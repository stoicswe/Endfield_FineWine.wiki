# Milestone 1 Results: Capturing the Actual Failure Signature

## Overview

Milestone 1 of the Endfield_FineWine project was dedicated to capturing the **real failure signature** of *Arknights: Endfield* on stock CrossOver for macOS. This was the critical observation that gated all subsequent research and development efforts. The milestone was completed on **2026-07-14** on real hardware, and the results fundamentally shaped the project's direction.

> **Status: ✅ MILESTONE 1 COMPLETE** — This observation superseded all prior assumptions about the failure mode and determined the entire roadmap that followed.

---

## 1. Why Milestone 1 Was Critical

Before this milestone, the project faced a fundamental uncertainty: **nobody had ever captured the actual failure signature of Endfield on stock CrossOver for macOS.** The only documented stock-Proton abort in primary sources was `unimplemented function msimg32.dll.AlphaBlend` — not an `ntoskrnl.exe` function. This meant:

- It was **not proven** that the dw-proton patches (which fix `ntoskrnl.exe` missing exports) were even the relevant fix for macOS
- The blocker could have been a **categorical ACE force-quit** that no user-space patch could cure
- Without this observation, all subsequent engineering effort would have been guessing

Milestone 1 was the **cheapest and most decisive** experiment in the entire roadmap — it required no compilation, only the ability to capture Wine debug logs.

---

## 2. Test Setup and Environment

### Hardware and Software

