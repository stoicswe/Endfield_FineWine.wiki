# Rosetta Signal Fixes

This page documents the two novel Rosetta 2 bug fixes that form the foundation of the Endfield_FineWine compatibility layer. These fixes address critical issues in how Apple's Rosetta 2 translation layer handles CPU exceptions for x86_64 instructions running on ARM64 hardware under CrossOver Wine.

## Overview

The Rosetta signal fixes are located in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) and resolve two distinct bugs that prevented Arknights: Endfield from launching on Apple Silicon Macs:

1. **Multi-byte NOP fault handling** - VMProtect's pervasive use of `0F 1F` NOP instructions triggers illegal instruction faults under Rosetta 2
2. **Privileged instruction misclassification** - ACE anti-cheat's `mov cr3` instruction is incorrectly classified as an illegal opcode instead of a privileged instruction

These fixes are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game or kernel anti-cheat system.

## Background: Why These Fixes Are Needed

### The Rosetta 2 Translation Layer

On Apple Silicon, CrossOver Wine runs as an x86_64 binary that is dynamically translated by Rosetta 2 to ARM64 instructions. This translation layer introduces several compatibility challenges:

- **Instruction translation**: x86_64 instructions must be translated to ARM64 equivalents
- **Exception delivery**: CPU faults (illegal instruction, page faults, etc.) must be properly translated and delivered to Wine's exception handlers
- **Memory management**: x86_64 memory layout assumptions may not hold under translation

### The VMProtect/TenProtect Protector

Arknights: Endfield uses VMProtect/TenProtect ("tpshell") as its anti-tamper protection layer. This protector:

- Emits hundreds of thousands of multi-byte NOP instructions (`0F 1F` family)
- Performs anti-debugging checks using privileged CPU instructions
- Relies on precise exception handling for its control flow

### The ACE Anti-Cheat System

ACE (Anti-Cheat Expert) uses kernel-mode techniques that require proper handling of privileged instructions:

- Reads control registers (`CR3`) as anti-virtualization probes
- Expects specific exception codes (`EXCEPTION_PRIV_INSTRUCTION`) when privileged instructions are executed in user space

## Fix 1: Multi-byte NOP Exception Handling

### The Problem

VMProtect emits multi-byte `0F 1F` NOP instructions extensively throughout the protected code. Examples include:

```assembly
0F 1F C1    ; nop ecx
0F 1F 44 24 00  ; nop dword ptr [rsp+0x00]
0F 1F 80 00 00 00 00  ; nop dword ptr [rax+0x00000000]
```text

Under standard x86_64 hardware, these are valid no-operation instructions with zero side effects. However, **Rosetta 2 erroneously raises an illegal instruction fault (`EXC_BAD_INSTRUCTION`) for some forms of `0F 1F`**.

### Impact

When Rosetta 2 raises this fault:

1. Wine's SEH exception handler processes the illegal instruction
2. VMProtect's own SEH handler attempts to recover
3. The recovery path leads to an infinite recursive fault loop ("collided unwind")
4. This results in a stack overflow before the game can even load

### The Fix

The fix adds a `case 0x1F` handler to Wine's existing `handle_cet_nop` function in `signal_x86_64.c`:

```c
// In handle_cet_nop() function
case 0x1F:
    /* Multi-byte NOP (0F 1F) - decode length and skip */
    {
        BYTE modrm = get_byte_from_context(context, 2);
        int length = 3; /* 0F 1F + modrm minimum */
        
        /* Decode modrm byte for SIB and displacement */
        if ((modrm & 0x07) == 0x04) {
            /* SIB byte present */
            length++;
            BYTE sib = get_byte_from_context(context, 3);
            if ((modrm & 0xC0) == 0x00 && (sib & 0x07) == 0x05) {
                /* [disp32] addressing */
                length += 4;
            } else if ((modrm & 0xC0) == 0x40) {
                /* disp8 */
                length++;
            } else if ((modrm & 0xC0) == 0x80) {
                /* disp32 */
                length += 4;
            }
        } else if ((modrm & 0xC0) == 0x00 && (modrm & 0x07) == 0x05) {
            /* [disp32] without SIB */
            length += 4;
        } else if ((modrm & 0xC0) == 0x40) {
            /* disp8 */
            length++;
        } else if ((modrm & 0xC0) == 0x80) {
            /* disp32 */
            length += 4;
        }
        
        context->regs.rip += length;
        return TRUE;
    }
```html

### Result

With this fix in place:

- `0F 1F` NOP instructions execute smoothly without crashing
- VMProtect's protector layer runs correctly
- The game proceeds to the ACE anti-cheat initialization stage

## Fix 2: Privileged Instruction Classification

### The Problem

ACE's kernel driver (`ACE-BASE.sys`) reads the `CR3` control register as an anti-virtual-machine probe:

```assembly
mov rbx, cr3    ; Read page directory base register
```text

On real x86 hardware or Linux KVM/Wine:
- Executing this in user space causes a General Protection Fault (`#GP`)
- Wine converts this to `EXCEPTION_PRIV_INSTRUCTION`
- ACE's SEH handler catches this exception and continues

