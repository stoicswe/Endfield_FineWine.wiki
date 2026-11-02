# Milestone 1 Results: The Actual Failure Signature

> **Project:** Endfield_FineWine  
> **Section:** Project History  
> **Status:** ✅ **Complete** — Captured 2026-07-14 on real hardware  
> **Related:** [Roadmap](../09-implementation-roadmap.md) · [Stage 1 Investigation](../12-stage1-protector-fault.md) · [Linux vs macOS Comparison](../11-linux-vs-macos-comparison.md) · [Working Solution](../13-working-solution.md)

---

## Status Summary

| Field | Value |
|-------|-------|
| **Milestone** | 1 — Capture the REAL failure signature |
| **Status** | ✅ DONE |
| **Date captured** | 2026-07-14 |
| **Hardware** | Apple M3, macOS 26.5.2 (arm64) |
| **CrossOver** | 26.3.0 (release) and 27.0 Preview |
| **Wine architecture** | x86_64 (under Rosetta 2) |
| **Key finding** | The blocker is a **protector exception-dispatch loop in `EndfieldBase.dll`**, not a kernel-driver wall and not a missing `ntoskrnl` function |

This milestone was the cheapest, most decisive gate in the project roadmap. It establishes what actually happens when Endfield is launched on stock CrossOver/macOS, before any patches are applied.

---

## Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* by CodeWeavers. The community consensus was that CrossOver + Endfield was impossible. Before investing effort in building a custom Wine, porting dw-proton patches, or swapping modules, the project needed to answer one question:

> **What is the actual failure signature on stock CrossOver/macOS?**

Milestone 1 captures that signature. The result: the game dies inside `EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" protector) **before ACE anti-cheat ever loads**. This is a user-space-fixable class of problem, squarely on the dw-proton path, and it downgrades the project's primary existential risk.

---

## Test Environment

### Hardware

| Component | Specification |
|-----------|---------------|
| **Chip** | Apple M3 |
| **Architecture** | arm64 (host) |
| **macOS** | 26.5.2 |

### Software

| Component | Version | Notes |
|-----------|---------|-------|
| **CrossOver** | 26.3.0 (release) | Also tested against 27.0 Preview (`cxpreview-20260702-rc1`) |
| **Wine binary** | x86_64 | `wineserver` is `Mach-O x86_64` → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield` | `ProductName` spoofed to `Windows 11 Pro` |
| **Game executable** | `Endfield.exe` | Loads at `0x140000000` |
| **Protector DLL** | `EndfieldBase.dll` | Loads at `0x6FFFFC060000` |

### Capture Methodology

Logs were captured using `scripts/01-capture-failure.sh`, which uses `CX_LOG` + `--wait-children`. A plain stderr redirect (`WINEDEBUG=… wine … > log 2>&1`) captures almost nothing because CrossOver's `bin/wine` is a Perl wrapper that detaches and overwrites `WINEDEBUG` for the real `wineloader`.

---

## The Verdict

**The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence.

| Was it...? | Result |
|------------|--------|
| A missing `ntoskrnl.exe` export? | ❌ No — no `unimplemented function … aborting` was ever emitted |
| ACE kernel driver (`ACE-BASE.sys`) failing? | ❌ No — no ACE module ever loads |
| A categorical ACE force-quit after one frame? | ❌ No — the process dies in the protector loop first |
| A Wine exception-dispatch problem? | ✅ Yes — inside `EndfieldBase.dll`'s SEH handler |

---

## Detailed Failure Analysis (Direct `Endfield.exe` Launch)

When launching `Endfield.exe` directly (without the Gryphline launcher), the following sequence occurs:

### Step 1: Modules Load Cleanly

`Endfield.exe` and `EndfieldBase.dll` both load as `native`. No ACE, `SGuard`, or `gsp_core` module ever loads — the failure precedes ACE bootstrap entirely.

### Step 2: Protector Anti-Debug Probes

`EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy anti-debug and environment probing via `NtQueryInformationProcess` (handle `-1`), with hundreds of calls:

| Class (hex) | Meaning | Hits |
|-------------|---------|------|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24` / `0x25` | ProcessCookie / image info | few |

### Step 3: Execute Fault at Constant Address

Execution jumps to an invalid address `0x6CD268` and attempts to execute it:

- **Exception:** `EXCEPTION_ACCESS_VIOLATION (c0000005)`
- **`info[0]`:** `8` (an **execute**/DEP fault, not a data read)
- **`rip`:** `0x6CD268`
- The caller unwinds through `EndfieldBase.dll`

### Step 4: SEH Handler Collision

The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0`** (`0x6FFFFC5102D0`) catches the fault. Under Wine's exception dispatch, it **re-enters itself repeatedly**:

```text
unwind_exception_handler detected collided unwind
```text

The same handler is invoked over and over.

### Step 5: Stack Overflow

The loop runs **273× `c0000005`** on one thread until:

```text
err:virtual:virtual_setup_exception stack overflow
```text

The thread dies from stack exhaustion.

### Step 6: Process Relaunch

The process then **relaunches** (a fresh `Endfield.exe` PID appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced because this is a handled-exception loop, not an unhandled crash.

### Trace Excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```python

### Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` not surviving Wine's exception-dispatch/unwind implementation. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops.

That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches ([docs/02](../02-dwproton-ace-patches.md)). So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

---

## Milestone 1b: Launcher Path (CONFIRMED)

A second capture (`20260714-152928`) ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**.

### Result

The game process dies in the **identical** `EndfieldBase.dll` loop:

- Same execute-fault at the **constant** address `0x6CD268`
- Same collided unwind → stack overflow
- **Retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines)

### Confirmations

| Observation | Detail |
|-------------|--------|
| **The launcher itself runs fine** | Full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll` / `hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load |
| **Only the game child crashes** | Matches CodeWeavers' "launcher frame renders, then the app is force-quit" |
| **Still no ACE module** | No `ntoskrnl` unimplemented-function abort |
| **Not a launch-method artifact** | The direct-`Endfield.exe` failure was the real blocker |

> ⚠️ **Correction:** An earlier draft claimed "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers. See [Stage 1 Investigation](../12-stage1-protector-fault.md) experiment E1 (a `+relay` run to check).

---

## Root Cause Hypothesis: Image Relocation & Load Layout

A new lead emerged from comparing load addresses across runs:

| Module | Preferred Base | Runtime Behavior |
|--------|---------------|------------------|
| `Endfield.exe` | `0x140000000` | Loads at preferred base (not relocated) |
| `EndfieldBase.dll` | `0x180000000` | **Relocated every run** (`0x6FFFFC060000` → `0x6FFFEF0…` → `0x6FFFee950000`) |
| `ntoskrnl.exe` (Wine builtin) | `0x180000000` | Also relocated (`→ 0x6fffff710000`) |

The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes. Therefore:

- `0x6CD268` is **not** `EndfieldBase_base + offset`
- It is a **fixed absolute address** the protector assumes is valid
- It is unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module)

### Hypothesis

The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation.

This is a **more specific and more testable** target than "generic exception dispatch," and it may explain why we never reach the `KiUser*Dispatcher` stage dw-proton patches.

### Reframe

The decisive experiment is now **Milestone 3 (Linux dw-proton)** — does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix.

---

## Important Caveats

1. **Neither run had any dw-proton patch applied.** Hitting the protector loop on stock CrossOver is expected. What is not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (Milestone 3) and a patched-Wine test (Milestone 6).
2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** (0 hits). Either the direct launch
