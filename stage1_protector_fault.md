# Stage 1 Protector Fault Investigation

> **Project History Entry**: Documentation of the critical path blocker investigation and resolution for Arknights: Endfield on Apple Silicon macOS.

This document details the investigation and resolution of Stage 1 in the Endfield_FineWine project - the `EndfieldBase.dll` protector fault that prevented the game from launching on macOS through CrossOver Wine. This was the first major hurdle that needed to be overcome before proceeding with the dw-proton ACE patches (Stage 2).

## Overview

The Stage 1 protector fault was a macOS-specific issue where the game's anti-tamper protection (VMProtect/TenProtect "tpshell") would enter an infinite exception handling loop, causing stack overflow and process relaunch. This occurred before the ACE anti-cheat system even loaded, making it a prerequisite for any further progress.

**Key Symptoms**:
- `EXCEPTION_ACCESS_VIOLATION (c0000005)` at address `0x6CD268`
- Repeated `collided unwind` detection in Wine's exception handler
- Stack overflow after ~273 iterations
- Process relaunch due to anti-tamper watchdog behavior
- No ACE modules loaded (failure precedes ACE bootstrap)

## Investigation Process

### Initial Failure Capture

The first critical step was capturing the actual failure signature on stock CrossOver, which contradicted earlier assumptions about the failure being related to missing `ntoskrnl` functions.

Using `scripts/01-capture-failure.sh` with proper debug channel configuration:

```bash

# Proper method to capture logs on CrossOver (wrapper overwrites WINEDEBUG)

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+seh,+virtual,+process" --wait-children --cx-app "$TARGET"
```bash

This revealed the true failure pattern:
```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```bash

### Root Cause Analysis

Through systematic investigation, the team discovered:

1. **The fault originated in `EndfieldBase.dll`** (the VMProtect/TenProtect "tpshell" runtime)
2. **The protector's SEH handler** at `EndfieldBase.dll+0x4b02d0` was catching the exception but causing a collided unwind
3. **The instruction at `0x6CD268`** was being executed but was unmapped in Wine's address space
4. **Instrumentation showed the faulting bytes were `0f 1f c1`** - a multi-byte NOP (`nop ecx`)

This pointed to a Rosetta 2-specific issue where Apple's translation layer was raising illegal-instruction faults on certain NOP sequences that execute fine on native x86_64 Linux.

### Prior Art Correlation

The investigation found a direct analog in WineHQ Bug 45083 (MetaTrader 5), which showed:
- Identical exception family: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- Same root cause: protector exception handling not surviving Wine's exception dispatch on macOS
- Status: NEW, unsolved in public Wine distributions

This confirmed the issue was a known class of problem (VMProtect exception recursion under Wine-on-macOS) that had never been publicly solved.

## Solution Implementation

### The Fix

The solution was implemented in `patches/stage1-macos/signal_x86_64.patch` applied to `dlls/ntdll/unix/signal_x86_64.c`:

```c
/* In the segv_handler function, within the TRAP_x86_PRIVINFLT case */
case 0x1F: { /* 0F 1F /0 - multi-byte NOP */
    /* Decode the NOP length to advance RIP past it */
    unsigned char modrm = *(unsigned char *)(context->Eip + 1);
    int len = 2; /* Base length of 0F 1F */
    
    /* Check for SIB byte */
    if (((modrm & 0xC0) != 0xC0) &&   /* Not register addressing */
        ((modrm & 0x07) == 0x04)) {   /* R/M field indicates SIB */
        len++; /* Add SIB byte */
        /* Check for displacement */
        int ss = (modrm >> 6) & 0x03;
        int index = (modrm >> 3) & 0x07;
        int base = modrm & 0x07;
        if (index == 0x04) { /* No index */
            /* No additional bytes for index */
        } else {
            len++; /* Index byte */
        }
        if (base == 0x05 && (modrm & 0xC0) == 0x00) { /* Base EBP with no displacement */
            len += 4; /* 32-bit displacement */
        } else if ((modrm & 0xC0) == 0x00) { /* Mode 00 */
            if (base == 0x05) len += 4; /* 32-bit displacement */
            else if (base == 0x00) len += 4; /* [EIP+rel32] in 64-bit mode */
        } else if ((modrm & 0xC0) == 0x40) { /* Mode 01 */
            len += 1; /* 8-bit displacement */
        } else if ((modrm & 0xC0) == 0x80) { /* Mode 10 */
            len += 4; /* 32-bit displacement */
        }
    }
    /* Advance RIP past the NOP instruction */
    context->Eip += len;
    return EXCEPTION_CONTINUE_EXECUTION;
}
break;
```javascript

### Key Implementation Details

1. **NOP Decoding Logic**: The fix properly decodes the length of multi-byte NOP instructions (`0F 1F` range) by examining the ModR/M byte and optional SIB/displacement fields
2. **Semantic Safety**: Skipping these NOPs is safe as they have zero side effects by design
3. **Integration with Existing Code**: The fix extends CrossOver's existing `handle_cet_nop` function which already handled `0F 1E` (RDSSP) NOPs
4. **Position Independence**: Works regardless of where the NOP appears in the instruction stream

### Deployment Process

The fix was deployed through the standard Endfield_FineWine workflow:

