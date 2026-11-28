# Milestone 1 Results — Project History

> **Status:** ✅ **Complete**  
> **Section:** Project History  
> **Page:** `milestone_1_results`  
> **Captured:** 2026-07-14 on real hardware (Apple M3, macOS 26.5.2)

This page documents the decisive observation from Milestone 1: the actual failure signature of Arknights: Endfield on stock CrossOver/macOS. It supersedes all earlier "unknown failure signature" caveats and is the gate the entire project roadmap was built around.

---

## Overview

Milestone 1 was the cheapest, most decisive experiment in the project: capture what actually happens when you try to launch Endfield on an unmodified CrossOver installation. Before this work, the team did not know whether the blocker was:

- A missing `ntoskrnl.exe` function (fixable with dw-proton patches)
- A categorical ACE force-quit (likely fatal to the project)
- Something else entirely

**Result:** The blocker is a **protector (anti-tamper) exception-handling loop** inside `EndfieldBase.dll` — VMProtect/TenProtect "tpshell" — that occurs **before ACE even loads**. It is a user-space-fixable class of problem, squarely on the dw-proton path. Risk #1 (categorical ACE force-quit) is downgraded by this evidence.

---

## Test Environment

| Component | Value |
|-----------|-------|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine architecture** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game executable** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`) |
| **Protector DLL** | `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture method** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

> **Why x86_64 matters:** The dw-proton int3 hack is guarded by `#ifdef __x86_64__`. This configuration confirms the build where that hack compiles — exactly what the project needs.

---

## The Verdict

| Question | Answer |
|----------|--------|
| Is it a kernel-driver wall? | **No.** ACE never loads. |
| Is it a missing `ntoskrnl` function? | **No.** No `unimplemented function … aborting` is ever emitted. |
| Is it user-space fixable? | **Yes.** It is an exception-dispatch/unwind problem in `EndfieldBase.dll`. |
| Is it on the dw-proton path? | **Yes.** The same problem class dw-proton fixes with its `KiUser*Dispatcher` int3 spoof. |

---

## Detailed Failure Analysis

### What Happens (Direct `Endfield.exe` Launch)

1. **Modules load cleanly.** `Endfield.exe` and `EndfieldBase.dll` both load as `native`. No ACE, `SGuard`, or `gsp_core` module ever loads — the failure precedes ACE bootstrap.

2. **Protector anti-debug probing.** `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class (hex) | Meaning | Hits |
   |-------------|---------|------|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | Debug/priority-related | 350 |
   | `0x24` / `0x25` | ProcessCookie / image info | few |

3. **Invalid execution.** Execution jumps to an invalid address `0x6CD268` and attempts to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.

4. **SEH collision loop.** The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly**. The log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

5. **Stack overflow.** The loop runs **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

6. **Process relaunch.** The process then relaunches (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it is a handled-exception loop, not an unhandled crash).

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

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton comment names) not surviving Wine's exception-dispatch/unwind implementation.

Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding does not match Windows semantics exactly, the handler collides and loops. That is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches ([docs/02](02-dwproton-ace-patches.md)).

So the macOS failure is **the same family** as the Linux one, and **user-space-addressable**.

---

## Milestone 1b — Launcher Path

**Status:** CONFIRMED (run `20260714-152928`)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

### Confirmations

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack, `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll` / `hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe` all load. Only the **game child** crashes. This matches CodeWeavers' "launcher frame renders, then the app is force-quit."
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

> **Correction:** An earlier draft said "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see [docs/12](12-stage1-protector-fault.md) E1 (a `+relay` run to check).

### Root-Cause Lead: Image Relocation / Load Layout

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs even though `EndfieldBase.dll`'s runtime base changes** (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it is a **fixed absolute address the protector assumes is valid**, and it is unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module). `Endfield.exe` itself loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does *not* get its preferred base.
- **Hypothesis:** The VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation. This is a **more specific and more testable** target than "generic exception dispatch," and it may explain why we never reach the `KiUser*Dispatcher` stage dw-proton patches.
- **Reframed fix hypothesis:** The decisive experiment is now **Milestone 3 (Linux dw-proton)** — does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix. The dw-proton `KiUser*` int3 hack may be necessary only at a *later* stage we never reach here.

---

## Important Caveats

1. **Both runs used the same machine/CrossOver; neither had any dw-proton patch applied.** Hitting the protector loop on stock CrossOver is expected. What is not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (Milestone 3) and a patched-Wine test (Milestone 6).
2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. So while this is the dw-proton *problem class*, it is **not yet confirmed that the specific int3 hack is the exact fix** on CrossOver. Milestone 3 (Linux bisect) + a patched-Wine test (Milestone 6) will confirm.
3. The exact meaning of NtQueryInformationProcess class `0x0c` (350 hits) was not pinned down; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

---

## Practical Guide: Capturing Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing (this is why the user's first runs had empty `wine.log`).

> **Corrected 2026-09:** With `--debugmsg +process` the same plain redirect captures the trace lines, with or without `--wait-children`.

### Working Methods

The first method is baked into `scripts/01-capture-failure.sh`:

```bash

# Full log
