# Linux vs macOS Execution Comparison

> **Project History · Research Archive**
>
> This page documents the log-sample comparison between the **Linux (dw-proton)** failure that prompted the original anti-cheat fix and the **macOS (CrossOver)** failure observed on Apple Silicon. It answers the central question that shaped the entire project: *does the Linux fix address our macOS crash?*
>
> **Verdict:** The dw-proton patches are **necessary but not sufficient**. The macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [The Linux Failure Signatures](#the-linux-failure-signatures)
3. [The macOS Failure Signature](#the-macos-failure-signature)
4. [Side-by-Side Comparison](#side-by-side-comparison)
5. [The Two-Stage Model](#the-two-stage-model)
6. [Why Stage 1 Passes on Linux but Fails on macOS](#why-stage-1-passes-on-linux-but-fails-on-macos)
7. [What This Means for the Plan](#what-this-means-for-the-plan)
8. [Reproducing the Comparison Yourself](#reproducing-the-comparison-yourself)
9. [Troubleshooting Common Misreadings](#troubleshooting-common-misreadings)
10. [Related Documentation](#related-documentation)
11. [Sources](#sources)

---

## Executive Summary

When this project began, the community consensus was that **Arknights: Endfield** could not run on macOS through CrossOver. CodeWeavers rated it *"Installs, Will Not Run"*. The Linux community, however, had already solved the problem via the **dw-proton** (Dawn Winery) project.

The natural first hypothesis was: *port the Linux fix to macOS*. This page records the research that tested that hypothesis — and found it incomplete.

| Question | Answer |
|---|---|
| Do the Linux failure logs exist? | **Yes** — three primary sources (WineHQ bug 59411, dwproton issue #30, GE-Proton issue #433). |
| Does the dw-proton patch set fix those Linux failures? | **Yes** — confirmed working on Linux. |
| Does the same patch set fix the macOS failure? | **No, not by itself** — macOS fails *earlier*, before the code paths dw-proton patches are ever reached. |
| Is the macOS failure a kernel-anti-cheat wall? | **No** — it is a user-space-fixable compatibility bug (see [Stage 1](#the-two-stage-model)). |

The outcome of this comparison directly shaped the project's two-stage architecture and the eventual working solution documented in [13 — The Working Solution](13-working-solution.md).

---

## The Linux Failure Signatures

Three independent primary sources document how Endfield fails on Linux. All three are **late-stage** failures — the game gets far enough to load ACE, initialize graphics, and only then hits a missing function.

### Source 1 — WineHQ Bug 59411

**Environment:** Ubuntu 25.04, `wine-11.2-staging`, reported 2026-02-14.

```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function
      ntoskrnl.exe.PsGetProcessImageFileName, aborting
```javascript

The attached log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`), **DXVK/Vulkan initializing on the GPU**, and only *then* a clean Wine "unimplemented function … aborting" — a graceful missing-export relay abort that hands off to `winedbg`.

### Source 2 — dwproton Issue #30

**Environment:** Endfield CN client.

```javascript
wine: Call from 00006FFFFFBFD917 to unimplemented function
      ntoskrnl.exe.PsGetProcessExitStatus, aborting
```javascript

Same shape: a single-threaded, clean abort on a missing `ntoskrnl.exe` export. The dw-proton maintainer later noted this abort *"isn't really related"* to the main blocker — it is a residual, not the load-bearing failure.

### Source 3 — GE-Proton Issue #433

**Environment:** GE-Proton (stock, without dw-proton patches).

```python
wine: Call from 00006FFFFFC0D1F7 to unimplemented function
      msimg32.dll.AlphaBlend, aborting
```python

Plus ACE's own dialog: **"driver error code (13-131104-257)"**. This is the failure that GE-Proton's maintainer identified as fixed by dw-proton commit `b816be489…` — *"4 misc patches imported from upstream wine."*

### What the Linux failures have in common

| Characteristic | Observation |
|---|---|
| **Stage** | Late — after the protector runs, after ACE loads, after graphics initialize |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → `winedbg`) |
| **Missing export** | A named `ntoskrnl.exe` or `msimg32.dll` function |
| **Recoverability** | Fixable by implementing the missing export (which dw-proton does) |

These are exactly the failures the dw-proton patch set addresses:

- The **`ntoskrnl.exe` em-backports** implement `PsGetProcessImageFileName` (the WineHQ 59411 blocker) and 16 other kernel functions.
- The **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage.
- The **`NtDelayExecution` QPC** patch handles ACE's timing sensitivity.

For the full patch inventory, see [02 — The dw-proton ACE Patches](02-dwproton-ace-patches.md).

---

## The macOS Failure Signature

The macOS failure was captured on real hardware on 2026-07-14. The full capture methodology and raw results are in [10 — Milestone 1 Results](10-milestone-1-results.md); this section summarizes the signature for comparison.

### Environment

| | |
|---|---|
| Hardware | Apple **M3**, macOS **26.5.2** (arm64) |
| CrossOver | **26.3.0** (release) and **27.0 Preview** — both tested |
| Wine arch | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| Bottle | `Arknights Endfield`; `ProductName` already spoofed to `Windows 11 Pro` |
| Capture | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

### The failure sequence

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" protector) runs heavy anti-debug probing via `NtQueryInformationProcess` — hundreds of calls across classes `0x07` (ProcessDebugPort), `0x1a` (ProcessWow64Information), `0x22` (ProcessExecuteFlags).
3. Execution jumps to an invalid address `0x6CD268` and tries to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault).
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind`.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (anti-tamper watchdog / re-exec behavior).

### One-line trace excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```javascript

### Key observations

- **The fault target `0x6CD268` is constant across all runs**, even though `EndfieldBase.dll`'s runtime base changes (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). It is a **fixed absolute address the protector assumes is valid**, and it is unmapped on Wine.
- **No `unimplemented function` abort is ever emitted** — the game dies before reaching any `ntoskrnl.exe` call.
- **No ACE module loads** — the failure is entirely within the protector layer.

---

## Side-by-Side Comparison

| | Linux (what dw-proton fixes) | macOS (CrossOver 26/27) |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | **Clean** `unimplemented function …, aborting` (single thread → `winedbg`) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |
| **Recoverable by dw-proton patches?** | ✅ Yes | ❌ No — the patched code paths are never reached |

**No public Linux/Proton report shows the macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

---

## The Two-Stage Model

The comparison produced the project's key mental model: the failure is **two stages**, and the dw-proton patch set actually spans both — a distinction that took a second research pass to see.

```text
STAGE 1  — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```bash

### How the dw-proton patches map to the stages

| Patch family | Target stage | Relevance to macOS |
|---|---|---|
| **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) | **Stage 1** — tpshell = `EndfieldBase.dll` | **Candidate stage-1 fix** — possibly *our* fix. See [12](12-stage1-protector-fault.md). |
| **`ntoskrnl` em-backports** | **Stage 2** — ACE kernel shim | Unreached until stage 1 clears. |
| **`NtDelayExecution` QPC** | **Stage 2** — ACE timing | Unreached until stage 1 clears. |

So it is **no longer certain** that the macOS blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (WineHQ Bug 45083 class). Applying the int3 spoof discriminates between these — that was the plan in [12](12-stage1-protector-fault.md).

> **Outcome:** The stage-1 fault was eventually root-caused to a **Rosetta 2 NOP-handling gap** — Rosetta raises an illegal-instruction fault on a plain `0F 1F` multi-byte NOP that VMProtect emits pervasively. The fix is a NOP-skip in `signal_x86_64.c`. See [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) and [13 — The Working Solution](13-working-solution.md).

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; macOS `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### 1. Rosetta 2 translation of exception-based / self-modifying code *(leading hypothesis — later confirmed)*

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

**Confirmed root cause:** Rosetta 2 raises an illegal-instruction fault on plain `0F 1F` NOPs. VMProtect emits these by the hundreds of thousands; CrossOver's `handle_cet_nop` had a case for `0F 1E` but not `0F 1F`. The fix decodes the NOP length and skips it.

### 2. Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### 3. Preferred-base contention specific to CrossOver's macOS address space *(weaker)*

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. **Weaker hypothesis** — Linux relocates too.

---

## What This Means for the Plan

### Stage 2 (dw-proton port) is staged but blocked

The dw-proton patches were fetched and prepared, but they cannot help until stage 1 clears. The build + patch infrastructure was still set up early, because any stage-1 fix also requires a rebuildable Wine.

### Stage 1 becomes the critical path

Stage 1 needs a custom Wine that can be instrumented and patched: test exception-handling behavior, image-base changes, and Rosetta interaction. See [09 — Implementation Roadmap](09-implementation-roadmap.md) (restructured around the two stages) and [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md).

### Honest expectation

Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments were:

1. Get a custom Wine building and swapping cleanly (milestone 4).
2. Bisect whether it's the exception-del
