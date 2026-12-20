# Rosetta 2 Signal Fixes

## Overview

FineWine relies on two critical Rosetta 2 signal-handling fixes to enable Windows games to run on Apple Silicon Macs. These fixes address how Rosetta 2 translates x86_64 instructions to ARM64, specifically handling edge cases that cause crashes in protected games like Arknights: Endfield.

Both fixes are implemented in `dlls/ntdll/unix/signal_x86_64.c` within the patched Wine build and are described in detail in the engineering notes [12](12-stage1-protector-fault.md) and [13](13-working-solution.md).

## Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

### Problem

VMProtect (used by Endfield's `EndfieldBase.dll` as "tpshell") emits multi-byte `0F 1F` NOPs pervasively (over 23,000 per launch). On real x86 hardware these are valid no-ops, but under Rosetta 2, some forms raise an illegal-instruction fault. Wine's SEH handling turns this into an endless recursive fault loop ("collided unwind") and stack overflow before the game even loads.

### Fix

On an illegal-instruction fault at a `0F 1F /0` NOP, decode the instruction length (prefixes, ModRM, SIB, displacement) and move `RIP` past it. `LOCK`-prefixed, reserved `/reg` and incomplete encodings still fault.

**Code location:** `dlls/ntdll/unix/signal_x86_64.c`, `handle_cet_nop` function

**Result:** The VMProtect-protected code runs without crashing, allowing the game to proceed past the protector stage.

### Technical Details

The fix adds a `case 0x1F` to the `handle_cet_nop` function that:
1. Decodes the instruction length using the ModRM byte and optional SIB/displacement
2. Advances `RIP` past the entire NOP instruction
3. Returns successfully without triggering an exception

This is semantically exact since `0F 1F /0` NOPs have zero side effects - they are true no-ops on all x86 implementations.

### Prior Art

This is a known class of problem documented in [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083), where VMProtect-3.x 64-bit apps run fine on Linux Wine but fault on macOS Wine with the identical exception family.

## Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

### Problem

The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware (and under Wine on Linux) this raises a General Protection Fault (`#GP`) in user space, which Wine turns into `EXCEPTION_PRIV_INSTRUCTION`; ACE's SEH handler catches that and continues.

Under Rosetta 2 the instruction raises an *invalid opcode* fault instead, so Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE got the wrong exception code, failed its check, and aborted with **"driver error 13"**.

### Fix

In the illegal-instruction path, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting instruction with Wine's `is_privileged_instr()`. If it's privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`, as on Linux.

**Code location:** `dlls/ntdll/unix/signal_x86_64.c`, privileged instruction detection in the signal handler

**Result:** ACE's anti-VM check passes, allowing the anti-cheat to initialize correctly.

### Technical Details

The fix adds a check in the illegal-instruction fault handler:
1. Identify the faulting instruction using `is_privileged_instr()`
2. If the instruction is privileged (like `mov cr3`), deliver `EXCEPTION_PRIV_INSTRUCTION`
3. Otherwise, fall through to the default `EXCEPTION_ILLEGAL_INSTRUCTION` handling

This ensures ACE receives the correct exception type it expects on Linux, preventing the "driver error 13" abort.

## Implementation Context

Both fixes are part of the minimal Wine build required for FineWine. The patch set is applied during the build process via `scripts/build-wine.sh` and is described in the engineering notes [04](04-building-crossover-wine.md).

The fixes are guarded by `#ifdef __x86_64__` since they apply to the x86_64 Wine build that runs under Rosetta 2 on Apple Silicon. A native arm64 CrossOver build would not include these fixes as the `#ifdef` guard would exclude them.

## Related Documentation

- [12](12-stage1-protector-fault.md) - Detailed investigation of the protector fault and Rosetta NOP fix
- [13](13-working-solution.md) - The complete working solution including both Rosetta fixes and dw-proton patches
- [07](07-rosetta-and-windows-spoofing.md) - Rosetta 2 detection surface and Windows/OS spoofing
- [02](02-dwproton-ace-patches.md) - The dw-proton ACE patches that follow the protector fix
- [04](04-building-crossover-wine.md) - Building the patched Wine from source

## Troubleshooting

If games fail after applying these fixes:

1. **Verify the patched Wine build** - Ensure the build includes both fixes via `git diff` or checking the build logs
2. **Check Rosetta 2 is installed** - `softwareupdate --install-rosetta --agree-to-license`
3. **Verify CrossOver 26.3** - The fixes are built against CrossOver 26.3 Wine base
4. **Review the failure signature** - If ACE still fails, check whether the issue is in stage 2 (dw-proton patches) rather than stage 1 (Rosetta fixes)
5. **Consult the engineering notes** - The project maintains detailed logs of what works and what doesn't

## Why These Fixes Matter

These two Rosetta 2 signal fixes are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game under CrossOver on macOS. They are worth upstreaming to CodeWeavers as [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) and represent the difference between a game that won't launch and one that reaches the login screen.

Without these fixes, Endfield displays the "Installs, Will Not Run" status that CodeWeavers officially reports, and the game cannot proceed past the VMProtect protector stage.