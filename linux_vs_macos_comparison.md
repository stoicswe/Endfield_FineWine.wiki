# Linux vs macOS Comparison — Endfield_FineWine

> **Section:** Project History · **Page:** `linux_vs_macos_comparison` · **Status:** Research record (superseded by implementation results in `13-working-solution.md`)
>
> This page documents the direct log-level comparison between Endfield's failure on Linux (where dw-proton patches make it work) and its failure on macOS under CrossOver. It establishes the **two-stage execution model** that frames the entire porting effort: Stage 1 (protector/anti-tamper) and Stage 2 (ACE anti-cheat init).

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [The Two-Stage Execution Model](#the-two-stage-execution-model)
3. [Linux Failure Analysis (dw-proton Reference)](#linux-failure-analysis-dw-proton-reference)
4. [macOS Failure Analysis (CrossOver)](#macos-failure-analysis-crossover)
5. [Side-by-Side Comparison](#side-by-side-comparison)
6. [Why Stage 1 Passes on Linux but Fails on macOS](#why-stage-1-passes-on-linux-but-fails-on-macos)
7. [Implications for the Porting Effort](#implications-for-the-porting-effort)
8. [Diagnostic Commands](#diagnostic-commands)
9. [Related Documentation](#related-documentation)
10. [Sources and References](#sources-and-references)

---

## Executive Summary

The central question this page answers: **Was there a Linux log that prompted the dw-proton fix, and does that fix address the macOS crash?**

**Verdict:** The dw-proton patches are **necessary-but-not-sufficient** for macOS. The macOS blocker is an **earlier, macOS-specific failure** that no public Linux report shows and that dw-proton does not fix.

| Dimension | Linux (dw-proton working) | macOS (CrossOver 26/27) |
|---|---|---|
| Where it dies | **After** protector runs and **after** ACE loads | **Before** ACE loads — inside `EndfieldBase.dll` |
| Failure type | Clean `unimplemented function … aborting` | `EXCEPTION_ACCESS_VIOLATION` → collided unwind → stack overflow |
| `KiUser*Dispatcher` `GetProcAddress` | Reached (int3 hack intercepts it) | Not observed (needs `+relay`) |
| Missing `ntoskrnl` export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | N/A — dies before any `ntoskrnl` call |

No public Linux/Proton report shows the macOS signature: no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

---

## The Two-Stage Execution Model

This is the key mental model for the entire project. Endfield's startup divides into two independent stages:

```mermaid
flowchart TD
    Start[Game Launch] --> Stage1["STAGE 1 — Protector Self-Check<br/>tpshell / EndfieldBase.dll<br/>(VMProtect/TenProtect)"]
    Stage1 -->|Linux: PASSES| Stage2["STAGE 2 — ACE Init<br/>ace-base.sys shim + dispatcher detection<br/>+ timing checks"]
    Stage1 -->|macOS: FAILS HERE| Dead1[Stack Overflow<br/>0x6CD268 execute-fault<br/>Collided unwind ×273]
    Stage2 -->|Linux: fails on stock Wine| Fixed2[dw-proton b816be489<br/>int3 spoof + ntoskrnl backports<br/>+ NtDelayExecution QPC]
    Stage2 -->|macOS: UNREACHED| Dead2[Never reached —<br/>blocked at Stage 1]
```bash

### Stage 1 — Protector Self-Check (`EndfieldBase.dll` / tpshell)

The game's protected base module (`EndfieldBase.dll`, ~35 MB, VMProtect/TenProtect "tpshell") runs anti-debug and environment probes before ACE ever initializes:

- `NtQueryInformationProcess` with classes:
  - `0x07` — `ProcessDebugPort` (anti-debug)
  - `0x1a` — `ProcessWow64Information` (architecture/environment detection)
  - `0x22` — `ProcessExecuteFlags` (DEP state)
  - `0x0c` — debug/priority-related (350+ hits)

On **Linux**, this protector passes and execution proceeds to ACE init. On **macOS**, execution jumps to an unmapped address (`0x6CD268`), triggers an execute-fault, and the protector's own SEH handler re-enters itself until the stack overflows.

### Stage 2 — ACE Anti-Cheat Init

Only reached if Stage 1 passes. ACE loads its kernel driver shim (`ACE-BASE.sys`), resolves `ntoskrnl.exe` exports, and performs dispatcher/timing checks. This is where dw-proton's patches operate:

- **int3 `KiUser*Dispatcher` spoof** — defeats tpshell's dispatcher-hook probe
- **`ntoskrnl.exe` em-backports** — implements missing kernel exports ACE calls
- **`NtDelayExecution` QPC reimplementation** — fixes timing-sensitive waits

---

## Linux Failure Analysis (dw-proton Reference)

On Linux, the game gets **far** into startup before failing on stock Wine. The failures that dw-proton's commit `b816be489` addresses are clean, single-thread "unimplemented function" aborts:

### WineHQ Bug 59411 (2026-02-14, Ubuntu 25.04, wine-11.2-staging)

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function
ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

- ACE's kernel driver actually loads (`\Device\ACE-BASE` created)
- DXVK/Vulkan initializes on the GPU
- Then a **clean** Wine "unimplemented function … aborting" (graceful missing-export relay abort → winedbg)

### dw-proton Issue #30 (Endfield CN)

```javascript
wine: Call from 00006FFFFFBFD917 to unimplemented function
ntoskrnl.exe.PsGetProcessExitStatus, aborting
```javascript

### GE-Proton Issue #433

```javascript
wine: Call from 00006FFFFFC0D1F7 to unimplemented function
msimg32.dll.AlphaBlend, aborting
```javascript
Plus ACE dialog: `"driver error code (13-131104-257)"`

**Key takeaway:** On Linux, the failures dw-proton fixes are **late-stage** (ACE already loaded) and **clean** (single thread, graceful abort). The dw-proton fix commit includes:
- `ntoskrnl.exe` **em-backports** including `PsGetProcessImageFileName` (the exact Bug 59411 blocker)
- **int3 `KiUser*Dispatcher` spoof** — handles the tpshell Wine-detection stage

---

## macOS Failure Analysis (CrossOver)

The macOS failure is **different and earlier** than anything in the Linux reports. Captured on Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview.

### What Actually Happens (Direct `Endfield.exe` Launch)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` runs heavy anti-debug/environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls.
3. Execution **jumps to invalid address `0x6CD268`** and tries to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read).
4. The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**:
  - `unwind_exception_handler detected collided unwind`
  - Re-invokes the same handler over and over
5. Loops **273× `c0000005`** on one thread until `virtual_setup_exception stack overflow` — thread dies from stack exhaustion.
6. Process **relaunches** (fresh `Endfield.exe` pid appears in macOS log) — anti-tamper watchdog/re-exec behavior. No macOS `.ips` crash report (handled-exception loop, not unhandled crash).

### One-Line Trace Excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```javascript

### Launcher Path (Milestone 1b)

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produces the **identical** `EndfieldBase.dll` loop:
- Same execute-fault at constant address `0x6CD268`
- Same collided unwind → stack overflow
- **4 retries** (4 stack overflows, 1092 `c0000005`, 261k log lines)
- **The launcher itself runs fine** — full Qt5/Qt5WebEngine/CEF stack loads. Only the **game child** crashes.
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.**

---

## Side-by-Side Comparison

| Aspect | Linux (Stock Wine → dw-proton) | macOS (CrossOver 26/27) |
|---|---|---|
| **Failure stage** | Stage 2 (ACE init) | Stage 1 (protector) |
| **Failure type** | `unimplemented function … aborting` | `c0000005` execute-fault → collided unwind → stack overflow |
| **ACE loaded?** | Yes (`\Device\ACE-BASE` created) | No |
| **ntoskrnl exports reached?** | Yes (`PsGetProcessImageFileName`, etc.) | No — dies before any ntoskrnl call |
| **Thread behavior** | Single thread → winedbg | 273× nested exceptions → stack overflow |
| **Process outcome** | Graceful abort | Anti-tamper relaunch loop |
| **dw-proton relevance** | Direct fix (em-backports + int3 spoof) | Indirect — int3 spoof is a stage-1 *candidate* |
| **Public precedent** | WineHQ 59411, dwproton #30, GE #433 | None — no public report shows this signature |
| **Fixability** | User-space patchable | User-space patchable (same class), but macOS-specific root cause |

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; macOS `EndfieldBase.dll` lands at `0x6FFFEE950000`). **"It got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

### Hypothesis 1 — Rosetta 2 Translation of Self-Modifying/Exception-Based Code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH/VEH handlers. Rosetta 2's x86_64→arm64 translation of:
- Self-modifying code
- DEP/execute faults
- Exception delivery

…may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2 — Wine-on-macOS Exception Delivery vs Linux Signals (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3 — Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. (Weaker because Linux also relocates.)

> **Honest assessment:** These are deep, macOS-specific Wine/Rosetta issues. This is the frontier of the project and the hard part. It does **not** make the project impossible (it's a compatibility bug, not a kernel-anti-cheat wall), but it is unsolved and may be difficult.

---

## Implications for the Porting Effort

### The dw-proton Set Spans Both Stages

A second research pass revealed that dw-proton's patches are not purely stage-2:

| Patch | Targets | Relevance to macOS |
|---|---|---|
| **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) | tpshell = `EndfieldBase.dll` = **Stage 1** | **Stage-1 fix candidate** — possibly *our* fix |
| **`ntoskrnl.exe` em-backports** | ACE kernel shim = **Stage 2** | Unreached until Stage 1 clears |
| **`NtDelayExecution` QPC** | ACE timing = **Stage 2** | Unreached until Stage 1 clears |

So it is **no longer certain** the macOS blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (Bug 45083 class). Applying the int3 spoof discriminates — that is the plan in `docs/12-stage1-protector-fault.md`.

### Roadmap Impact

- **Stage 2 (dw-proton port)** is staged but **blocked** behind Stage 1. Build + patches are set up now because any Stage
