# Rosetta Signal Fixes

## Overview

This page documents the two novel Rosetta 2 signal-handling fixes that form the foundation of the Endfield_FineWine project. These fixes address fundamental bugs in how Apple's Rosetta 2 translates x86_64 instructions on Apple Silicon, enabling Arknights: Endfield to run on macOS under CrossOver Wine.

**Status**: ✅ Implemented and verified. Both fixes are applied to CrossOver 26.3's Wine 11.0 build and are essential for the game to past the VMProtect/TenProtect protector stage.

**Confidence**: [high] — These fixes have been tested and verified on Apple M3/M4 chips running macOS 26.5/27.0.

---

## The Two Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Fix 1: Multi-byte NOP (`0F 1F`) Decode & Skip

**Problem**: VMProtect/TenProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix**: When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Code Location**: `dlls/ntdll/unix/signal_x86_64.c` — added a `case 0x1F` to the `handle_cet_nop` function that decodes the multi-byte NOP's length and advances `RIP` past it.

**Result**: VMProtect executes smoothly without crashing. The protector runs, and ACE fully loads — `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`).

**Confidence**: [high] — Verified on Apple M3/M4 chips; the protector's exception-based control flow now works correctly under Rosetta 2.

**Related**: This is a Rosetta-2 NOP-handling gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

### Fix 2: Privileged Instruction (`mov cr3`) Classification

**Problem**: The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix**: In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Code Location**: `dlls/ntdll/unix/signal_x86_64.c` — added privileged instruction detection in the `TRAP_x86_PRIVINFLT` case handler.

**Result**: ACE's anti-VM check passes completely. The game proceeds past the ACE driver check to the login screen.

**Confidence**: [high] — Verified on test hardware; ACE no longer reports error 13.

---

## Patch Files and Application

The fixes are applied as part of the broader patch set to CrossOver 26.3's Wine 11.0:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** (`patches/stage1-macos/`) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |

**Patches**: [`patches/stage1-macos/`](../patches/stage1-macos/) (our Rosetta fixes) + [`patches/stage2-dwproton/`](../patches/stage2-dwproton/) (dw-proton set).

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How the Fixes Enable the Broader Project

These two fixes are **stage 1** of the Endfield_FineWine solution. Without them, the game fails at the VMProtect/TenProtect protector stage (`EndfieldBase.dll`), before ACE even loads. With them applied:

1. **Stage 1 cleared**: The protector (`EndfieldBase.dll`) runs successfully, and ACE loads.
2. **Stage 2 enabled**: The dw-proton patches (int3 spoof, ntoskrnl em-backports, QPC timing) can now take effect.
3. **Full launch path open**: The game reaches the login screen and is playable.

**The two-stage model**:

```bash
STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
  ├─ Linux (dw-proton): PASSES
  └─ macOS (without fixes): FAILS — execute-fault at 0x6CD268 → collided-unwind loop → stack overflow

STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
  ├─ Linux (dw-proton): fails on stock Wine → THIS is what dw-proton fixes
  └─ macOS: UNREACHED without stage 1 fixes
```text

---

## Technical Details

### Fix 1: Multi-byte NOP Decoding

The `0F 1F` instruction group in x86_64 includes various forms:

| Bytes | Mnemonic | Meaning |
|-------|----------|---------|
| `0F 1F C0` | `nop r/m32` | NOP with ModRM byte |
| `0F 1F C1` | `nop ecx` | NOP with ECX operand |
| `0F 1F C9` | `nop r/m32` | NOP with ModRM byte |
| `0F 1F D0` | `nop r/m32` | NOP with ModRM byte |
| `0F 1F D1` | `nop r/m32` | NOP with ModRM byte |
| `0F 1F C0` | `nop r/m32` | NOP with ModRM byte (SIB-free) |
| `0F 1F /0` | `nop` | The `0F 1F C0` form (no displacement) |

The fix decodes the instruction using ModRM/SIB byte analysis to determine the exact length (2–7 bytes) and advances the instruction pointer past it. Since `0F 1F` NOPs have **zero side effects**, skipping them is semantically exact and safe.

### Fix 2: Privileged Instruction Detection

The `mov rbx, cr3` instruction (encoded as `48 0F 22 D8` on x86_64) is a privileged instruction that should generate a General Protection Fault (#GP) on real hardware. Under Rosetta 2, this fault classification is incorrect.

The fix uses Wine's existing `is_privileged_instr()` function to check the faulting opcode. If privileged, it delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, matching Linux behavior that ACE expects.

---

## Deployment and Verification

### Building with the Fixes

The fixes are included when building CrossOver's Wine from source using the project's build scripts:

```bash

# Build the patched Wine with all fixes

./scripts/build-wine.sh all

# Apply patches (included in the build)

git apply patches/stage1-macos/signal_x86_64.patch

# Rebuild Wine

./scripts/build-wine.sh build
```text

### Verifying the Fixes Work

After building and deploying the patched CrossOver:

1. Launch Endfield through `CrossOver_Endfield_Patch.app`
2. Verify the game reaches the login screen (not a crash loop)
3. Check for absence of "driver error 13" in logs
4. Confirm ACE modules load: `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`

### Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Game crashes immediately on launch | Fixes not applied or improperly built | Rebuild Wine with `./scripts/build-wine.sh all` and verify patches apply cleanly |
| "driver error 13" still appears | Privileged instruction fix not taking effect | Verify `is_privileged_instr()` is called in the `segv_handler`; check for conflicting patches |
| Protector loop (stack overflow) | NOP skip fix not active | Check `handle_cet_nop` has the `case 0x1F` branch; verify `RIP` advancement |
| Game launches but ACE fails later | Stage 2 patches missing | Ensure dw-proton patches (`patches/stage2-dwproton/`) are also applied |

---

## Related Documentation

| Document | What It Covers |
|----------|----------------|
| [`12-stage1-protector-fault.md`](12-stage1-protector-fault.md) | Full investigation record of the `EndfieldBase.dll` fault, root cause analysis, and experiment results |
| [`10-milestone-1-results.md`](10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver (the stage-1 protector loop) |
| [`01-ace-anticheat-and-endfield.md`](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and the Linux vs. macOS failure comparison |
| [`02-dwproton-ace-patches.md`](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape |
| [`07-rosetta-and-windows-spoofing.md`](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |
| [`13-working-solution.md`](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked |
| [`patches/stage1-macos/`](../patches/stage1-m
