# Linux vs macOS Comparison

> **Project History · Document 11** — The log-sample comparison that separated the Linux failure from the macOS failure, and reshaped the entire implementation plan.

This page answers one question that decided the project's direction:

> **The dw-proton patches make *Arknights: Endfield* launch on Linux. Do they also fix the crash we see on macOS?**

**Short answer: no — not on their own.** The macOS failure is an *earlier*, macOS-specific fault that no public Linux report shows and that dw-proton does not address. The dw-proton patches are **necessary but not sufficient**. This page documents the evidence, the two-stage model that came out of it, and how the project ultimately cleared both stages.

---

## Table of Contents

1. [Why this comparison matters](#1-why-this-comparison-matters)
2. [The Linux failure — what dw-proton fixes](#2-the-linux-failure--what-dw-proton-fixes)
3. [The macOS failure — what we actually observed](#3-the-macos-failure--what-we-actually-observed)
4. [Side-by-side comparison](#4-side-by-side-comparison)
5. [The two-stage model](#5-the-two-stage-model)
6. [Why stage 1 passes on Linux but fails on macOS](#6-why-stage-1-passes-on-linux-but-fails-on-macos)
7. [How the comparison reshaped the plan](#7-how-the-comparison-reshaped-the-plan)
8. [Resolution — what actually fixed each stage](#8-resolution--what-actually-fixed-each-stage)
9. [Reproducing the comparison yourself](#9-reproducing-the-comparison-yourself)
10. [Troubleshooting & FAQ](#10-troubleshooting--faq)
11. [Lessons learned](#11-lessons-learned)
12. [Related documentation](#12-related-documentation)
13. [References](#13-references)

---

## 1. Why this comparison matters

Before this investigation, the working assumption was simple: *Linux works because dw-proton carries the ACE patches; port those patches to CrossOver's Wine and macOS will work too.*

That assumption was **wrong in an important way**. It is true that the dw-proton patch set is required — but on macOS the game never reaches the code those patches fix. It dies earlier, inside the game's own anti-tamper protector, before ACE even loads.

Getting this wrong would have meant:

- Porting the dw-proton patches correctly,
- Rebuilding Wine,
- Swapping the modules into CrossOver,
- …and watching the game crash in exactly the same place.

The comparison below is what prevented that. It is the reason the project forked into **two stages** instead of one, and the reason the first real fix turned out to be a **Rosetta 2 bug**, not an anti-cheat patch.

> [!IMPORTANT]
> **The headline finding:** the macOS blocker is a *protector* fault (`EndfieldBase.dll` / VMProtect / TenProtect "tpshell"), not an ACE fault. It is a **user-space-fixable class of problem** — but it is a different problem from the one Linux solved.

---

## 2. The Linux failure — what dw-proton fixes

On Linux, the game gets **far**. It runs the protector, loads ACE's kernel driver, initialises DXVK/Vulkan on the GPU, and only *then* hits a clean, graceful Wine abort. Three primary sources document this.

### 2.1 WineHQ Bug 59411 — the canonical Linux abort

| Field | Value |
|---|---|
| Reported | 2026-02-14 |
| Environment | Ubuntu 25.04, `wine-11.2-staging` |
| Failure | `unimplemented function ntoskrnl.exe.PsGetProcessImageFileName` |

```text
wine: Call from 00006FFFFFBFD887 to unimplemented function
      ntoskrnl.exe.PsGetProcessImageFileName, aborting
```

The attached log (attachment 80378) shows the sequence *before* the abort:

```text
ntoskrnl:IoCreateDeviceSecure  ... L"\\Device\\ACE-BASE"     ← ACE kernel driver loads
... DXVK / Vulkan initialises on the GPU ...
wine: Call from 00006FFFFFBFD887 to unimplemented function
      ntoskrnl.exe.PsGetProcessImageFileName, aborting       ← clean missing-export abort
```

This is a **single-threaded, graceful** abort: Wine detects a missing export, prints the message, and hands control to `winedbg`. It is exactly the class of failure the dw-proton `em-backports` set was written to fix — `PsGetProcessImageFileName` is patch `0010` in that set.

### 2.2 dw-proton issue #30 — the Endfield CN variant

| Field | Value |
|---|---|
| Game | Arknights: Endfield (CN client) |
| Failure | `unimplemented function ntoskrnl.exe.PsGetProcessExitStatus` |

```text
wine: Call from 00006FFFFFBFD917 to unimplemented function
      ntoskrnl.exe.PsGetProcessExitStatus, aborting
```

Same shape, different missing export. The dw-proton maintainer later noted this abort "isn't really related" to the main blocker — it is a residual, not the wall.

### 2.3 GE-Proton issue #433 — the ACE-init failure

| Field | Value |
|---|---|
| Failure | `unimplemented function msimg32.dll.AlphaBlend` |
| ACE dialog | `driver error code (13-131104-257)` |

```text
wine: Call from 00006FFFFFC0D1F7 to unimplemented function
      msimg32.dll.AlphaBlend, aborting
```

This is the failure that prompted GE-Proton's maintainer to identify dw-proton commit `b816be489…` as the fix. It is the *only* documented Endfield abort in the primary source — and notably it is **not** an `ntoskrnl.exe` function.

### 2.4 What all three Linux failures have in common

| Property | Linux (all three) |
|---|---|
| Where it dies | **After** the protector runs and **after** ACE loads |
| Failure type | Clean `unimplemented function …, aborting` |
| Threads involved | One |
| `unimplemented function` abort emitted | **Yes** — this *is* the failure |
| Missing export named | Yes (`PsGetProcessImageFileName`, `PsGetProcessExitStatus`, `msimg32.dll.AlphaBlend`) |

---

## 3. The macOS failure — what we actually observed

Captured on 2026-07-14 on real hardware (Apple M3, macOS 26.5.2, CrossOver 26.3.0 and 27.0 Preview). Full capture methodology and raw logs: [10 — Milestone 1 results](10-milestone-1-results.md).

### 3.1 What loads, and what doesn't

```text
Endfield.exe          → loads at 0x140000000 (native, not relocated)
EndfieldBase.dll      → loads, but Wine relocates it every run
ACE-Base64.dll        → NEVER LOADS
ACE-Service64.exe     → NEVER LOADS
ACE-BASE.sys          → NEVER LOADS
```

**No ACE module ever loads.** The failure precedes ACE bootstrap entirely.

### 3.2 The protector's anti-debug probing

`EndfieldBase.dll` — the game's VMProtect/TenProtect "tpshell" protector — runs heavy environment probing via `NtQueryInformationProcess`:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | `ProcessDebugPort` (anti-debug) | 21 |
| `0x1a` | `ProcessWow64Information` (arch/env detection) | 71 |
| `0x22` | `ProcessExecuteFlags` (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24` / `0x25` | ProcessCookie / image info | few |

### 3.3 The fatal loop

Execution then jumps to a **constant absolute address `0x6CD268`** — which is **unmapped** on macOS — and tries to execute it:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault (DEP)
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

The mechanism, step by step:

1. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`) catches the fault.
2. Under Wine's exception dispatch, the handler **re-enters itself** — the log prints `unwind_exception_handler detected collided unwind`.
3. Each re-entry nests a fresh exception frame.
4. After **273 iterations** of `c0000005`, the guard page is hit → `virtual_setup_exception stack overflow` → `abort_thread(1)`.
5. The process **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog behaviour.
6. No macOS `.ips` crash report is produced, because this is a *handled-exception loop*, not an unhandled crash.

### 3.4 The launcher path confirms it

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produces the **identical** failure — same execute-fault at the **constant** address `0x6CD268`, same collided unwind, same stack overflow — retried **4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

The launcher itself runs fine (full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll`, `hgdownloadsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load). Only the **game child** crashes.

> [!NOTE]
> This rules out "the direct-launch fault is an artifact of skipping the launcher." It is the real blocker.

### 3.5 The critical negative result

**No `unimplemented function …, aborting` line is ever emitted.** The failure is not a missing export. It is an exception-dispatch loop inside the protector.

---

## 4. Side-by-side comparison

| | Linux (what dw-proton fixes) | **macOS (CrossOver 26/27)** |
|---|---|---|
| **Where it dies** | After the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_set