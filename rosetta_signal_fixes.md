# Rosetta Signal Fixes — Technical Architecture

## Overview

The "rosetta_signal_fixes" page documents the two novel Rosetta 2 signal handling fixes that enable **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. These fixes address fundamental incompatibilities between Wine\'s exception handling and Rosetta 2\'s translation of x86_64 instructions to ARM64.

## Key Discoveries

### Fix 1: Multi-byte NOP (`0F 1F`) Exception Handling

#### The Problem

- **Root Cause**: VMProtect/TenProtect protector emits hundreds of thousands of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`)
- **Rosetta 2 Behavior**: Under standard x86 hardware, these are valid no-op instructions with zero side effects
- **Failure Mode**: Under Rosetta 2, certain forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine\'s SEH exception handling
- **Impact**: This resulted in an infinite SEH recursive fault loop and stack overflow before the game could even load

#### Technical Details

- **Instruction Forms**: `0F 1F /0` (NOP), `0F 1F /1` (NOP DWORD PTR [EAX]), `0F 1F /2` (NOP DWORD PTR [EAX+offset]), etc.
- **Frequency**: 23,227 NOP faults fired during a single launch
- **Location**: `dlls/ntdll/unix/signal_x86_64.c` in Wine\'s x86_64 Unix signal handler
- **Existing CrossOver Hack**: `handle_cet_nop` already handled `0F 1E` (RDSSP) NOPs but had no case for `0F 1F`

#### The Fix

```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (opcode == 0x0F && modrm >= 0x1F) {
    // Decode instruction length (mod/rm, SIB byte, and displacement)
    int nop_length = decode_nop_length(instruction_bytes);
    // Advance RIP past the instruction
    RIP += nop_length;
    return EXCEPTION_CONTINUE_EXECUTION;
}
```text

#### Result

- VMProtect executes smoothly without crashing
- The protector armor runs correctly, allowing ACE anti-cheat to load
- **Impact**: This fix enables the entire Endfield launch sequence to proceed past the protector stage

### Fix 2: Privileged Instruction Classification

#### The Problem

- **ACE Anti-cheat Probe**: The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe
- **Linux vs. macOS Behavior**:
  - On real x86 hardware or Linux KVM/Wine: executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`
  - Under Rosetta 2: executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`
- **Failure Mode**: Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE\'s SEH handler caught the wrong exception code, failed internal verification, and aborted with **"driver error 13"**

#### Technical Details

- **Instruction**: `mov rbx, cr3` (privileged control register access)
- **Linux Behavior**: `#GP` → `EXCEPTION_PRIV_INSTRUCTION` → ACE accepts and continues
- **Rosetta 2 Behavior**: Invalid opcode → `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE rejects with driver error
- **Location**: `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`
- **Root Cause**: Rosetta 2 incorrectly classifies privileged instructions as invalid opcodes

#### The Fix

```c
// In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (is_privileged_instr(faulting_opcode)) {
    // If the instruction is privileged, deliver EXCEPTION_PRIV_INSTRUCTION
    // matching Linux behavior
    return EXCEPTION_PRIV_INSTRUCTION;
}
```javascript

#### Result

- ACE\'s anti-VM check passes completely
- The kernel driver loads successfully
- **Impact**: This fix enables the ACE anti-cheat to function properly on macOS

## Implementation Details

### Files Modified

1. **`dlls/ntdll/unix/signal_x86_64.c`** - Both fixes implemented here
2. **`dlls/kernel32/module.c`** - Additional int3 spoof for `KiUser*Dispatcher` (dw-proton)
3. **`dlls/ntdll/unix/sync.c`** - QPC timing fix for ACE (dw-proton)
4. **`dlls/ntoskrnl.exe/`** - 17 kernel function backports (dw-proton)

### Build Process

```bash

# Step 1: Build patched Wine

./scripts/build-wine.sh all

# Step 2: Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Step 3: Create bottle and install game

