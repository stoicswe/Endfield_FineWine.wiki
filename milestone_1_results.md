# Milestone 1 Results: The Actual Failure Signature

> **Status: milestone 1 DONE.** This is the observation the whole roadmap was gated on. Captured 2026-07-14 on the real hardware. Supersedes the "unknown failure signature" caveat in earlier docs.

## Overview

This document records the first decisive observation of why **Arknights: Endfield** fails on stock CrossOver for macOS. The milestone was to capture the *actual* failure signature — what the game does when it crashes — so the rest of the project could be prioritised around a fact rather than a hypothesis.

**The verdict:** The blocker is a protector (anti-tamper) exception-handling loop, **NOT** a kernel-driver wall and **NOT** a missing `ntoskrnl` function. This is a **user-space-fixable class of problem** and is squarely on the dw-proton path.

---

## Setup

| | |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2**. ✅ confirms the config where the dw-proton `#ifdef __x86_64__` int3 hack compiles |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **`Windows 11 Pro`** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

---

## The Verdict

**The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. The existential risk of "ACE runs a macOS check no user-space Wine patch can satisfy" is **downgraded** by this evidence.

---

## What Actually Happens (direct `Endfield.exe` launch)

### Step-by-step failure sequence

1. **`Endfield.exe` and `EndfieldBase.dll` load fine** (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.

2. **`EndfieldBase.dll`** (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |
   | `0x24`/`0x25` | ProcessCookie / image info | few |

3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### One-line trace excerpts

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

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) not surviving Wine's exception-dispatch/unwind implementation. Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers; when Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops. That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches.

So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

---

## Milestone 1b — Launcher path (CONFIRMED)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

### Confirmations

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll`/`hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load. Only the **game child** crashes. This matches CodeWeavers' "launcher frame renders, then the app is force-quit."
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.
- ⚠️ **Correction:** an earlier draft said "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see the experiment in the stage-1 protector fault doc.

### ⭐ New root-cause lead: image relocation / load-layout, not just exception dispatch

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs even though `EndfieldBase.dll`'s runtime base changes** (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module). `Endfield.exe` itself loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does *not* get its preferred base.
- **Hypothesis:** the VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation. This is a **more specific and more testable** target than "generic exception dispatch," and it may explain why we never reach the `KiUser*Dispatcher` stage dw-proton patches.

**This reframes the fix hypothesis:** the decisive experiment is now the **Linux dw-proton baseline** — does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix. The dw-proton `KiUser*` int3 hack may be necessary only at a *later* stage we never reach here.

---

## Important Caveats (do not over-conclude)

1. **Both runs used the same machine/CrossOver; neither had any dw-proton patch applied.** Hitting the protector loop on *stock* CrossOver is expected. What's not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline and a patched-Wine test.
2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. So while this is the dw-proton *problem class*, it's **not yet confirmed that the specific int3 hack is the exact fix** on CrossOver. The Linux bisect + a patched-Wine test will confirm.
3. The exact meaning of `NtQueryInformationProcess` class `0x0c` (350 hits) wasn't pinned down; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

---

## Practical Finding: How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing (this is why the user's first runs had empty `wine.log`).

*(Corrected 2026-09: with `--debugmsg +process` the same plain redirect captures the trace lines, with or without `--wait-children`.)*

### Working capture methods

The first is baked into `scripts/01-capture-failure.sh`:

```bash

# Full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```python

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list; `--wait-children` keeps the wrapper attached until the game's children exit.

### Recommended debug channels for capturing this class of failure

```bash
--debugmsg "+seh,+unwind,+virtual,+module,+loaddll,+process,+ntoskrnl"
```python

For deeper investigation (when you need to see `GetProcAddress` calls), add `+relay` — but be aware relay logs are enormous; filter via `HKCU\Software\Wine\Debug` `RelayInclude`, or accept a large log and grep.

---

## Next Steps (Updates the Roadmap)

Based on these results, the roadmap is restructured into two stages:

### STAGE 1 — the `EndfieldBase.dll` `0x6CD268` protector fault (CRITICAL PATH, unsolved)

macOS-specific; not fixed by dw-proton. Investigation + experiments are documented in the [stage-1 protector fault doc](12-stage1-protector-fault.md). Everything below (milestone 4 build platform) exists to enable this.

### STAGE 2 — the dw-proton port (deferred)

Milestones 3/6 apply the staged patches — but only *after* stage 1 is cleared, since we never reach the ACE stage today.

**Immediate next actions:**

- **Milestone 4** (build + swap a vanilla 64-bit CrossOver Wine, prove parity) → then the stage-1 experiments in the stage-1 doc.
- Milestones 2 (free spoofs) and 3 (Linux bisect) are **lower value now**: OS-version spoof is already applied (bottle = Windows 11 Pro), and the user has no Linux box. Skip/defer them.

---

## Artifacts on Disk

`~/endfield-debug/20260714-152216/` (the decisive direct-`Endfield.exe` run):

- `cxlog.txt` (76,837 lines — the real trace)
- `inventory.txt`
- `macos-log.txt`

Earlier runs `20260714-1511xx`/`1512xx` are pre-capture-fix (near-empty `wine.log`) and only useful for the process-tree/no-crash-report observations.

---

## Related Documentation

| Doc | What it covers |
|---|---|
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ solved. |
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here for the solution.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked. |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | The Linux-vs-macOS log comparison: why the dw-proton patches were necessary-but-not-sufficient, and the macOS-specific stage-1 fault. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands. |
| [08-risks-unknowns-open
