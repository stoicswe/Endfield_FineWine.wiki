# Milestone 1 Results — Project History

> **Section:** Project History · **Page:** `milestone_1_results` · **Status:** ✅ Complete
>
> This page documents the decisive failure signature captured for **Arknights: Endfield** on stock CrossOver/macOS. It is the observation the entire implementation roadmap was gated on, and it established that the blocker is a **user-space-fixable protector exception loop**, not a categorical anti-cheat force-quit.

---

## Table of Contents

- [Overview](#overview)
- [Environment & Setup](#environment--setup)
- [The Verdict](#the-verdict)
- [Step-by-Step Failure Analysis](#step-by-step-failure-analysis)
- [Trace Excerpts](#trace-excerpts)
- [Interpretation](#interpretation)
- [Milestone 1b — Launcher Path](#milestone-1b--launcher-path)
- [New Root-Cause Lead: Image Relocation](#new-root-cause-lead-image-relocation)
- [Important Caveats](#important-caveats)
- [Practical Guide: Capturing Logs on CrossOver](#practical-guide-capturing-logs-on-crossover)
- [Next Steps](#next-steps)
- [Artifacts on Disk](#artifacts-on-disk)
- [Related Documentation](#related-documentation)

---

## Overview

**Milestone 1** was the cheapest, most decisive experiment in the project's de-risking plan: capture the *real* failure signature of Endfield on stock CrossOver before investing effort in building, patching, or swapping Wine binaries.

Prior to this capture, the only documented stock-Proton abort for Endfield was `unimplemented function msimg32.dll.AlphaBlend` (GE-Proton issue #433). It was **not yet proven** whether the macOS blocker was a missing `ntoskrnl.exe` function (fixable via the dw-proton backports) or a categorical ACE force-quit that no user-space patch could cure.

Milestone 1 resolved that ambiguity: the failure is a **VMProtect/TenProtect exception-dispatch loop inside `EndfieldBase.dll`**, occurring *before* ACE loads. This is the same problem class that dw-proton fixes on Linux, making it addressable through Wine-side patching.

---

## Environment & Setup

| Component | Value |
|-----------|-------|
| **Hardware** | Apple **M3** (MacBook Pro) |
| **macOS** | **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine architecture** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` spoofed to **Windows 11 Pro** |
| **Game executable** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Protector DLL** | `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

> **Why `CX_LOG` instead of `WINEDEBUG`?** CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` itself — defaulting to `-all` unless `CX_LOG` or `--debugmsg` overrides it. An exported `WINEDEBUG` variable never reaches Wine, which is why plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing in earlier runs.

---

## The Verdict

> **The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**
>
> This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence.

| Question | Answer |
|----------|--------|
| Does ACE load? | **No.** No ACE / `SGuard` / `gsp_core` module ever loads. |
| Is it a missing `ntoskrnl` export? | **No.** The failure precedes any `ntoskrnl` call. |
| Is it a categorical ACE force-quit? | **No.** It is a handled-exception loop in the protector. |
| Is it fixable? | **Likely yes** — same problem class as dw-proton's `KiUser*Dispatcher` int3 spoof. |

---

## Step-by-Step Failure Analysis

The following sequence describes what happens during a direct `Endfield.exe` launch on stock CrossOver:

### 1. Protectors load cleanly

`Endfield.exe` and `EndfieldBase.dll` both load as `native` modules. No ACE module (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) ever appears in the log — the failure occurs before ACE bootstrap.

### 2. Anti-debug / environment probing

`EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") performs heavy environment probing via `NtQueryInformationProcess` using handle `-1` (the current process):

| Class (hex) | Meaning | Hits |
|-------------|---------|------|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24` / `0x25` | ProcessCookie / image info | few |

### 3. Jump to an unmapped address

Execution jumps to the constant absolute address **`0x6CD268`** and attempts to execute it:

- Fault: `EXCEPTION_ACCESS_VIOLATION (c0000005)`
- `info[0] = 8` → an **execute/DEP fault**, not a data read
- `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`

### 4. Collided unwind loop

The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0`** (`0x6FFFFC5102D0`) catches the fault. Under Wine's exception dispatch, the handler **re-enters itself repeatedly**:

- Wine reports `unwind_exception_handler detected collided unwind`
- The same handler is re-invoked over and over
- Each re-fault nests a fresh exception frame

### 5. Stack overflow and process relaunch

After approximately **273 `c0000005` faults** on one thread, the guard page is hit:

```text
err:virtual:virtual_setup_exception stack overflow
```text

The thread dies from stack exhaustion. The process then **relaunches** (a fresh `Endfield.exe` PID appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced because this is a handled-exception loop, not an unhandled crash.

---

## Trace Excerpts

One-line excerpts from `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```python

---

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" referenced in dw-proton patch comments) not surviving Wine's exception-dispatch/unwind implementation.

Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops. That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches ([docs/02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)).

**Conclusion:** the macOS failure is the **same family** as the Linux one, and **user-space-addressable**.

---

## Milestone 1b — Launcher Path

A second capture (`20260714-152928`) ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**.

| Observation | Detail |
|-------------|--------|
| **Result** | The game process dies in the **identical** `EndfieldBase.dll` loop |
| **Fault address** | Constant `0x6CD268` → collided unwind → stack overflow |
| **Retries** | 4 stack overflows, 1092 `c0000005`, 261k log lines |
| **Launcher itself** | Runs fine — full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load |
| **Only the game child crashes** | Matches CodeWeavers' observation: "launcher frame renders, then the app is force-quit" |
| **ACE module** | Still none — no `ntoskrnl` unimplemented-function abort |

**Correction:** An earlier draft claimed "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see [docs/12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md) experiment E1.

### New Root-Cause Lead: Image Relocation

- `EndfieldBase.dll` has **preferred base `0x180000000`** and is **relocated every run** (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`).
- Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes. So `0x6CD268` is **not** `EndfieldBase_base + offset` — it is a **fixed absolute address the protector assumes is valid**, and it is unmapped on Wine (`base 0 rip 6cd268` = no module).
- `Endfield.exe` loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does **not** get its preferred base.

**Hypothesis:** The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation.

This reframes the fix hypothesis: the decisive experiment is now **Milestone 3 (Linux dw-proton)** — does the same `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix.

---

## Important Caveats

> [!WARNING]
> Do not over-conclude from Milestone 1 alone.

1. **Neither run had any dw-proton patch applied.** Hitting the protector loop on stock CrossOver is expected. What is not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (Milestone 3) and a patched-Wine test (Milestone 6).
2. **`GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` was not observed** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. While this is the dw-proton *problem class*, it is **not yet confirmed** that the specific int3 hack is the exact fix on CrossOver.
3. The exact meaning of `NtQueryInformationProcess` class `0x0c` (350 hits) was not pinned down; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

---

## Practical Guide: Capturing Logs on CrossOver

CrossOver's `bin/wine` is a Perl wrapper that intercepts `WINEDEBUG`. Use the methods below instead.

### Method 1: Full capture with `CX_LOG` (recommended)

This is baked into `scripts/01-capture-failure.sh`. It captures the wrapper's own log plus CrossOver's default channels and your requested channels.

```bash

# Set output directory

OUTDIR="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$OUTDIR"

# Full log: wrapper log + default channels + your channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
    --debugmsg "+..." \
    --wait-children \
    --cx-app "$TARGET"
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list. `--wait-children` keeps the wrapper attached until the game's
