# Linux vs macOS Comparison

> **Section:** Project History — Research Phase Archive
> **Status:** ✅ Resolved (see [13 — The Working Solution](13-working-solution.md))
> **Research date:** 2026-07-14
> **Source:** [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)

---

## Overview

This page documents the critical comparison that shaped the entire project: **how Arknights: Endfield fails on Linux (via Proton/dw-proton) versus how it fails on macOS (via CrossOver Wine + Rosetta 2).**

The central question this comparison answered was:

> **Was the Linux failure signature that prompted the dw-proton fix the same failure we were hitting on macOS?**

**Verdict: No.** The dw-proton patches are **necessary-but-not-sufficient** — our macOS blocker is an *earlier, macOS-specific failure* that no public Linux report shows and that dw-proton does not fix.

This finding re-prioritized the project: **Stage 1 (the protector fault)** became the critical path, and the dw-proton port (Stage 2) was staged but blocked behind it.

---

## The Two-Stage Failure Model

Endfield's launch failure decomposes into two distinct stages. Understanding which stage you're stuck in determines what fix applies.

```bash
┌─────────────────────────────────────────────────────────────────────────────┐
│ STAGE 1 — Protector self-check (tpshell / EndfieldBase.dll, VMProtect)     │
│   ├─ Linux:  PASSES  → proceeds to ACE init                                │
│   └─ macOS:  FAILS HERE  → execute-fault at 0x6CD268 → collided unwind     │
│              ← WE ARE STUCK HERE. Not fixed by dw-proton.                  │
├─────────────────────────────────────────────────────────────────────────────┤
│ STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher + timing)       │
│   ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser probe)  │
│   │          → THIS is what dw-proton b816be489 fixes.                      │
│   └─ macOS:  UNREACHED — we never get here until Stage 1 clears.            │
└─────────────────────────────────────────────────────────────────────────────┘
```bash

**Key insight:** the dw-proton patch set actually spans *both* stages — a distinction that required a second research pass to see:

| dw-proton patch | Targets | Relevance to macOS |
|---|---|---|
| **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) | **Stage 1** — tpshell = `EndfieldBase.dll` | **Stage-1 fix *candidate*** — possibly *our* fix |
| **`ntoskrnl` em-backports** | **Stage 2** — ACE kernel shim | Unreached until Stage 1 clears |
| **`NtDelayExecution` QPC** | **Stage 2** — timing checks | Unreached until Stage 1 clears |

So it is **no longer certain** our blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (WineHQ Bug 45083 class). Applying the int3 spoof discriminates between these.

---

## Linux (dw-proton / Proton) — What Works

On Linux, Endfield gets **far**. The documented Linux failure signatures all occur **after** the protector runs and **after** ACE loads:

| Source | Failure signature | Stage reached |
|---|---|---|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late — ACE loaded |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late — ACE loaded |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog *"driver error code (13-131104-257)"* | ACE init |

**What the Linux logs show before the abort:**

- ACE's kernel driver actually loads: `ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`
- DXVK/Vulkan initializes on the GPU
- Only *then* a **clean** Wine `unimplemented function …, aborting` (a graceful missing-export relay abort → winedbg)

These are the failures dw-proton's commit **`b816be489`** ("4 misc patches imported from upstream wine") fixes:

- Its `ntoskrnl` **em-backports include `PsGetProcessImageFileName`** — the exact 59411 blocker
- Its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage
- Its `NtDelayExecution` QPC reimplementation handles timing-sensitive checks

**On Linux, the game reaches ACE and dies on missing kernel exports — a fixable, documented class of problem.**

---

## macOS (CrossOver + Rosetta 2) — The Original Blocker

Our captured failure signature (Milestone 1, M3 / macOS 26.5 / CrossOver 26.3.0) is **fundamentally different**:

| Metric | Linux (dw-proton target) | **macOS (CrossOver 26/27)** |
|---|---|---|
| Where it dies | **After** protector runs, **after** ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| Failure type | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION (c0000005)` execute-fault** at constant `0x6CD268` |
| Exception flow | One abort → winedbg | Protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (that's what the int3 hack intercepts) | Not observed — but **NOT logged** (needs `+relay`; may well happen) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**Trace excerpts from the decisive run** (`~/endfield-debug/20260714-152216/cxlog.txt`):

```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```text

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

### One-line trace of what actually happens

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (21× `ProcessDebugPort`, 71× `ProcessWow64Information`, 137× `ProcessExecuteFlags`).
3. Execution **jumps to an invalid address `0x6CD268` and tries to execute it** → execute/DEP fault (`info[0]=8`).
4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0`** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process **relaunches** (anti-tamper watchdog / re-exec behavior). No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

---

## Architecture Comparison: Why the Same Game Fails Differently

CrossOver's Wine and Proton's Wine diverge in ways that matter for exception handling:

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| Wine arch on Apple Silicon | **x86_64 under Rosetta 2** | native x86_64 |
| Exception delivery | Mach exceptions → BSD signals via `winemac` | native POSIX signals |

### The Rosetta 2 factor

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** (x86_64 → arm64). This adds surface area the Linux fix never had to survive:

- **Rosetta 2 translation of exception-based / self-modifying code.** VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's translation of these constructs may produce the bad `0x6CD268` target where native x86_64 Linux does not.
- **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals.** The `collided unwind` loop is generic Wine ntdll unwind code; macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.
- **Preferred-base contention specific to CrossOver's macOS address space.** `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver; if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it.

**Note:** "it got relocated" is **not** the differentiator —
