# Rosetta Signal Fixes

## Overview

The **Rosetta signal fixes** are two novel, macOS-specific patches to Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) that resolve critical bugs in how **Apple's Rosetta 2** translation layer delivers CPU exceptions for x86_64 instructions running on ARM64 hardware. These fixes are essential for running **Arknights: Endfield** (and other VMProtect/TenProtect-protected games) on Apple Silicon Macs through CrossOver Wine.

> **⚠️ These are general CrossOver-on-Apple-Silicon bugs** that affect any VMProtect/TenProtect-protected title. They are worth reporting to CodeWeavers (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference).

---

## Background: The Problem

Arknights: Endfield uses **VMProtect/TenProtect ("tpshell")** — an anti-tamper protector that runs before the ACE anti-cheat system. This protector emits **multi-byte NOP instructions** (`0F 1F`) pervasively throughout its code (tens of thousands per launch). On real x86 hardware, these are valid no-op instructions with zero side effects.

However, under **Rosetta 2** (which translates x86_64 instructions to ARM64 on Apple Silicon), certain forms of `0F 1F` NOPs erroneously raise an **illegal-instruction fault** (`EXC_BAD_INSTRUCTION`). This triggers Wine's Structured Exception Handling (SEH), which then enters an infinite recursive fault loop — a "collided unwind" — ultimately causing a stack overflow before the game can even load.

Additionally, the **ACE anti-cheat kernel driver** (`ACE-BASE.sys`) performs anti-virtual-machine checks by reading the `CR3` control register using `mov rbx, cr3`. On real x86 hardware or Linux, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, this instruction generates an *invalid opcode* fault instead of `#GP`, causing Wine to report `EXCEPTION_ILLEGAL_INSTRUCTION` — which ACE does not expect, leading to a "driver error 13" abort.

---

## The Two Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler), specifically in the `segv_handler` function and its interaction with `handle_cet_nop`.

### Fix 1: Skipping Multi-Byte NOP Faults (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Implementation Details:**

```c
// In handle_cet_nop() or segv_handler()
case 0x1F:
    // Decode multi-byte NOP (0F 1F /0) and skip it
    // These have zero side effects, so skipping is semantically exact
    rip += decode_nop_length(rip);
    return TRUE;
```text

**Result:** VMProtect executes smoothly without crashing. The protector runs and ACE loads.

### Fix 2: Privileged Instruction Classification (`mov cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Implementation Details:**

```c
// In segv_handler(), before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION
if (is_privileged_instr(rip))
{
    exception->code = EXCEPTION_PRIV_INSTRUCTION;
    return handle_priv_instruction_exception(exception, context);
}
```html

**Result:** ACE's anti-VM check passes completely. The game proceeds past the anti-cheat initialization.

---

## Technical Deep Dive

### Wine's Exception Delivery on macOS

On macOS, Wine's x86_64 signal handler (`segv_handler` in `signal_x86_64.c`) is responsible for translating Unix signals (like `SIGSEGV`) into Windows-style structured exceptions. The handler must:

1. Determine the type of fault (access violation, illegal instruction, privileged instruction, etc.)
2. Construct the appropriate `EXCEPTION_RECORD`
3. Dispatch it through Wine's SEH mechanism

Under Rosetta 2, the translation layer synthesizes certain fault information differently than the Linux kernel does, leading to misclassification.

### The Collided Unwind Problem

When a fault occurs inside an SEH handler, Wine's `unwind_exception_handler` detects a "collided unwind" — meaning the exception occurred while processing another exception. This is normal Windows behavior, but under certain conditions (like the NOP fault loop), it can recurse indefinitely:

```text
Fault → SEH handler → handler re-faults → collided unwind → re-enter handler → ...
```text

This recursion eventually exhausts the stack, triggering `virtual_setup_exception` to report a stack overflow.

### Why These Fixes Are General-Purpose

