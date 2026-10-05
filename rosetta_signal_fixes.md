# Rosetta 2 Signal Handling Fixes

This document details the two novel Rosetta 2 CPU bug fixes implemented in Endfield_FineWine to enable Arknights: Endfield to run on Apple Silicon macOS. These fixes address specific issues in how Rosetta 2 translates and handles x86_64 exceptions on ARM64 hardware, which were preventing the game's anti-tamper protection and anti-cheat systems from functioning correctly.

## Overview

Arknights: Endfield employs VMProtect/TenProtect ("tpshell") for anti-tamper protection and ACE (Anti-Cheat Expert) for anti-cheat measures. Both systems rely on specific x86_64 CPU behaviors that Rosetta 2 handles incorrectly when translating to ARM64, causing the game to fail during launch. The fixes implemented in `dlls/ntdll/unix/signal_x86_64.c` resolve these translation errors without modifying game logic or bypassing security measures.

## Fix 1: Multi-byte NOP (`0F 1F`) Handling

### Problem

VMProtect's "tpshell" protection emits vast quantities of multi-byte `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`) as part of its obfuscation strategy. While these are valid no-op instructions with zero side effects on native x86 hardware, Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) for certain `0F 1F` forms during translation.

This triggers Wine's structured exception handling (SEH) mechanism, which attempts to process the fault. However, because the fault occurs within the protector's own exception handling code, it creates an infinite recursive loop:
1. Rosetta 2 faults on `0F 1F` NOP → `EXC_BAD_INSTRUCTION`
2. Wine's SEH handler processes the exception
3. During unwind, execution jumps to a corrupted address
4. This triggers another `0F 1F` fault → back to step 1

The result is a "collided unwind" condition leading to stack overflow before the game's anti-cheat system even initializes.

### Solution

The fix modifies Wine's signal handler to specifically recognize and correctly process `0F 1F` NOP faults:

```c
/* In segv_handler within TRAP_x86_PRIVINFLT case */
if (opcode[0] == 0x0F && opcode[1] == 0x1F) {
    /* Decode multi-byte NOP length */
    length = decode_nop_length(opcode);
    
    /* Advance RIP past the NOP instruction (no side effects) */
    context->rip += length;
    
    /* Return success - exception handled */
    return EXCEPTION_CONTINUE_EXECUTION;
}
```javascript

The `decode_nop_length()` function properly interprets the ModR/M byte, optional SIB byte, and displacement field to calculate the exact instruction length, ensuring `RIP` is advanced precisely past the NOP instruction.

### Result

VMProtect's NOP sleds now execute without triggering exception handling, allowing the protector to complete its initialization and proceed to load the ACE anti-cheat system. This fix resolves the initial stack overflow that prevented the game from launching.

## Fix 2: Privileged Instruction (`mov cr3`) Classification

### Problem

The ACE kernel driver (`ACE-BASE.sys`) contains anti-virtual-machine probes that read the `CR3` control register using instructions like `mov rbx, cr3`. On genuine x86 hardware or in Linux/KVM environments:
- Executing `mov rbx, cr3` in user space causes a General Protection Fault (`#GP`)
- Wine correctly translates `#GP` to `EXCEPTION_PRIV_INSTRUCTION`
- ACE's SEH handler expects and catches `EXCEPTION_PRIV_INSTRUCTION`, allowing execution to continue

However, under Rosetta 2 on Apple Silicon:
- The same `mov rbx, cr3` instruction generates an *invalid opcode* fault instead of `#GP`
- Wine incorrectly translates this to `EXCEPTION_ILLEGAL_INSTRUCTION`
- ACE receives the wrong exception code, fails internal verification, and aborts with "driver error 13"

This prevented ACE from initializing properly, even after the VMProtect protector was satisfied.

### Solution

The fix enhances Wine's signal handler to correctly identify privileged instructions that Rosetta 2 misclassifies:

