# Milestone 1 Results: The Actual Failure Signature

> **Status: ✅ Milestone 1 complete.** This was the observation the entire project roadmap was gated on. Captured on **2026-07-14** on real hardware (Apple M3). It supersedes the "unknown failure signature" caveat that earlier planning documents (the [implementation roadmap](implementation_roadmap), the [risk register](risks_unknowns_open_questions)) had to assume.
>
> **Historical note:** This page is part of the Project History archive. It records *how the blocker was first characterised*. The problem it describes was later solved — see [The Working Solution](working_solution) for the fix (the `0F 1F` NOP-skip) and [Stage 1 Protector Fault](stage1_protector_fault) for the full root-cause investigation.

---

## Overview

Before this milestone, nobody had captured what actually happens when *Arknights: Endfield* launches on stock CrossOver on Apple Silicon. The community consensus (and CodeWeavers' own rating of *"Installs, Will Not Run"*) treated it as an unsolvable anti-cheat wall.

Milestone 1 captured the real failure and produced a decisive verdict:

> **The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.**

This reclassified the problem as a **user-space-fixable class of issue**, squarely on the dw-proton path, and downgraded the project's top existential risk (a categorical ACE force-quit that no patch could satisfy).

---

## Test Setup

| | |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver** | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| **Wine arch** | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2**. This confirms the configuration where the dw-proton `#ifdef __x86_64__` int3 hack can compile. |
| **Bottle** | `Arknights Endfield`; `ProductName` already spoofed to **`Windows 11 Pro`** |
| **Game** | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| **Capture** | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` (a plain stderr redirect captures nothing — see [Capturing logs on CrossOver](#capturing-logs-on-crossover) below) |

---

## The Verdict

The failure is a **protector (VMProtect/TenProtect "tpshell") exception-dispatch loop inside `EndfieldBase.dll`**. It occurs **before ACE even loads**, which means:

- It is **not** a categorical ACE force-quit (the existential "kill signal" the roadmap feared).
- It is **not** a missing `ntoskrnl.exe` export abort.
- It **is** a user-space-fixable problem — the same *family* that dw-proton addresses on Linux.

---

## What Actually Happens (Direct `Endfield.exe` Launch)

The failure unfolds in six distinct stages:

1. **Modules load cleanly.** `Endfield.exe` and `EndfieldBase.dll` both load as `native`. **No ACE / `SGuard` / `gsp_core` module ever loads** — the failure precedes ACE bootstrap entirely.

2. **The protector runs anti-debug / environment probes.** `EndfieldBase.dll` (the VMProtect/TenProtect protected base) issues hundreds of `NtQueryInformationProcess` calls against handle `-1` (the current process):

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
   | `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
   | `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |
   | `0x24` / `0x25` | ProcessCookie / image info | few |

3. **Execution jumps to an invalid address.** The protector jumps to `0x6CD268` and tries to *execute* it, producing `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` — an **execute/DEP fault**, not a data read. `rip == 0x6CD268`, and the caller unwinds through `EndfieldBase.dll`.

4. **The protector's own SEH handler catches it — and re-enters itself.** The handler at `EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`) catches the fault, but under Wine's exception dispatch it **re-enters repeatedly**. The log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.

5. **The loop exhausts the stack.** This repeats **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.

6. **The process relaunches.** A fresh `Endfield.exe` pid appears (anti-tamper watchdog / re-exec behavior). No macOS `.ips` crash report is produced, because this is a *handled*-exception loop, not an unhandled crash.

### Trace excerpts

From `~/endfield-debug/20260714-152216/cxlog.txt`:

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

---

## Interpretation

This is the **VMProtect/TenProtect exception-based obfuscation and anti-tamper** in `EndfieldBase.dll` (the "tpshell" the dw-proton patch comments name) failing to survive Wine's exception-dispatch/unwind implementation.

Protectors like this deliberately trigger execute-faults and drive control flow through their SEH/VEH handlers. When Wine's `KiUserExceptionDispatcher` / unwinding doesn't match Windows semantics exactly, the handler collides and loops. This is precisely the **problem class dw-proton fixes** with its `KiUser*Dispatcher` int3 spoof and related patches (see [dw-proton ACE patches](dwproton_ace_patches)).

**Conclusion:** the macOS failure is the **same family** as the Linux one, and is **user-space-addressable**.

---

## Milestone 1b — The Launcher Path (Confirmed)

**Run `20260714-152928`.** The direct `Endfield.exe` launch was re-tested through the faithful path: `GRYPHLINK/Launcher.exe` → **Launch**.

**Result: the game process dies in the identical `EndfieldBase.dll` loop** — same execute-fault at the constant address `0x6CD268` → collided unwind → stack overflow — and **retried 4 times** (4 stack overflows, 1092 `c0000005`, 261k log lines).

This confirmed:

- **The launcher itself runs fine.** The full Qt5 / Qt5WebEngine / CEF stack loads — `CrashSight64.dll` (Tencent), `hgdownloadsdk.dll` / `hgeventlogsdk.dll`, `libcurl`, `Games.exe`, `QtWebEngineProcess.exe`. Only the **game child** crashes. This matches CodeWeavers' observation that "the launcher frame renders, then the app is force-quit."
- **Still no ACE module and no `ntoskrnl` unimplemented-function abort.** So the direct-launch failure was **not** a launch-method artifact — it is the real blocker.

> [!NOTE]
> **Correction to an earlier draft:** an earlier note claimed "no `GetProcAddress("KiUser*Dispatcher")`" was observed. That is **unverified** — these runs used `+loaddll,+seh,+ntoskrnl`, and `GetProcAddress` calls only appear under `+