These fixes address fundamental incompatibilities between:

- **VMProtect/TenProtect** protectors (which rely on specific x86 exception behavior)
- **Rosetta 2** (which translates x86_64 to ARM64 with subtle differences in fault delivery)
- **Wine's exception handling** (which expects Linux-style fault semantics)

They are not specific to Arknights: Endfield — any game using similar protection schemes would benefit.

---

## Applying the Fixes

### Via the Patcher (Recommended)

The fixes are included in the latest release patcher available on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). The patcher automatically applies all necessary patches when building the custom Wine.

### Manual Build

If building from source:

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (includes the Rosetta signal fixes)

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh
```text

The patches are located in [`patches/stage1-macos/`](../patches/stage1-macos/) and are applied automatically during the build process.

### Patch Files

| File | Purpose |
|---|---|
| `patches/stage1-macos/0001-ntdll-Add-0F-1F-NOP-skip-for-Rosetta.patch` | Fix 1: Skip multi-byte NOP faults |
| `patches/stage1-macos/0002-ntdll-Fix-privileged-instruction-classification.patch` | Fix 2: Correct `mov cr3` exception classification |

---

## Verification

After applying the fixes, you can verify they are working by checking the Wine debug output:

```bash

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Look for these indicators in the log:

# - No "collided unwind" messages

# - No stack overflow errors

# - ACE services loading successfully

# - No "driver error 13"

```text

### Expected Behavior After Fixes

1. **VMProtect protector** runs without exception loops
2. **ACE anti-cheat** initializes successfully (no driver error 13)
3. **Unity engine** loads and initializes
4. **Graphics backend** (D3DMetal/DXMT) initializes correctly

---

## Troubleshooting

### Still Seeing "Driver Error 13"

If you still encounter ACE "driver error 13" after applying the fixes:

1. **Verify the patched app is being used** — ensure you're launching through `CrossOver_Endfield_Patch.app`, not the stock CrossOver.
2. **Check the swap was successful** — verify the patched modules are in place:
   ```bash

# Check that ntdll.so has the rpath fix

   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash
3. **Re-seal the bundle** if you've made manual changes:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Stack Overflow / Collided Unwind Still Occurring

1. **Ensure all patches are applied** — check that both stage1-macos patches are in the build.
2. **Check for conflicting patches** — if you've manually modified Wine source, ensure the signal handler changes don't conflict.
3. **Capture a full debug log** for analysis:
   ```bash
   DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Bundle Signature Issues

If macOS reports the patched app as "damaged":

1. **Click Cancel** (not "Move to Trash")
2. **Re-run the swap script**:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. **If you edited files manually**, re-seal:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

---

## Related Documentation

- [Technical Architecture](technical.md) — Full architectural deep dive including all patches and fixes
- [Installation & Setup](installation.md) — Step-by-step build and deployment guide
- [Troubleshooting](troubleshooting.md) — Common failures and solutions
- [ACE Anti-Cheat Analysis](project-information/01-ace-anticheat-and-endfield.md) — Background on ACE and how it works
- [dw-proton ACE Patches](project-information/02-dwproton-ace-patches.md) — The Linux patches this project ports
- [Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md) — Detailed investigation of the protector fault
- [Working Solution](project-information/13-working-solution.md) — The complete solution and deployment

---

## Contributing

These fixes are general CrossOver-on-Apple-Silicon bugs and should be reported to **CodeWeavers** (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference). Pull requests to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

### Upstreaming

When submitting these fixes upstream:

1. Reference WineHQ Bug 45083 (the prior art that framed the Rosetta VMProtect problem)
2. Include test cases for both the NOP skip and privileged instruction classification
3. Note that these fixes are `#ifdef __x86_64__` guarded and only apply to x86_64 Wine builds (which is what runs under Rosetta 2 on Apple Silicon)

---

## License

These patches are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license). See [patches/README.md](../patches/README.md) for details.