```c
/* In segv_handler, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION */
if (is_privileged_instr(faulting_opcode)) {
    /* Deliver the correct exception type matching Linux behavior */
    return EXCEPTION_PRIV_INSTRUCTION;
}
/* Otherwise proceed with original handling */
return EXCEPTION_ILLEGAL_INSTRUCTION;
```javascript

The `is_privileged_instr()` function checks whether the faulting opcode corresponds to a privileged instruction (like `mov to/from CR0-CR7`, `DR0-DR7`, etc.) that should trigger `EXCEPTION_PRIV_INSTRUCTION` rather than `EXCEPTION_ILLEGAL_INSTRUCTION`.

### Result

ACE's anti-VM probe now receives the expected `EXCEPTION_PRIV_INSTRUCTION` exception, passes its internal verification, and continues initialization. This resolves the "driver error 13" that was blocking ACE from functioning.

## Technical Implementation

Both fixes are implemented in `dlls/ntdll/unix/signal_x86_64.c` within the `segv_handler` function, specifically in the `TRAP_x86_PRIVINFLT` case that handles privilege and instruction faults.

### Code Location

```javascript
dlls/ntdll/unix/signal_x86_64.c
```javascript

### Key Functions Modified

1. `handle_cet_nop()` - Extended to handle `0F 1F` NOP cases
2. Privileged instruction detection logic - Added before illegal instruction fallback

### Build Process

These fixes are applied during the Wine build process via patches in `patches/stage1-macos/`:
```bash
./scripts/build-wine.sh apply  # Applies all patches including Rosetta fixes
```bash

### Verification

The fixes are verified by:
1. Successful launch of Arknights: Endfield past the VMProtect protector stage
2. ACE driver loading without "driver error 13"
3. Game reaching the login screen
4. Absence of stack overflow logs related to `0x6CD268` faults

## How the Fixes Work Together

These two fixes address sequential failure points in the game's startup sequence:

1. **First Fix (NOP Handling)**: Allows VMProtect's "tpshell" protector to complete initialization by preventing infinite exception loops during its anti-tamper checks
2. **Second Fix (Privileged Instruction)**: Enables ACE's anti-cheat driver to initialize correctly by providing the expected exception type for its VM probes

Without both fixes, the game fails at different stages:
- Without NOP fix: Stack overflow during protector initialization (before ACE loads)
- Without privileged instruction fix: "Driver error 13" when ACE attempts to load

Together, they create a clean execution path from game launch through protector initialization to ACE activation, allowing the game to proceed to graphics initialization and gameplay.

## Related Documentation

- [Technical Architecture](../technical.md) - Deep dive into how these fixes fit into the overall compatibility solution
- [Working Solution](../project-information/13-working-solution.md) - Summary of the complete fix set that enables the game to run
- [Milestone 1 Results](../project-information/10-milestone-1-results.md) - Documentation of the original failure signature these fixes resolve
- [Stage 1 Protector Fault](../project-information/12-stage1-protector-fault.md) - Detailed investigation of the VMProtect/TenProtect fault that led to these fixes
- [Linux vs macOS Comparison](../project-information/11-linux-vs-macos-comparison.md) - Comparison showing why these fixes were needed specifically for macOS/Rosetta 2

## Testing and Validation

To verify these fixes are working correctly:

1. Check for the absence of these patterns in logs:
```text
   err:virtual:virtual_setup_exception stack overflow
   seh:unwind_exception_handler detected collided unwind
```text

2. Look for successful protector initialization:
```text
   ACE-BASE.sys loaded successfully
   \\Device\\ACE-BASE created
```text

3. Confirm the game progresses past initial launch:
```text
   Using d3dmetal as the graphics backend
   Login screen rendered
```text

These fixes are specific to the Rosetta 2 translation layer on Apple Silicon and do not affect Linux or Windows builds of Wine. They address genuine bugs in how Rosetta 2 handles certain x86_64 exception scenarios, bringing the behavior closer to what the game expects on native x86 hardware or in Linux/KVM environments.
