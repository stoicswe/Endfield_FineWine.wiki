# Rosetta Signal Fixes — Endfield_FineWine Wiki

## Overview

This page documents the **two novel Rosetta 2 signal-handling fixes** that form the foundation of the Endfield_FineWine project. These fixes address fundamental bugs in how Apple's Rosetta 2 translates x86_64 instructions on Apple Silicon, enabling Arknights: Endfield to pass its VMProtect/TenProtect protector and ACE anti-cheat under CrossOver Wine.

**Status:** ✅ Solved and deployed — verified on Apple M4 Pro (macOS 27.0, CrossOver 26.3.0), M3 (macOS 26.5), and base M4 with 16 GB RAM.

**Related documentation:**
- [12 — Stage 1: the `EndfieldBase.dll` protector fault](project-information/12-stage1-protector-fault.md) — full investigation record
- [07 — Rosetta 2 detection surface & Windows/OS spoofing](project-information/07-rosetta-and-windows-spoofing.md) — Layer A (Rosetta fingerprints) and Layer B (free spoof levers)
- [13 — The working solution ✅](project-information/13-working-solution.md) — deployment pipeline and final state
- [02 — The dw-proton ACE patches](project-information/02-dwproton-ace-patches.md) — stage-2 anti-cheat port
- [10 — Milestone 1 results: the actual failure signature](project-information/10-milestone-1-results.md) — the capture that started it all

---

## 1. The Two Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They fix bugs in how Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing. The protector runs, and ACE fully loads.

**Code location:** `dlls/ntdll/unix/signal_x86_64.c` — `handle_cet_nop` case addition for `0x1F`.

**Impact:** Affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"** (`KeBugCheckEx 0x65636157` effectively, though the check happens later in `DriverEntry`).

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely. The game reaches the login screen.

**Code location:** `dlls/ntdll/unix/signal_x86_64.c` — `segv_handler` modification in the `TRAP_x86_PRIVINFLT` case.

**Impact:** General CrossOver-on-Apple-Silicon bug; affects any title using `mov cr3` as an anti-VM probe.

---

## 2. Technical Details

### Fix 1: `0F 1F` NOP Decode and Skip

The multi-byte NOP `0F 1F` has the following encoding formats:

| Encoding | Mnemonic | Description |
|---|---|---|
| `0F 1F /0` | `nop` | 2–7 byte NOP, zero side effects |
| `0F 1F /1` | `nop ecx` | NOP with `ecx` dependency |
| `0F 1F /2` | `nop eax` | NOP with `eax` dependency |
| `0F 1F /3` | `nop dx` | NOP with `dx` dependency |
| `0F 1F /4` | `nop sreg` | NOP with segment register |
| `0F 1F 00` | `nop` | 3-byte NOP |
| `0F 1F 01` | `nop ecx` | 3-byte NOP with `ecx` |
| `0F 1F 02` | `nop eax` | 3-byte NOP with `eax` |
| `0F 1F 04 00` | `nop [eax]` | 4-byte NOP with memory operand |
| `0F 1F 04 01` | `nop [ecx]` | 4-byte NOP with `ecx` memory operand |
| `0F 1F 04 02` | `nop [edx]` | 4-byte NOP with `edx` memory operand |
| `0F 1F 04 04` | `nop [eax+0]` | 4-byte NOP with displacement |
| `0F 1F 04 05` | `nop [eax+disp32]` | 6-byte NOP with 32-bit displacement |
| `0F 1F 04 06` | `nop [eax+disp32]` | 7-byte NOP with 32-bit displacement (SIB) |
| `0F 1F 04 07` | `nop [eax+disp8]` | 6-byte NOP with 8-bit displacement |

The decode logic extracts:
- **ModR/M byte:** determines register/size attributes
- **SIB byte (if present):** scale-index-base addressing
- **Displacement:** optional 8-bit or 32-bit displacement following SIB/modrm

The fix simply advances `RIP` past the decoded instruction length, treating it as a true NOP with no side effects.

### Fix 2: Privileged Instruction Classification

The `is_privileged_instr()` function in Wine's `dlls/ntdll/unix/signal_x86_64.c` already exists for CET (Control-flow Enforcement Technology) support. The fix extends it to also handle the `mov cr3` case:

```c
/* Before the fix: segv_handler defaulted to EXCEPTION_ILLEGAL_INSTRUCTION
   for all invalid-opcode faults on the Rosetta path. */

if (is_privileged_instr(faulting_opcode)) {
    /* Deliver EXCEPTION_PRIV_INSTRUCTION, matching Linux behavior.
       ACE's SEH handler catches this and continues. */
    exception->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
} else {
    /* Default: EXCEPTION_ILLEGAL_INSTRUCTION */
    exception->ExceptionRecord->ExceptionCode = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```html