| Component | Specification |
|---|---|
| **Hardware** | Apple **M3** (MacBook Pro 14") |
| **CPU** | 8-core CPU (4 Performance + 4 Efficiency) |
| **macOS** | **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine Architecture** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` spoofed to **Windows 11 Pro** |
| **Game Binary** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Protected Module** | `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |

### Key Confirmation: x86_64 Under Rosetta 2

The fact that CrossOver's Wine is an **x86_64 build running under Rosetta 2** was a critical confirmation:

```python
$ file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
wineserver: Mach-O universal binary with 2 architectures
  x86_64: Mach-O 64-bit executable x86_64
```python

This meant the dw-proton `#ifdef __x86_64__` int3 hack **would compile** in this environment — a crucial piece of good news for the port.

---

## 3. How to Capture Logs on CrossOver (Important Practical Finding)

During Milestone 1, the team discovered a critical gotcha about capturing Wine debug logs under CrossOver:

### The Problem

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. This means:

```bash

# ❌ THIS CAPTURES ALMOST NOTHING

WINEDEBUG=+seh,+loaddll wine --bottle "Arknights Endfield" --cx-app "Endfield.exe" > log 2>&1
```bash

The exported `WINEDEBUG` environment variable **never reaches Wine** because CrossOver's wrapper overwrites it.

### The Solution

Use `CX_LOG` instead, which CrossOver's wrapper recognizes and respects:

```bash

# ✅ FULL LOG: wrapper's own log + CrossOver's default channels + your channels

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+seh,+loaddll,+module,+ntoskrnl,+process" \
  --wait-children --cx-app "$TARGET"

# ✅ LIGHTWEIGHT: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "err+all" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

When `CX_LOG` is set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list. The `--wait-children` flag keeps the wrapper attached until the game's children exit.

The working capture method is baked into `scripts/01-capture-failure.sh`.

---

## 4. The Verdict: What Actually Happens

### The Core Finding

**The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.** This is a **user-space-fixable class of problem** and is squarely on the dw-proton path.

The failure occurs **before ACE even loads** — inside `EndfieldBase.dll`, which is the game's VMProtect/TenProtect "tpshell" protector layer that runs **before** the ACE anti-cheat.

### Step-by-Step Execution Flow

Here is exactly what happens when launching `Endfield.exe` directly:

1. **`Endfield.exe` and `EndfieldBase.dll` load fine** (both marked `native`). No ACE/`SGuard`/`gsp_core` module ever loads — the failure precedes ACE bootstrap entirely.

2. **`EndfieldBase.dll` runs heavy anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

3. **Execution jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

4. **The protector's own SEH handler** at `EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`) catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

5. **This loops 273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

6. **The process then relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### One-Line Trace Excerpts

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

---

## 5. Interpretation: Why This Matters

### The Problem Class

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) not surviving Wine's exception-dispatch/unwind implementation. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers; when Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops.

**This is precisely the problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches. So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

### Risk Assessment Update

Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence. The actual failure is a fixable protector-compatibility issue, not an existential anti-cheat wall.

---

## 6. Milestone 1b — Launcher Path (CONFIRMED)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

### Key Confirmations

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll`/`hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load. Only the **game child** crashes. This matches CodeWeavers' "launcher frame renders, then the app is force-quit" observation.
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

### ⚠️ Correction: `KiUser*Dispatcher` Observation

An earlier draft said "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; this needs a `+relay` run to confirm.

---

## 7. Important Caveats (Do Not Over-Conclude)

1. **Both runs used the same machine/CrossOver; neither had any dw-proton patch applied.** Hitting the protector loop on *stock* CrossOver is expected. What's not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (milestone 3) and a patched-Wine test (milestone 6).

2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. So while this is the dw-proton *problem class*, it's **not yet confirmed that the specific int3 hack is the exact fix** on CrossOver. Milestone 3 (Linux bisect) + a patched-Wine test (milestone 6) will confirm.

3. The exact meaning of NtQueryInformationProcess class `0x0c` (350 hits) wasn't pinned down; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

---

## 8. Next Steps (Updates the Roadmap)

Based on the Milestone 1 findings, the roadmap was restructured:

- **Milestone 1b — Launcher path.** Run through `GRYPHLINK/Launcher.exe`, let it start the game (needs a GUI click), capture with `CX_LOG`. Compare: does the faithful path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? This decides whether the direct-launch fault is an artifact. ✅ **DONE — confirmed identical failure.**

- **Milestone 2 — Cheap mitigations (no rebuild).** `ProductName` is already Windows 11; still try `HideWineExports`. More relevant here: test whether disabling the protector's need for the failing path helps (little user-space leverage without a rebuild — the real fix is patched Wine).

- **Milestone 3 — Linux dw-proton bisect.** Confirm which patches are load-bearing for the *same* `EndfieldBase.dll` exception behavior on Linux; that's the minimal set to port.

- **Milestone 6 — Patched Wine.** The exception-dispatch/int3 patches are the direct candidates. Because the fault is an execute-fault handled by a colliding unwind, also watch Wine's `KiUserExceptionDispatcher` and `RtlUnwindEx`/`call_seh_handlers` behavior — the fix may extend beyond the two `KiUser*Dispatcher` symbols.

---

## 9. Artifacts on Disk

```text
~/endfield-debug/20260714-152216/   # The decisive direct-Endfield.exe run
├── cxlog.txt                         # 76,837 lines — the real trace
├── inventory.txt
└── macos-log.txt

~/endfield-debug/20260714-152928/   # The launcher-path run
```text

Earlier runs `20260714-1511xx`/`1512xx` are pre-capture-fix (near-empty `wine.log`) and only useful for the process-tree/no-crash-report observations.

---

## 10. Related Documentation

| Document | What it covers |
|---|---|
| [12-stage1-protector-fault.md](stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault investigation, hypotheses, experiments, and the eventual root cause (Rosetta rejects a plain NOP). ✅ solved. |
| [11-linux-vs-macos-comparison.md](linux-vs-macos-comparison.md) | The Linux-vs-macOS log comparison: why the dw-proton patches were necessary-but-not-sufficient, and the macOS-specific stage-1 fault. |
| [13-working-solution.md](working-solution.md) | ✅ The complete working solution: the two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked. |
| [09-implementation-roadmap.md](implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands. Milestones 0–1 done; see 10/13 for the rest. |
| [02-dwproton-ace-patches.md](dwproton-ace-patches.md
