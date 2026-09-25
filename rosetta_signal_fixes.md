# Rosetta 2 Signal Handling Fixes

> **Location:** `dlls/ntdll/unix/signal_x86_64.c` — Wine's x86_64 Unix signal handler (`segv_handler`, `TRAP_x86_PRIVINFLT` case).
> **Status:** ✅ Solved (2026-07-14). These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect-protected title — not Endfield-specific.

## Overview

Arknights: Endfield uses VMProtect/TenProtect ("tpshell") anti-tamper technology that emits multi-byte NOP instructions and privileged register accesses. Under Rosetta 2 translation, these trigger incorrect exception classifications that Wine's signal handler cannot handle, causing immediate crashes before the game even loads.

Two novel bugs were discovered and fixed:

1. **Rosetta faults on plain NOPs** — VMProtect's `0F 1F` multi-byte NOPs raise illegal-instruction faults
2. **Rosetta mis-classifies privileged instructions** — `mov cr3` arrives as invalid-opcode instead of general-protection fault

---

## Bug 1: Rosetta Faults on Multi-byte NOPs (`0F 1F`)

### The Problem

VMProtect emits hundreds of thousands of multi-byte NOPs (e.g., `0F 1F C1` = `nop ecx`) during protection. On standard x86 hardware, these are valid no-ops with zero side effects. Under Rosetta 2 translation, certain `0F 1F` forms erroneously raise `EXC_BAD_INSTRUCTION` (illegal instruction).

Wine's existing `handle_cet_nop` handler only covered CET-space `0F 1E` (RDSSP) NOPs — it had **no case for `0F 1F`**. Each rejected NOP triggered an exception, leading to a collided-unwind loop and stack overflow.

### The Fix

Added a `case 0x1F` to `handle_cet_nop` in `segv_handler` that decodes the multi-byte NOP's length (ModRM + optional SIB + displacement) and advances `RIP` past it:

```c
case 0x1F:
    // Decode multi-byte NOP length and skip it.
    // 0F 1F /0 NOPs have zero side effects — semantically exact to skip.
    break;
```

**Result:** VMProtect executes smoothly without crashing. 23,227+ NOPs per launch are now silently skipped.

---

## Bug 2: Privileged Instruction Misclassification (`mov cr3`)

### The Problem

ACE's kernel driver reads `CR3` (control register 3) via `mov rbx, cr3` as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, this generates a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler expects this exception and continues.

Under Rosetta 2, `mov rbx, cr3` generates an **invalid-opcode fault** instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

### The Fix

In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`:

```c
if (is_privileged_instr()) {
    // Deliver EXCEPTION_PRIV_INSTRUCTION to match Linux behavior
    return EXCEPTION_PRIV_INSTRUCTION;
}
```

**Result:** ACE's anti-VM check passes completely. The driver loads and initializes.

---

## Technical Details

### File Location
- **File:** `dlls/ntdll/unix/signal_x86_64.c`
- **Function:** `segv_handler` (the `TRAP_x86_PRIVINFLT` case)
- **Patch size:** 8 files, ~394 lines total (including dw-proton stage 2)

### Interaction with Existing Code

These fixes complement CrossOver's existing hacks:
- `handle_cet_nop` — previously only handled `0F 1E` (RDSSP)
- `emulate_xgetbv` — AVX-512 simulation (unrelated to this fix)

### Why This Matters Generally

These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title:
- WineHQ Bug 45083 (MetaTrader 5) — same exception family, never solved publicly
- Any game using VMProtect's exception-based obfuscation
- Any anti-cheat probing privileged instructions

---

## Verification & Testing

### Confirming the Fixes

After applying the patches and rebuilding:

1. **NOP skip verification:** `EndfieldBase.dll` loads without `c000001d` illegal instruction faults
2. **Privileged instruction verification:** ACE driver loads without "driver error 13"
3. **End-to-end:** Game reaches login screen (see [13-working-solution.md](13-working-solution.md))

### Debug Logging

To verify the fixes are active:

```bash
DEBUG=light ./scripts/launch-endfield.sh
```

Look for absence of:
- `EXCEPTION_ILLEGAL_INSTRUCTION` in `EndfieldBase.dll`
- `driver error 13` from ACE

---

## Related Documentation

- **[Installation Guide](installation.md)** — How to build and deploy these patches
- **[Technical Architecture](technical.md)** — Full system overview including these fixes
- **[Working Solution](13-working-solution.md)** — Complete solution record with patch inventory
- **[Stage 1 Investigation](12-stage1-protector-fault.md)** — How the NOP fault was discovered
- **[dw-proton ACE Patches](02-dwproton-ace-patches.md)** — The anti-cheat patches that work alongside these fixes
- **[Troubleshooting](troubleshooting.md)** — Common issues after applying fixes

---

## Upstreaming

These fixes are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve `handle_cet_nop` to include `0F 1F` handling and privileged instruction classification would benefit the entire CrossOver community.

See [Contributing](../CONTRIBUTING.md) for details.