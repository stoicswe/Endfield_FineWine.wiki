# Linux vs macOS Execution Comparison

> **Project History — Research Archive**
>
> This page records the log-sample comparison that answered the project's central question: *was there a Linux log that prompted the dw-proton fix, and does that same fix address the macOS crash?* It was researched on 2026-07-14 from primary sources, including a recovery of WineHQ's anti-bot-walled bug report and its attached log.
>
> **Verdict:** the dw-proton patches are **necessary but not sufficient**. The macOS blocker is an *earlier*, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## Overview

When this project began, the working assumption was that Arknights: Endfield failed on macOS for the same reason it failed on stock Linux Wine — a missing `ntoskrnl.exe` export or an ACE environment probe — and that porting the Linux **dw-proton** patch set would be enough.

This page tests that assumption by putting the Linux failure logs and the macOS failure log side by side. The conclusion reshaped the entire roadmap: the project had to solve a **stage-1 protector fault** before the dw-proton **stage-2** patches could even be reached.

| Question | Answer |
|---|---|
| Do Linux failure logs exist? | **Yes** — three primary sources, all showing a clean `unimplemented function … aborting` after ACE loads. |
| Does the macOS failure match them? | **No** — macOS dies *before* ACE loads, inside the `EndfieldBase.dll` protector, with an execute-fault loop. |
| Are the dw-proton patches still needed? | **Yes** — but only *after* the macOS-specific stage-1 fault is cleared. |
| Is the macOS fault unsolved elsewhere? | **Yes** — no public Linux/Proton report shows this signature. |

---

## Background: the two platforms

Before comparing failures, it helps to know what each platform is actually running.

### Linux (the known-good reference)

On Linux, Endfield runs under **Proton** — Valve's Wine-based compatibility layer — and specifically under **dw-proton** (Dawn Winery), a Proton fork aimed at gacha games. dw-proton carries a set of Wine patches that make ACE (Tencent's Anti-Cheat Expert) initialise under Wine.

The relevant patch set is commit `b816be489049a10453b470c6a12dcf552ea41773`, described by GE-Proton's maintainer as *"4 misc patches imported from upstream wine."* For a full patch-level inventory, see [02 — The dw-proton ACE patches](02-dwproton-ace-patches.md).

### macOS (the target)

