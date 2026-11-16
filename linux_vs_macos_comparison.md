# Linux vs macOS Comparison — Endfield_FineWine

> **Section:** Project History · **Status:** Research record · **Relevance:** Explains why the dw-proton fixes that work on Linux were not sufficient for macOS, and defines the two-stage failure model that guided the entire porting effort.

This page documents the direct comparison between the **Linux failure** (which dw-proton fixes) and the **macOS failure** (which we encountered on CrossOver). It is the foundational analysis that established the two-stage mental model used throughout this project: **Stage 1** (protector self-check) and **Stage 2** (ACE anti-cheat initialization).

---

## TL;DR

| | Linux (what dw-proton fixes) | macOS (CrossOver 26/27) |
|---|---|---|
| **Where it dies** | After the protector runs and after ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `collided unwind` ×273 → `stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | Not observed — but not logged (needs `+relay`) |
| **`unimplemented function` abort** | Yes (the whole failure) | Never emitted |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | N/A — we die before any ntoskrnl call |

**No public Linux/Proton report shows our macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

---

## The Two-Stage Model (Key Mental Model)

This is the central framework for understanding the Endfield compatibility problem:

```mermaid
flowchart TD
    Start["Game Launch"] --> Stage1{"STAGE 1:\nProtector Self-Check\n(tpshell / EndfieldBase.dll)"}
    Stage1 -->|Linux: PASSES| Stage2{"STAGE 2:\nACE Init\n(ace-base.sys shim + dispatcher detection)"}
    Stage1 -->|macOS: FAILS HERE| Fail1["Execute-fault at 0x6CD268\n→ collided-unwind loop\n→ stack overflow\n← WE ARE STUCK HERE"]
    Stage2 -->|Linux: fails on stock Wine| DwProton["dw-proton b816be489 fixes:\n• int3 KiUser*Dispatcher spoof\n• ntoskrnl em-backports\n• NtDelayExecution QPC timing"]
    Stage2 -->|macOS: UNREACHED| Fail2["Never reached on macOS\nuntil Stage 1 clears"]
```

### Stage 1 — Protector Self-Check (`EndfieldBase.dll` / tpshell)

The game's protected base library (`EndfieldBase.dll`, VMProtect/TenProtect "tpshell") runs anti-debug and environment probes, then drives control flow through its own SEH/VEH exception handlers.

- **On Linux:** The relocated protector executes its exception-based control flow correctly and proceeds to ACE initialization.
- **On macOS:** An execute-fault at the constant unmapped address `0x6CD268` triggers a collided-unwind loop that exhausts the stack and aborts the process.

### Stage 2 — ACE Initialization (`ACE-BASE.sys` shim + dispatcher detection)

Once Stage 1 passes, the Anti-Cheat Expert (ACE) user-mode component initializes and attempts to communicate with its kernel driver through Wine's `ntoskrnl.exe` emulation layer.

- **On Linux:** Stock Wine fails here due to missing `ntoskrnl.exe` exports, dispatcher probes, and timing sensitivity. This is exactly what dw-proton commit `b816be489` fixes.
- **On macOS:** Unreached until Stage 1 is cleared.

> **Bottom line:** The dw-proton set spans both stages. The int3 `KiUser*Dispatcher` spoof targets tpshell (`EndfieldBase.dll` = our Stage 1 protector), making it a Stage 1 fix candidate. The `ntoskrnl` em-backports target Stage 2, which remains unreached on macOS until Stage 1 is solved.

---

## Linux Failure Samples That Prompted the dw-proton Fix

These are the documented Linux failures that the dw-proton patches address. They exist in public bug trackers and issue trackers:

| Source | Date | Environment | The Linux Failure | Stage |
|---|---|---|---|---|
| **WineHQ bug 59411** | 2026-02-14 | Ubuntu 25.04, wine-11.2-staging | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** | — | Endfield CN | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | — | — | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

### What the Linux logs show

On Linux, the game gets **far**:

1. ACE's kernel driver actually loads (`ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`)
2. DXVK/Vulkan initializes on the GPU
3. Only *then* does a **clean** Wine "unimplemented function … aborting" occur (a graceful missing-export relay abort → winedbg)

These are the failures dw-proton commit `b816be489` fixes:
- Its **ntoskrnl em-backports** include `PsGetProcessImageFileName` (the exact WineHQ 59411 blocker)
- Its **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage

---

## Our macOS Failure (Detailed)

Captured on Apple M3 / macOS 26.5.2 with CrossOver 26.3.0 and 27.0 Preview, running an x86_64 Wine build under Rosetta 2.

### The Exception Sequence

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` runs heavy anti-debug/environment probing via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

   | Class | Meaning | Hits |
   |---|---|---|
   | `0x07` | ProcessDebugPort (anti-debug) | 21 |
   | `0x1a` | ProcessWow64Information (arch/env detection) | 71 |
   | `0x22` | ProcessExecuteFlags (DEP state) | 137 |
   | `0x0c` | (debug/priority-related) | 350 |
   | `0x24`/`0x25` | ProcessCookie / image info | few |

3. Execution jumps to an invalid address `0x6CD268` and tries to execute it → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an execute/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.
4. The protector's own SEH handler at `EndfieldBase.dll+0x4b02d0` catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on one thread until `err:virtual:virtual_setup_exception stack overflow` — the thread dies from stack exhaustion.
6. The process then **relaunches** (a fresh `Endfield.exe` pid appears in the macOS log) — anti-tamper watchdog/re-exec behavior. No macOS `.ips` crash report is produced.

### One-Line Trace Excerpts

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```

### Launcher Path Confirmation (Milestone 1b)

Running through `GRYPHLINK/Launcher.exe` and clicking **Launch** produced the **identical** `EndfieldBase.dll` loop — same execute-fault at the constant address `0x6CD268` → collided unwind → stack overflow — retried 4 times (4 stack overflows, 1092 `c0000005`, 261k log lines).

- The launcher itself runs fine (full Qt5/QtWebEngine/CEF stack loads). Only the **game child** crashes.
- Still no ACE module and no `ntoskrnl` unimplemented-function abort.

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### Hypothesis 1 — Rosetta 2 Translation (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta 2's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2 — Wine-on-macOS Exception Delivery (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3 — Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. (Note: Linux relocates too, so this is weaker than hypotheses 1 and 2.)

---

## What This Means for the Project Plan

### Stage 2 (dw-proton port) is staged but blocked

The dw-proton patches are prepared and staged, but they cannot help until Stage 1 is cleared. We still set up the build + swap pipeline early because any Stage 1 fix also requires a rebuildable, instrumentable Wine.

### Stage 1 becomes the critical path

Stage 1 needs a custom Wine we can instrument and patch:
- Test exception-handling behavior
- Test image-base changes
- Test Rosetta interaction

See the implementation roadmap ([09-implementation-roadmap.md](../project-information/09-implementation-roadmap.md)) and the Stage 1 investigation ([12-stage1-protector-fault