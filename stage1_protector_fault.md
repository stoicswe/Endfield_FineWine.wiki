# stage1_protector_fault

## Overview

The `EndfieldBase.dll` protector fault represents the critical path blocker in running Arknights: Endfield on macOS through CrossOver Wine. This document details the investigation, root cause analysis, and resolution of the stage 1 failure that prevented the game from even loading the ACE anti-cheat system.

## The Critical Path Problem

### Initial Failure Signature

When attempting to launch Endfield on macOS using stock CrossOver 26.3/27, the game would fail before reaching the ACE anti-cheat initialization stage. The failure manifested as:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow
```javascript

This resulted in a stack overflow after approximately 273 iterations of the exception handler re-entering itself.

### Why This Was Critical

Unlike the Linux dw-proton fixes that address missing `ntoskrnl.exe` functions, this failure occurred **before** ACE even loaded. The protector (VMProtect/TenProtect "tpshell") in `EndfieldBase.dll` was failing during its initial anti-debug/environment checks.

## Root Cause Analysis

### The Instruction That Broke Everything

Through instrumentation of the illegal instruction handler, we discovered the root cause:

```assembly
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

### The Rosetta 2 Problem

Rosetta 2, Apple's x86_64 to ARM64 translation layer, was raising an `EXC_BAD_INSTRUCTION` fault on this seemingly valid multi-byte NOP instruction. Wine's `segv_handler` in `signal_x86_64.c` already had a CrossOver hack (`handle_cet_nop`) for CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on, but it had **no case for `0F 1F`**.

### Why VMProtect Uses These NOPs

VMProtect emits multi-byte `0F 1F` NOPs extensively (over 23,000 per launch) as part of its code obfuscation strategy. Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, however, some forms of `0F 1F` erroneously raise an illegal-instruction fault.

## The Fix

### Implementation Location

The fix was implemented in `dlls/ntdll/unix/signal_x86_64.c` as part of the stage 1 patches.

### The Solution Code

```c
// In handle_cet_nop function, added case for 0F 1F multi-byte NOPs
case 0x1F:
    // Decode the multi-byte NOP length (mod/rm, SIB byte, and displacement)
    // and increment RIP past the instruction
    // This is semantically exact and safe since 0F 1F NOPs have no side effects
    info->rip += decode_multibyte_nop_length(info->rip);
    break;
```html

### Complete Patch Set

The stage 1 fix involved:

1. **Rosetta NOP-skip fix**: Handle `0F 1F` multi-byte NOPs that Rosetta faults on
2. **Privileged instruction fix**: Correct handling of `mov cr3` instructions that ACE uses as anti-VM probes

## The Two Novel Rosetta 2 Bug Fixes

### Bug 1: Multi-byte NOP Exception

**Problem**: VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing infinite loops.

**Fix**: When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment `RIP` past the instruction.

**Result**: VMProtect executes smoothly without crashing.

### Bug 2: Privileged Instruction Misclassification

**Problem**: ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code and aborted with "driver error 13".

**Fix**: In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result**: ACE's anti-VM check passes completely.

## Impact on the Project

### Before the Fix

- Endfield would crash during protector initialization
- ACE anti-cheat never loaded
- Game was completely unplayable
- Community consensus was that CrossOver + Endfield was impossible

### After the Fix

- Protector runs successfully
- ACE anti-cheat loads and initializes
- Game progresses to login screen
- First known working setup on macOS

## Related Documentation

- [13-working-solution.md](13-working-solution.md) - Complete solution including all patches
- [10-milestone-1-results.md](10-milestone-1-results.md) - Detailed failure capture and analysis
- [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) - Platform comparison
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - Linux fixes that informed macOS work
- [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) - Rosetta detection surface

## Technical Details

### Memory Layout Observations

The fault target `0x6CD268` was a constant absolute address that the protector assumed was valid. This address was:
- Unmapped on macOS Wine
- Mapped and executable on Linux Wine
- Computed from the protector's internal logic, not a simple base+offset calculation

### Exception Handling Chain

1. Protector triggers execute-fault at `0x6CD268`
2. Wine's exception handler catches it as `EXCEPTION_ACCESS_VIOLATION`
3. Protector's SEH handler attempts recovery
4. Recovery jumps back to same invalid address
5. Loop repeats 273 times until stack overflow

### Why This Was macOS-Specific

The same `EndfieldBase.dll` protector runs correctly on Linux under dw-proton because:
- Linux signal handling differs from macOS Mach exceptions
- Rosetta 2's x86_64 translation behaves differently than native Linux x86_64
- Memory layout and exception delivery paths vary between platforms

## Lessons Learned

1. **Rosetta 2 has specific instruction translation bugs** that affect protected Windows code
2. **Multi-byte NOPs are not always safe** under translation layers
3. **Exception handling differences** between platforms can break anti-tamper technology
4. **Prior art exists** (WineHQ Bug 45083) for similar VMProtect issues under Wine-on-macOS

## Future Considerations

These Rosetta 2 fixes are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game. They should be reported to CodeWeavers for upstreaming, with WineHQ Bug 45083 as reference.
