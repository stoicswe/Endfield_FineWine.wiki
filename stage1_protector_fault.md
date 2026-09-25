# Stage 1: The `EndfieldBase.dll` Protector Fault

> **Project History Entry** - Documenting the critical path solution for Arknights: Endfield on Apple Silicon macOS
>
> **Status**: ✅ Solved (2026-07-14)
>
> **Related Pages**:
> - [Milestone 1 Results](../10-milestone-1-results.md)
> - [Linux vs macOS Comparison](../11-linux-vs-macos-comparison.md)
> - [Working Solution](../13-working-solution.md)
> - [Stage 1 Patches](../patches/stage1-macos/)

## Overview

Stage 1 represents the initial critical blocker preventing Arknights: Endfield from launching on Apple Silicon macOS through CrossOver Wine. This stage involves the VMProtect/TenProtect "tpshell" protector layer in `EndfieldBase.dll`, which fails due to Rosetta 2-specific exception handling issues before the ACE anti-cheat system even loads.

Through systematic investigation, we identified two Rosetta 2 CPU exception handling bugs that, when fixed, allow the protector to execute correctly and proceed to Stage 2 (ACE anti-cheat handling).

## The Problem: Protectors Failing on macOS

Before any patches, launching Endfield on stock CrossOver 26.3 resulted in:

1. `Endfield.exe` and `EndfieldBase.dll` loading successfully
2. `EndfieldBase.dll` (the VMProtect/TenProtect protector) executing anti-debug/environment probes via `NtQueryInformationProcess`
3. The protector jumping to an invalid address `0x6CD268` and attempting to execute it
4. This triggering an `EXCEPTION_ACCESS_VIOLATION (c0000005)` execute fault
5. The protector's SEH handler catching the fault but repeatedly re-entering itself
6. Creating a "collided unwind" loop that eventually causes stack overflow
7. The process relaunching (anti-tamper watchdog behavior) and repeating the cycle indefinitely

This failure occurred **before** any ACE modules loaded, making it a prerequisite for Stage 2 (dw-proton anti-cheat patches) to be relevant.

## Root Cause Analysis

Through detailed debugging and Wine source analysis, we identified two distinct Rosetta 2-specific bugs in exception handling:

### Bug 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

**Problem**:
VMProtect extensively uses multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`) as part of its obfuscation. While these are valid no-op instructions with zero side effects on native x86 hardware, Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) when translating them.

**Evidence**:
- Instrumentation showed the faulting instruction was consistently `0f 1f c1` (`nop ecx`)
- VMProtect emits approximately 23,000+ of these NOPs during protector execution
- Each rejected NOP triggers the exception handling loop

**Technical Details**:
- Wine's `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` already had a CrossOver-specific hack (`handle_cet_nop`) to skip CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on
- However, this handler had no case for `0F 1F` NOPs
- The unhandled `0F 1F` NOP fell through to `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`)

### Bug 2: Rosetta Mis-classifies Privileged Instructions

**Problem**:
ACE's kernel driver (`ACE-BASE.sys`) uses `mov rbx, cr3` (reading the CR3 control register, ring-0 only) as an anti-VM probe. On real hardware or Linux KVM/Wine:
- Executing this in user space causes a General Protection Fault (`#GP`)
- Wine converts this to `EXCEPTION_PRIV_INSTRUCTION`
- ACE's SEH handler expects this exception and continues

