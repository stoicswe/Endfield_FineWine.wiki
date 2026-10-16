# Rosetta 2 Signal Handling Fixes

> **Section:** How It Works  
> **Project:** Endfield_FineWine  
> **Status:** ✅ Implemented and verified  
> **Location in source:** `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler)

---

## Overview

Arknights: Endfield could not launch on Apple Silicon macOS under CrossOver because of two bugs in how Apple's **Rosetta 2** translation layer delivers CPU exceptions for x86_64 instructions. These bugs manifested as:

1. An infinite structured exception handling (SEH) loop caused by multi-byte `0F 1F` NOP instructions emitted by VMProtect/TenProtect.
2. ACE anti-cheat aborting with **"driver error 13"** because Rosetta 2 misclassified the privileged `mov rbx, cr3` instruction as an illegal instruction instead of a general-protection fault.

Both fixes live in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) and are general CrossOver-on-Apple-Silicon bugs — they affect any VMProtect/TenProtect-protected title, not just Endfield. They are worth upstreaming to CodeWeavers (see [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as prior art).

---

## How Rosetta 2 and Wine Handle Exceptions

To understand the fixes, it helps to understand the exception delivery chain on Apple Silicon:

| Component | Role |
|-----------|------|
| **Rosetta 2** | Translates x86_64 guest code to ARM64 at runtime and raises Mach/BSD signals when translated code faults. |
| **Wine (`ntdll.so`)** | Installs a Mach exception / POSIX signal handler (`segv_handler`) that converts hardware faults into Windows SEH exceptions (`EXCEPTION_ACCESS_VIOLATION`, `EXCEPTION_ILLEGAL_INSTRUCTION`, `EXCEPTION_PRIV_INSTRUCTION`, etc.). |
| **Game (Endfield)** | Installs its own SEH/VEH handlers to catch these exceptions as part of VMProtect obfuscation and ACE anti-VM checks. |

When Rosetta 2 raises a fault that Wine does not recognize or misclassifies, Wine delivers the wrong Windows exception code. The game's handler then takes the wrong code path, leading to infinite unwind loops, stack overflows, or anti-cheat aborts.

---

## Bug 1: Rosetta Faults on Multi-byte NOP (`0F 1F`)

### Symptoms

- The game crashes immediately during protector initialization.
- Logs show repeated `EXCEPTION_ACCESS_VIOLATION (c0000005)` execute-faults at a constant unmapped address (e.g. `0x6CD268`).
- Wine reports `unwind_exception_handler detected collided unwind`.
- After ~273 nested exceptions, `virtual_setup_exception stack overflow` kills the thread.
- The process relaunches and loops indefinitely.

### Root Cause

VMProtect/TenProtect ("tpshell") emits multi-byte `0F 1F` NOP instructions pervasively — over 100,000 per launch. For example:

| Bytes | Instruction | Meaning |
|-------|-------------|---------|
| `0F 1F C1` | `nop ecx` | Multi-byte NOP, group `0F 1F /0` |
| `0F 1F 00` | `nop eax` | Multi-byte NOP, group `0F 1F /0` |

On real x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`). Wine's existing `handle_cet_nop` hack already skipped CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on, but it had **no case for `0F 1F`**. The NOP fell through to `EXCEPTION_ILLEGAL_INSTRUCTION`, triggering the protector's SEH handler, which jumped back to a bad address, re-faulted, and nested forever.

### The Fix

A new `case 0x1F` was added to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`. When an illegal-instruction fault is received on `0x0F 0x1F`:

1. Decode the instruction length (ModR/M byte, optional SIB byte, and optional displacement).
2. Advance `RIP` past the instruction.
3. Resume execution — the NOP has no side effects, so skipping it is semantically exact and safe.

```c
/* Conceptual representation of the fix in signal_x86_64.c */
case 0x1F: {
    /* 0F 1F is a multi-byte NOP. Decode its length and skip it. */
    rip += decode_nop_length(faulting_rip);
    break;
}
```text

### Result

- `c000001d` (illegal instruction) count drops to zero.
- The protector runs cleanly and ACE loads.
- This cleared **Stage 1** of the launch chain.

---

## Bug 2: Privileged Instruction (`mov cr3`) Misclassification

### Symptoms

- ACE anti-cheat aborts during driver initialization with **"driver error 13"**.
- Logs show `err:ntoskrnl:KeBugCheckEx` or equivalent ACE failure during `DriverEntry`.
- The game never reaches the login screen.

### Root Cause

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```asm
mov rbx, cr3    ; privileged instruction, ring 0 only
```text

On real x86 hardware or Linux KVM/Wine, executing this in user space causes a **General Protection Fault (`#GP`)**, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues normally.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid opcode fault** instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, the handler now inspects the faulting opcode using Wine's existing `is_privileged_instr()` helper. If the instruction is privileged, it delivers `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior.

