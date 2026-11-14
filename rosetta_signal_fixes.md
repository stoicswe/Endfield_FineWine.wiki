# Rosetta 2 Signal Fixes

> **How It Works** — The two novel Rosetta 2 bug fixes that make Arknights: Endfield launch on Apple Silicon.

---

## Overview

Apple's **Rosetta 2** translates x86_64 instructions to ARM64 at runtime. For most Windows games this translation is seamless, but **Arknights: Endfield**'s anti-tamper protector (VMProtect / TenProtect "tpshell") and **ACE anti-cheat** driver rely on precise CPU exception behavior that Rosetta 2 gets wrong in two specific cases. These are not Wine bugs — they are **Rosetta 2 translation gaps** that manifest only on Apple Silicon.

This page documents the two fixes discovered and implemented in `dlls/ntdll/unix/signal_x86_64.c` — the Wine x86_64 Unix signal handler. Both fixes are **general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect-protected title, not just Endfield.

```mermaid
flowchart LR
    Game["Endfield.exe<br>(VMProtect / ACE)"]
    Game -->|"0F 1F NOPs"| Rosetta["Rosetta 2<br>Translation"]
    Rosetta -->|"erroneously raises<br>EXC_BAD_INSTRUCTION"| NOPFix["Fix 1:<br>Decode & skip 0F 1F"]
    
    ACE["ACE-BASE.sys<br>mov rbx, cr3"]
    ACE -->|"probe for VM"| Rosetta
    Rosetta -->|"raises invalid-opcode<br>instead of #GP"| PRIVFix["Fix 2:<br>Deliver EXCEPTION_PRIV_INSTRUCTION"]
    
    NOPFix -->|"VMProtect executes<br>smoothly"| Working["Game Launches ✅"]
    PRIVFix -->|"ACE anti-VM check<br>passes"| Working
```html

---

## Fix 1: Rosetta Faults on a Multi-Byte NOP (`0F 1F`)

### The Problem

VMProtect (the anti-tamper protector embedded in `EndfieldBase.dll`) emits multi-byte `0F 1F` NOPs by the hundreds of thousands per launch. For example:

```text
0F 1F C1   =   nop ecx   (multi-byte NOP, Intel opcode group 0F 1F /0)
```text

On standard x86 hardware, these are valid no-op instructions with **zero side effects**. Under Rosetta 2, however, certain forms of `0F 1F` erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION` / `EXCEPTION_ILLEGAL_INSTRUCTION`, exception code `c000001d`).

This triggers Wine's SEH (Structured Exception Handling) exception path. The protector's own SEH handler processes the fault, but during its unwind it jumps to a mis-computed recovery address (`0x6CD268`), which is unmapped on macOS. The result is an infinite recursive fault loop:

```text
EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)
  → Protector SEH handler at EndfieldBase.dll+0x4b02d0
    → Jumps to unmapped 0x6CD268
      → EXCEPTION_ACCESS_VIOLATION (c0000005, execute fault)
        → Wine reports "collided unwind"
          → Re-invokes handler → re-jumps to 0x6CD268 → re-faults
            → ~273 nested exception frames
              → virtual_setup_exception stack overflow
                → Thread dies → game relaunches → loop
```javascript

**This failure occurs before ACE even loads.** It is the stage-1 blocker that must be cleared before any dw-proton anti-cheat patches become relevant.

> **Prior art:** WineHQ Bug 45083 documents an identical signature (recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow") for a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine. Status: NEW, never fixed publicly.

### The Fix

The fix adds a `case 0x1F` to Wine's existing `handle_cet_nop()` function in `dlls/ntdll/unix/signal_x86_64.c`. This function already handles CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — it simply had no case for `0F 1F`.

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */
static int handle_cet_nop(void)
{
    /* ... existing 0F 1E handling ... */
    
    /* NEW: handle 0F 1F multi-byte NOPs */
    case 0x1F:
    {
        /* Decode the multi-byte NOP length:
        - 0F 1F /0  → mod/rm byte, optional SIB, optional displacement
        - 0F 1F /1  → same with different mod/rm encoding
        - 0F 1F /2  → same
        - 0F 1F /3  → same
        - 0F 1F /4  → same
        - 0F 1F /5  → same
        - 0F 1F /6  → same
        - 0F 1F /7  → same
         */
        unsigned char modrm = *(unsigned char *)(RIP + 2);
        int len = 3;  /* 0F 1F + mod/rm minimum */
        
        /* Handle SIB byte (modrm.mod != 0x3 && modrm.rm == 0x4) */
        if ((modrm & 0xC7) == 0x04)  /* mod != 11, rm == 100 (SIB follows) */
            len++;
        
        /* Handle displacement (modrm.mod == 0x00 && modrm.rm == 0x05,
        - or modrm.mod == 0x01/0x02 with rm != 0x04) */
        if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x05)
            len += 4;  /* disp32 */
        else if ((modrm & 0xC0) == 0x40)
            len += 1;  /* disp8 */
        else if ((modrm & 0xC0) == 0x80)
            len += 4;  /* disp32 */
        
        /* A 0F 1F /0 NOP has zero side effects — skip it */
        RIP += len;
        return 1;  /* exception handled */
    }
}
```text

