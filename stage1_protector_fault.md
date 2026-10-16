# Stage 1: The Protector Fault

## Overview

The **stage 1 protector fault** was the first critical blocker encountered when attempting to run **Arknights: Endfield** on Apple Silicon macOS through CrossOver. This fault occurs inside `EndfieldBase.dll` — the game's VMProtect/TenProtect ("tpshell") anti-tamper protection layer — and prevents the game from proceeding to ACE anti-cheat initialization.

> **Status:** ✅ **SOLVED** — The root cause was identified as Rosetta 2 incorrectly raising an illegal-instruction fault on multi-byte NOP (`0F 1F`) instructions. The fix is implemented in [`patches/stage1-macos/`](../patches/stage1-macos/).

---

## Table of Contents

1. [Background & Context](#background--context)
2. [The Fault Signature](#the-fault-signature)
3. [Root Cause Analysis](#root-cause-analysis)
4. [The Fix: `0F 1F` NOP-Skip](#the-fix-0f-1f-nop-skip)
5. [Investigation Timeline](#investigation-timeline)
6. [Prior Art & Related Issues](#prior-art--related-issues)
7. [Verification & Results](#verification--results)
8. [Related Documentation](#related-documentation)

---

## Background & Context

### What Is the Protector?

`EndfieldBase.dll` is the **VMProtect/TenProtect "tpshell"** runtime — a heavily obfuscated anti-tamper layer that runs **before** ACE anti-cheat initializes. Key characteristics:

| Property | Value |
|---|---|
| Image size | 35 MB |
| `.tvm0` VM section | 27 MB |
| Preferred base | `0x180000000` |
| Relocated to | `0x6FFFxxxx` (varies per run) |
| Function | Anti-debug, anti-tamper, environment probing |

### Why This Matters

The protector uses **exception-based obfuscation** — it deliberately triggers CPU faults and drives control flow through SEH (Structured Exception Handling) / VEH (Vectored Exception Handling) handlers. When Wine's exception dispatch doesn't match Windows semantics exactly, the handler collides and loops indefinitely.

### The Two-Stage Model

```bash
STAGE 1 — Protector self-check (tpshell / EndfieldBase.dll)
           ├─ Linux:  PASSES — the relocated protector executes correctly
           └─ macOS:  FAILS HERE — execute-fault → collided-unwind loop → stack overflow

STAGE 2 — ACE init (kernel driver + dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine → fixed by dw-proton patches
           └─ macOS:  UNREACHED — we never get here
```text

---

## The Fault Signature

### What Happens (Direct Launch)

1. **`Endfield.exe` and `EndfieldBase.dll` load** — both marked `native` in Wine logs. No ACE module ever loads; the failure precedes ACE bootstrap.

2. **Anti-debug probing** — `EndfieldBase.dll` runs hundreds of `NtQueryInformationProcess` calls:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | ProcessDebugPort (anti-debug) | 21 |
| `0x1a` | ProcessWow64Information (arch/env detection) | 71 |
| `0x22` | ProcessExecuteFlags (DEP state) | 137 |
| `0x0c` | Debug/priority-related | 350 |

3. **Execute-fault at constant address** — Execution jumps to `0x6CD268` (unmapped on macOS) → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (execute/DEP fault).

4. **Collided unwind loop** — The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches the fault but re-enters itself repeatedly. Wine logs `unwind_exception_handler detected collided unwind`.

5. **Stack overflow** — Loops 273× `c0000005` on one thread until `err:virtual:virtual_setup_exception stack overflow`.

6. **Process relaunches** — Anti-tamper watchdog behavior; a fresh `Endfield.exe` pid appears.

### Log Excerpt

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d
```text

### Key Observation

The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes (`0x6ffffc060000` → `0x6fffef0...` → `0x6fffee950000`). This means `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address** the protector assumes is valid, and it's unmapped on Wine for macOS.

---

## Root Cause Analysis

### The Actual Root Cause (Solved)

After building a custom x86_64 CrossOver-26.3 Wine, reproducing the fault, and instrumenting the illegal-instruction handler to log faulting bytes, the root cause was found to be **simpler than initially hypothesized**:

**The exception sequence:**
1. Before the `0x6CD268` execute-fault, the first exception is an **`EXCEPTION_ILLEGAL_INSTRUCTION (c000001d)`** inside `EndfieldBase.dll`'s `.tvm0` (VMProtect VM).
2. The protector's SEH handler processes it and, during its unwind, jumps to `0x6CD268` → the collided-unwind loop → stack overflow.
3. So `0x6CD268` is the protector's **mis-computed recovery** from an illegal instruction; the illegal instruction is the true root cause.

**The offending instruction (captured via instrumentation):**
```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

**Rosetta 2 raises an illegal-instruction fault on a plain NOP.** Wine's `segv_handler` (`TRAP_x86_PRIVINFLT`) already has a CrossOver hack, `handle_cet_nop`, that skips CET-space `0F 1E` (RDSSP) NOPs Rosetta wrongly faults on — **but it has no case for `0F 1F`.** So our NOP fell through to `c000001d`.

VMProtect emits `0F 1F` NOPs **pervasively** (23,227 of them fire in one launch), and each one Rosetta rejects.

### Why This Happens

- **On x86 hardware:** `0F 1F` NOPs are valid no-op instructions with zero side effects.
- **Under Rosetta 2:** Some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling.
- **VMProtect's design:** The protector emits hundreds of thousands of these NOPs as part of its obfuscation. On Windows, they execute silently. Under Rosetta 2, each one triggers an exception that the protector's SEH handler must process — and the handler's recovery logic computes a bad target (`0x6CD268`).

### Superseded Hypotheses

<details>
<summary>AVX-512 / `emulate_xgetbv` hypothesis (WRONG — kept for record)</summary>

Earlier reasoning suspected `emulate_xgetbv` over-advertising AVX-512 (`0xe7`) on macOS 15+, leading the protector to run an AVX-512 instruction Rosetta rejects. The instruction-byte capture disproved it (`0f 1f c1` is a NOP, not AVX-512).
</details>

<details>
<summary>Memory layout / preferred base hypothesis (PARTIALLY CORRECT)</summary>

The constant `0x6CD268` target and the fact that `EndfieldBase.dll` never gets its preferred base (`0x180000000`) under CrossOver suggested a memory-layout issue. While this observation was correct, it was a **symptom**, not the root cause — the true root cause was the `0F 1F` NOP fault that preceded the bad jump.
</details>

---

## The Fix: `0F 1F` NOP-Skip

### Implementation

The fix is implemented in `patches/stage1-macos/`, applied to `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, the `TRAP_x86_PRIVINFLT` case).

**What it does:** Adds a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (modrm + optional SIB + displacement) and advances `RIP` past it.

**Why it's safe:** A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact.

### Patch Location

```text
patches/stage1-macos/
└── (signal_x86_64.c modification)
    dlls/ntdll/unix/signal_x86_64.c
    └── segv_handler → TRAP_x86_PRIVINFLT → handle_cet_nop
         └── NEW: case 0x1F → decode NOP length → advance RIP
```bash

### Build & Deployment

The fix is part of the stage-1 patch set applied during the Wine build:

```bash

# Build the patched Wine (applies all patches including stage1-macos)

./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh
```text

The patched `ntdll.so` (containing both Rosetta fixes + `NtDelayExecution` QPC timing) is swapped into the CrossOver bundle at:
```text
lib/wine/x86_64-unix/ntdll.so
```text

---

## Investigation Timeline

### Phase 1: Capture the Failure (Milestone 1)

- **Setup:** Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview
- **Result:** Captured the real failure signature — protector exception-dispatch loop, not a kernel-driver wall
- **Key finding:** The blocker is user-space-fixable, on the dw-proton path

### Phase 2: Root Cause Identification

- Built custom x86_64 CrossOver Wine
- Instrumented the illegal-instruction handler to log faulting bytes
- **Discovery:** The faulting instruction was `0F 1F C1` (a NOP), not AVX-512 as previously hypothesized
- **Mechanism:** Rosetta 2 faults on `0F 1F` NOPs → protector's SEH recovery computes bad target → collided-unwind loop

### Phase 3: Fix Implementation

- Added `0F 1F` NOP-skip to `handle_cet_nop` in `signal_x86_64.c`
- Verified: `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0
- **Result:** The protector runs, and ACE fully loads

---

## Prior Art & Related Issues

### WineHQ Bug 45083

A near-exact, documented-but-UNFIXED analog:
- **Title:** VMProtect-3.x 64-bit app (MetaTrader 5) that runs fine on Linux Wine but faults on macOS Wine
- **Signature:** Recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow"
- **Status:** NEW, empty "Fixed by" field
- **Analyst conclusion:** "incompatibility of the software protection scheme with Wine on macOS"

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**.

### Other Related Issues

| Issue | Signature | Status |
|---|---|---|
| WineHQ Bug 34254 | Same terminal signature, different root cause | Unfixed |
| vinegar #382 | Identical stack overflow for Roblox/Hyperion | Unfixed |
| dawn issue #12 | macOS detected as Virtual Machine by VMProtect | Adjacent |

### Why This Matters Generally

This is a Rosetta-2 NOP-handling gap that affects **any** VMProtect/TenProtect-protected game under CrossOver on Apple Silicon. The fix belongs upstream in CrossOver's `handle_cet_nop` alongside their existing `0F 1E` case.

---

## Verification & Results

### After the Fix

| Metric | Before | After |
|---|---|---|
| `c000001d` (illegal instruction) | Present | **0** |
| `0x6CD268` execute-fault | Present | **0** |
| Stack overflow | Present | **0** |
| Protector (`EndfieldBase.dll`) | Crashes | **Runs** |
| ACE modules loaded | None | **ACE-Base64.dll, ACE-Setup64.exe, ACE-Service64.exe, ACE-BASE.sys** |

### Parity with Linux

After the stage-1 fix, the macOS behavior reaches **exact parity** with working Linux/dw-proton — the game then hits the *stage-2* `ntoskrnl.exe.KeAcquireGuardedMutex` abort that dw-proton's em-backports fix addresses.

---

## Related Documentation

### User Guides

- [Installation & Setup](installation.md) — Full requirements, build, deploy, bottle creation
- [Graphics & Performance](graphics-performance.md) — DirectX 11 rule, backend selection, GPTK4
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained measurements

### Engineering Reference

- [13 — The Working Solution](13-working-solution.md) ✅ Start here — The complete solution overview
- [14 — ACE-CORE Regression](14-ace-core-regression.md) — The Oct 2026 driver update
- [10 — Milestone 1 Results](10-milestone-1-results.md) — The captured failure signature
- [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) — Two-stage model analysis
- [02 — dw-proton ACE Patches](02-dwproton-ace-patches.md) — Patch-level inventory

### Research Archive

- [00 — Executive Summary](00-EXECUTIVE-SUMMARY.md) — Pre-work overview (⚠️ historical)
- [08 — Risks & Unknowns](08-risks-unknowns-open-questions.md) — Risk register
- [09 — Implementation Roadmap](09-implementation-roadmap.md) — De-risking milestone plan

### Sub-System Docs

- [01 — ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) — What ACE is and how it launches
- [03 — CrossOver Wine Architecture](03-crossover-wine-architecture.md) — `win32on64`, Rosetta 2, bundle layout
- [04 — Building CrossOver Wine](04-building-crossover-wine.md) — Toolchain, configure flags, build process
- [05 — Swapping into CrossOver](05-swapping-into-crossover.md) — Module swap, code-signing, SIP
- [06 — Graphics & GPTK](06-graphics-and-gptk.md) — D3DMetal, DXMT, DXVK, backend selection
- [07 — Rosetta & Windows Spoofing](07-rosetta-and-windows-spoofing.md) — Detection surface, Wine-hiding

### Related Sub-Packages

- [Mod Injection Research](../mod-injection/README.md) — XXMI Launcher / EFMI mod loading on the patched build
- [Patches README](../patches/README.md) — Wine patch inventory + licensing
- [Scripts README](../scripts/README.md) — Build/swap/bottle/launch/capture scripts
