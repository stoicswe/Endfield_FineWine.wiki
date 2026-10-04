# Milestone 1 Results: The Actual Failure Signature

> **Status: ✅ Milestone 1 DONE.** This is the observation the entire [implementation roadmap](09-implementation-roadmap.md) was gated on. Captured **2026-07-14** on real hardware. Supersedes the "unknown failure signature" caveat in earlier research documents.

## Overview

Milestone 1 was the single most decisive experiment in the project: **capture the actual failure signature of Arknights: Endfield on stock CrossOver/macOS** before committing to any build effort. The [executive summary](00-EXECUTIVE-SUMMARY.md) and [risk register](08-risks-unknowns-open-questions.md) both flagged this as the critical unknown — without knowing *what* the game actually does when it fails, every subsequent patch decision would be guesswork.

The result: **the blocker is a protector (anti-tamper) exception-handling loop in `EndfieldBase.dll`, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.** This is a user-space-fixable class of problem, squarely on the [dw-proton](02-dwproton-ace-patches.md) path. The existential risk (#1 in the [risk register](08-risks-unknowns-open-questions.md)) was **downgraded** by this evidence.

---

## Test Environment

| Component | Value |
|---|---|
| **Hardware** | Apple **M3** (arm64) |
| **macOS** | **26.5.2** |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine architecture** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game path** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Protector DLL** | `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

> **Why x86_64 matters:** This confirms the configuration where the dw-proton `#ifdef __x86_64__` int3 hack compiles. A native arm64 CrossOver build would not include that patch. See [CrossOver Wine Architecture](03-crossover-wine-architecture.md) for the Rosetta 2 layering.

---

## The Verdict

**The blocker is a protector (VMProtect/TenProtect) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This finding has three major implications:

1. **User-space-fixable.** The failure is in the game's own anti-tamper layer, not in a kernel boundary that Wine/CrossOver cannot cross.
2. **On the dw-proton path.** The problem class matches what the [dw-proton ACE patches](02-dwproton-ace-patches.md) address on Linux.
3. **Risk #1 downgraded.** The "categorical ACE force-quit" scenario (the existential risk) is not what's happening. The game is not being killed by ACE; it is dying in its own protector's exception machinery.

---

## What Actually Happens (Direct `Endfield.exe` Launch)

The following sequence was observed in the captured log. Each step is a distinct phase of the failure:

### Step 1: Modules Load Successfully

`Endfield.exe` and `EndfieldBase.dll` both load as `native` modules. **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap entirely.

### Step 2: Anti-Debug / Environment Probing

`EndfieldBase.dll` (the VMProtect/TenProtect "tpshell" protector) runs heavy anti-debug and environment probing via `NtQueryInformationProcess` (handle `-1` = `NtCurrentProcess`). Hundreds of calls are made:

| Class ID | Meaning | Hits |
|---|---|---|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

### Step 3: Jump to Invalid Address

Execution **jumps to the constant address `0x6CD268`** and attempts to execute it. This produces:

- `EXCEPTION_ACCESS_VIOLATION` (`c0000005`)
- `info[0]=8` — an **execute/DEP fault**, not a data read
- `rip == 0x6CD268`
- The caller unwinds through `EndfieldBase.dll`

### Step 4: Protector SEH Handler Re-Enters

The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0`** (absolute address `0x6FFFFC5102D0`) catches the fault. However, under Wine's exception dispatch, the handler **re-enters itself repeatedly**:

- The log prints `unwind_exception_handler detected collided unwind`
- The same handler is re-invoked over and over
- Each re-fault nests a fresh exception frame

### Step 5: Stack Overflow

After **273 iterations** of `c0000005` on one thread:

```text
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```text

The thread dies from stack exhaustion.

### Step 6: Process Relaunch

The process **relaunches** (a fresh `Endfield.exe` PID appears in the macOS log) — this is anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced because it's a handled-exception loop, not an unhandled crash.

---

## Trace Excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt` (76,837 lines):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

---

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" that the dw-proton patch comment names) not surviving Wine's exception-dispatch/unwind implementation.

**How protectors like this work:** They deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops.

**Why this matters for the project:** This is precisely the **problem class** that [dw-proton fixes](02-dwproton-ace-patches.md) with its `KiUser*Dispatcher` int3 spoof and related patches. The macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

For a deeper analysis of the mechanism, see [Stage 1 Protector Fault Investigation](12-stage1-protector-fault.md).

---

## Milestone 1b — Launcher Path (CONFIRMED)

**Run:** `20260714-152928`

The game was launched through `GRYPHLINK/Launcher.exe` and the **Launch** button was clicked.

### Result

The game process dies in the **identical** `EndfieldBase.dll` loop:

- Same execute-fault at the **constant** address `0x6CD268`
- Same collided unwind → stack overflow
- **Retried 4 times** (4 stack overflows, 1,092 `c0000005` exceptions, 261,000 log lines)

### Confirmations

| Observation | Significance |
|---|---|
| The launcher itself runs fine | Full Qt5 / Qt5WebEngine / CEF stack loads: `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll`, `hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` |
| Only the game child crashes | Matches CodeWeavers' "launcher frame renders, then the app is force-quit" observation |
| Still no ACE module | No `ntoskrnl` unimplemented-function abort |
| Direct-launch failure was not an artifact | The faithful launcher path produces the same failure |

> ⚠️ **Correction to an earlier draft:** An earlier draft stated "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. The tpshell may well resolve those dispatchers. See [Stage 1 investigation](12-stage1-protector-fault.md) experiment E1 for a `+relay` run to check.

---

## Root-Cause Lead: Image Relocation / Load Layout

A critical observation from the logs reframes the problem:

### The Relocation Pattern

- `EndfieldBase.dll` has **preferred base `0x180000000`**
- Wine **relocates it every run**: `relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`
- Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`)
- `Endfield.exe` loads at its preferred `0x140000000` (not relocated)

### The Constant Fault Target

The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes:

```text
Run 1: EndfieldBase.dll base = 0x6ffffc060000  → fault at 0x6CD268
Run 2: EndfieldBase.dll base = 0x6fffef0...    → fault at 0x6CD268
Run 3: EndfieldBase.dll base = 0x6fffee950000  → fault at 0x6CD268
```bash

So `0x6CD268` is **NOT** `EndfieldBase_base + offset` — it's a **fixed absolute address** the protector assumes is valid, and it's unmapped on Wine.

### Hypothesis

The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation.

**This is a more specific and more testable target** than "generic exception dispatch," and it may explain why we never reach the `KiUser*Dispatcher` stage that dw-proton patches.

### Reframed Fix Hypothesis

The decisive experiment is now **Milestone 3 (Linux dw-proton baseline)**: does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two platforms to pinpoint the fix.

---

## Important Caveats

These caveats prevent over-conclusion from the Milestone 1 data:

1. **No dw-proton patches were applied.** Both runs used stock CrossOver. Hitting the protector loop on stock CrossOver is expected. What's not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (Milestone 3) and a patched-Wine test (Milestone 6).

2. **`GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` was not observed.** The exact call that dw-proton's int3 hack intercepts had 0 hits. Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. While this is the dw-proton *problem class*, it's **not yet confirmed** that the specific int3 hack is the exact fix on CrossOver.

3. **The meaning of `NtQueryInformationProcess` class `0x0c` (350 hits) wasn't pinned down.** The `0x07`/`0x1a`/`0x22` classes are the load-bearing, confirmed ones.

---

## Practical Finding: How to Capture Logs on CrossOver

This is a critical operational detail that was discovered during Milestone 1 and is now baked into the project's tooling.

### The Problem

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. An exported `WINEDEBUG` **never reaches Wine**. This is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing.

> *(Corrected 2026-09: with `--debugmsg +process` the same plain redirect captures the trace lines, with or without `--wait-children`.)*