### Why This Is Safe

A `0F 1F` multi-byte NOP is semantically a no-op. It:
- Does not modify any registers
- Does not access memory
- Does not affect flags
- Does not change control flow

Skipping it by advancing `RIP` past the instruction is therefore **exactly equivalent** to executing it. There is no correctness concern.

### Verification

After applying this fix:
- `c000001d` (illegal instruction) count: **0** (was 23,227+ per launch)
- `0x6CD268` execute-fault count: **0**
- Stack overflow / collided unwind: **0**
- VM protector runs, ACE fully loads, game reaches login screen

---

## Fix 2: Rosetta Mis-Classifies Privileged Instructions (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the **CR3** control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3    ; Read page table base register (ring-0 only)
```text

On real x86 hardware (or Linux KVM/Wine), executing this in user space causes a **General Protection Fault (#GP)**. Wine converts this to `EXCEPTION_PRIV_INSTRUCTION`, and ACE's SEH handler catches it and continues — this is expected behavior.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the **wrong exception code**, fails internal verification, and aborts with **"driver error 13"**.

The key difference:

| Environment | Hardware behavior | Wine exception code | ACE result |
|---|---|---|---|
| Real x86 / Linux KVM | `#GP` (General Protection Fault) | `EXCEPTION_PRIV_INSTRUCTION` | ✅ Passes |
| **Rosetta 2** | Invalid opcode fault | `EXCEPTION_ILLEGAL_INSTRUCTION` | ❌ "driver error 13" |

### The Fix

In `segv_handler` (the x86_64 signal handler in `dlls/ntdll/unix/signal_x86_64.c`), before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, the handler now inspects the faulting opcode using Wine's existing `is_privileged_instr()` function:

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case: */
static int segv_handler(void *addr, uint64_t flags)
{
    /* ... existing CET NOP handling ... */
    
    /* Check if this is a privileged instruction mis-classified by Rosetta 2 */
    if (is_privileged_instr((unsigned char *)RIP)) {
        /* Rosetta 2 raised an invalid-opcode fault for a privileged instruction.
        - On real hardware this would be a #GP, which Wine reports as
        - EXCEPTION_PRIV_INSTRUCTION. Deliver that instead so ACE's
        - anti-VM check passes. */
        return handle_exception(EXCEPTION_PRIV_INSTRUCTION, info);
    }
    
    /* Fall through to default illegal-instruction handling */
    return handle_exception(EXCEPTION_ILLEGAL_INSTRUCTION, info);
}
```javascript

The `is_privileged_instr()` function checks for instructions that can only execute at ring 0, including:
- `MOV reg, CRn` (control register access)
- `MOV reg, DRn` (debug register access)
- `LTR`, `STR` (task register)
- `CLTS`, `SMSW`, `LMSW`, etc.
- `IN`, `OUT` I/O instructions
- `HLT`, `RDMSR`, `WRMSR`, etc.

### Why This Is Correct

The fix makes Rosetta 2 behavior match Linux/x86 behavior. On Linux, a privileged instruction in user space always raises `#GP`, never an invalid-opcode. By delivering `EXCEPTION_PRIV_INSTRUCTION`, Wine presents the same exception to the Windows program regardless of whether it's running on real hardware, Linux KVM, or Rosetta 2.

