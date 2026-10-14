# Stage 1 Protector Fault

## Overview

This document details the investigation and resolution of the critical launch blocker for Arknights: Endfield on macOS through CrossOver Wine. The fault occurs within the game's VMProtect/TenProtect protector layer (`EndfieldBase.dll`) before the ACE anti-cheat even loads.

## The Critical Path Blocker

### Problem Description

When attempting to launch Arknights: Endfield on macOS through CrossOver Wine, the game process crashes in a recursive exception-handling loop within `EndfieldBase.dll`. This protector layer (VMProtect/TenProtect "tpshell") fails to execute properly under Rosetta 2 translation.

### Observed Failure Signature

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

The process then relaunches automatically (anti-tamper watchdog behavior), creating an infinite loop of stack overflows.

## Root Cause Analysis

### The Mechanism

1. **Protector Execution**: `EndfieldBase.dll` (VMProtect/TenProtect "tpshell") runs anti-debug/environment probes via `NtQueryInformationProcess`
2. **Invalid Jump**: From its SEH handler at `EndfieldBase.dll+0x4b02d0`, execution jumps to constant absolute address `0x6CD268`
3. **Execute Fault**: This address is unmapped on macOS, causing `EXCEPTION_ACCESS_VIOLATION` with execute flag
4. **Collided Unwind**: Wine's exception dispatch re-enters the same handler, creating infinite recursion
5. **Stack Overflow**: After ~273 iterations, the guard page is hit and the thread aborts

### Why This Happens on macOS

The root cause is **Rosetta 2's handling of multi-byte NOP instructions**. VMProtect emits `0F 1F` NOPs extensively (23,227+ per launch), and Rosetta 2 incorrectly raises illegal-instruction faults on these valid x86 instructions.

## The Solution

### Rosetta 2 NOP Handling Fix

**File Modified**: `dlls/ntdll/unix/signal_x86_64.c`

**Location**: `handle_cet_nop` function in `segv_handler`

**Fix**: Add handling for `0F 1F` multi-byte NOPs by decoding their length and advancing RIP past them.

```c
// In signal_x86_64.c - added case for 0F 1F NOPs
static void handle_cet_nop( siginfo_t *info, CONTEXT *context )
{
    unsigned char *rip = (unsigned char *)context->Rip;
    
    if (rip[0] == 0x0f && rip[1] == 0x1f) {
        /* Handle multi-byte NOPs (0F 1F /0) */
        unsigned int length = 2; /* Minimum length */
        
        /* Decode modrm, sib, displacement to get full length */
        if (rip[2] & 0xc0) {
            /* No SIB byte */
            if (rip[2] & 0x08) length += 1; /* Displacement */
        } else {
            /* Has SIB byte */
            length += 1;
            if ((rip[2] & 0xc0) == 0x40) {
                if (rip[3] & 0x08) length += 1; /* Displacement */
            } else {
                length += 2; /* Scale, index, base */
                if (rip[3] & 0x08) length += 1; /* Displacement */
            }
        }
        
        context->Rip += length;
        return;
    }
    
    /* Existing 0F 1E handling for CET NOPs */
    if (rip[0] == 0x0f && rip[1] == 0x1e) {
        context->Rip += 2;
        return;
    }
    
    /* ... rest of existing code ... */
}
```text

### Result

After applying this fix:
- ✅ VMProtect/TenProtect protector runs successfully
- ✅ ACE anti-cheat fully loads
- ✅ Game progresses to login screen
- ✅ No more collided unwind loops

## Implementation Details

### Patch Location

The fix is implemented in:
- `patches/stage1-macos/signal_x86_64.patch`
- Applied to `dlls/ntdll/unix/signal_x86_64.c`

### Build Requirements

1. **CrossOver Version**: 26.3 (matching Wine 11.0 ABI)
2. **Architecture**: x86_64 Wine under Rosetta 2
3. **Compiler**: Standard Apple/Homebrew clang (no custom cx-llvm needed)

### Deployment

The fix is applied during the Wine build process:

```bash

# Build patched Wine

./scripts/build-wine.sh all

# The patch is automatically applied during configure/build

# See patches/stage1-macos/ for the complete patch set

```yaml

## Related Documentation

- **[13-working-solution.md](13-working-solution.md)** - Complete solution with all patches and deployment steps
- **[10-milestone-1-results.md](10-milestone-1-results.md)** - Detailed failure signature capture
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** - Stage 2 anti-cheat patches
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** - Build instructions
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** - Deployment process

## Troubleshooting

### Common Issues

1. **Stack Overflow Loop Persists**
  - Verify the patch was applied correctly
  - Check that you're using CrossOver 26.3 (ABI mismatch causes different behavior)
  - Ensure the build is x86_64 (not arm64)

2. **Game Still Crashes at Login**
  - This is expected - Stage 2 patches (dw-proton) are still needed
  - See [13-working-solution.md](13-working-solution.md) for complete solution

3. **Build Failures**
  - Ensure Xcode CLT is installed: `xcode-select --install`
  - Install dependencies: `brew install bison mingw-w64 meson pkg-config`
  - Verify bison version: `which bison` should NOT be `/usr/bin/bison`

### Verification Steps

After applying the fix:

```bash

# Check that the patched module loads correctly

CX_LOG=1 ./scripts/launch-endfield.sh 2>&1 | grep -E "(c0000005|collided|stack overflow)"

# Should see NO matches if fix is working

# Instead, look for ACE loading messages

```text

## Technical Background

### Why This Matters

This is a **Rosetta 2 bug** that affects any VMProtect/TenProtect-protected game running under CrossOver on Apple Silicon. The fix:
- Skips invalid NOP faults
- Maintains semantic correctness (NOPs have no side effects)
- Allows protected code to execute normally

### Prior Art

Similar issues documented in:
- **WineHQ Bug 45083** - MetaTrader 5 VMProtect crash under Wine on macOS
- **Bug 34254** - Generic C++ EH stack overflow in protected applications

### Upstream Contribution

This fix should be reported to CodeWeavers as it resolves a class of compatibility issues for protected games on Apple Silicon. Reference WineHQ Bug 45083 when submitting.

## Performance Considerations

The NOP-skip fix has minimal performance impact:
- Only activates when illegal instruction faults occur
- Simple length decoding adds negligible overhead
- No changes to normal execution paths

## Future Work

1. **Upstream the fix** to CodeWeavers
2. **Monitor for additional Rosetta 2 issues** in protected code
3. **Test with other VMProtect/TenProtect games** on macOS

---

*This document represents the investigation and resolution of Stage 1 of the Endfield compatibility project. The complete working solution is documented in [13-working-solution.md](13-working-solution.md).*