The `is_privileged_instr()` check inspects the opcode to determine if it's a control-register access (`cr0`, `cr2`, `cr3`, `cr4`, `dr0`-`dr7`, `pat`, `effctrl`, etc.). The `mov rbx, cr3` instruction is classified as privileged, so the correct exception is delivered.

---

## 3. Discovery and Engineering Process

### How the fixes were found

1. **Milestone 1 capture (2026-07-14):** Captured the actual failure signature on stock CrossOver 26.3/M3 using `scripts/01-capture-failure.sh`. The blocker was identified as a protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`, *not* a missing ntoskrnl function or ACE force-quit.

2. **Root cause isolation:** Instrumented the illegal-instruction handler to log the faulting bytes. Found that the first exception was `EXCEPTION_ILLEGAL_INSTRUCTION` (c000001d) inside `EndfieldBase.dll`'s `.tvm0` VM section, from a `0F 1F C1` (nop ecx) instruction. Rosetta 2 was raising this fault on a plain NOP.

3. **Privileged instruction observation:** Noted that ACE's `mov cr3` probe was generating `EXCEPTION_ILLEGAL_INSTRUCTION` instead of the expected `EXCEPTION_PRIV_INSTRUCTION` under Rosetta 2, causing ACE to abort.

4. **The two fixes:**
  - Added `0F 1F` decode/skip to `handle_cet_nop`
  - Added `is_privileged_instr()` check before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`

### Verification

- Built a custom x86_64 CrossOver 26.3 Wine with both patches applied
- Reproduced the fault, confirmed both fixes eliminate the stack overflow
- Verified the protector runs and ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, `ACE-BASE.sys` registering `\\Device\\ACE-BASE`)
- Confirmed exact parity with working Linux/dw-proton — the game then hits the stage-2 `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix addresses

---

## 4. Code Changes Summary

### File: `dlls/ntdll/unix/signal_x86_64.c`

**Change 1 — `0F 1F` NOP case in `handle_cet_nop`:**

```c
/* Added case for 0F 1F multi-byte NOP */
case 0x1F:
    /* Decode the multi-byte NOP instruction length and skip it.
       0F 1F has variable length depending on mod/rm, SIB, and displacement. */
    if (decode_0F1F_length(opcode, &inst_len) == 0) {
        RIP += inst_len;
        return;  /* Successfully skipped the NOP */
    }
    /* Fall through to default handling if decode fails */
    /* ... existing code ... */
    break;
```text

**Change 2 — `segv_handler` privileged instruction check:**

```c
/* In the TRAP_x86_PRIVINFLT case, before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION: */

if (is_privileged_instr(faulting_opcode)) {
    /* ACE reads CR3 as an anti-VM probe; on Linux this is #GP → EXCEPTION_PRIV_INSTRUCTION.
       Under Rosetta 2 without this fix, Wine reports EXCEPTION_ILLEGAL_INSTRUCTION,
       causing ACE to abort with "driver error 13". */
    exception->ExceptionRecord->ExceptionCode = EXCEPTION_PRIV_INSTRUCTION;
} else {
    exception->ExceptionRecord->ExceptionCode = EXCEPTION_ILLEGAL_INSTRUCTION;
}
```python

---

## 5. Deployment and Verification

### Build and Deploy Pipeline

The fixes are applied during the Wine build process:

```bash

# 1. Build patched Wine with the Rosetta fixes

./scripts/build-wine.sh all  # or: deps → fetch → apply → configure → build

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh

# 4. Launch via Gryphline launcher

# - Or: open /Applications/CrossOver_Endfield_Patch.app

```text

### Verification Checks

After deployment, confirm:

1. **Protector runs:** Game reaches past `EndfieldBase.dll` without stack overflow
2. **ACE loads:** `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe` present
3. **Kernel driver loads:** `ACE-BASE.sys` registers `\\Device\\ACE-BASE`
4. **Login screen renders:** Game reaches account login
5. **Graphics backend works:** DXMT (`-force-d3d11`) or D3DMetal renders correctly

### Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Game crashes at launch with stack overflow | Missing `0F 1F` NOP skip | Re-apply Rosetta fix in `signal_x86_64.c` |
| ACE aborts with "driver error 13" | Missing privileged-instruction fix | Add `is_privileged_instr()` check |
| Black screen after renderer change | Backend misconfiguration | Set `CX_GRAPHICS_BACKEND=dxmt` or `d3dmetal` |
| DLSS black screen on DXMT 0.80 | NGX resource-parameter bug | Use TAAU/FSR3, or DXMT with NGX fix (3Shain/dxmt#23
