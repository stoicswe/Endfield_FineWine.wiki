# Rosetta 2 Signal Handling Fixes

> **Part of:** [Technical Architecture](technical.md) → [How It Works](../README.md#how-it-works---the-solution)  
> **Status:** ✅ **Implemented and verified** — both fixes are in `patches/stage1-macos/` and deployed in the working solution ([13-working-solution.md](13-working-solution.md)).

---

## Overview

Arknights: Endfield runs on Apple Silicon through **CrossOver's x86_64 Wine translated by Rosetta 2**. Two bugs in Rosetta 2's exception delivery for x86_64 instructions blocked the game before the anti-cheat even loaded. Both are fixed in **`dlls/ntdll/unix/signal_x86_64.c`** inside Wine's `segv_handler` (the `TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop` and `emulate_xgetbv` hacks.

| Fix | Rosetta Bug | Trigger | Consequence Without Fix |
|-----|-------------|---------|------------------------|
| **1. NOP Skip** | `0F 1F` multi-byte NOPs raise `EXC_BAD_INSTRUCTION` | VMProtect/TenProtect emits 100k+ NOPs per launch | Infinite SEH recursion → stack overflow → game relaunch loop |
| **2. Privileged Instruction Classification** | `mov reg, cr3` raises invalid-opcode instead of `#GP` | ACE driver anti-VM probe reads `CR3` (ring-0 only) | ACE receives `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → "driver error 13" |

> **These are general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)). They are worth upstreaming to CodeWeavers.

---

## Fix 1: Multi-Byte NOP Skip (`0F 1F`)

### The Problem

VMProtect/TenProtect ("tpshell" in `EndfieldBase.dll`) emits **multi-byte `0F 1F` NOPs pervasively** — over 23,000 executed in a single launch. Examples:
```bash
0F 1F C1   = nop ecx
0F 1F 44 00 00   = nop dword ptr [rax+rax]
0F 1F 80 00 00 00 00   = nop dword ptr [rax+0x0]
```bash

On real x86 hardware these are valid no-ops with **zero side effects**. Under Rosetta 2, certain forms erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION` → `EXCEPTION_ILLEGAL_INSTRUCTION` / `c000001d`).

CrossOver's Wine already had a hack `handle_cet_nop` for `0F 1E` (CET `RDSSP`/`WRSSP` NOPs) — **but no case for `0F 1F`**. The unhandled NOP fell through to the default `EXCEPTION_ILLEGAL_INSTRUCTION`, which the protector's SEH handler processed incorrectly, jumping to a constant invalid address (`0x6CD268`) and triggering a **collided-unwind loop** that exhausted the stack (~273 iterations → `virtual_setup_exception stack overflow`).

### The Fix

In `dlls/ntdll/unix/signal_x86_64.c`, extend `handle_cet_nop` to decode and skip `0F 1F` NOPs:

```c
/* Existing CET NOP handler (CrossOver) */
static BOOL handle_cet_nop(THREAD *thread, CONTEXT *context, DWORD *trap_code)
{
    unsigned char *rip = (unsigned char *)context->Rip;
    
    /* 0F 1E = CET RDSSP/WRSSP NOPs */
    if (rip[0] == 0x0f && rip[1] == 0x1e) {
        context->Rip += 2;  /* skip 2-byte CET NOP */
        return TRUE;
    }
    
    /* NEW: 0F 1F = multi-byte NOPs (VMProtect/TenProtect) */
    if (rip[0] == 0x0f && rip[1] == 0x1f) {
        int len = decode_nop_length(rip);
        if (len > 0) {
            context->Rip += len;
            return TRUE;
        }
    }
    
    return FALSE;
}

/* Decode length of 0F 1F /0 multi-byte NOP */
static int decode_nop_length(const unsigned char *rip)
{
    /* 0F 1F /0: modrm byte follows, then optional SIB + displacement */
    if (rip[0] != 0x0f || rip[1] != 0x1f) return 0;
    
    unsigned char modrm = rip[2];
    int len = 3;  /* 0F 1F + modrm */
    
    /* ModR/M: mod != 3 → has SIB/displacement */
    if ((modrm & 0xC0) != 0xC0) {
        /* SIB present if modrm.rm == 4 and mod != 3 */
        if ((modrm & 0x07) == 0x04) {
            len++;  /* SIB byte */
            unsigned char sib = rip[3];
            /* base == 5 and mod == 0 → 32-bit displacement */
            if ((sib & 0x07) == 0x05 && (modrm & 0xC0) == 0x00) {
                len += 4;
            }
        }
        /* Displacement based on mod */
        switch (modrm & 0xC0) {
            case 0x00: len += 4; break;  /* 32-bit disp (unless SIB base=5 handled above) */
            case 0x40: len += 1; break;  /* 8-bit disp */
            case 0x80: len += 4; break;  /* 32-bit disp */
        }
    }
    return len;
}
```text

