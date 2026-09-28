# Rosetta Signal Fixes

## Overview

The Rosetta Signal Fixes are two critical patches that address Apple Silicon-specific bugs in how Rosetta 2 translates and raises CPU exceptions for x86_64 instructions. These fixes are essential for running Arknights: Endfield on macOS through CrossOver Wine, as they resolve exception handling issues that would otherwise cause the game to crash before even reaching the anti-cheat stage.

## The Two Novel Discoveries

### 1. Multi-byte NOP Exception Handling

**Problem:** Rosetta 2 incorrectly raises illegal-instruction faults on multi-byte NOP instructions (`0F 1F` family).

**Root Cause:** VMProtect/TenProtect obfuscation emits hundreds of thousands of `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). On standard x86 hardware, these are valid no-op instructions with zero side effects. However, under Rosetta 2 translation, certain forms of `0F 1F` erroneously trigger `EXC_BAD_INSTRUCTION`.

**Impact:** This caused an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game could even load.

**Fix Location:** `dlls/ntdll/unix/signal_x86_64.c`

**Implementation:** Added a case to `handle_cet_nop` function to decode multi-byte NOPs and advance RIP past them:

```c
// In signal_x86_64.c, segv_handler function
case 0x1F: {
    // Decode multi-byte NOP (0F 1F /r)
    // Extract modrm, optional SIB, and displacement bytes
    // Advance RIP past the instruction
    break;
}
```text

**Result:** VMProtect executes smoothly without crashing, allowing the game to proceed to ACE initialization.

### 2. Privileged Instruction Classification

**Problem:** Rosetta 2 misclassifies privileged instructions like `mov rbx, cr3` as invalid opcodes instead of general protection faults.

**Root Cause:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`, causing ACE to abort with "driver error 13".

**Impact:** ACE anti-cheat fails to initialize, preventing the game from launching.

**Fix Location:** `dlls/ntdll/unix/signal_x86_64.c`

**Implementation:** Enhanced `segv_handler` to check faulting opcode against Wine’s `is_privileged_instr()` before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
// In signal_x86_64.c, segv_handler function
if (is_privileged_instr(rip, faulting_opcode)) {
    exception = EXCEPTION_PRIV_INSTRUCTION;
    // Set appropriate exception information
    break;
}
```javascript

**Result:** ACE's anti-VM check passes completely, allowing the anti-cheat to initialize properly.

## Technical Details

### File: `dlls/ntdll/unix/signal_x86_64.c`

This file contains the core exception handling logic for x86_64 Wine builds under Rosetta 2. The fixes modify the `segv_handler` function to:

1. **Handle multi-byte NOPs:** When an illegal instruction fault occurs on `0x0F 0x1F`, decode the instruction length and advance RIP past it.

2. **Classify privileged instructions:** Before treating an illegal instruction as `EXCEPTION_ILLEGAL_INSTRUCTION`, check if it's a privileged instruction that should generate `EXCEPTION_PRIV_INSTRUCTION`.

### Architecture Considerations

- **x86_64-specific:** Both fixes are guarded by `#ifdef __x86_64__`, meaning they only apply to x86_64 Wine builds (the only configuration where Rosetta 2 translation occurs).
- **Rosetta 2 dependency:** These fixes are specific to Apple Silicon's Rosetta 2 translation layer and won't affect Linux Wine builds.
- **Compatibility:** The fixes maintain Windows-faithful exception behavior while accommodating Rosetta 2's translation quirks.

## Why These Fixes Matter

### Project Impact

These fixes resolve the **stage-1 blocker** that prevented Arknights: Endfield from even reaching the ACE anti-cheat stage. Without them:

1. The VMProtect/TenProtect protector layer would crash with a collided-unwind loop
2. The game would never progress to ACE initialization
3. The dw-proton anti-cheat patches (stage-2) would never be reached

### Broader Significance

These fixes are not just specific to Endfield—they represent a **general class of Rosetta 2 compatibility issues** that affect any VMProtect/TenProtect-protected game running under CrossOver on Apple Silicon. They address WineHQ Bug 45083, which documents similar issues with protected games on macOS.

## Testing and Verification

### Reproduction Steps

To verify these fixes work:

1. Build the custom Wine with the patches applied
2. Deploy into CrossOver using `scripts/swap-into-crossover.sh`
3. Launch Endfield
4. Observe that the game progresses past the VMProtect protector to ACE initialization

### Expected Behavior

- **Before fix:** Game crashes with `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268`, followed by collided-unwind loop and stack overflow
- **After fix:** Game loads past VMProtect, ACE initializes successfully, and the game reaches the login screen

## Integration with dw-proton

These fixes work alongside the dw-proton anti-cheat patches:

1. **Stage 1 (Rosetta fixes):** Resolve the VMProtect/TenProtect exception handling loop
2. **Stage 2 (dw-proton):** Handle ACE kernel API backports and dispatcher spoofing

The dw-proton patches include their own `#ifdef __x86_64__` guards, confirming that the int3 dispatcher spoof also depends on the x86_64/Rosetta configuration.

## Files Modified

### Primary Patch: `patches/stage1-macos/`

The main fix is contained in `patches/stage1-macos/` directory:

```text
patches/stage1-macos/
├── 0001-rosetta-nop-fix.patch
└── 0002-rosetta-privileged-instr-fix.patch
```text

These patches are applied to CrossOver 26.3's Wine 11.0 during the build process.

## Build Integration

### Build Script

The fixes are automatically integrated when building Wine:

```bash

# Build the patched Wine with all fixes

./scripts/build-wine.sh all

# This applies:

# 1. Rosetta signal fixes (stage1-macos)

# 2. dw-proton anti-cheat patches (stage2-dwproton)

# 3. Other necessary patches

```bash

### Deployment

After building, the patched Wine modules are deployed into CrossOver:

```bash

# Deploy into CrossOver with the fixes

./scripts/swap-into-crossover.sh
```bash

## Related Documentation

For a complete understanding of the Endfield_FineWine project, see:

- [13-working-solution.md](13-working-solution.md) - The complete working solution
- [10-milestone-1-results.md](10-milestone-1-results.md) - The actual failure signature captured
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Detailed investigation of the stage-1 fault
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - dw-proton anti-cheat patches (stage-2)

## Future Considerations

### Upstream Integration

These fixes should be upstreamed to CodeWeavers as they represent general Rosetta 2 compatibility issues affecting any VMProtect/TenProtect-protected game on Apple Silicon.

### Native ARM64 Transition

As CrossOver moves toward native ARM64 builds (dropping Rosetta 2), these fixes may become less relevant. However, the underlying exception handling issues may persist in different forms.

### Broader Compatibility

These fixes establish a pattern for handling Rosetta 2-specific exception translation issues that may be needed for other compatibility projects on Apple Silicon.

## Conclusion

The Rosetta Signal Fixes are foundational to the Endfield_FineWine project. They resolve critical exception handling issues that would otherwise prevent the game from even reaching the anti-cheat stage. By addressing Rosetta 2's incorrect handling of multi-byte NOPs and privileged instructions, these fixes enable the dw-proton anti-cheat patches to function properly, ultimately allowing Arknights: Endfield to run on Apple Silicon macOS through CrossOver Wine.

These fixes represent not just a solution for Endfield, but a contribution to the broader compatibility community working with Wine on Apple Silicon, addressing WineHQ Bug 45083 and establishing patterns for handling Rosetta 2-specific translation quirks.
