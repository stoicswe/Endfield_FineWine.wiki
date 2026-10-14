# rosetta_signal_fixes

## Overview

The Rosetta signal fixes are two critical patches that resolve fundamental compatibility issues between Apple's Rosetta 2 translation layer and Wine's exception handling mechanism. These fixes enable protected Windows games (like Arknights: Endfield) to run properly on Apple Silicon Macs through CrossOver Wine.

## The Problem

When running x86_64 Windows applications through Rosetta 2 on Apple Silicon, certain CPU instructions trigger exceptions that Wine's exception handler cannot properly process. This leads to infinite exception loops and application crashes before they even begin.

## The Two Fixes

### Fix 1: Multi-byte NOP Exception Handling

**Location:** `dlls/ntdll/unix/signal_x86_64.c`

**Problem:** VMProtect and TenProtect protectors emit multi-byte `0F 1F` NOP instructions. Under standard x86 hardware, these are valid no-op instructions with zero side effects. However, under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing infinite loops.

**Solution:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
// In segv_handler, add case for 0x1F
case 0x1F:
    // Decode multi-byte NOP and skip it
    info->si_addr = (void*)((char*)info->si_addr + decode_nop_length(info->si_addr));
    break;
```html

**Impact:** This fix allows VMProtect/TenProtect protected applications to execute without crashing during their initial anti-debug checks.

### Fix 2: Privileged Instruction Classification

**Location:** `dlls/ntdll/unix/signal_x86_64.c`

**Problem:** The ACE (Anti-Cheat Expert) kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with "driver error 13".

**Solution:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
// In segv_handler, check for privileged instructions
if (is_privileged_instr(info->si_addr)) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION instead of ILLEGAL_INSTRUCTION
    info->p1 = EXCEPTION_PRIV_INSTRUCTION;
    return;
}
```html

**Impact:** This fix allows ACE's anti-VM checks to pass completely, enabling the anti-cheat system to initialize properly.

## Technical Details

### Implementation Location

Both fixes are implemented in the same file:
- `dlls/ntdbll/unix/signal_x86_64.c` (in the Wine source tree)

### Why These Are Necessary

1. **VMProtect/TenProtect Behavior:** These protectors use exception-based control flow as part of their anti-tampering mechanisms. They deliberately trigger specific CPU exceptions to detect debugging or virtualization.

2. **Rosetta 2 Translation Differences:** Rosetta 2's x86_64 to arm64 translation doesn't perfectly replicate all x86_64 exception behaviors, particularly around:
  - Multi-byte NOP instruction handling
  - Privileged instruction fault classification

3. **Wine's Exception Model:** Wine expects Windows-style exception delivery. When Rosetta delivers different exception types than expected, Wine's exception unwinding can enter infinite loops.

## Verification

These fixes can be verified by:

1. Building a custom CrossOver Wine with the patches applied
2. Running a protected application that would previously crash
3. Observing that the application progresses past its initial anti-debug checks

## Related Documentation

- [13-working-solution.md](13-working-solution.md) - Complete technical architecture and implementation details
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Investigation of the protector fault
- [10-milestone-1-results.md](10-milestone-1-results.md) - Failure signature capture and analysis
- [patches/stage1-macos/](../patches/stage1-macos/) - The actual patch files

## Integration

These fixes are automatically applied when building the patched Wine using:
```bash
./scripts/build-wine.sh all
```bash

The patches are located in `patches/stage1-macos/` and are applied during the build process.

## References

- WineHQ Bug 45083 - Related issue with VMProtect and Wine on macOS
- [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) - Additional context on Rosetta detection
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - Related patches from the dw-proton project
