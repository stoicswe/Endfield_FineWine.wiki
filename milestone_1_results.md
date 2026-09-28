# Milestone 1 Results — Capturing the Real Failure Signature

> **Status: ✅ MILESTONE 1 COMPLETE**
>
> This milestone captured the actual failure signature of *Arknights: Endfield* on stock CrossOver for macOS — the observation the entire project roadmap was gated on. What was discovered fundamentally reshaped the understanding of the blocker and confirmed it was a user-space-fixable problem, not an insurmountable kernel anti-cheat wall.
>
> **Related Docs:** [13 — The Working Solution](13-working-solution.md) · [11 — Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) · [12 — Stage 1 Protector Fault](12-stage1-protector-fault.md) · [09 — Implementation Roadmap](09-implementation-roadmap.md)

---

## Table of Contents

1. [Overview](#overview)
2. [Setup & Environment](#setup--environment)
3. [The Verdict](#the-verdict)
4. [What Actually Happens](#what-actually-happens)
5. [Trace Excerpts](#trace-excerpts)
6. [Interpretation](#interpretation)
7. [Milestone 1b — Launcher Path](#milestone-1b--launcher-path)
8. [Root Cause Lead: Image Relocation](#root-cause-lead-image-relocation)
9. [Caveats & Limitations](#caveats--limitations)
10. [Practical Finding: Capturing Logs on CrossOver](#practical-finding-capturing-logs-on-crossover)
11. [Next Steps](#next-steps)
12. [Artifacts on Disk](#artifacts-on-disk)

---

## Overview

The central open question of the research phase was: **what actually happens when *Arknights: Endfield* launches on stock CrossOver for macOS?**

Prior to this milestone, all evidence was indirect — Linux logs, community reports, and inference. No one had captured the real macOS failure signature. This milestone closed that gap. The finding was decisive and unexpectedly optimistic:

> **The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This is a **user-space-fixable class of problem** and sits squarely on the dw-proton path. The existential risk of a categorical ACE force-quit was **downgraded** by this evidence.

---

## Setup & Environment

| Property | Value |
|---|---|
| **Hardware** | Apple **M3** (arm64) |
| **macOS** | **26.5.2** |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **`Windows 11 Pro`** |
| **Game binary** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Protector DLL** | `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

**Why this configuration matters:** The x86_64-under-Rosetta configuration confirms that the dw-proton `#ifdef __x86_64__` int3 hack **will compile** into this Wine build — a critical architectural fact for all subsequent milestones.

---

## The Verdict

The game fails **before ACE even loads**, inside the protector layer (`EndfieldBase.dll` = VMProtect/TenProtect "tpshell"). The failure is an **exception-dispatch loop** caused by the protector jumping to an unmapped address, which triggers a collided-unwind loop that eventually exhausts the stack.

This is fundamentally different from the Linux failure (which dies *after* ACE loads on a missing `ntoskrnl.exe` function), but it belongs to the **same problem class** that dw-proton addresses — protector/anti-tamper compatibility with Wine's exception machinery.

---

## What Actually Happens

The following sequence was observed directly in the captured logs:

### Step 1: Game loads normally

`Endfield.exe` and `EndfieldBase.dll` both load successfully. **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap entirely.

### Step 2: Protector runs anti-debug probes

`EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell", 35 MB image with 27 MB `.tvm0` VM section) runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

| Class | Meaning | Hits |
|---|---|---|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

### Step 3: Jump to invalid address

Execution jumps to an invalid address **`0x6CD268`** and tries to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

### Step 4: Protector's SEH handler re-enters itself

The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0`** (`0x6FFFFC5102D0`) catches the fault, but under Wine's exception dispatch it **re-enters itself repeatedly**. The log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

### Step 5: Loop until stack overflow

This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

### Step 6: Process relaunches

The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

---

## Trace Excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt` (76,837 lines — the real trace):

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```python

---

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) not surviving Wine's exception-dispatch/unwind implementation.

Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops. This is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches.

Therefore, the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

### Key observation: The launcher itself works fine

When launched through the Gryphline launcher, the full Qt5 / Qt5WebEngine / CEF stack loads correctly. Only the **game child** crashes. This matches CodeWeavers' observation of "launcher frame renders, then the app is force-quit" — but the root cause is not ACE; it's the protector.

---

## Milestone 1b — Launcher Path

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

**Confirmations:**
- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll`/`hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load. Only the **game child** crashes.
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** The direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

---

## Root Cause Lead: Image Relocation / Load-Layout

A critical observation emerged from the capture that reframes the fix hypothesis:

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too.
- The fault target `0x6CD268` is **constant across all runs even though `EndfieldBase.dll`'s runtime base changes** (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine.

**Hypothesis:** The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation.

This reframes the fix hypothesis: the decisive experiment is to determine whether the same `EndfieldBase.dll` faults at `0x6CD268` on working Linux/dw-proton, or sails past. If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix.

---

## Caveats & Limitations

1. **Both runs used the same machine/CrossOver; neither had any dw-proton patch applied.** Hitting the protector loop on *stock* CrossOver is expected. What's not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline and a patched-Wine test.
2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. A `+relay` trace is needed to confirm.
3. The exact meaning of `NtQueryInformationProcess` class `0x0c` (350 hits) wasn't pinned down; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

---

## Practical Finding: How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing.

**Working methods** (the first is baked into `scripts/01-capture-failure.sh`):

```bash

# full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list. `--wait-children` keeps the wrapper attached until the game's children exit.

---

## Next Steps

Based on the milestone 1 findings, the roadmap was restructured into two stages:

- **Milestone 1b** — Run the faithful launcher path (not direct `Endfield.exe`), capture with `CX_LOG`. Compare: does the faithful path still stack-overflow in `EndfieldBase.dll`, or reach the ACE/`KiUser*Dispatcher` stage? **✅ DONE — confirmed identical failure.**
- **Milestone 2** — Cheap mitigations (no rebuild). `ProductName` is already Windows 11; still try `HideWineExports`. More relevant here: test whether disabling the protector's need for the failing path helps (little user-space leverage without a rebuild — the real fix is patched Wine).
- **Milestone 3** — Linux dw-proton bisect. Confirm which patches are load-bearing for the *same* `EndfieldBase.dll` exception behavior on Linux; that's the minimal set to port.
- **Milestone 6** — Patched Wine. The exception-dispatch/int3 patches are the direct candidates. Because the fault is an execute-fault handled by a colliding unwind, also watch Wine's `KiUserExceptionDispatcher` and `RtlUnwindEx`/`call_seh_handlers` behavior — the fix may extend beyond the two `KiUser*Dispatcher` symbols.

---

## Artifacts on Disk

- `~/endfield-debug/20260714-152216/` — the decisive direct-`Endfield.exe` run:
  - `cxlog.txt` (76,837 lines — the real trace)
  - `inventory.txt`
  - `macos-log.txt`
- Earlier runs `20260714-1511xx`/`1512xx` are pre-capture-fix (near-empty `wine.log`) and only useful for the process-tree/no-crash-report observations.

---

## Key Takeaways

1. **The blocker is user-space-fixable.** It's not a kernel anti-cheat wall — it's a protector exception-handling loop that Wine's patches can address.
2. **The failure is earlier than Linux.**