On macOS, Endfield runs under **CrossOver** (CodeWeavers' commercial Wine distribution). On Apple Silicon, CrossOver's Wine is an **x86_64 build translated by Rosetta 2** to ARM64, with a `win32on64` scheme for 32-bit code, a Metal graphics stack, and Mach-based synchronisation (MSync).

Every one of those extra layers is surface area the Linux fix never had to survive. For the architecture, see [03 — CrossOver's Wine on macOS](03-crossover-wine-architecture.md).

---

## The Linux failure logs

Three primary sources document how Endfield fails on stock (unpatched) Linux Wine. All three show the **same class of failure**: a clean, single-threaded `unimplemented function … aborting` that drops into `winedbg`.

### WineHQ bug 59411

Reported 2026-02-14 on Ubuntu 25.04 with `wine-11.2-staging`:

```text
wine: Call from 00006FFFFFBFD887 to unimplemented function
      ntoskrnl.exe.PsGetProcessImageFileName, aborting
```

The attached log is the most informative of the three. It shows the game getting **far**:

- ACE's kernel driver actually loads — `ntoskrnl:IoCreateDeviceSecure … L"\Device\ACE-BASE"`.
- DXVK/Vulkan initialises on the GPU.
- *Then* the clean missing-export abort fires.

This is a **late-stage** failure: the protector has already run, ACE has already loaded, and the graphics stack is up.

### dw-proton issue #30

Reported against the Endfield CN client:

```text
wine: Call from 00006FFFFFBFD917 to unimplemented function
      ntoskrnl.exe.PsGetProcessExitStatus, aborting
```

Also a late-stage failure. Notably, dw-proton's maintainer later observed that this particular abort was *"not really related"* to the launch blocker — it is a residual, not the wall.

### GE-Proton issue #433

The report that identified the fix:

```text
wine: Call from 00006FFFFFC0D1F7 to unimplemented function
      msimg32.dll.AlphaBlend, aborting
```

…accompanied by ACE's own dialog: *"driver error code (13-131104-257)"*. This is an **ACE-init** failure — earlier than the other two, but still after the protector has run.

### What these logs establish

All three Linux failures share a shape:

1. The **protector runs successfully**.
2. **ACE loads** (or begins to).
3. A **single, clean abort** fires on a missing export.
4. Wine drops into `winedbg` — a graceful, debuggable stop.

These are exactly the failures dw-proton's commit `b816be489` fixes:

- Its `ntoskrnl` **em-backports include `PsGetProcessImageFileName`** — the exact WineHQ 59411 blocker.
- Its **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage.
- Its **`NtDelayExecution` QPC** patch handles ACE's timing sensitivity.

---

## The macOS failure

The macOS failure was captured on real hardware — an Apple M3 running macOS 26.5.2 with CrossOver 26.3.0 and 27.0 Preview. The full capture is documented in [10 — Milestone 1 results](10-milestone-1-results.md); the summary is here.

### The captured signature

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d ...
```

### What is happening

1. `Endfield.exe` and `EndfieldBase.dll` load fine.
2. **No ACE module ever loads** — no `ACE-Base64.dll`, no `ACE-Service64.exe`, no `\Device\ACE-BASE`.
3. `EndfieldBase.dll` — the VMProtect/TenProtect "tpshell" protector — runs heavy anti-debug probing via `NtQueryInformationProcess`.
4. Execution jumps to the constant address `0x6CD268` and tries to execute it → `EXCEPTION_ACCESS_VIOLATION` with `info[0]=8` (an **execute** fault).
5. The protector's own SEH handler catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — `detected collided unwind`.
6. This loops **273 times** until `virtual_setup_exception stack overflow` kills the thread.
7. The process then **relaunches** — anti-tamper watchdog behaviour.

The fault target `0x6CD268` is **constant across all runs**, even though `EndfieldBase.dll`'s runtime base changes each time. It is a fixed absolute address the protector assumes is valid — and it is unmapped on Wine.

---

## Side-by-side comparison

| | Linux (what dw-proton fixes) | macOS (CrossOver 26/27) |
|---|---|---|
| **Where it dies** | *After* the protector runs and *after* ACE loads (`\Device\ACE-BASE` created, DXVK up) | *Before* ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows the macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no stack-overflow loop. It is CrossOver/macOS-x86_64-specific.

---

## The two-stage model

The comparison produced the mental model that drove the rest of the project. The failure is not one wall but two, stacked:

```mermaid
flowchart TD
    Start["Game launches"] --> Stage1{"STAGE 1<br/>Protector self-check<br/>(tpshell / EndfieldBase.dll)"}
    Stage1 -->|Linux: PASSES| Stage2{"STAGE 2<br/>ACE init<br/>(ace-base.sys shim,<br/>KiUser* dispatcher, timing)"}
    Stage1 -->|macOS: FAILS HERE| Fault["Execute-fault at 0x6CD268<br/>→ collided-unwind loop<br/>→ stack overflow"]
    Stage2 -->|Linux stock: FAILS<br/>missing ntoskrnl export| DwProton["dw-proton b816be489 fixes this"]
    Stage2 -->|Linux dw-proton: PASSES| Play["Game runs"]
    Fault --> Stuck["WE ARE STUCK HERE<br/>Not fixed by dw-proton"]
```

### Stage 1 — protector self-check

The VMProtect/TenProtect "tpshell" layer in `EndfieldBase.dll` runs **before** ACE. It deliberately triggers execute-faults and drives control flow through its SEH/VEH handlers.

- **On Linux:** it passes. The relocated protector executes its exception-based control flow correctly and proceeds to ACE init.
- **On macOS:** it fails. The execute-fault at `0x6CD268` collides with Wine's unwind and loops until the stack overflows.

### Stage 2 — ACE init

ACE's kernel-driver shim, its `KiUser*Dispatcher` detection, and its timing checks.

- **On Linux (stock Wine):** it fails on a missing `ntoskrnl` export, the `KiUser*` detection, or timing. **This is what dw-proton `b816be489` fixes.**
- **On macOS:** **unreached** — we never get here.

### The key insight

The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = the stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

So it is **no longer certain** the macOS blocker is "novel and unsolved." It may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual. Applying the int3 spoof discriminates between the two — that was the plan in [12 — Stage 1: the protector fault](12-stage1-protector-fault.md).

---

## Why does stage 1 pass on Linux but fail on macOS?

Both platforms relocate the protector into the `0x6FFFxxxx` region — Linux abort callers sit at `0x6FFFFFBFD887` and similar, and macOS's `EndfieldBase.dll` lands at `0x6FFFEE950000`. So **"it got relocated" is not the differentiator**; Linux relocates it too and the protector still runs.

Three macOS-specific factors could break the protector's execute-fault/exception-trampoline scheme:

### 1. Rosetta 2 translation of self-modifying code *(leading hypothesis)*

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### 2. Wine-on-macOS exception delivery *(leading hypothesis)*

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### 3. Preferred-base contention *(weaker)*

`EndfieldBase.dll` has preferred base `0x180000000` and is never granted it under CrossOver. If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. This is weaker because Linux relocates too.

> These are deep, macOS-specific Wine/Rosetta issues. **This is the frontier of the project and the hard part.** It does *not* make the project impossible — it is a compatibility bug, not a kernel-anti-cheat wall — but it is unsolved and may be difficult.

---

## What this means for the project

### Stage 2 is staged but blocked

The dw-proton port is prepared in [`patches/x64/stage2-dwproton/`](../patches/) — but it can only be applied *after* stage 1 is cleared, since the game never reaches the ACE stage today.

### Stage 1 becomes the critical path

Stage 1 needs a custom Wine