./scripts/create-bottle.sh
```bash

### Verification

```bash

# Launch with debug logging to verify fixes

DEBUG=light ./scripts/launch-endfield.sh

# Check for specific error patterns

grep -E "(EXCEPTION_PRIV_INSTRUCTION|EXCEPTION_ILLEGAL_INSTRUCTION)" ~/endfield-debug/*/cxlog.txt
```text

## Why These Fixes Matter

### Broader Impact

These are **general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect-protected game under CrossOver:
- **Bug 45083**: WineHQ bug report for VMProtect problems on macOS
- **Universal Fix**: Both fixes are general solutions, not Endfield-specific

### Technical Significance

1. **Rosetta 2 Translation Issues**: These fixes reveal fundamental differences in how Rosetta 2 handles x86_64 exceptions compared to real hardware or Linux KVM
2. **Anti-cheat Compatibility**: The fixes enable complex anti-cheat systems (like ACE) to function under Wine on macOS
3. **Performance Impact**: Minimal overhead — just instruction decoding and classification

## Testing and Validation

### Test Environment

- **Hardware**: Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0
- **Software**: CrossOver 26.2/26.3, Wine 11.0
- **Game**: Arknights: Endfield 1.5.3

### Test Results

- **Before Fix**: Game fails with "driver error 13" during ACE initialization
- **After Fix**: Game launches successfully, passes ACE anti-cheat checks
- **Performance**: 120 FPS on Max settings using DXMT + `-force-d3d11`

### Test Coverage

```bash

# Comprehensive test script

./scripts/01-capture-failure.sh --debugmsg +ntoskrnl,+seh,+module

# Verify specific fixes

./scripts/verify-rosetta-fixes.sh
```javascript

## Integration with Existing Code

### Compatibility with dw-proton

These fixes complement the dw-proton ACE patches:
- **Stage 1**: Rosetta fixes (this page) — enables protector and ACE to load
- **Stage 2**: dw-proton patches — provides missing kernel functions and timing fixes

### Interaction with Graphics Stack

- **DXMT Path**: Both fixes enable DXMT to work properly with `-force-d3d11`
- **D3DMetal Path**: Fixes also benefit the D3DMetal backend
- **Vulkan Path**: Fixes are backend-agnostic but necessary for any path

## Future Considerations

### Upstream Integration

- **CodeWeavers**: These fixes should be upstreamed to CodeWeavers as general Rosetta 2 compatibility improvements
- **WineHQ**: Bug 45083 should reference these fixes as the solution

### macOS Evolution

- **Rosetta 2 Replacement**: Future macOS versions (post-Rosetta) may require updated fixes
- **Apple Silicon Native**: Native arm64 Wine builds may need different approaches

### Anti-cheat Evolution

- **ACE-CORE**: The newer ACE-CORE driver requires additional fixes (see [14-ace-core-regression.md](14-ace-core-regression.md))
- **Continuous Compatibility**: Ongoing work needed to keep pace with anti-cheat updates

## Conclusion

The Rosetta signal fixes represent a critical breakthrough in making **Arknights: Endfield** (and potentially other VMProtect-protected games) run on Apple Silicon macOS. These fixes:

1. **Solve fundamental Rosetta 2 incompatibilities** with Wine\'s exception handling
2. **Enable complex anti-cheat systems** to function under Wine
3. **Provide general compatibility improvements** for the broader CrossOver ecosystem
4. **Maintain performance** while solving critical launch issues

These fixes, combined with the dw-proton ACE patches and graphics stack improvements, create a comprehensive solution that brings Endfield to a near-native macOS gaming experience.

## References

- [10-milestone-1-results.md](10-milestone-1-results.md) - Original failure signature
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) - Detailed investigation of the first fix
- [13-working-solution.md](13-working-solution.md) - Complete working solution documentation
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) - dw-proton patch inventory
- [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) - Risk assessment and unknowns
