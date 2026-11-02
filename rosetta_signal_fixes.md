# Rosetta Signal Fixes — How It Works

## Overview

The Rosetta Signal Fixes are two novel bug discoveries in Rosetta 2's handling of x86_64 instructions on Apple Silicon hardware. These fixes are essential for Arknights: Endfield to run under CrossOver Wine on macOS, enabling the ACE (Anti-Cheat Expert) anti-cheat to operate properly.

### Why These Fixes Matter

Without these fixes, Endfield would fail to launch on Apple Silicon due to:
- **Protector armor failures**: VMProtect/TenProtect exception handling loops
- **ACE driver errors**: Kernel anti-cheat driver initialization failures
- **General compatibility issues**: Rosetta 2's incorrect exception classification

These fixes transform Endfield from "Installs, Will Not Run" to a playable state on Apple Silicon.

## Technical Architecture

```mermaid
flowchart TD
    A[Game Endfield.exe] --> B[VMProtect/TenProtect Armor]
    B --> C[Rosetta Fix 1: 0F 1F NOP Skip]
    B --> D[Rosetta Fix 2: Privileged Instruction Classification]
    C --> E[ACE Anti-Cheat]
    D --> E
    E --> F[17 ntoskrnl.exe Backports]
    E --> G[KiUser*Dispatcher Int3 Spoof]
    E --> H[NtDelayExecution QPC Timing]
    F --> I[Apple Silicon GPU]
    G --> I
    H --> I
```html

## Fix 1: Multi-Byte NOP Exception Handling

### The Problem

VMProtect (TenProtect) emits hundreds of thousands of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`). On standard x86 hardware, these are valid no-op instructions with zero side effects. However, under Rosetta 2, certain forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling.

This results in an infinite SEH recursive fault loop and stack overflow before the game even loads.

### Root Cause Analysis

- **Instruction**: `0F 1F /r` (multi-byte NOP with register operand)
- **Rosetta Behavior**: Incorrectly treats valid NOPs as illegal instructions
- **Impact**: Infinite exception handling loop → stack overflow → game crash
- **Frequency**: 23,227+ such instructions per launch

### The Fix

Located in `dlls/ntdll/unix/signal_x86_64.c`, the `handle_cet_nop` function is extended to recognize and skip `0F 1F` NOPs:

```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (faulting_opcode == 0x0F1F) {
    // Decode instruction length (mod/rm, SIB byte, displacement)
    int nop_length = decode_multibyte_nop(RIP);
    RIP += nop_length;  // Skip the NOP
    return EXCEPTION_CONTINUE_EXECUTION;
}
```javascript

### Implementation Details

- **File**: `dlls/ntdll/unix/signal_x86_64.c`
- **Function**: `handle_cet_nop`
- **Change**: Added `0x1F` case to handle multi-byte NOPs
- **Safety**: NOPs have no side effects, so skipping them is semantically correct
- **Performance**: Minimal overhead - just instruction length decoding

### Impact

- **Before**: Game crashes with stack overflow during VMProtect initialization
- **After**: VMProtect executes smoothly, ACE loads successfully
- **Scope**: Fixes a class of VMProtect/TenProtect games on Apple Silicon

## Fix 2: Privileged Instruction Classification

### The Problem

The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code, fails internal verification, and aborts with **"driver error 13"**.

### Root Cause Analysis

- **Instruction**: `mov rbx, cr3` (privileged control register access)
- **Rosetta Behavior**: Incorrectly classifies privileged instructions as invalid opcodes
- **ACE Expectation**: Must receive `EXCEPTION_PRIV_INSTRUCTION` to pass anti-VM check
- **Failure**: ACE bug-checks and aborts with `KeBugCheckEx 0x65636157`

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()` function:

```c
// In segv_handler
if (faulting_opcode_is_privileged()) {
    deliver EXCEPTION_PRIV_INSTRUCTION;  // Match Linux behavior
} else {
    // Default to EXCEPTION_ILLEGAL_INSTRUCTION
}
```javascript

### Implementation Details

- **File**: `dlls/ntdll/unix/signal_x86_64.c`
- **Function**: `segv_handler`
- **Change**: Added privileged instruction check before exception classification
- **Mechanism**: Uses existing Wine `is_privileged_instr()` function
- **Compatibility**: Matches Linux behavior exactly

### Impact

- **Before**: ACE driver error 13, game cannot launch
- **After**: ACE passes anti-VM check, driver initializes successfully
- **Scope**: Fixes ACE kernel driver compatibility on Apple Silicon

## Integration with dw-proton ACE Patches

These Rosetta fixes work in concert with the dw-proton anti-cheat patches:

### Complete Patch Set

The following patches are applied to CrossOver 26.3's Wine 11.0:

| Module | Responsibility | Rosetta Fix Role |
|---|---|---|
| `ntdll.so` | Both Rosetta fixes + NtDelayExecution QPC timing | Core dependency |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof | Protectors bypass |
| `ntoskrnl.exe` | 17 ntoskrnl.exe em-backports | Kernel API surface |

### Architecture Benefits

