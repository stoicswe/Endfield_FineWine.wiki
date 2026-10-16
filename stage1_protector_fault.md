# Stage 1: The Protector Fault

## Overview

**Status: ✅ SOLVED (2026-07-14)** — The `EndfieldBase.dll` protector fault has been identified and fixed. The root cause was a Rosetta 2 bug that rejects plain multi-byte NOP instructions (`0F 1F`), causing an illegal-instruction exception that triggered a recursive SEH unwind loop and stack overflow in VMProtect's anti-tamper layer.

This page documents the investigation, the fault mechanism, and the fix. For the final outcome and patch set, see [13 — The Working Solution](13-working-solution.md).

---

## The Fault

### What happens on stock CrossOver (macOS)

When launching `Endfield.exe` on an unpatched CrossOver build for Apple Silicon, the game never reaches the ACE anti-cheat stage. Instead, it fails inside `EndfieldBase.dll` — the game's VMProtect/TenProtect "tpshell" anti-tamper layer:

```bash
Endfield.exe and EndfieldBase.dll load fine
  → EndfieldBase.dll runs anti-debug probes (NtQueryInformationProcess)
  → Jumps to unmapped address 0x6CD268
  → EXCEPTION_ACCESS_VIOLATION (c0000005), info[0]=8 (execute fault)
  → Protector SEH handler re-enters itself repeatedly
  → "detected collided unwind" ×273
  → virtual_setup_exception stack overflow
  → Process relaunches → loop
```bash

### Key Evidence

| Property | Value |
|---|---|
| Faulting module | `EndfieldBase.dll` (TenProtect "tpshell") |
| Fault address | `0x6CD268` (constant across all runs) |
| Exception code | `c0000005` (EXCEPTION_ACCESS_VIOLATION) |
| Info[0] | `0x8` (execute/DEP fault) |
| Loop count | ~273 collisions before stack overflow |
| ACE modules loaded | **None** — failure precedes ACE bootstrap |

Full capture: [10 — Milestone 1 Results](10-milestone-1-results.md).

---

## Root Cause: Rosetta 2 Rejects a Plain NOP

### The discovery

After building a custom x86_64 CrossOver-26.3 Wine and instrumenting the illegal-instruction handler (`segv_handler` in `dlls/ntdll/unix/signal_x86_64.c`), the faulting bytes were captured:

```text
0f 1f c1  =  nop ecx  (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) on a plain NOP.** This was simpler than the earlier AVX-512 hypothesis (which was wrong).

### Why it happens

VMProtect emits multi-byte `0F 1F` NOPs pervasively — **23,227 of them fire in a single launch**. On real x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault, triggering Wine's SEH exception handling.

CrossOver's existing `handle_cet_nop` hack already handles CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on — **but it has no case for `0F 1F`.** So each NOP fell through to `c000001d`, and the protector's SEH handler, processing the illegal instruction during its unwind, computed a bad recovery target (`0x6CD268`) → collided unwind loop → stack overflow.

### The fix

Add a `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`:

```c
case 0x1F: {
    /* Decode multi-byte NOP length (modrm + optional SIB + displacement)
    - and advance RIP past it. A 0F 1F /0 NOP has zero side effects,
    - so skipping it is semantically exact and safe. */
    unsigned char modrm = *(unsigned char *)(rip + 2);
    int len = 3;  // 0F 1F + modrm
    if ((modrm & 0xC7) == 0x04) {  // SIB byte present
        len++;
        if ((modrm & 0x07) == 0x05)  // disp32 follows SIB
            len += 4;
    } else if ((modrm & 0xC7) == 0x05) {  // disp32, no SIB
        len += 4;
    }
    context->Rip += len;
    return TRUE;
}
```html

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. The protector runs, and ACE fully loads.

---

## Investigation Timeline

### Phase 1: Capture the failure (Milestone 1)

- Captured on Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview
- Confirmed the failure is a protector exception loop, **not** a kernel-driver wall and **not** a missing `ntoskrnl` function
- Established that the failure occurs **before** ACE loads — a user-space-fixable class of problem

### Phase 2: Prior art hunt

- **WineHQ Bug 45083** — a near-exact documented-but-unfixed analog: a VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine with the identical exception family (recursive `c0000005` + `RtlUnwindEx` + stack overflow). Status: NEW, never solved publicly.
- **Bug 34254** — same terminal signature, different root cause
- **vinegar #382** — identical `virtual_setup_exception stack overflow` for Roblox/Hyperion

### Phase 3: Wine-source analysis

Established with high confidence:

- The collided-unwind loop and stack-overflow are **portable C** — byte-identical on macOS and Linux. Wine is NOT buggy here; it faithfully resumes an unwind whose handler re-faults.
- The root cause is that `0x6CD268` is mapped+executable on Linux but **unmapped on macOS**.
- `info[0]=8` (execute-fault) survives only because DEP is enabled in the process. On macOS, `ERROR_sig` (the x86 page-fault error byte yielding bit `0x08`) is **synthesized by Rosetta 2**, not delivered by hardware — a prime macOS/Linux divergence point.

### Phase 4: Instrumentation and fix

- Built custom x86_64 CrossOver Wine
- Instrumented `segv_handler` to log faulting bytes
- Identified the `0F 1F` NOP as the root cause
- Implemented and verified the NOP-skip fix

---

## The Patch

**Location:** `patches/stage1-macos/`  
**Target file:** `dlls/ntdll/unix/signal_x86_64.c`  
**Function:** `handle_cet_nop()` in `segv_handler`, `TRAP_x86_PRIVINFLT` case

The patch adds a `0F 1F` case to the existing CET NOP handler that decodes the multi-byte NOP's length and advances `RIP` past it. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

### Why this matters generally

This is a Rosetta 2 NOP-handling gap that affects **any** VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. Bug 45083). The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## Superseded Hypothesis: AVX-512

Earlier reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xe7`) on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. The instruction-byte capture disproved this — `0f 1f c1` is a NOP, not AVX-512.

<details>
<summary>Full AVX-512 hypothesis (for the record)</summary>

Earlier reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xe7`) on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. The instruction-byte capture disproved it (`0f 1f c1` is a NOP, not AVX-512).

</details>

---

## Related Documentation

| Document | Description |
|---|---|
| [10 — Milestone 1 Results](10-milestone-1-results.md) | The original failure capture and analysis |
| [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why the dw-proton patches are necessary-but-not-sufficient |
| [13 — The Working Solution](13-working-solution.md) | The complete patch set and final outcome |
| [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) | The stage-2 anti-cheat patches |
| [09 — Implementation Roadmap](09-implementation-roadmap.md) | The original milestone plan |

---

## Key Identifiers

```javascript
Fault address:    0x6CD268 (constant, unmapped on macOS)
Faulting module:  EndfieldBase.dll (TenProtect "tpshell")
Exception:        c0000005 (EXCEPTION_ACCESS_VIOLATION), info[0]=8
NOP opcode:       0F 1F C1 (nop ecx)
Prior art:        WineHQ Bug 45083 (VMProtect on macOS)
Fix file:         dlls/ntdll/unix/signal_x86_64.c
Fix function:     handle_cet_nop() in segv_handler
```javascript
