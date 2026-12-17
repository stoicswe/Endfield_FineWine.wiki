# Rosetta Signal Fixes

## Overview

This page documents the two Rosetta 2 signal-handling fixes that are critical for running Arknights: Endfield and other VMProtect/TenProtect-protected games on Apple Silicon Macs via CrossOver/FineWine. These fixes address how Rosetta 2 translates x86_64 instructions to ARM64, specifically handling multi-byte NOPs and privileged instructions that would otherwise cause crashes or infinite loops.

**Status**: ✅ Implemented and verified. These fixes are part of the stage-1 protector fault resolution and are essential for stage-2 ACE anti-cheat initialization.

## The Two Rosetta 2 Bug Fixes

### Fix 1: Multi-byte NOP (`0F 1F`) Handling

| **Problem** | **Root Cause** | **Fix** | **Result** |
|-------------|----------------|---------|------------|
| VMProtect emits multi-byte `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`) by the hundreds of thousands. On real x86 hardware these are valid no-ops. Under Rosetta 2, some forms raise an illegal-instruction fault, which Wine's SEH handling turns into an endless recursive fault loop ("collided unwind") and stack overflow before the game even loads. | Rosetta 2's `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` had no case for `0F 1F` group instructions. It only handled `0F 1E` (RDSSP) NOPs via the existing `handle_cet_nop` function. | Added `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (prefixes, ModRM, SIB, displacement) and advances `RIP` past it. `LOCK`-prefixed, reserved `/reg` and incomplete encodings still fault as expected. | The VMProtect-protected code runs without crashing. The protector's exception-based control flow proceeds normally, allowing ACE to initialize. |

**Key insight**: A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

### Fix 2: Privileged Instruction (`mov reg, cr3`) Classification

| **Problem** | **Root Cause** | **Fix** | **Result** |
|-------------|----------------|---------|------------|
| The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware (and under Wine on Linux) this raises a General Protection Fault (`#GP`) in user space, which Wine turns into `EXCEPTION_PRIV_INSTRUCTION`; ACE's SEH handler catches that and continues. Under Rosetta 2 the instruction raises an *invalid opcode* fault instead, so Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE got the wrong exception code, failed its check, and aborted with **"driver error 13"**. | Rosetta 2 mis-classifies privileged instructions. The `is_privileged_instr()` check was only applied in certain paths, defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION` for all illegal-instruction faults. | In the illegal-instruction path, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting instruction with Wine's `is_privileged_instr()`. If it's privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`, as on Linux. | ACE's anti-VM check passes. The game no longer aborts with "driver error 13" when running under Rosetta 2. |

**Key insight**: This fix is guarded by `#ifdef __x86_64__`, meaning it only compiles into an x86_64 Wine build (i.e., the Rosetta-translated build). A native arm64 CrossOver Wine would not contain it.

## Technical Details

### File: `dlls/ntdll/unix/signal_x86_64.c`

The two fixes are implemented in `dlls/ntdll/unix/signal_x86_64.c`, specifically in the `segv_handler` function and the `handle_cet_nop` helper:

```c
// Fix 1: Multi-byte NOP handling
case 0x1F:
    // Decode the instruction length
    // Advance RIP past the NOP
    break;

// Fix 2: Privileged instruction classification
if (is_privileged_instr()) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION
} else {
    // Default to EXCEPTION_ILLEGAL_INSTRUCTION
}
```bash

### CrossOver Integration

These fixes are applied to CrossOver 26.3's Wine 11.0 build and are essential for the stage-1 protector resolution. Without them, Endfield fails with a stack overflow loop in `EndfieldBase.dll`'s VMProtect/TenProtect "tpshell" runtime before ACE even loads.

**Deployment**: The fixes are included in `scripts/build-wine.sh` when building the patched Wine, and are automatically swapped into CrossOver via `scripts/swap-into-crossover.sh`.