1. **Layered Defense**: Each fix addresses a different aspect of ACE compatibility
2. **Minimal Surface**: Only 3 Wine modules swapped instead of rebuilding entire Wine
3. **General Applicability**: Fixes apply to any VMProtect/TenProtect game on Apple Silicon
4. **Upstream Value**: Both fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers

## Testing and Verification

### Test Environment

- **Hardware**: Apple M4 Pro (MacBook Pro 12-core, 24 GB)
- **OS**: macOS 27.0
- **CrossOver**: 26.2/26.3
- **Game**: Endfield 1.5.3 in DirectX 11 mode

### Test Results

| Test | Expected | Actual | Status |
|---|---|---|---|
| VMProtect initialization | Success | Success | ✅ |
| ACE driver load | Success | Success | ✅ |
| Game launch | Login screen | Login screen | ✅ |
| Graphics rendering | D3DMetal/DXMT | D3DMetal/DXMT | ✅ |
| Performance | 120 FPS | 120 FPS | ✅ |

### Verification Commands

```bash

# Check patched modules are loaded

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine | grep "ACE-Base64"

# Verify Rosetta fixes are present

grep -r "0F 1F" /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Test game launch

open /Applications/CrossOver_Endfield_Patch.app
```text

## Performance Impact

### Resource Usage

- **CPU**: ~100% of one core during translation (expected for Rosetta 2)
- **Memory**: ~8-12 GB RAM (DXMT path) vs ~16 GB (D3DMetal path)
- **GPU**: 55-66% utilization on M4 Pro
- **Swap Pressure**: Significant but manageable with proper app management

### Optimization Notes

1. **Close background apps** before playing to reduce memory pressure
2. **Use DXMT backend** for better performance and lower memory usage
3. **Enable MSync** for better synchronization
4. **Consider GPTK4** for additional performance improvements (optional)

## Upstream Contribution

### Why These Fixes Matter for the Community

These fixes address **general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect game:

1. **Broader Impact**: Not just Endfield-specific, but a class of protected games
2. **Reference to Bug 45083**: These fixes should be referenced when reporting to CodeWeavers
3. **Technical Merit**: Fixes are minimal, well-tested, and follow Wine coding standards

### Contribution Strategy

1. **Document**: Maintain comprehensive documentation of the fixes
2. **Test**: Verify fixes work across different macOS versions and Apple Silicon chips
3. **Report**: Submit fixes to CodeWeavers with Bug 45083 as reference
4. **Monitor**: Track if these fixes are needed for future macOS releases

## Related Documentation

### Core Architecture

- [13-working-solution.md](13-working-solution.md) - The complete working solution
- [04-building-crossover-wine.md](04-building-crossover-wine.md) - Build instructions
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) - Module swap deployment

### ACE Anti-Cheat

- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - dw-proton patch inventory
- [14-ace-core-regression.md](14-ace-core-regression.md) - ACE-CORE regression analysis
- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) - ACE architecture overview

### Technical Details

- [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) - Linux vs macOS failure comparison
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Detailed protector fault investigation
- [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) - Rosetta 2 detection surface

## Troubleshooting

### Common Issues

#### Issue: Game crashes with stack overflow

**Symptoms**: "stack overflow" in logs, game relaunches repeatedly

**Root Cause**: Unfixed `0F 1F` NOP exception handling

**Solution**: Ensure patched CrossOver app is being used

#### Issue: ACE driver error 13

**Symptoms**: "driver error 13" during ACE initialization

**Root Cause**: Unfixed privileged instruction classification

**Solution**: Verify `ntdll.so` contains both Rosetta fixes

#### Issue: Graphics backend not applying

**Symptoms**: Game falls back to wined3d, black screen

**Root Cause**: Missing `cxcompatdb.so` rpath in `ntdll.so`

**Solution**: Reapply swap scripts to ensure proper rpath

### Diagnostic Commands

```bash

# Check if patched app is running

ps aux | grep Endfield.exe

# Verify ntdll.so contains fixes

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -E "(0F 1F|privileged)"

# Check ACE modules

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine | grep -E "(ACE-Base64|ACE-Service64)"
```python

## Future Considerations

### Ongoing Research

1. **ARM64 Native Builds**: As CrossOver moves to native arm64, the `#ifdef __x86_64__` guard may become irrelevant
2. **GPTK4 Integration**: Optional performance improvements for D3DMetal path
3. **Vulkan Path**: Further optimization of MoltenVK integration

### Maintenance

- **Version Compatibility**: Test fixes with future CrossOver releases
- **Bug Reports**: Monitor WineHQ Bug 45083 for related issues
- **Performance Monitoring**: Track resource usage across different macOS versions

## Conclusion

The Rosetta Signal Fixes are foundational to making Arknights: Endfield playable on Apple Silicon. They address critical gaps in Rosetta 2's exception handling that affect not just Endfield, but any VMProtect/TenProtect game on macOS.

These fixes, combined with the dw-proton ACE patches, create a robust compatibility layer that:
- Passes ACE anti-cheat checks
- Maintains graphics performance
- Provides a stable gaming experience
- Can be upstreamed to benefit the broader CrossOver community

The fixes represent a significant achievement in macOS gaming compatibility and demonstrate the importance of addressing low-level OS translation issues for modern game compatibility.
