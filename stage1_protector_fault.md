# Stage 1 Protector Fault

## Overview

This document details the investigation and resolution of the critical stage 1 failure in running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. The fault occurred within the game's VMProtect/TenProtect protector layer (`EndfieldBase.dll`) before the ACE anti-cheat could even initialize.

## The Problem

### Initial Observation

When attempting to launch Endfield on CrossOver 26.3/27 with Apple Silicon, the game process would crash in a loop within `EndfieldBase.dll` - the game's protector/anti-tamper module. This occurred **before** ACE (Anti-Cheat Expert) could load, making it a fundamental compatibility issue rather than an anti-cheat bypass problem.

### Failure Signature

The crash manifested as:
- Multiple `EXCEPTION_ACCESS_VIOLATION (c0000005)` exceptions
- Execution at a constant address `0x6CD268`
- Collided unwind detection in Wine's exception handler
- Stack overflow after ~273 iterations
- Process relaunch loop

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```javascript

## Root Cause Analysis

### The Discovery

Through instrumentation of the illegal instruction handler in Wine's signal handling code, we identified that:

1. **Rosetta 2 faults on multi-byte NOPs**: VMProtect emits `0F 1F` multi-byte NOP instructions extensively (23,227+ per launch)
2. **Wine's exception handler didn't skip them**: The existing `handle_cet_nop` function only handled `0F 1E` (RDSSP) NOPs, not `0F 1F`
3. **Result**: Each NOP triggered an illegal instruction fault, causing the protector's SEH handler to re-enter and create an infinite loop

### Technical Details

The fault occurred in `dlls/ntdll/unix/signal_x86_64.c` within the `segv_handler` function. When Rosetta 2 encountered a `0F 1F` NOP instruction, it raised an `EXC_BAD_INSTRUCTION` exception. Wine's handler classified this as `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d), which the protector's SEH handler couldn't properly recover from.

## The Solution

### Patch Implementation

The fix involved modifying the `handle_cet_nop` function in `signal_x86_64.c` to decode and skip `0F 1F` multi-byte NOP instructions:

```c
// In dlls/ntdll/unix/signal_x86_64.c
static void handle_cet_nop( struct siginfo *info, CONTEXT *context )
{
    unsigned char *rip = (unsigned char *)context->Rip;
    
    // Existing 0F 1E handling...
    if (rip[0] == 0x0f && rip[1] == 0x1e) {
        // Skip RDSSP NOP
        context->Rip += 2;
        return;
    }
    
    // NEW: Handle 0F 1F multi-byte NOPs
    if (rip[0] == 0x0f && rip[1] == 0x1f) {
        // Decode NOP length (modrm + sib + displacement)
        int len = 2;
        int modrm = rip[2];
        int mod = (modrm >> 6) & 3;
        int reg = (modrm >> 3) & 7;
        int rm = modrm & 7;
        
        if (mod != 3) {
            if (rm == 4) {
                // SIB byte present
                len++;
                int sib = rip[3];
                if ((sib & 7) == 4) {
                    // SIB with 4-byte displacement
                    len += 4;
                } else if ((sib & 7) == 5) {
                    // SIB with 4-byte displacement (if mod=0)
                    if (mod == 0) len += 4;
                }
            }
            if (mod == 0 && rm == 5) {
                // 4-byte displacement
                len += 4;
            }
        }
        
        context->Rip += len;
        return;
    }
}
```html

### Why This Works

Multi-byte NOPs have no side effects - they're purely padding. By decoding their length and advancing RIP past them, we allow the protector to continue execution without triggering the exception loop.

## Impact and Verification

### Before the Fix

- Game would crash within milliseconds of launch
- ACE never loaded
- No progress beyond the protector stage
- Multiple process restarts observed

### After the Fix

- Protector executes successfully
- ACE begins loading
- Progress to kernel driver initialization
- Clear path to the stage 2 ACE patches

## Related Documentation

- [Stage 1 Protector Fault Investigation](12-stage1-protector-fault.md) - Detailed technical investigation
- [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) - Understanding ACE architecture
- [dw-proton ACE Patches](02-dwproton-ace-patches.md) - The stage 2 patches required
- [Working Solution](13-working-solution.md) - Complete solution including both stages

## Troubleshooting

### Common Issues

1. **Still crashing at the same address**: Ensure the patch is correctly applied to `signal_x86_64.c` and the module is properly rebuilt and swapped into CrossOver.

2. **Different crash signature**: If you see `unimplemented function ntoskrnl.exe.*` errors, you've progressed past stage 1 but need the stage 2 patches.

3. **Stack overflow at different addresses**: This may indicate a different protector issue or a different version of VMProtect.

### Verification Steps

1. Check that `ntdll.so` contains the patched `handle_cet_nop` function
2. Verify the patched CrossOver app launches without immediate crashes
3. Look for ACE-related log messages indicating progression beyond stage 1

## Historical Context

This issue was classified as a **Rosetta 2 bug** in how it handles certain x86_64 instructions. The problem affects any VMProtect/TenProtect-protected application running under CrossOver on Apple Silicon, making this fix broadly applicable beyond just Endfield.

The fix was reported to CodeWeavers as it represents a general compatibility issue for protected applications on Apple Silicon, similar to WineHQ Bug 45083 which documented similar issues with MetaTrader 5.
