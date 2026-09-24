# Milestone 1 Results

> **Status: ✅ Milestone 1 DONE.** This page documents the actual failure signature of Arknights: Endfield on stock CrossOver/macOS — the observation the entire roadmap was gated on. Captured 2026-07-14 on real hardware (Apple M3, macOS 26.5.2). It supersedes the "unknown failure signature" caveat that appeared in earlier research docs.
>
> **See also:** [13-working-solution.md](13-working-solution.md) for the final working solution, [12-stage1-protector-fault.md](12-stage1-protector-fault.md) for the full investigation record, and [09-implementation-roadmap.md](09-implementation-roadmap.md) for the original milestone plan.

---

## Overview

Milestone 1 was the **cheapest and most decisive** gate in the implementation roadmap: capture the real failure signature of Endfield running on stock CrossOver on Apple Silicon, with **no patches applied**. The goal was to determine whether the blocker was:

- A **categorical ACE force-quit** (likely fatal — kill criteria), or
- A **fixable missing-function abort** (on the dw-proton path), or
- Something else entirely.

**Result:** The blocker is a **protector (VMProtect/TenProtect) exception-handling loop inside `EndfieldBase.dll`** — an `EXCEPTION_ACCESS_VIOLATION` at a constant address (`0x6CD268`) that triggers a colliding-unwind / stack-overflow cycle. This is a **user-space-fixable class of problem**, squarely on the dw-proton path. Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence.

---

## Setup

| | |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2**. ✅ Confirms the config where the dw-proton `#ifdef __x86_64__` int3 hack compiles |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **`Windows 11 Pro`** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

> ⚠️ **Important:** A plain stderr redirect captures **nothing** — CrossOver's `bin/wine` is a Perl wrapper that detaches and overwrites `WINEDEBUG`. See the [log capture section](#practical-finding-how-to-capture-logs-on-crossover) below for the working methods.

---

## The Verdict

> **The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. The existential risk (Risk #1 in [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)) — that ACE might fingerprint the Rosetta environment and force-quit categorically — is **downgraded** by this evidence.

The failure occurs **before ACE even loads**. No `ACE-Base64.dll`, `ACE-Service64.exe`, or `ACE-BASE.sys` module ever appears. The failure is entirely within `EndfieldBase.dll`'s VMProtect/TenProtect "tpshell" anti-tamper runtime.

---

## What Actually Happens (Step by Step)

### 1. Clean loading

`Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap entirely.

### 2. Heavy anti-debug / environment probing

`EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs extensive **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), totaling hundreds of calls:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

### 3. Execute-fault at a constant invalid address

Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

### 4. Colliding unwind loop

The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

### 5. Stack overflow and relaunch

This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

---

## Trace Excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt` (76,837 lines — the decisive direct-`Endfield.exe` run):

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

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) **not surviving Wine's exception-dispatch/unwind implementation**. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers; when Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops.

That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches ([02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)). So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

### Root cause: image relocation / load-layout

A deeper investigation revealed a contributing factor:

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too.
- The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine.
- **Hypothesis:** the VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation.

### Why this matters generally

This is a Rosetta-2 / Wine-on-macOS VMProtect compatibility gap that affects *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083), a near-exact documented-but-unfixed analog with MetaTrader 5). The fix belongs upstream in CrossOver's exception-handling code.

---

## Milestone 1b — Launcher Path (CONFIRMED)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

Confirmations:

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll`/`hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load. Only the **game child** crashes. This matches CodeWeavers' "launcher frame renders, then the app is force-quit."
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

> ⚠️ **Correction:** an earlier draft said "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see [12-stage1-protector-fault.md](12-stage1-protector-fault.md) experiment E1 (a `+relay` run to check).

---

## Important Caveats

1. **Both runs used the same machine/CrossOver; neither had any dw-proton patch applied.** Hitting the protector loop on *stock* CrossOver is expected. What's not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (milestone 3) and a patched-Wine test (milestone 6).

2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. So while this is the dw-proton *problem class*, it's **not yet confirmed that the specific int3 hack is the exact fix** on CrossOver. Milestone 3 (Linux bisect) + a patched-Wine test (milestone 6) will confirm.

3. The exact meaning of NtQueryInformationProcess class `0x0c` (350 hits) wasn't pinned down; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

4. **The Linux control was dw-proton (PATCHED), not vanilla.** Vanilla/GE-Proton without the dw-proton tpshell hack *also* fails on Endfield (GE #433). So it is **not yet proven** that our fault is purely macOS-specific vs. simply the missing tpshell patch — and that ambiguity is exactly what the #1 experiment resolves.

---

## Practical Finding: How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing (this is why the user's first runs had empty `wine.log`).

### Working methods

```bash

# Full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app
