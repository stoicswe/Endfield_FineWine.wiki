# Rosetta Signal Fixes

## Overview

The **Rosetta signal fixes** are two novel bug fixes in Wine's x86_64 signal handling layer (`dlls/ntdll/unix/signal_x86_64.c`) that resolve critical compatibility issues when running x86_64 Windows applications under **Rosetta 2** on Apple Silicon. These fixes address how Rosetta 2 delivers CPU exceptions for certain x86 instructions, which previously caused infinite exception loops and crashes in protected Windows applications.

These fixes are essential for running **Arknights: Endfield** on Apple Silicon Macs, as the game's anti-tamper protection (VMProtect/TenProtect) and anti-cheat system (ACE) rely on specific x86 instruction behaviors that Rosetta 2 mishandles.

---

## Background: Rosetta 2 and Wine Integration

### How Wine Runs on Apple Silicon

On Apple Silicon Macs, CrossOver's Wine is built as an **x86_64 binary** that runs under Apple's **Rosetta 2** translation layer:

```json
Windows API → Wine (x86_64) → Rosetta 2 (x86_64 → arm64) → Apple Silicon CPU
```json

Rosetta 2 dynamically translates x86_64 instructions to ARM64 at runtime. However, when certain x86 instructions trigger CPU exceptions (like illegal instruction faults or privileged instruction faults), Rosetta 2's exception delivery mechanism differs from native x86 hardware, causing Wine's signal handlers to misinterpret the fault type.

### The Problem

Wine's x86_64 signal handler (`segv_handler` in `signal_x86_64.c`) is responsible for converting Unix signals (SIGSEGV, SIGILL) into Windows-style structured exception handling (SEH) exceptions. When Rosetta 2 delivers an exception for certain instructions, it uses different fault codes or exception types than what Wine expects, leading to:

1. **Wrong exception codes** being delivered to the application
2. **Infinite exception loops** when SEH handlers re-enter themselves
3. **Stack overflows** from recursive exception handling

---

## Fix 1: Multi-byte NOP (0F 1F) Exception Handling

### Problem Description

VMProtect and TenProtect (the anti-tamper protection used by Arknights: Endfield) emit **multi-byte NOP instructions** extensively — often hundreds of thousands per launch. These are valid x86 instructions with no side effects:

```text
0F 1F C1    =    nop ecx     (multi-byte NOP, group 0F 1F /0)
0F 1F 44 00 00 = nop dword [eax+eax]  (longer form)
```text

On real x86 hardware, these execute silently. However, **Rosetta 2 erroneously raises an illegal instruction fault** (`EXC_BAD_INSTRUCTION`) for some forms of `0F 1F` NOPs.

### Impact

When Wine receives this illegal instruction fault, it converts it to `EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D). The protector's SEH handler catches this exception, but during its unwind process, it jumps to an invalid memory address, triggering another exception. This creates an **infinite recursive fault loop**:

```javascript
EXCEPTION_ILLEGAL_INSTRUCTION → SEH handler → jump to invalid addr → EXCEPTION_ACCESS_VIOLATION →
SEH handler re-enters → EXCEPTION_ACCESS_VIOLATION → ... (273×) → stack overflow
```javascript

### The Fix

The fix adds a new case to Wine's `handle_cet_nop` function in `signal_x86_64.c`:

```c
// In handle_cet_nop(), add case for 0F 1F multi-byte NOPs
case 0x1F:
    /* Decode multi-byte NOP length and skip it */
    // Parse modrm, SIB, and displacement bytes to determine instruction length
    // Advance RIP past the instruction
    context->Rip += decoded_length;
    return TRUE;  // Exception handled, continue execution
```html

Since `0F 1F` NOPs have **zero side effects**, skipping them is semantically exact and safe.

### Result

- Eliminates the illegal instruction fault loop
- Allows VMProtect/TenProtect to execute normally
- Clears the stage-1 protector fault, allowing the game to proceed to ACE initialization

---

## Fix 2: Privileged Instruction (mov cr3) Exception Classification

### Problem Description

ACE (Anti-Cheat Expert) uses a **privileged instruction probe** as an anti-virtual-machine check. Specifically, it reads the `CR3` control register:

```text
mov rbx, cr3    ; Read CR3 (page directory base register, ring-0 only)
```text

On real x86 hardware or Linux KVM/Wine:
- Executing this in user space causes a **General Protection Fault** (`#GP`)
- Wine converts this to `EXCEPTION_PRIV_INSTRUCTION` (0x80000005)
- ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues

Under **Rosetta 2**, however:
- Executing `mov rbx, cr3` generates an **invalid opcode fault** instead of `#GP`
- Wine translates this to `EXCEPTION_ILLEGAL_INSTRUCTION` (0xC000001D)
- ACE receives the wrong exception code, fails its internal verification, and aborts with **"driver error 13"**

### Impact

ACE's anti-VM check fails, preventing the game from launching. The error manifests as:

```text
ACE: driver error 13
Game process terminated
```text

### The Fix

The fix modifies Wine's `segv_handler` in `signal_x86_64.c` to check for privileged instructions before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`:

```c
// In segv_handler(), before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(context))
{
    exception_code = EXCEPTION_PRIV_INSTRUCTION;
    // Match Linux behavior for ACE's SEH handler
}
```javascript

The `is_privileged_instr()` function checks the faulting opcode against known privileged instructions (like `mov cr3`, `mov cr4`, `lgdt`, etc.) and returns `EXCEPTION_PRIV_INSTRUCTION` when matched.