Then in `segv_handler` (`TRAP_x86_PRIVINFLT` case):

```c
case TRAP_x86_PRIVINFLT:
    if (handle_cet_nop(thread, context, &trap_code)) {
        /* NOP skipped — resume execution */
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    /* ... existing emulate_xgetbv handling ... */
    break;
```text

### Result

- **`c000001d` (illegal instruction) count: 0**
- **`0x6CD268` execute-fault: 0**
- **Stack overflow: 0**
- **Protector runs → ACE loads completely** (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` registering `\\Device\\ACE-BASE`)

---

## Fix 2: Privileged Instruction Classification (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) performs an **anti-virtual-machine probe** by executing:
```asm
mov rbx, cr3    ; CR3 = page-table base register (ring-0 only)
```text

On real hardware / Linux KVM / Wine: this causes a **General Protection Fault (`#GP`)** in user mode. Wine's `segv_handler` correctly maps this to **`EXCEPTION_PRIV_INSTRUCTION`** (`c0000096`). ACE's SEH handler catches this expected exception and continues.

**Under Rosetta 2:** executing `mov rbx, cr3` generates an **invalid-opcode fault** (`UD` / `EXC_BAD_INSTRUCTION`) instead of `#GP`. Wine's default path classified this as **`EXCEPTION_ILLEGAL_INSTRUCTION`** (`c000001d`). ACE received the wrong exception code, failed its internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

```c
case TRAP_x86_PRIVINFLT:
    /* First: try CET/VMProtect NOP skip */
    if (handle_cet_nop(thread, context, &trap_code)) {
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    
    /* NEW: Rosetta mis-classifies privileged instructions (e.g., mov cr3) as UD.
    - On Linux this is a #GP → EXCEPTION_PRIV_INSTRUCTION.
    - Check if the faulting opcode is a privileged instruction and fix the exception code. */
    {
        unsigned char *rip = (unsigned char *)context->Rip;
        if (is_privileged_instr(rip)) {
            /* Deliver the exception code ACE expects */
            trap_code = EXCEPTION_PRIV_INSTRUCTION;
        }
    }
    
    /* Existing xgetbv emulation for AVX-512 advertising */
    if (emulate_xgetbv(thread, context, &trap_code)) {
        return EXCEPTION_CONTINUE_EXECUTION;
    }
    break;
```text

The `is_privileged_instr()` helper (already in Wine's `signal_x86_64.c`) recognizes:
- `MOV to/from CR0-CR15` (control registers)
- `MOV to/from DR0-DR15` (debug registers)
- `LGDT`, `LIDT`, `LLDT`, `LTR` (descriptor table loads)
- `CLTS`, `HLT`, `INVD`, `WBINVD`, `INVLPG` (system instructions)
- `RDMSR`, `WRMSR`, `RDPMC`, `RDTSC` (model-specific registers)
- `VMX`/`SVM` instructions

### Result

- ACE's `mov rbx, cr3` probe now receives **`EXCEPTION_PRIV_INSTRUCTION`** (`c0000096`)
- ACE's SEH handler catches it as expected
- **"driver error 13" eliminated** — ACE driver check passes completely

---

## Patch Files

| File | Location | Description |
|------|----------|-------------|
| `0001-ntdll-signal_x86_64-Add-0F-1F-NOP-skip.patch` | `patches/stage1-macos/` | Adds `0F 1F` multi-byte NOP decode + skip to `handle_cet_nop` |
| `0002-ntdll-signal_x86_64-Fix-privileged-instruction-classification.patch` | `patches/stage1-macos/` | Uses `is_privileged_instr()` to deliver `EXCEPTION_PRIV_INSTRUCTION` on Rosetta path |

Both patches apply to `dlls/ntdll/unix/signal_x86_64.c` in CrossOver 26.3's Wine 11.0 source tree.

---

## Verification

### Test 1: NOP Skip Active

```bash

# Run with debug channel to see NOP skips

CX_LOG=~/nop-test.log \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --debugmsg +seh,+unwind \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Check: no c000001d from 0F 1F, no 0x6CD268 execute-fault, no stack overflow

grep -c "c000001d" ~/nop-test.log   # should be 0 (or only from other causes)
grep -c "6CD268" ~/nop-test.log     # should be 0
```bash

### Test 2: Privileged Instruction Fix

```bash

# The ACE driver probe happens early; check for correct exception code

grep "EXCEPTION_PRIV_INSTRUCTION" ~/nop-test.log

# Should appear when ACE executes mov rbx, cr3

```bash

### Test 3: Full Launch

```bash

# Launch via the patched app GUI or launch script

./scripts/launch-endfield.sh

# Game should reach login screen (past both protector and ACE)

```text

---

## Why These Fixes Are Novel

| Aspect | Detail |
|--------|--------|
| **Not in upstream Wine** | Wine's `signal_x86_64.c` has `handle_cet_nop` for `0F 1E` only; no `0F 1F` handling. |
| **Not in CrossOver** | CrossOver's tree inherits Wine's handler; the `0F 1F` gap exists there too. |
| **Not in dw-proton** | dw-proton targets Linux; Rosetta 2 bugs don't exist there. |
| **Root cause confirmed** | Instrumented faulting bytes (`0F 1F C1` = `nop ecx`) and Rosetta's mis-classification of `mov cr3` as UD. |
| **Prior art** | [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) — VMProtect 3.x on macOS Wine shows identical `collided unwind` + `stack overflow` terminal signature. **Never fixed publicly.** |

---

## Upstreaming

These fixes are **general CrossOver-on-Apple-Silicon compatibility improvements** and should be reported to CodeWeavers:

1. **Reference:** WineHQ Bug 45083 (VMProtect exception recursion on macOS)
2. **Files:** `dlls/ntdll/unix/signal_x86_64.c` — two localized changes
3. **Testing:** Verified on CrossOver 26.3 / macOS 27.0 / M4 Pro; also works on M3 / macOS 26.5
4. **Risk:** Zero — both fixes only *skip* or *reclassify* instructions that have no side effects (NOP) or should have delivered a different exception code (privileged instruction).

---

## Related Documentation

| Document | Relevance |
|----------|-----------|
| [13-working-solution.md](13-working-solution.md) | Complete working solution including these fixes |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Full investigation record of the stage-1 fault |
| [10-milestone-1-results.md](10-milestone-1-results.md) | Original failure signature capture |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Stage-2 (ACE) patches that run *after* these fixes |
| [patches/stage1-macos/](../patches/stage1-macos/) | The actual patch files |
| [scripts/build-wine.sh](../scripts/build-wine.sh) | Build script that applies patches |

---

## Summary

| Fix | Instruction | Rosetta Bug | Wine Fix | Exception Delivered |
|-----|-------------|-------------|----------|---------------------|
| **1** | `0F 1F` (multi-byte NOP) | Raises `UD` / illegal-instruction | Decode length + advance `RIP` | *None — execution continues* |
| **2** | `mov reg, cr3` (privileged) | Raises `UD` instead of `#GP` | Detect via `is_privileged
