# Milestone 1 Results: The Actual Failure Signature

## Overview

**Status:** ✅ **Milestone 1 DONE** — This is the observation the whole roadmap was gated on. Captured 2026-07-14 on real hardware (Apple M3, macOS 26.5.2, CrossOver 26.3.0/27.0 Preview).

**The Blocker:** The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall.

**Key Takeaway:** The blocker is **not** a missing `ntoskrnl.exe` function and **not** a categorical ACE force-quit. It is a VMProtect/TenProtect anti-tamper exception-handling loop that occurs in user space before ACE even initializes.

---

## 1. The Verdict

| Aspect | Finding |
|--------|---------|
| **Blocker Type** | Protector exception-dispatch loop (VMProtect/TenProtect "tpshell") |
| **When It Fails** | Before ACE loads — inside `EndfieldBase.dll` |
| **Failure Type** | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → collided-unwind loop ×273 → `virtual_setup_exception stack overflow` |
| **ACE Involvement** | None — ACE never gets a chance to load |
| **Fix Category** | User-space-fixable (Rosetta 2 / Wine exception dispatch) |

> **Risk #1 (ACE categorical force-quit) is downgraded.** The actual failure captured on M3/CrossOver 26/27 is an exception-dispatch loop, not a kernel-driver wall.

---

## 2. Setup

| Component | Details |
|-----------|---------|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2** ✅ |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **Windows 11 Pro** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` |

**Record for later milestones:**
- CrossOver version, Wine base version, wine binary arch (x86_64 vs arm64), macOS version
- These feed every later decision (esp. risks #2 and #3 in [08](08-risks-unknowns-open-questions.md))

---

## 3. What Actually Happens (Direct `Endfield.exe` Launch)

### 3.1 Execution Flow

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:
  - `0x07` — **ProcessDebugPort** (anti-debug): **21** hits
  - `0x1a` — **ProcessWow64Information** (arch/env detection): **71** hits
  - `0x22` — **ProcessExecuteFlags** (DEP state): **137** hits
  - `0x0c` — (debug/priority-related): **350** hits
  - `0x24`/`0x25` — ProcessCookie / image info: few hits
3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION` (c0000005) with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.
4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog / re-exec behavior. No macOS `.ips` crash report is produced (it's a handled-exception loop, not an unhandled crash).

### 3.2 One-Line Trace Excerpts (from `~/endfield-debug/20260714-152216/cxlog.txt`)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```javascript

### 3.3 Launcher Path (CONFIRMED, run `20260714-152928`)

Ran through `GRYPHLINK/Launcher.exe` and clicked **Launch**. Result: **the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the **constant** address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

- **The launcher itself runs fine.** Full Qt5 / Qt5WebEngine / CEF stack loads. Only the **game child** crashes.
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-`Endfield.exe` failure was **not** a launch-method artifact — it is the real blocker.

> ⚠️ **Correction:** an earlier draft said "no `GetProcAddress("KiUser*Dispatcher")`." That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+relay`. tpshell may well resolve those dispatchers; see [12](12-stage1-protector-fault.md) E1 (a `+relay` run to check).

### 3.4 New Root-Cause Lead: Image Relocation / Load Layout

- `EndfieldBase.dll` has **preferred base `0x180000000`** and **Wine relocates it** every run (`relocating EndfieldBase.dll dynamic base 180000000 -> 6fffee950000`). That region is contended — Wine's own `ntoskrnl.exe` PE also has preferred base `0x180000000` and gets relocated too (`-> 6fffff710000`).
- The fault target `0x6CD268` is **constant across all runs** even though `EndfieldBase.dll`'s runtime base changes (`0x6ffffc060000` → `0x6fffef0…` → `0x6fffee950000`). So `0x6CD268` is **not** `EndfieldBase_base + offset` — it's a **fixed absolute address the protector assumes is valid**, and it's unmapped on Wine (the unwind shows `base 0 rip 6cd268` = no module).
- `Endfield.exe` itself loads at its preferred `0x140000000` (not relocated); `EndfieldBase.dll` does **not** get its preferred base.

**Hypothesis:** the VMProtect/tpshell layer makes an absolute jump/allocation that is valid on Windows (where `EndfieldBase.dll` loads at `0x180000000` and/or a low region is available) but points to unmapped memory on Wine's win32on64 address-space layout after relocation. This is a **more specific and more testable** target than "generic exception dispatch."

> **This reframes the fix hypothesis:** the decisive experiment is now **milestone 3 (Linux dw-proton)** — does the *same* `EndfieldBase.dll` fault at `0x6CD268` on working Linux, or sail past? If it sails past, diff Wine's relocation / address-space / exception-dispatch handling between the two to pinpoint the fix.

---

## 4. Important Caveats

1. **Both runs used the same machine/CrossOver; neither had any dw-proton patch applied.** Hitting the protector loop on *stock* CrossOver is expected. What's not yet known is whether the dw-proton patch set (or a relocation fix) clears `0x6CD268` — that requires the Linux baseline (milestone 3) and a patched-Wine test (milestone 6).

2. **We did NOT observe `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")`** — the exact call dw-proton's int3 hack intercepts (0 hits). Either the direct launch faults before that stage, or CrossOver's Wine reaches the protector's exception machinery by a different route than Proton. So while this is the dw-proton *problem class*, it's **not yet confirmed that the specific int3 hack is the exact fix** on CrossOver. Milestone 3 (Linux bisect) + a patched-Wine test (milestone 6) will confirm.

3. **The exact meaning of NtQueryInformationProcess class `0x0c` (350 hits) wasn't pinned down**; `0x07`/`0x1a`/`0x22` are the load-bearing, confirmed ones.

4. **Rosetta 2 translation of the protector's exception-based / self-modifying code** may produce the bad `0x6CD268` target where native x86_64 Linux does not. This is a **leading hypothesis** for why stage 1 passes on Linux but fails on macOS.

5. **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals.** The `collided unwind` loop is generic Wine ntdll unwind code; macOS' exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. Another **leading hypothesis**.

6. **Preferred-base contention specific to CrossOver's macOS address space.** `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS' particular relocation could break it where Linux' doesn't. **Weaker hypothesis** — Linux relocates too and the protector still runs.

---

## 5. Practical Finding: How to Capture Logs on CrossOver

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. That, not the wrapper's forking, is why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing (this is why the user's first runs had empty `wine.log`).

**Working methods** (baked into `scripts/01-capture-failure.sh`):

```bash

# Full log: the wrapper's own log + CrossOver