### Result

- ACE's anti-VM check passes correctly
- The game proceeds past ACE initialization
- Eliminates the "driver error 13" failure

---

## Technical Implementation Details

### File Location

Both fixes are implemented in:
```javascript
dlls/ntdll/unix/signal_x86_64.c
```javascript

Specifically in the `segv_handler` function and the `handle_cet_nop` helper.

### Integration with Existing Code

The fixes integrate with CrossOver's existing Rosetta 2 handling code:

```c
// Existing CrossOver hacks for Rosetta 2
handle_cet_nop()     // Handles CET-space NOPs Rosetta faults on
emulate_xgetbv()     // Handles xgetbv instruction emulation

// New additions
case 0x1F:           // Multi-byte NOP handling (Fix 1)
is_privileged_instr() // Privileged instruction detection (Fix 2)
```bash

### Patch Application

The fixes are applied as part of the stage-1 macOS patches:

```bash

# From the project root

cd build/wine-src
git apply ../../patches/stage1-macos/0001-rosetta-signal-fixes.patch
```text

### Build Requirements

- CrossOver 26.3 Wine source (Wine 11.0 base)
- x86_64 build target (required for Rosetta 2 compatibility)
- Standard Wine build dependencies

---

## Verification

### Testing Methodology

The fixes were verified through:

1. **Instrumentation**: Logging faulting instruction bytes during exception handling
2. **Before/After comparison**: Confirming the specific fault addresses and exception codes
3. **End-to-end testing**: Running Arknights: Endfield through the complete launch sequence

### Before Fix

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```text

### After Fix

```text

# No illegal instruction faults from 0F 1F NOPs

# No EXCEPTION_ILLEGAL_INSTRUCTION from mov cr3

# Game proceeds to ACE initialization successfully

```text

### Log Evidence

With `WINEDEBUG=+seh,+virtual,+ntdll`, the fixed version shows:

```text

# Fix 1: NOP instructions execute without faulting

ntdll: No EXCEPTION_ILLEGAL_INSTRUCTION from 0F 1F NOPs

# Fix 2: Privileged instruction correctly classified

ntdll: EXCEPTION_PRIV_INSTRUCTION delivered for mov cr3
ACE: Anti-VM check passed
```text

---

## Broader Applicability

### General Impact

These fixes address **general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect-protected application or kernel-mode anti-cheat system. They are not specific to Arknights: Endfield.

### Related Issues

- **WineHQ Bug 45083**: Reports similar issues with VMProtect-protected applications on Wine for macOS
- **Other protected games**: Any title using VMProtect, TenProtect, or similar protectors may benefit

### Upstream Potential

These fixes are candidates for upstreaming to:
1. **CodeWeavers CrossOver** (primary target, as they affect CrossOver-on-Apple-Silicon)
2. **WineHQ** (for the broader Wine community)

---

## Related Documentation

- [Installation Guide](installation.md) — How to build and deploy the patched Wine
- [Technical Architecture](technical.md) — Full architectural overview of the solution
- [Working Solution](13-working-solution.md) — Complete solution documentation
- [Stage 1 Protector Fault](12-stage1-protector-fault.md) — Detailed investigation of the protector fault
- [ACE Anti-Cheat Analysis](01-ace-anticheat-and-endfield.md) — Anti-cheat system details
- [dw-proton ACE Patches](02-dwproton-ace-patches.md) — Port of Linux anti-cheat patches

---

## Troubleshooting

### Common Issues

#### Issue: "driver error 13" persists after applying fixes

**Possible causes:**
1. The patched `ntdll.so` was not properly deployed
2. The rpath fix was not applied (see [13-working-solution.md](13-working-solution.md))

**Solution:**
```bash

# Verify the patched module is in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Check rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash

#### Issue: Stack overflow still occurs

**Possible causes:**
1. The NOP fix was not applied correctly
2. A different protector version with different NOP patterns

**Solution:**
```bash

# Enable detailed SEH logging

DEBUG=1 ./scripts/launch-endfield.sh

# Look for EXCEPTION_ILLEGAL_INSTRUCTION in the logs

grep "EXCEPTION_ILLEGAL_INSTRUCTION" ~/endfield-debug/*/cxlog.txt
```yaml

#### Issue: Game crashes with different error after fixes

**Possible causes:**
1. The fixes resolved stage 1 but revealed a stage 2 issue
2. Graphics backend configuration problems

**Solution:**
- Check [troubleshooting.md](troubleshooting.md) for graphics-related issues
- Verify the bottle is configured for DirectX 11 mode
- Ensure GPTK4/D3DMetal is properly installed

---

## Performance Considerations

### Runtime Overhead

The fixes introduce minimal runtime overhead:

1. **NOP handling**: Only triggers on illegal instruction faults (rare after fix)
2. **Privileged instruction check**: Only runs when an illegal instruction fault occurs
3. **No continuous polling**: Fixes are event-driven, not periodic checks

### Memory Impact

No additional memory allocation is required. The fixes modify existing exception handling paths.

---

## Future Improvements

### Potential Enhancements

1. **More comprehensive privileged instruction detection**: Extend `is_privileged_instr()` to cover additional privileged instructions
2. **Performance optimization**: Cache decoded NOP lengths for frequently encountered patterns
3. **Upstream integration**: Submit fixes to WineHQ and CodeWeavers for official inclusion

### Monitoring

The fixes should be monitored for:
- Compatibility with future macOS/Rosetta updates
- Interaction with other Wine patches
- Performance impact on non-protected applications