```c
/* Conceptual representation of the fix in signal_x86_64.c */
if (is_privileged_instr(faulting_opcode)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
} else {
    deliver_exception(EXCEPTION_ILLEGAL_INSTRUCTION);
}
```text

### Result

- ACE's anti-VM `CR3` check passes completely.
- The "driver error 13" abort is eliminated.
- ACE initializes and the game proceeds past the kernel-driver shim stage.

---

## Implementation Details

### File and Functions

| Item | Detail |
|------|--------|
| **File** | `dlls/ntdll/unix/signal_x86_64.c` |
| **Primary function** | `segv_handler` |
| **Helper function** | `handle_cet_nop` (extended) |
| **Architecture guard** | `__x86_64__` (only compiles into x86_64 Wine builds under Rosetta 2) |

### Patch Inventory

The two Rosetta fixes are part of `patches/stage1-macos/` in the repository. They are applied alongside the dw-proton stage-2 patches (`patches/stage2-dwproton/`).

| Patch | Origin | Purpose |
|-------|--------|---------|
| `signal_x86_64.c` | **Endfield_FineWine (novel)** | `0F 1F` NOP-skip + privileged-instruction → `PRIV_INSTRUCTION` |
| `kernel32/module.c` | dw-proton | `KiUser*Dispatcher` int3 stub spoof |
| `ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` QPC timing |
| `ntoskrnl.exe/*` | dw-proton | 17 `ntoskrnl.exe` em-backports |

### Build and Deploy

The fixes are built as part of the minimal 64-bit-only Wine tree and surgically swapped into CrossOver:

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Swap the patched modules into CrossOver

./scripts/swap-into-crossover.sh

# 3. Verify the patched app seals correctly

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```javascript

Only three modules are swapped into CrossOver; the fix for Bug 1 lives in `ntdll.so`:

| Module | CrossOver Path | Contains |
|--------|---------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

> **Note:** After swapping `ntdll.so`, the script adds `@loader_path/../../../lib64` to its `LC_RPATH` via `install_name_tool` so `cxcompatdb.so` (and thus D3DMetal) loads correctly. See [05-swapping-into-crossover.md](05-swapping-into-crossover.md) for the full recipe.

---

## Verification

### What Success Looks Like

After applying the fixes and launching through `CrossOver_Endfield_Patch.app`:

1. **No `c000001d` (illegal instruction) faults** from `0F 1F` NOPs.
2. **No `collided unwind` / `stack overflow`** loops in `EndfieldBase.dll`.
3. **ACE loads fully** — `ACE-Base64.dll`, `ACE-Service64.exe`, and `ACE-BASE.sys` register without "driver error 13".
4. The game reaches the **login screen**.

### Debug Logging

To capture signal-related failures:

```bash
DEBUG=light ./scripts/launch-endfield.sh

# or for full CrossOver logging:

DEBUG=1 ./scripts/launch-endfield.sh
```text

Look for:
- `seh:dispatch_exception code=c000001d` — indicates an illegal instruction was not handled (Bug 1 not applied).
- `err:ntoskrnl:KeBugCheckEx` — indicates ACE aborting (Bug 2 not applied, or stage-2 patches missing).
- `set_graphics_backend using d3dmetal as the graphics backend` — confirms the `LC_RPATH` fix is working.

---

## Relationship to Other Fixes

The Rosetta signal fixes are **Stage 1** of a two-stage launch chain:

```text
STAGE 1 — Protector self-check (EndfieldBase.dll / VMProtect / TenProtect)
          ├─ Fix: 0F 1F NOP skip (signal_x86_64.c)
          └─ Fix: mov cr3 → EXCEPTION_PRIV_INSTRUCTION (signal_x86_64.c)
          → Result: Protector runs, ACE loads

STAGE 2 — ACE init (ntoskrnl shim + dispatcher spoof + timing)
          ├─ Fix: KiUser*Dispatcher int3 spoof (kernel32.dll)
          ├─ Fix: 17 ntoskrnl.exe em-backports (ntoskrnl.exe)
          └─ Fix: NtDelayExecution QPC timing (ntdll.so)
          → Result: Game reaches login screen and gameplay
```text

Stage 1 must clear before Stage 2 is reachable. The dw-proton patches alone cannot fix the macOS launch because the game never gets past the protector loop on stock CrossOver.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `c000001d` faults +