This is a **compatibility fix**, not an evasion hack — it makes the Rosetta 2 environment behave like the environments ACE was designed to run on.

---

## The Patch Files

Both fixes live in a single patch file:

```text
patches/x64/stage1-macos/0001-rosetta-signal-fixes.patch
```text

**Target file:** `dlls/ntdll/unix/signal_x86_64.c`

**What it modifies:**
- `segv_handler()` — adds privileged instruction detection
- `handle_cet_nop()` — adds `0F 1F` multi-byte NOP decoding

**Total size:** ~120 lines of C

### How to Apply

The patch is applied during the build process by `scripts/build-wine.sh`:

```bash

# The patch is automatically applied in the "apply" step:

./scripts/build-wine.sh apply

# Or apply manually:

cd build/wine-src
git apply ../../patches/x64/stage1-macos/0001-rosetta-signal-fixes.patch
```bash

### Build Requirements

These fixes only apply to **x86_64** Wine builds (not native ARM64), because:
1. The `segv_handler` is in the x86_64 signal handling path
2. Rosetta 2 only exists for x86_64 → ARM64 translation
3. The privileged instruction detection relies on x86 opcode semantics

```bash

# Verify you're building for x86_64 (under Rosetta 2):

arch -x86_64 bash
./scripts/build-wine.sh all
```bash

---

## Technical Deep Dive

### How Rosetta 2 Delivers Exceptions

Understanding the fix requires understanding how Rosetta 2 delivers CPU exceptions to x86_64 processes:

```text
x86_64 Instruction (e.g., 0F 1F C1)
    → Rosetta 2 translates to ARM64
    → ARM64 executes translation
    → On invalid 0F 1F: ARM64 raises undefined-instruction exception
    → macOS delivers SIGILL to the process
    → Wine's segv_handler catches SIGILL
    → Wine synthesizes Windows exception (EXCEPTION_ILLEGAL_INSTRUCTION)
    → Windows SEH dispatch
```text

The bug is that Rosetta 2 raises the **wrong kind of fault** for certain x86 instructions. The fix compensates at the Wine layer by reclassifying the exception.

### The Signal Handler Flow

```c
/* Simplified flow in segv_handler: */
void segv_handler(void *addr, uint64_t flags)
{
    switch (flags) {
    case TRAP_x86_ILLEGAL_INSTR:
        /* 1. Check for CET NOPs Rosetta wrongly faults on */
        if (handle_cet_nop()) return;  /* ← Fix 1: 0F 1F case added here */
        
        /* 2. Check for privileged instructions Rosetta mis-classified */
        if (is_privileged_instr((unsigned char *)RIP))
            return handle_exception(EXCEPTION_PRIV_INSTRUCTION, info);  /* ← Fix 2 */
        
        /* 3. Default: illegal instruction */
        return handle_exception(EXCEPTION_ILLEGAL_INSTRUCTION, info);
        
    case TRAP_x86_PRIVINFLT:
        /* Existing: handle general protection fault */
        return handle_exception(EXCEPTION_PRIV_INSTRUCTION, info);
        
    default:
        /* ... other fault types ... */
    }
}
```text

### Interaction with dw-proton Patches

These two Rosetta fixes are **stage 1** — they clear the protector fault so the game reaches ACE initialization. Once past this, the **stage 2** dw-proton patches become relevant:

| Stage | What it fixes | Patches |
|---|---|---|
| **Stage 1** | Rosetta 2 signal handling (this page) | `patches/x64/stage1-macos/` |
| **Stage 2** | ACE anti-cheat compatibility | `patches/x64/stage2-dwproton/` |

Stage 1 must be cleared before Stage 2 has any effect — the game never reaches ACE init while the protector fault is active.

---

## Verification & Testing

### How to Verify the Fixes Are Active

```bash

# 1. Build with the patches applied

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Launch the game with debug logging

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
    "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+seh,+unwind,+ntoskrnl" \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# 4. Check the log for:

# - NO "c000001d" (illegal instruction) exceptions

# - NO "collided unwind" messages

# - NO "stack overflow" in virtual_setup_exception

# - ACE modules loading: ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys

```text

### Expected Log Output (Working)

```text
seh:dispatch_exception code=c000000
