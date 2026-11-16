# Linux vs macOS Comparison

> **Section:** Project History · **Page:** `linux_vs_macos_comparison` · **Project:** Endfield_FineWine
>
> This page compares the **Linux failure** that the dw-proton patches fix against the **macOS failure** observed under CrossOver. It answers the key question: *Was there a log that prompted the dw-proton fix, and does that fix address our macOS crash?*
>
> **Verdict:** The dw-proton patches are **necessary-but-not-sufficient** for macOS. Our macOS blocker is an **earlier, macOS-specific failure** that no public Linux report shows and that dw-proton does not fix.

---

## Overview

Arknights: Endfield uses **ACE (Anti-Cheat Expert)**, Tencent's anti-cheat (a rebrand of TenProtect/"TP"). On Linux, dw-proton (Dawn Winery) makes the game launch with four Wine patches. On macOS through CrossOver, the game does not launch — CodeWeavers rates it *"Installs, Will Not Run."*

This document compares the two failure signatures using primary sources recovered in July 2026, including WineHQ bug reports, dw-proton issues, and GE-Proton issue #433. It establishes the **two-stage model** that drives the rest of the project's implementation roadmap.

> [!NOTE]
> **Status:** Research completed 2026-07-14. The macOS blocker is now understood to be a **protector exception-dispatch loop in `EndfieldBase.dll`** (VMProtect/TenProtect anti-tamper) that occurs *before* ACE loads — a user-space-fixable class of problem, not a kernel wall.

---

## The Log Samples That Prompted the Fix

Yes — the Linux failure logs exist and are well documented. The table below summarizes the three primary sources.

| Source | Date / Environment | The Linux Failure | Stage |
|--------|-------------------|-------------------|-------|
| **WineHQ bug 59411** | 2026-02-14, Ubuntu 25.04, wine-11.2-staging | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** | Endfield CN | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | — | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog `"driver error code (13-131104-257)"` | ACE init |

### Representative Log Excerpt (WineHQ bug 59411)

On Linux, the game gets **far** before failing:

```text
ntoskrnl:IoCreateDeviceSecure ... L"\Device\ACE-BASE"
...
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting
```

ACE's kernel driver actually loads (`\Device\ACE-BASE` is created), DXVK/Vulkan initializes on the GPU, and *then* a clean Wine "unimplemented function … aborting" occurs. These are exactly the failures dw-proton commit `b816be489` fixes:

- Its **ntoskrnl em-backports** include `PsGetProcessImageFileName` (the exact WineHQ 59411 blocker).
- Its **int3 `KiUser*Dispatcher` spoof** handles the tpshell Wine-detection stage.

---

## Our macOS Failure vs. the Linux Failure

The macOS failure is **different and earlier** than anything seen in the public Linux reports.

| | Linux (what dw-proton fixes) | **macOS (CrossOver 26 / 27)** |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\Device\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed — but not logged** (needs `+relay`; may well happen) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

> [!WARNING]
> **No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

### One-Line Trace Excerpt (macOS)

```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0xffffffffffffffff,0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840
```

---

## The Two-Stage Model

This is the key mental model for the project. Endfield's startup divides into two independent stages:

```mermaid
flowchart TD
    Start["Game Launch (Endfield.exe)"] --> Stage1["STAGE 1: Protector Self-Check<br/>tpshell / EndfieldBase.dll (VMProtect/TenProtect)"]
    
    Stage1 -->|Linux: PASSES| LinuxACE["STAGE 2: ACE Init<br/>ace-base.sys shim + KiUser* dispatcher detection + timing"]
    Stage1 -->|macOS: FAILS HERE| MacLoop["Execute-fault at 0x6CD268<br/>→ collided-unwind loop<br/>→ stack overflow<br/>← WE ARE STUCK HERE"]
    
    LinuxACE -->|Stock Wine: fails on missing ntoskrnl export /<br/>KiUser detection / timing| DwProton["dw-proton b816be489 fixes this"]
    LinuxACE -->|macOS: UNREACHED| MacUnreached["We never get here —<br/>blocked at Stage 1"]
    
    DwProton -->|ntoskrnl em-backports| Stage2Done["ACE reaches RUNNING<br/>game launches"]
    
    style Stage1 fill:#f96,stroke:#333
    style MacLoop fill:#f66,stroke:#333,color:#fff
    style MacUnreached fill:#ccc,stroke:#999
```

### How dw-proton Spans Both Stages

A second research pass revealed that dw-proton's patches actually touch **both** stages — a distinction that is easy to miss:

| Patch | Target | Stage |
|-------|--------|-------|
| **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) | `tpshell` = `EndfieldBase.dll` | **Stage 1** — our protector |
| **`ntoskrnl` em-backports** (`em-backports/0001–0017`) | ACE kernel shim | **Stage 2** — unreached on macOS |

So it is **no longer certain** that our blocker is "novel and unsolved." It may be:
1. The missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or
2. A genuinely macOS-specific residual (WineHQ Bug 45083 class).

Applying the int3 spoof discriminates between these — that is the plan in [docs/12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md).

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault / exception-trampoline scheme:

### Hypothesis 1: Rosetta 2 Translation (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta 2's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2: Wine-on-macOS Exception Delivery (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code. macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3: Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc). If the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. *(Note: Linux relocates too, so this is weaker than hypotheses 1 and 2.)*

> [!NOTE]
> These are deep, macOS-specific Wine/Rosetta issues. This is the **frontier of the project and the hard part**. It does *not* make the project impossible — it is a compatibility bug, not a kernel-anti-cheat wall — but it is unsolved and may be difficult.

---

## What This Means for the Plan

The roadmap ([docs/09-implementation-roadmap.md](../project-information/09-implementation-roadmap.md)) has been restructured around this finding:

1. **Stage 2 (dw-proton port)** is staged but **blocked behind Stage 1**. We still set up the build + patches now, because any Stage 1 fix also requires a rebuildable Wine.
2. **Stage 1 becomes the critical path.** It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction.
3. **Honest expectation:** Stage 1 may be **harder than the entire dw-proton port**. The next decisive, cheap-ish experiments are:
   - Get a custom Wine building and swapping cleanly (milestone 4).
   - Bisect whether it's the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes.

---

## Not Our Bug (Ruled Out)

`RyuConnor/Arknights_Endfield-Fix` (GitHub) is a **Windows-side PowerShell** workaround for a *different* access violation — a null-pointer crash in the Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup. It is **not** our `EndfieldBase.dll` game-process fault.

Noted in case the Qt backend variable ever becomes relevant to the launcher UI, but it does not address Stage 1.

---

## Sources

| Source | Link |
|--------|------|
| WineHQ bug 59411 (+ attachment 80378) | <https://bugs.winehq.org/show_bug.cgi?id=59411> |
| dwproton issue #30 | <https://dawn.wine/dawn-winery/dwproton/issues/30> |
| GE-Proton #433 | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| GamingOnLinux GE-Proton 10-31 | <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/> |
| Wine 5.