## How These Fixes Enable Endfield

The Rosetta signal fixes are the **first stage** in getting Endfield running on macOS:

```javascript
Stage 1: Rosetta signal fixes → EndfieldBase.dll protector runs → ACE loads
         │
Stage 2: dw-proton ACE patches → Game is playable
```javascript

Without the Rosetta fixes, the game crashes inside `EndfieldBase.dll` with a stack overflow from repeated execute-faults at constant address `0x6CD268`. With the fixes, the protector runs normally and ACE can initialize, though additional ACE-CORE driver patches are needed for full functionality.

## Related Documentation

- `project-information/12-stage1-protector-fault.md` - Detailed investigation of the protector fault and how the Rosetta fixes resolve it
- `project-information/13-working-solution.md` - The complete working solution that got Endfield to the login screen
- `project-information/01-ace-anticheat-and-endfield.md` - Overview of ACE anti-cheat and Endfield specifics
- `project-information/08-risks-unknowns-open-questions.md` - Risk register and open questions (risk #1 was downgraded after these fixes were found)
- `project-information/09-implementation-roadmap.md` - The milestone plan for the port

## Practical Implications

### For Users

- These fixes are **automatically included** when using the FineWine Patcher or building from the repository
- No manual configuration is needed beyond using the patched CrossOver
- If you're building manually, ensure you're using `scripts/build-wine.sh` which applies these fixes

### For Developers

- The fixes are in `dlls/ntdll/unix/signal_x86_64.c` in the `segv_handler` function
- Fix 1 adds a `case 0x1F` to `handle_cet_nop`
- Fix 2 adds `is_privileged_instr()` check before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`
- Both are `#ifdef __x86_64__` guarded, so they only apply to x86_64 Wine under Rosetta 2

### For Troubleshooting

If you encounter issues after applying these fixes:

1. **Game still crashes at launch**: Verify you have the complete stage-1 fix set. Check that `ntdll.so` was rebuilt with the patches applied.

2. **ACE still fails with "driver error 13"**: This may indicate the privileged instruction fix wasn't applied. Verify the build includes both fixes.

3. **Performance issues**: These fixes should not impact performance significantly. If you see degradation, check that you're running on the correct architecture (x86_64 under Rosetta 2, not native arm64).

## Building with These Fixes

### Using the FineWine Patcher

The FineWine Patcher automatically includes these fixes when creating a patched CrossOver build. No additional steps are needed.

### Building from Source

If building manually:

```bash

# Build the patched Wine with Rosetta signal fixes

./scripts/build-wine.sh all

# The build will apply:

# - patches/x64/stage1-macos/0001 (NOP handling)

# - patches/x64/stage1-macos/0002 (privileged instruction handling)

# Then swap into CrossOver

./scripts/swap-into-crossover.sh
```text

## Verification

To verify the fixes are working:

1. Launch Endfield through the patched CrossOver
2. Check that the game reaches the login screen (not a crash loop)
3. Look for the absence of `c0000005` execute-faults in the debug log
4. Confirm ACE modules load (`ACE-Base64.dll`, `ACE-Service64.exe`)

## Future Considerations

- These fixes are **x86_64-only** under Rosetta 2. Future native arm64 CrossOver builds would need equivalent fixes.
- The fixes address a general class of VMProtect/TenProtect-protected games on Apple Silicon, not just Endfield.
- Upstreaming these changes to CodeWeavers would benefit all CrossOver users running protected Windows games on macOS.

## Conclusion

The Rosetta 2 signal fixes are a critical enabler for running Arknights: Endfield and other VMProtect-protected games on Apple Silicon Macs. By addressing two specific Rosetta 2 translation bugs, these fixes allow the game's protector to run normally, which is the prerequisite for the ACE anti-cheat initialization that follows. They represent a significant milestone in the FineWine project and demonstrate that user-space compatibility issues can be resolved through targeted Wine patches.
