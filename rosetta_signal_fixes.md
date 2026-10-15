# Rosetta Signal Fixes

## Overview

The **Rosetta signal fixes** are two novel corrections to how Apple's **Rosetta 2** translation layer delivers CPU exceptions for x86_64 instructions on ARM64 hardware. These fixes reside in Wine's x86_64 Unix signal handler (`dlls/ntdll/unix/signal_x86_64.c`) and address bugs that prevent **VMProtect/TenProtect-protected** games and **kernel-mode anti-cheat drivers** from running correctly under CrossOver on Apple Silicon.

These fixes are **general-purpose** — they apply to any protected application or anti-cheat system that relies on standard x86 exception semantics, not just Arknights: Endfield.

---

## Background: Why Rosetta 2 Signal Handling Matters

When running x86_64 Windows applications under CrossOver on Apple Silicon:

```text
Windows x86_64 code → Wine (x86_64) → Rosetta 2 (x86_64 → arm64) → ARM64 CPU
```text

Rosetta 2 translates x86_64 instructions to ARM64 at runtime. When an x86_64 instruction triggers a CPU exception (e.g., illegal instruction, privileged instruction), Rosetta 2 must translate that into the appropriate POSIX signal or Mach exception that Wine can handle.

**The problem:** Rosetta 2 does not perfectly emulate x86_64 exception semantics. Two specific classes of instructions are mishandled:

1. **Multi-byte NOP instructions (`0F 1F`)** — Rosetta raises an illegal-instruction fault where real x86 hardware would execute them as no-ops.
2. **Privileged instructions (`mov reg, cr3`)** — Rosetta raises an invalid-opcode fault where real x86 hardware would raise a General Protection Fault (`#GP`).

These mismatches cause Wine's Structured Exception Handling (SEH) to behave incorrectly, leading to crashes, infinite exception loops, and anti-cheat failures.

---

## Fix 1: Multi-byte NOP (`0F 1F`) Exception Loop

### Problem

VMProtect and TenProtect (the protector layers used by Arknights: Endfield and many other games) emit **multi-byte NOP instructions** pervasively — often **hundreds of thousands** per launch. These are valid x86_64 no-op instructions with zero side effects:

```asm
0F 1F C1    ; nop ecx     (multi-byte NOP, group 0F 1F /0)
0F 1F 44 24 00  ; nop dword ptr [rsp+0x00]
0F 1F 80 00 00 00 00  ; nop qword ptr [rax+0x00000000]
```text

On real x86 hardware, these execute silently. Under Rosetta 2, **some forms of `0F 1F` erroneously raise an `EXC_BAD_INSTRUCTION` fault**, which Wine translates into `EXCEPTION_ILLEGAL_INSTRUCTION` (`c000001d`).

When this happens inside a protector's SEH handler, it triggers an **infinite recursive fault loop**:

```javascript
EXCEPTION_ILLEGAL_INSTRUCTION → SEH handler → re-faults → collided unwind → stack overflow
```javascript

This was the **primary launch blocker** for Arknights: Endfield on macOS — the game would crash before even reaching the ACE anti-cheat initialization stage.

### Fix

The fix adds a `case 0x1F` handler to Wine's existing `handle_cet_nop` function in `dlls/ntdll/unix/signal_x86_64.c`. When an illegal-instruction fault is received on a `0x0F 0x1F` opcode, the handler:

1. **Decodes the instruction length** by parsing the ModR/M byte, SIB byte (if present), and displacement.
2. **Advances `RIP` past the instruction**, effectively skipping it.

Since a `0F 1F` NOP has **zero side effects**, skipping it is semantically exact and safe.

### Code Location

```javascript
patches/stage1-macos/0001-ntdll-skip-0F-1F-NOP-faults-under-Rosetta.patch
```javascript

Applied to: `dlls/ntdll/unix/signal_x86_64.c` → `handle_cet_nop()` function

### Impact

- **Before:** `c000001d` (illegal instruction) fires 23,227+ times per launch → stack overflow → crash
- **After:** `c000001d` = 0, stack overflow = 0 — the protector runs smoothly

---

## Fix 2: Privileged Instruction Misclassification (`mov reg, cr3`)

### Problem

ACE (Anti-Cheat Expert) and other kernel-mode anti-cheat drivers perform **anti-virtual-machine probes** by reading the `CR3` control register:

```asm
mov rbx, cr3    ; Read CR3 (page directory base register, ring-0 only)
```text

On real x86 hardware or Linux KVM/Wine, executing this in user space causes a **General Protection Fault (`#GP`)**, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this exception and continues execution.

