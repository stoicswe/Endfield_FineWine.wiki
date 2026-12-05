# Rosetta Signal Fixes

## Overview

This page documents the two novel Rosetta 2 signal handling fixes that enable Arknights: Endfield to run on Apple Silicon macOS under CrossOver Wine. These fixes address fundamental bugs in how Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler) and are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. They are referenced in WineHQ Bug 45083 and are worth upstreaming to CodeWeavers.

## Bug 1: Multi-byte NOP (`0F 1F`) Faults

### Problem
VMProtect (the anti-tamper used by Endfield) emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

### Fix
When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

### Result
VMProtect executes smoothly without crashing. This fix cleared stage 1 — the protector runs and ACE loads.

## Bug 2: Privileged Instruction (`mov reg, cr3`) Mis-classification

### Problem
The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with "driver error 13".

### Fix
In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### Result
ACE's anti-VM check passes completely.

## Technical Implementation

### The Fix Location
Both fixes are implemented in the `segv_handler` function within Wine's x86_64 Unix signal handler. The key changes involve:

1. **NOP fix**: Decoding the multi-byte NOP instruction and advancing the instruction pointer past it
2. **Privileged instruction fix**: Checking if an instruction is privileged and delivering the correct exception type

### How They Work Together
These two fixes address the two distinct failure points that prevented Endfield from launching:
- Bug 1 fixes the VMProtect/TenProtect protector (`EndfieldBase.dll`)
- Bug 2 fixes the ACE anti-cheat kernel driver probe

Together, they allow the game to progress past the initial protector check and into the ACE initialization phase, where the dw-proton patches (covered elsewhere) take over.

## Discovery and Development

### How the Fixes Were Found
The fixes were discovered through reverse engineering of the Endfield failure signature captured on July 14, 2026. The failure manifested as:

1. An `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM)
2. A `mov rbx, cr3` instruction being mis-classified under Rosetta 2

### Key Insights
- The AVX-512 hypothesis was initially suspected but disproven - the actual instruction was a NOP, not AVX-512
- The collided-unwind loop and stack overflow are portable C code - byte-identical on macOS and Linux
- The root cause is that `0x6CD268` is mapped+executable on Linux but unmapped on macOS
- Rosetta 2 synthesizes `ERROR_sig` (the x86 page-fault error byte that yields bit `0x08`) differently than the Linux kernel

### Upstreaming
These fixes are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. They are referenced in WineHQ Bug 45083 and should be upstreamed to CodeWeavers.

## Broader Context

### Role in the Compatibility Stack
These Rosetta signal fixes are the foundation upon which the broader Endfield_FineWine compatibility layer is built. Without them, the game would fail at the very first stage - the VMProtect protector check. They enable:

1. The VMProtect protector to run successfully
2. ACE anti-cheat to initialize
3. The Unity engine to load
4. Graphics rendering through D3DMetal

### Related Documentation
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Detailed investigation of the stage-1 protector fault
- [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) - Rosetta 2 detection surface and Windows/OS spoofing
- [13-working-solution.md](13-working-solution.md) - The working solution that got Endfield running
- [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) - Pre-work summary of the project

## Troubleshooting

### Common Issues

1. **If the game still fails after these fixes:**
   - Ensure the patched Wine modules are properly swapped into CrossOver
   - Verify the bundle identifier has been changed to `com.codeweavers.CrossOvEF`
   - Check that the launcher path has been updated to target the patched app

2. **Performance considerations:**
   - These fixes enable the game to launch, but performance tuning is covered in [graphics-performance.md](graphics-performance.md)
   - Memory management and FEX patches are documented in [project-information/29-performance-analysis.md](project-information/29-performance-analysis.md)

3. **Known limitations:**
   - These fixes address stage 1 of the compatibility problem
   - Stage 2 (dw-proton ACE patches) and stage 3 (timing/QPC fixes) are covered in other documentation
   - The game may still require additional fixes for specific updates or configurations

### Verification
To verify these fixes are working:
1. Launch Endfield through the patched CrossOver app
2. Check for successful login screen rendering
3. Confirm ACE modules load without "driver error 13"
4. Monitor CX_LOG for successful module loads

## Conclusion

The two Rosetta 2 signal handling fixes are critical enablers for running Arknights: Endfield on Apple Silicon macOS. By addressing the VMProtect protector exception handling and the ACE anti-cheat privileged instruction mis-classification, these fixes clear the path for the broader compatibility layer to function. They represent general CrossOver-on-Apple-Silicon