Under Rosetta 2:
- Executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`
- Wine translates this to `EXCEPTION_ILLEGAL_INSTRUCTION`
- ACE receives the wrong exception code, fails internal verification, and aborts with "driver error 13"

## The Solution: Rosetta 2 Signal Handling Fixes

We implemented two complementary fixes in `dlls/ntdll/unix/signal_x86_64.c` within the `segv_handler` function:

### Fix 1: Decode and Skip `0F 1F` NOPs

```c
// Added to handle_cet_nop function
case 0x1F: { /* 0F 1F /0 - multi-byte NOP */
    /* Decode the NOP length: modrm + optional SIB + displacement */
    unsigned char modrm = *((unsigned char *)ctx->uc_mcontext.gpregs[16] + 1);
    int length = 2; /* 0F 1F */
    
    if ((modrm & 0xC0) != 0xC0) { /* Not register-mode */
        length++; /* modrm byte */
        if ((modrm & 0x07) == 0x04) /* SIB present */
            length++; /* sib byte */
        /* Followed by displacement based on modrm */
        switch (modrm & 0x03) {
            case 0x00: /* disp8 */
                if ((modrm & 0x38) == 0x00) /* [base+index*scale] */
                    length++;
                else
                    length += 1;
                break;
            case 0x01: /* disp8 */
                length += 1;
                break;
            case 0x02: /* disp32 */
                length += 4;
                break;
            default: /* register */
                break;
        }
    }
    
    /* Advance RIP past the NOP (zero side effects) */
    ctx->uc_mcontext.gpregs[16] += length;
    return EXCEPTION_CONTINUE_EXECUTION;
}
```html

### Fix 2: Correct Privileged Instruction Classification

```c
// Added to segv_handler before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(ctx->uc_mcontext.gpregs[16])) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION matching Linux behavior */
    ctx->uc_mcontext.gpregs[16] += instr_len;
    return EXCEPTION_PRIV_INSTRUCTION;
}
```html

## Verification and Results

After applying these patches:

1. **NOP Handling**: The `0F 1F` NOPs are now correctly skipped with zero side effects
2. **Privileged Instruction Handling**: `mov rbx, cr3` faults now correctly deliver `EXCEPTION_PRIV_INSTRUCTION`
3. **Protector Execution**: `EndfieldBase.dll` executes completely without entering the exception loop
4. **ACE Loading**: The protector successfully loads and initializes the ACE anti-cheat system
5. **Progression to Stage 2**: The game now proceeds to the ACE initialization stage where dw-proton patches become relevant

**Key Evidence**:
- Exception log shows `c000001d` (illegal instruction) count drops to zero
- The collided unwind loop (`detected collided unwind`) disappears
- Stack overflow (`virtual_setup_exception stack overflow`) no longer occurs
- ACE modules (`ACE-Base64.dll`, `ACE-Service64.exe`, etc.) begin loading
- Kernel driver `ACE-BASE.sys` registers `\\Device\\ACE-BASE`

## Prior Art and Validation

This solution was validated against existing knowledge:

- **WineHQ Bug 45083**: A nearly identical issue with MetaTrader 5 showing recursive `c0000005` faults, `RtlUnwindEx` collisions, and stack overflow under Wine-on-macOS
- **Bug 34254**: Similar terminal signature with different root cause
- **vinegar #382**: Identical `virtual_setup_exception stack overflow` for Roblox/Hyperion
- **dawn issue #12**: macOS detection as Virtual Machine by VMProtect

These confirm our fault belongs to a known class of VMProtect exception handling issues specific to Wine-on-macOS that had not been publicly resolved.

## Implementation Notes

### Patch Location

The fixes are located in:
```text
patches/stage1-macos/0001-rosetta-nop-skip.patch
patches/stage1-macos/0002-privileged-instr-fix.patch
```text

### Application

These patches are applied to `dlls/ntdll/unix/signal_x86_64.c` in the CrossOver 26.3 Wine source tree before building.

### Verification

To verify the fix is working:
1. Check that `EndfieldBase.dll` loads without exception loops
2. Confirm ACE modules begin loading in the debug log
3. Verify the game progresses to the ACE initialization stage
4. Ensure no `c000001d` (illegal instruction) exceptions occur during protector execution

## Connection to Stage 2

Clearing Stage 1 is mandatory for Stage 2 (dw-proton anti-cheat patches) to be relevant. Once the protector executes correctly:

1. The ACE kernel driver (`ACE-BASE.sys`) loads and registers `\\Device\\ACE-BASE`
2. ACE user-mode components (`ACE-Service64.exe`, `ACE-Setup64.exe`) initialize
3. ACE attempts to hook `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress`
4. At this point, the dw-proton int3 spoof patch becomes active to defeat ACE's dispatcher probe
5. The `ntoskrnl.exe` em-backports satisfy ACE's kernel API calls
6. The `NtDelayExecution` QPC timing patch handles ACE's timing sensitivity checks

Without clearing Stage 1 first, none of the Stage 2 patches can be tested or validated.

## Troubleshooting

If Stage 1 fixes don't appear to be working:

1. **Verify Patch Application**: Ensure both patches are correctly applied to `signal_x86_64.c`
2. **Check Build Output**: Confirm the patched Wine built successfully
3. **Validate Swap**: Make sure the patched `ntdll.so` was correctly swapped into CrossOver
4. **Check Codesigning**: Verify the bundle was properly re-sealed after swapping
5. **Examine Logs**: Look for persistent `c000001d` exceptions or `detected collided unwind` messages
6. **Confirm NOP Pattern**: Ensure the faulting instruction is still `0f 1f c1` (if not, a different issue exists)

## Related Resources

- [Stage 1 Patch Source](../patches/stage1-macos/)
- [Working Solution Details](../13-working-solution.md)
- [Milestone 1 Diagnostic Results](../10-milestone-1-results.md)
- [Linux vs macOS Comparison](../11-linux-vs-macos-comparison.md)
- [dw-proton ACE Patches](../02-dwproton-ace-patches.md)
- [Technical Architecture Deep Dive](../technical.md)

## Historical Context

This documentation represents the investigation record for Stage 1, kept for historical reference even though the issue has been solved. The actual implementation and final results are documented in [the working solution](../13-working-solution.md).

> **Last Updated**: 2026-07-14
> **Status**: ✅ Solved - Protector fault resolved via Rosetta 2 signal handling fixes
> **Impact**: Enabled progression to Stage 2 (ACE anti-cheat handling) and ultimately made Endfield playable on Apple Silicon macOS
---

This stage represents the first major breakthrough in the Endfield_FineWine project, transforming what was considered impossible ("Installs, Will Not Run") into a solvable compatibility issue through precise identification and correction of Rosetta 2-specific CPU exception handling bugs.
