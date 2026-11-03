# Rosetta 2 Signal Handling Fixes

> **Part of the [How It Works](../README.md#technical-architecture-under-the-hood) documentation.**
> These fixes are the **foundation** that allows Arknights: Endfield to run on Apple Silicon — they resolve two distinct bugs in how Rosetta 2 delivers CPU exceptions to Wine's signal handler, which previously caused the VMProtect/TenProtect protector (`EndfieldBase.dll`) and the ACE anti-cheat kernel driver (`ACE-BASE.sys`) to fail catastrophically.

---

## Overview

When running x86_64 Windows applications on Apple Silicon via CrossOver/Wine, the entire Wine process executes under **Rosetta 2** (Apple's x86_64 → ARM64 dynamic binary translator). Rosetta 2 translates x86_64 instructions to ARM64 at runtime, but it has two documented bugs in how it raises CPU exceptions for certain instruction patterns:

| Bug | Instruction Pattern | Rosetta's Fault | Expected Behavior | Impact |
|-----|---------------------|-----------------|-------------------|--------|
| **1** | Multi-byte `NOP` (`0F 1F …`) | `EXC_BAD_INSTRUCTION` → `EXCEPTION_ILLEGAL_INSTRUCTION` | Silent no-op (zero side effects) | VMProtect/TenProtect emits 100k+ of these → infinite SEH loop → stack overflow |
| **2** | `mov reg, cr3` (privileged) | Invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION` | General Protection Fault (`#GP`) → `EXCEPTION_PRIV_INSTRUCTION` | ACE kernel driver's anti-VM probe fails → "driver error 13" |

Both fixes live in **`dlls/ntdll/unix/signal_x86_64.c`** inside Wine's x86_64 Unix signal handler (`segv_handler`). They are **general CrossOver-on-Apple-Silicon bugs** — any title using VMProtect/TenProtect or a kernel-mode anti-cheat that probes `CR3` will hit them (cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)).

---

## Bug 1: Rosetta Faults on Multi-Byte `NOP` (`0F 1F`)

### The Problem

VMProtect/TenProtect ("tpshell" in `EndfieldBase.dll`) emits **multi-byte `NOP` instructions** pervasively — over **23,000 per launch** in Endfield's case. Common forms include:

```bash
0F 1F C1    = nop ecx
0F 1F 44 00 00  = nop [rax+rax*1+0x0]
0F 1F 84 00 00 00 00 00  = nop [rax+rax*1+0x00000000]
```text

On real x86 hardware and Linux/KVM, these are valid no-op instructions with **zero side effects**. Under Rosetta 2, however, certain encodings of the `0F 1F` (multi-byte NOP) opcode **erroneously raise an illegal-instruction fault** (`EXC_BAD_INSTRUCTION` / `SIGILL`).

Wine's signal handler (`segv_handler` → `TRAP_x86_PRIVINFLT`) converts this to `EXCEPTION_ILLEGAL_INSTRUCTION` and dispatches it to the protector's SEH handler. The protector's handler (at `EndfieldBase.dll+0x4b02d0`) attempts to resume, but because the faulting instruction was a `NOP` with no side effects, the handler **re-computes the same bad target** (`0x6CD268`) and faults again. This creates a **collided-unwind loop**:

```text
EXCEPTION_ACCESS_VIOLATION (c0000005) at 0x6CD268
  → SEH handler at EndfieldBase.dll+0x4b02d0 catches it
  → unwind_exception_handler detects "collided unwind", resumes original unwind
  → handler continuation re-jumps to 0x6CD268 → re-faults
  → repeats ~273 times until guard page hit
  → virtual_setup_exception: "stack overflow" → abort_thread(1)
  → game relaunches → infinite loop
```javascript

**Result:** The game never reaches ACE initialization — it dies in the protector.

### The Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `handle_cet_nop()` (extended)

CrossOver already had a hack called `handle_cet_nop` that skips CET-space `0F 1E` (RDSSP) NOPs which Rosetta also mis-handles. We **added a `case 0x1F`** to decode and skip the multi-byte `NOP` family:

```c
/* Existing CET NOP handler (0F 1E) */
static BOOL handle_cet_nop(THREAD *thread, EXCEPTION_RECORD *exc, CONTEXT *ctx)
{
    unsigned char *rip = (unsigned char *)ctx->Rip;
    if (rip[0] == 0x0f && rip[1] == 0x1e) { /* 0F 1E = CET NOP (RDSSP) */
        ctx->Rip += 2;  /* skip the two-byte instruction */
        return TRUE;
    }
    return FALSE;
}

/* NEW: Handle 0F 1F multi-byte NOPs */
static BOOL handle_multibyte_nop(THREAD *thread, EXCEPTION_RECORD *exc, CONTEXT *ctx)
{
    unsigned char *rip = (unsigned char *)ctx->Rip;
    if (rip[0] == 0x0f && rip[1] == 0x1f) { /* 0F 1F = multi-byte NOP */
        size_t len = 2;  /* base opcode */
        unsigned char modrm = rip[2];
        len++;  /* ModR/M byte */
        if ((modrm & 0xc7) == 0x04) {  /* SIB byte present */
            len++;
            unsigned char sib = rip[3];
            if ((sib & 0x07) == 0x05 && (modrm & 0xc0) == 0x00) {
                len += 4;  /* 32-bit displacement */
            }
        }
        /* Displacement handling per ModR/M mod field */
        switch (modrm >> 6) {
            case 0x01: len += 1; break;  /* 8-bit disp */
            case 0x02: len += 4; break;  /* 32-bit disp */
        }
        ctx->Rip += len;  /* skip the entire NOP — zero side effects */
        return TRUE;
    }
    return FALSE;
}

/* In segv_handler, TRAP_x86_PRIVINFLT case: */
if (handle_cet_nop(thread, exc, ctx) || handle_multibyte_nop(thread, exc, ctx)) {
    return EXCEPTION_CONTINUE_EXECUTION;
}
```text

**Why this is safe:** A `NOP` by definition has **no architectural side effects** — it modifies no registers, no flags, no memory. Skipping it is semantically identical to executing it.

**Result:** All 23,000+ `0F 1F` NOPs are silently skipped. The protector runs cleanly, ACE loads, and the game proceeds to the next stage.

---

## Bug 2: Rosetta Mis-classifies `mov reg, cr3` (Privileged Instruction)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) performs an **anti-virtual-machine probe** by executing:

```asm
mov rbx, cr3    ; read CR3 control register (ring-0 only)
```text

On real hardware, Linux/KVM, and Windows, executing a privileged instruction in user mode (CPL=3) raises a **General Protection Fault (`#GP`)**. Wine's signal handler converts `#GP` to **`EXCEPTION_PRIV_INSTRUCTION`** (0xC0000096), which ACE's SEH handler expects and catches — the check passes.

Under **Rosetta 2**, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine's `segv_handler` (in the `TRAP_x86_PRIVINFLT` case) defaulted to delivering **`EXCEPTION_ILLEGAL_INSTRUCTION`** (0xC000001D). ACE received the wrong exception code, failed its internal verification, and aborted with **"driver error 13"**.

### The Fix

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Location:** `segv_handler` → `TRAP_x86_PRIVINFLT` case

Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, we **inspect the faulting opcode** using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, we deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux/Windows behavior:

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */

/* First, handle CET NOPs and multi-byte NOPs (Bug 1) */
if (handle_cet_nop(thread, exc, ctx) || handle_multibyte_nop(thread, exc, ctx)) {
    return EXCEPTION_CONTINUE_EXECUTION;
}

/* NEW: Check for privileged instructions that Rosetta mis-classifies */
unsigned char *rip = (unsigned char *)ctx->Rip;
/* is_privileged_instr() is Wine's existing x86 decoder helper */
if (is_privileged_instr(rip)) {
    /* Deliver the exception code Windows/Linux would: PRIV_INSTRUCTION */
    exc->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
    exc->ExceptionFlags = EXCEPTION_NONCONTINUABLE;
    exc->NumberParameters = 0;
    return EXCEPTION_EXECUTE_HANDLER;
}

/* Fall through to existing illegal-instruction handling */
exc->ExceptionCode = EXCEPTION_ILLEGAL_INSTRUCTION;
```html

**The `is_privileged_instr()` helper** (in `dlls/ntdll/unix/signal_i386.c`, shared) recognizes:
- `MOV CRx` (control registers: CR0, CR2, CR3, CR4, CR8)
- `MOV DRx` (debug registers)
- `LGDT`, `LIDT`, `LLDT`, `LTR`
- `CLTS`, `HLT`, `INVD`, `WBINVD`, `INVLPG`
- `RDMSR`, `WRMSR`, `RDPMC`, `RDTSC`, `RDTSCP`
- `VMX`/`SVM` instructions, etc.

**Result:** ACE's `mov rbx, cr3` probe now receives `EXCEPTION_PRIV_INSTRUCTION`, its SEH handler catches it, the anti-VM check passes, and the driver initializes successfully.

---

## Combined Impact

| Stage | Before Fixes | After Fixes |
|-------|--------------|-------------|
| **Protector (`EndfieldBase.dll`)** | Infinite SEH loop → stack overflow → relaunch loop | Runs cleanly; 23k+ NOPs skipped |
| **ACE User-Mode (`ACE-Base64.dll`)** | Never reached | Loads and initializes |
| **ACE Kernel Driver (`ACE-BASE.sys`)** | "driver error 13" on `mov cr3` probe | `DriverEntry` succeeds; `\\Device\\ACE-BASE` created |
| **Game Engine (`unityplayer.dll`)** | Never reached | Loads; renders login screen |

---

## Why These Are General Fixes (Not Endfield-Specific)

1. **VMProtect/TenProtect is widely used** — hundreds of Windows titles use this protector family. All emit `0F 1F` NOPs pervasively. Any such title on CrossOver/Apple Silicon will hit Bug 1.

2. **Kernel anti-cheats probe `CR3`** — reading the page-table base register is a standard anti-VM technique. Any kernel-mode anti-cheat (ACE, BattlEye, EAC, Vanguard, etc.) that runs under Wine on Apple Silicon will hit Bug 2.

3. **WineHQ Bug 45083** — documents a VMProtect 3.x application (MetaTrader 5) with the **identical exception family** (recursive `c0000005` + collided unwind + stack overflow) on macOS Wine, working fine on Linux. Status: **NEW**, unfixed upstream.

4. **CrossOver's existing `handle_cet_nop`** — proves CodeWeavers already knew Rosetta mis-handles certain NOP-space opcodes (`0F 1E`). Our fix extends the same pattern to `0F 1F`.

---

## Patch Location & Application

The fixes are in **`patches/x64/stage1-macos/`**:

```bash
patches/x64/stage1-macos/
├── 0001-ntdll-Add-0F-1F-multi-byte-NOP-skip-in-signal-handler.patch
└── 0002-ntdll-Deliver-PRIV_INSTRUCTION-for-privileged-instructions.patch
```bash

Applied during the build by `scripts/build-wine.sh` (between `fetch` and `configure` stages):

```bash
./scripts/build-wine.sh apply  # git apply all patches including stage1-macos/
```bash

The patched `ntdll.so` is then swapped into CrossOver by `scripts/swap-into-crossover.sh`:

```bash

# Swapped module:

lib/wine/x86_64-unix/ntdll.so  ← contains BOTH fixes
```bash

---

## Verification

### Runtime Logs (with `WINEDEBUG=+seh,+unwind`)

**Before fix (Bug 1):**
```text
seh:dispatch_exception code=c000001d (EXCEPTION_ILLEGAL_INSTRUCTION) addr=...
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow 1984 bytes
```text

**After fix (Bug 1):**
```text

# No c000001d, no collided unwind, no stack overflow

trace:seh:RtlAddVectoredExceptionHandler ...
```text

**Before fix (Bug 2):**
```text
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0   # "Wace" = driver error 13
```text

**After fix (Bug 2):**
```text
trace:ntoskrnl:IoCreateDeviceSecure ... L"\\Device\\ACE-BASE"
trace:ntoskrnl:KeRegisterBugCheckCallback ...

# Driver initializes, no bugcheck

```bash

### Quick Test

```bash

# Build and deploy

./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh 2>&1 | grep -E "(0F 1F|PRIV_INSTRUCTION|ACE-BASE)"
```html

Expected: No `0F 1F` faults, `PRIV_INSTRUCTION` delivered for `mov cr3`, `ACE-BASE` device created.

---

## Upstreaming

These fixes are **candidates for upstreaming to CodeWeavers CrossOver** (and potentially Wine):

- **Bug 1** extends the existing `handle_cet_nop` pattern — minimal, safe, follows precedent.
- **Bug 2** uses Wine's own `is_privileged_instr()` decoder — correct architecture, no heuristics.

Reference: **WineHQ Bug 45083**
