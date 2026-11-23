# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works · **Page:** rosetta_signal_fixes · **Project:** Endfield_FineWine
>
> **Status:** ✅ Implemented and verified · **Component:** Wine `ntdll` signal handler · **Affected builds:** CrossOver 26.3 / Wine 11.0 x86_64 under Rosetta 2

The Rosetta 2 signal handling fixes are two novel patches to Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) that allow **Arknights: Endfield** — and other VMProtect/TenProtect-protected games — to run on Apple Silicon macOS under CrossOver. Without them, the game crashes during protector initialization before the ACE anti-cheat even loads.

These fixes address bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware. They are general CrossOver-on-Apple-Silicon bugs, not Endfield-specific workarounds, and are worth reporting upstream to CodeWeavers (see [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as a related reference).

---

## Table of Contents

1. [Overview](#overview)
2. [Why These Fixes Are Needed](#why-these-fixes-are-needed)
3. [Bug 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)](#bug-1-rosetta-faults-on-multi-byte-nop-0f-1f)
4. [Bug 2: Rosetta Mis-classifies Privileged Instructions (`mov reg, cr3`)](#bug-2-rosetta-mis-classifies-privileged-instructions-mov-reg-cr3)
5. [Implementation Details](#implementation-details)
6. [Code Examples](#code-examples)
7. [Deployment](#deployment)
8. [Testing and Verification](#testing-and-verification)
9. [Related Documentation](#related-documentation)
10. [Troubleshooting](#troubleshooting)

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The Rosetta 2 signal fixes clear **layer 1** (the protector) and unblock **layer 2** (ACE's kernel driver probe). They live alongside CrossOver's existing `handle_cet_nop` hack, which already skipped CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — but had no case for `0F 1F`.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| Fix1["Rosetta Fix 1: Decode & skip NOP faults"]
    Fix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| Fix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Fix2 --> Success["Game reaches ACE init & login screen"]
```html

---

## Why These Fixes Are Needed

On Apple Silicon, CrossOver Wine runs as an **x86_64 build translated by Rosetta 2** (x86_64 → arm64). Rosetta 2 translates x86_64 instructions at runtime and raises CPU exceptions when it encounters instructions it cannot handle correctly. Wine's signal handler (`segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`) converts Mach exceptions into Windows Structured Exception Handling (SEH) exceptions.

Two specific mismatches between Rosetta 2 behavior and Windows/x86 expectations break Endfield:

| # | Symptom | Root Cause | Effect on Endfield |
|---|---------|------------|-------------------|
| 1 | `EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`) on `0F 1F` NOPs | Rosetta 2 erroneously raises illegal-instruction faults on valid multi-byte NOPs | VMProtect protector enters an infinite SEH collided-unwind loop → stack overflow → game crashes before ACE loads |
| 2 | `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` on `mov rbx, cr3` | Rosetta 2 generates an invalid-opcode fault instead of a General Protection Fault (`#GP`) for privileged instructions | ACE's anti-VM probe receives the wrong exception code, fails verification, and aborts with **"driver error 13"** |

Without Fix 1, the game never reaches ACE. Without Fix 2, ACE initializes but immediately fails its kernel-driver check.

---

## Bug 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

### The Problem

VMProtect (the protector inside `EndfieldBase.dll`) emits multi-byte `0F 1F` NOPs **pervasively** — over 23,000 times during a single launch. Examples:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F 00` | `nop eax` | Multi-byte NOP, modrm `/0` |
| `0F 1F C1` | `nop ecx` | Multi-byte NOP, modrm `/1` |
| `0F 1F 40 00` | `nop [rax+0x00]` | Multi-byte NOP with displacement |

On real x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` **erroneously raise an illegal-instruction fault** (`EXC_BAD_INSTRUCTION`).

Wine's `segv_handler` already contains CrossOver's `handle_cet_nop` hack, which skips CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on. However, it had **no case for `0F 1F`**, so these NOPs fell through to `c000001d`.

### The Consequence

The protector's SEH handler catches the illegal-instruction fault, but during its unwind it jumps to a computed address (e.g. `0x6CD268`) that is unmapped under Wine. This triggers another execute-fault, which re-enters the same handler — a **collided unwind**. Each re-fault nests a fresh exception frame. After ~273 iterations, the guard page is hit:

```text
err:virtual:virtual_setup_exception stack overflow
```text

The thread dies from stack exhaustion, the process relaunches, and the loop repeats indefinitely. The game never reaches the ACE stage.

### The Fix

When an illegal-instruction fault is received on `0x0F 0x1F`:

1. Decode the instruction length (mod/rm byte, optional SIB byte, and displacement).
2. Increment `RIP` past the instruction.
3. Resume execution — the NOP has zero side effects, so skipping it is **semantically exact and safe**.

This is implemented as a new `case 0x1F` in `handle_cet_nop` within `dlls/ntdll/unix/signal_x86_64.c`.

**Result:** `c000001d` faults drop to zero, the stack overflow disappears, and the protector runs to completion. ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` registering `\\Device\\ACE-BASE`).

---

## Bug 2: Rosetta Mis-classifies Privileged Instructions (`mov reg, cr3`)

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3    ; Read CR3 (ring-0 only instruction)
```text

On real x86 hardware or under Linux KVM/Wine, executing this in user space causes a **General Protection Fault** (`#GP`). Wine converts `#GP` to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues normally.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails its internal verification, and aborts with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` — matching Linux behavior.

**Result:** ACE's anti-VM check passes completely. The driver-error-13 abort is eliminated.

---

## Implementation Details

### File Location

Both fixes reside in:

```javascript
dlls/ntdll/unix/signal_x86_64.c
```javascript

Specifically within the `segv_handler` function, in the `TRAP_x86_PRIVINFLT` case, alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks.

### Patch Files

The fixes are distributed as part of the repository's patch set:

| Patch File | Location | Contents |
|------------|----------|----------|
| `signal_x86_64.c` patch | `patches/x64/stage1-macos/` | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |

### Relationship to Existing Code

- **CrossOver's `handle_cet_nop`**: Already skips `0F 1E` (RDSSP) NOPs. The new `0F 1F` case extends this pattern.
- **`is_privileged_instr()`**: Existing Wine helper used to identify privileged instructions. Reused for the `mov cr3` fix.
- **`emulate_xgetbv`**: Related Rosetta workaround for AVX-512 handling (not part of these two fixes, but in the same file).

### Scope

These are **general CrossOver-on-Apple-Silicon bugs**. They affect any VMProtect/TenProtect-protected game or any software using kernel-driver-style privileged probes under Rosetta 2. They are not Endfield-specific.

---

## Code Examples

### Fix 1: `0F 1F` NOP Skip (Conceptual)

```c
/* In handle_cet_nop, within segv_handler */
case 0x1F: {
    /* 0F 1F is a multi-byte NOP with zero side effects.
    - Rosetta 2 erroneously faults on some forms. Decode the
    - instruction length and skip past it. */
    int len = decode_nop_length(faulting_rip);
    context->__rip += len;
    return EXCEPTION_CONTINUE_EXECUTION;
}
```html

### Fix 2: Privileged Instruction Classification (Conceptual)

```c
/* In segv_handler, TRAP_x86_PRIVINFLT case */
if (is_privileged_instr(faulting_opcode)) {
    /* Rosetta 2 raises invalid-opcode instead of #GP for
    - privileged instructions like mov rbx, cr3. Deliver
    - EXCEPTION_PRIV_INSTRUCTION to match Linux/Windows behavior. */
    return deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
}
```text

### Full Signal Handler Context

The fixes sit within Wine's x86_64 Unix signal handler:

```c
/* dlls/ntdll/unix/signal_x86_64.c */
static void segv_handler(int sig, siginfo_t *si, void *context)
{
    /* ... existing Mach exception handling ... */
    
    switch (trapno)
    {
    case TRAP_x86_PRIVINFLT:
        /* Existing CrossOver hack: skip CET NOPs Rosetta faults on */
        if (handle_cet_nop(context)) return;
        
        /* NEW: Skip 0F 1F multi-byte NOPs Rosetta faults on */
        if (handle_0f1f_nop(context)) return;
        
        /* NEW: Deliver PRIV_INSTRUCTION for privileged instructions */
        if (is_privileged_instr(opcode))
            return deliver_priv_instruction_exception();
        
        /* Fall through to illegal instruction */
        /* ... */
    }
}
```python

---

## Deployment

The Rosetta signal fixes are applied as part of the standard FineWine Patcher build and deployment pipeline.

### Step 1: Build the Patched Wine

```bash
cd Endfield_FineWine

# Build all components (deps, fetch, apply patches, configure, build)

./scripts/build-wine.sh all
```bash

The `apply` step applies all patches from `patches/x64/stage1-macos/` (including the signal fixes) and `patches/x64/stage2-dwproton/` (dw-proton ACE patches).

### Step 2: Deploy into CrossOver

```bash

# Copy CrossOver 26.3, swap in patched modules, re-seal, verify

./scripts/swap-into-crossover.sh
```javascript

This produces `/Applications/CrossOver_Endfield_Patch.app` containing:

| Module | Location | Contains |
|--------|----------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Step 3: Create the Bottle and Run

```bash
./scripts/create-bottle.sh

# Then launch the game from the Gryphline launcher in the patched app

```bash

---

## Testing and Verification

### Verifying Fix 1 (NOP Skip)

Capture a launch log and confirm no `c000001d` (illegal instruction) faults appear:

```bash
CX_LOG="$HOME/endfield-de