Under Rosetta 2, however, executing `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translates this into `EXCEPTION_ILLEGAL_INSTRUCTION` (`c0000005`). ACE receives the wrong exception code, fails its internal verification, and aborts with **"driver error 13"**.

### Fix

The fix modifies Wine's `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`. Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, the handler:

1. **Inspects the faulting opcode** using Wine's `is_privileged_instr()` helper.
2. **If the instruction is privileged**, delivers `EXCEPTION_PRIV_INSTRUCTION` instead — matching Linux behavior.

This ensures ACE's anti-VM check passes completely, as the SEH handler receives the expected exception code.

### Code Location

```javascript
patches/stage1-macos/0002-ntdll-deliver-PRIV_INSTRUCTION-for-privileged-opcodes.patch
```javascript

Applied to: `dlls/ntdll/unix/signal_x86_64.c` → `segv_handler()` function

### Impact

- **Before:** ACE receives `EXCEPTION_ILLEGAL_INSTRUCTION` → "driver error 13" → anti-cheat fails
- **After:** ACE receives `EXCEPTION_PRIV_INSTRUCTION` → check passes → anti-cheat initializes

---

## Technical Deep Dive

### Wine's Exception Delivery Pipeline

```python
x86_64 fault (in Rosetta-translated code)
        ↓
Rosetta 2 translates to Mach exception
        ↓
Wine's segv_handler (signal_x86_64.c)
        ↓
Wine inspects faulting opcode
        ↓
Wine delivers appropriate SEH exception
        ↓
Application's SEH/VEH handler
```javascript

The fixes intervene at the **Wine inspection** stage, correcting Rosetta's misclassification before the exception reaches the application.

### The `handle_cet_nop` Function

Wine already had a `handle_cet_nop` function to handle CET (Control-flow Enforcement Technology) NOPs that Rosetta 2 mishandles. The existing code handled `0F 1E` (RDSSP) NOPs:

```c
static BOOL handle_cet_nop( CONTEXT *context )
{
    BYTE *code = (BYTE *)context->Rip;
    if (code[0] == 0x0f && code[1] == 0x1e)  // Existing: 0F 1E (RDSSP)
    {
        // Skip the NOP
        context->Rip += decode_nop_length(code);
        return TRUE;
    }
    return FALSE;
}
```html

The fix extends this to also handle `0F 1F`:

```c
static BOOL handle_cet_nop( CONTEXT *context )
{
    BYTE *code = (BYTE *)context->Rip;
    if (code[0] == 0x0f && code[1] == 0x1e)  // RDSSP NOP
    {
        context->Rip += decode_nop_length(code);
        return TRUE;
    }
    if (code[0] == 0x0f && code[1] == 0x1f)  // NEW: multi-byte NOP
    {
        context->Rip += decode_nop_length(code);
        return TRUE;
    }
    return FALSE;
}
```javascript

### The `is_privileged_instr` Helper

Wine's `is_privileged_instr()` function checks whether an x86_64 instruction accesses privileged resources (control registers, debug registers, I/O ports, etc.). The fix uses this to distinguish between:

- **Genuinely illegal instructions** → `EXCEPTION_ILLEGAL_INSTRUCTION`
- **Privileged instructions** → `EXCEPTION_PRIV_INSTRUCTION` (matching Linux)

---

## Broader Applicability

These fixes are **not specific to Arknights: Endfield**. They address fundamental Rosetta 2 translation bugs that affect:

| Game/Application | Protector | Anti-Cheat | Affected by Fix 1 | Affected by Fix 2 |
|---|---|---|---|---|
| Arknights: Endfield | VMProtect/TenProtect | ACE | ✅ | ✅ |
| Genshin Impact | VMProtect | mHypernet | ✅ | ✅ |
| Honkai: Star Rail | TenProtect | ACE | ✅ | ✅ |
| Tower of Fantasy | VMProtect | ACE | ✅ | ✅ |
| Any VMProtect game | VMProtect | — | ✅ | — |
| Any kernel anti-cheat | — | Various | — | ✅ |

### WineHQ Bug 45083

These fixes directly address **[WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)** — a long-standing issue reporting that VMProtect-protected applications crash under Wine on macOS but work fine on Linux. The bug was filed as **NEW** with no resolution, and these fixes provide the solution.

---

## Deployment

### Via the Patcher

The fixes are automatically included in every release of the **FineWine Patcher.app** and the `swap-into-crossover.sh` script. No additional configuration is needed.

### Manual Verification

To verify the fixes are active in your patched CrossOver:

```bash

# Check that the patched ntdll.so is in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Verify the rpath is correct (needed for D3DMetal initialization)

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash

### Debug Logging

To confirm the fixes are working during a game launch:

```bash

# Capture a debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Look for these indicators in the log:

# - No "c000001d" (illegal instruction) errors from EndfieldBase.dll

# - No "driver error 13" from ACE

# - "set_graphics_backend using d3dmetal as the graphics backend"

```text

---

## Related Documentation

- **[12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md)** — Full investigation of the stage-1 protector fault, including how the root cause was found
- **[13-working-solution.md](project-information/13-working-solution.md)** — The complete working solution, including the full patch set
- **[02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md)** — The dw-proton anti-cheat patches that the Rosetta fixes complement
- **[07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md)** — Other Rosetta 2 detection surfaces and spoofing techniques
- **[installation.md](installation.md)** — Full installation and setup guide
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes

---

## Upstreaming

These fixes are **general CrossOver-on-Apple-Silicon bugs** and are worth reporting to **CodeWeavers** (with [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083) as reference). They fix a whole class of protected games on Apple Silicon, not just Arknights: Endfield.

See the [Contributing](README.md#contributing--upstreaming) section for details on how to submit these fixes upstream.