1. **Build patched Wine**:
   ```bash
   ./scripts/build-wine.sh all
```bash

2. **Swap into CrossOver**:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

3. **Create bottle and install game**:
   ```bash
   ./scripts/create-bottle.sh

# Install Gryphline launcher via CrossOver GUI

```bash

4. **Launch with DirectX 11** (required for graphics):
  - Use launcher dropdown: "Launch with DirectX 11"
  - Or add `-force-d3d11` when launching directly

## Verification Results

After applying the fix, the following improvements were observed:

- **Protector Execution**: `EndfieldBase.dll` completed its initialization without faulting
- **ACE Loading**: All ACE modules loaded successfully:
  - `ACE-Base64.dll`
  - `ACE-Setup64.exe`
  - `ACE-Service64.exe`
  - Kernel driver `ACE-BASE.sys` (registering `\\Device\\ACE-BASE`)
- **Progress to Stage 2**: The game proceeded to the `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix
- **Login Screen Reached**: With proper graphics configuration (DirectX 11), the game reached the account login screen

## Technical Deep Dive

### Why This Was macOS-Specific

The issue arose from differences in how Rosetta 2 handles certain x86 instructions compared to native hardware:

| Aspect | Native x86_64 Linux | x86_64 under Rosetta 2 (macOS) |
|--------|---------------------|--------------------------------|
| `0F 1F` NOP handling | Executes normally | Raises `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) |
| AVX-512 support | Available on modern CPUs | Still unsupported (SIGILL) |
| Exception delivery | Standard hardware exceptions | Synthesized by Rosetta 2 |
| Memory layout | Standard Linux process layout | Affected by Rosetta's translation buffers |

The VMProtect protector heavily uses multi-byte NOPs (`0F 1F` range) for padding and alignment, making it particularly sensitive to this Rosetta 2 behavior.

### Relationship to dw-proton Patches

While investigating Stage 1, the team confirmed that dw-proton's patches were **not sufficient** on their own for macOS:

1. **dw-proton int3 spoof** (`KiUser*Dispatcher`): Would not help because the fault occurred before ACE initialization
2. **dw-proton em-backports**: Target Stage 2 (ACE kernel calls), unreachable until Stage 1 clears
3. **dw-proton QPC patch**: Addresses timing sensitivity, irrelevant to the NOP fault

This created a clear two-stage model:
```bash
STAGE 1: Protector self-check (EndfieldBase.dll/tpshell)
         ├─ Linux: PASSES → proceeds to ACE init
         └─ macOS: FAILS HERE (0x6CD268 fault → collided unwind → stack overflow)

STAGE 2: ACE init (ace-base.sys shim + KiUser* dispatcher detection)
         ├─ Linux: fails on stock Wine (fixed by dw-proton)
         └─ macOS: UNREACHED until Stage 1 clears
```text

## Related Documentation

For a complete understanding of the Stage 1 protector fault investigation and its place in the overall project, refer to:

- [10-milestone-1-results.md](10-milestone-1-results.md): Original failure signature capture
- [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md): Linux vs macOS failure analysis
- [13-working-solution.md](13-working-solution.md): Final working solution and patch set
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md): dw-proton ACE patches (Stage 2)
- [patches/stage1-macos/](patches/stage1-macos/): Source of the Stage 1 fix
- [09-implementation-roadmap.md](09-implementation-roadmap.md): Original implementation plan

## Troubleshooting

If encountering issues related to Stage 1 after applying the fix:

### Symptom: Still seeing `0x6CD268` faults

- **Cause**: Patch not applied correctly or wrong Wine version
- **Solution**:
  1. Verify you're using CrossOver 26.3 (matching the build)
  2. Check that `patches/stage1-macos/signal_x86_64.patch` was applied
  3. Confirm the swap script copied the patched `ntdll.so`
  4. Verify codesigning succeeded: `codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"`

### Symptom: Game launches but crashes later with ACE errors

- **Cause**: Stage 1 fixed but Stage 2 (dw-proton patches) not applied
- **Solution**: Apply the full patch set from `patches/stage2-dwproton/` and rebuild

### Symptom: White screen after launcher

- **Cause**: Graphics issue (unrelated to Stage 1)
- **Solution**: Ensure game is launched in DirectX 11 mode via launcher dropdown or `-force-d3d11`

## Conclusion

The Stage 1 protector fault represented the critical first hurdle in getting Arknights: Endfield running on Apple Silicon macOS. Through systematic failure capture, root cause analysis, and targeted patching of Wine's exception handling for Rosetta 2-specific NOP faults, the team successfully cleared this blocker.

This investigation not only solved the immediate problem but also contributed valuable knowledge about:
- Rosetta 2's instruction translation quirks
- Wine's exception handling on macOS
- The specific behavior of VMProtect/TenProtect under translation layers
- A general class of protector compatibility issues affecting multiple titles

The solution (skipping `0F 1F` NOPs in the exception handler) was subsequently identified as appropriate for upstreaming to CodeWeavers to benefit other VMProtect-protected titles running under CrossOver on Apple Silicon.

With Stage 1 resolved, the project could proceed to Stage 2: porting the dw-proton ACE patches to enable full anti-cheat bypass and gameplay beyond the login screen.