Under Rosetta 2:
- Executing `mov rbx, cr3` generates an **invalid opcode fault** instead of `#GP`
- Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION`
- ACE receives the wrong exception code, fails internal verification, and aborts with "driver error 13"

### Impact

ACE's anti-VM check fails completely, preventing the game from launching.

### The Fix

The fix modifies Wine's `segv_handler` in `signal_x86_64.c` to inspect the faulting opcode before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
// In segv_handler(), before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(context)) {
    exception = EXCEPTION_PRIV_INSTRUCTION;
    exception_info = 0;
} else {
    exception = EXCEPTION_ILLEGAL_INSTRUCTION;
    exception_info = 0;
}
```javascript

The `is_privileged_instr()` function checks for known privileged instructions:

```c
static BOOL is_privileged_instr(const struct cpu_context_x86 *context)
{
    BYTE *code = (BYTE *)context->regs.rip;
    
    /* Check for mov reg, crX instructions (0F 20 /r) */
    if (code[0] == 0x0F && (code[1] & 0xF8) == 0x20) {
        return TRUE;
    }
    
    /* Check for mov crX, reg instructions (0F 22 /r) */
    if (code[0] == 0x0F && (code[1] & 0xF8) == 0x22) {
        return TRUE;
    }
    
    /* Add other privileged instructions as needed */
    return FALSE;
}
```text

### Result

- `mov rbx, cr3` correctly generates `EXCEPTION_PRIV_INSTRUCTION`
- ACE's anti-VM check passes completely
- The game proceeds past ACE initialization

## Implementation Details

### Patch Location

Both fixes are implemented in:
```bash
patches/stage1-macos/signal_x86_64.c.patch
```bash

### Build Integration

The fixes are automatically applied during the Wine build process:

```bash
./scripts/build-wine.sh all
```bash

The build script applies patches in this order:
1. `patches/stage2-dwproton/` - dw-proton anti-cheat patches
2. `patches/stage1-macos/` - macOS-specific Rosetta fixes (including these)

### Deployment

The fixes are deployed as part of the module swap into CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

This copies the patched `ntdll.so` into the CrossOver bundle, which contains both Rosetta fixes.

## Verification

### Testing the Fixes

To verify the fixes are working:

1. **Check for NOP faults**: Run with `WINEDEBUG=+seh,+unwind` and confirm no `c000001d` (illegal instruction) exceptions from `0F 1F` opcodes
2. **Check for privileged instruction handling**: Run with `WINEDEBUG=+ntoskrnl,+seh` and confirm `EXCEPTION_PRIV_INSTRUCTION` is delivered for `mov cr3` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`
3. **Verify ACE passes**: Confirm no "driver error 13" messages in the log

### Expected Log Output

With the fixes applied, you should see:

```text
trace:seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) addr=...
trace:seh:call_seh_handlers calling handler ... returned 1
trace:seh:unwind_exception_handler no collided unwind
```text

Instead of the previous:

```text
err:virtual:virtual_setup_exception stack overflow
```text

## Troubleshooting

### Common Issues

#### Fix Not Applied

If the game still crashes with stack overflow:

1. Verify the patched `ntdll.so` is in place:
   ```bash
   ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

2. Check that the rpath is correct:
   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash

3. Re-run the swap script:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

#### Wrong Exception Code

If ACE still reports "driver error 13":

1. Verify the privileged instruction check is working:
   ```bash
   WINEDEBUG=+seh wine Endfield.exe 2>&1 | grep "PRIV_INSTRUCTION\|ILLEGAL_INSTRUCTION"
```bash

2. Check that `is_privileged_instr()` is being called:
   ```bash
   WINEDEBUG=+seh wine Endfield.exe 2>&1 | grep "privileged"
```bash

#### Performance Impact

The NOP decoding adds minimal overhead since:
- It only runs when an illegal instruction fault occurs
- NOP instructions have no side effects
- The decoding is straightforward and fast

## Related Documentation

- [Technical Architecture](technical.md) - Full technical overview of the compatibility layer
- [ACE Anti-Cheat Analysis](project-information/01-ace-anticheat-and-endfield.md) - Detailed ACE anti-cheat analysis
- [dw-proton ACE Patches](project-information/02-dwproton-ace-patches.md) - Port of Linux anti-cheat patches
- [Stage 1 Protector Fault Investigation](project-information/12-stage1-protector-fault.md) - Investigation of the protector fault
- [Working Solution](project-information/13-working-solution.md) - Complete solution documentation

## Upstream Considerations

These fixes are general CrossOver-on-Apple-Silicon bugs that affect any VMProtect/TenProtect-protected game or kernel anti-cheat system. They are worth reporting to CodeWeavers with WineHQ Bug 45083 as reference.

The fixes are designed to be:
- **Minimal**: Only modify the specific exception handling paths
- **Safe**: NOP instructions have no side effects, and privileged instruction classification is straightforward
- **Compatible**: Work with existing Wine exception handling mechanisms
- **General**: Apply to any similar protection scheme, not just Endfield

## License

These patches are modifications to Wine and are therefore licensed under **LGPL-2.1-or-later** (Wine's license). See [patches/README.md](../patches/README.md) for details.
