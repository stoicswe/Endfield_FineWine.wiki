# Linux vs macOS Comparison — Endfield_FineWine

> **Project History** | **Last Updated:** 2026-07-14 | **Status:** Research Complete — Implementation Followed

---

## Overview

This document captures the critical log-sample comparison between the **Linux/dw-proton** failure that prompted the upstream fix and the **macOS/CrossOver** failure observed on Apple Silicon. The comparison revealed that the dw-proton patches are **necessary but not sufficient** for macOS — the macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## The Linux Failure (What dw-proton Fixes)

On Linux, Arknights: Endfield gets **far** into the launch sequence before failing. The game passes the protector stage, loads the ACE anti-cheat kernel driver, initializes DXVK/Vulkan on the GPU, and only then hits a clean Wine "unimplemented function" abort.

| Source | Failure Signature | Stage |
|--------|-------------------|-------|
| **WineHQ Bug 59411** (Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded, `\\Device\\ACE-BASE` created, DXVK up) |
| **dwproton Issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton Issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Key observation:** On Linux, the game reaches **ACE kernel driver loading** and **DXVK/Vulkan GPU initialization** before failing. The failures are clean, single-threaded "unimplemented function" aborts that gracefully enter `winedbg`.

---

## The macOS Failure (What We Actually Hit)

On macOS under CrossOver 26.3/27 (Apple Silicon, x86_64 Wine under Rosetta 2), the game dies **much earlier** — inside the VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`), **before ACE loads at all**.

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|--------|-------------------------|----------------------------|
| **Where it dies** | After protector runs, after ACE loads | **Before ACE loads** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` |
| **Exception behavior** | Single thread → winedbg | Protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (int3 hack intercepts this) | **Not observed** — but NOT logged (needs `+relay`) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. This is **CrossOver/macOS-x86_64-specific**.

---

## The Two-Stage Model (Key Mental Model)

```bash
STAGE 1  — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```bash

**Critical insight:** The dw-proton patch set actually **spans both stages**:
- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our Stage 1 protector**. It is therefore a **Stage 1 fix candidate** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **Stage 2** ACE kernel shim — unreached until Stage 1 clears.

---

## Why Stage 1 Passes on Linux but Fails on macOS (Hypotheses)

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

### Leading Hypotheses

| # | Hypothesis | Rationale |
|---|------------|-----------|
| **1** | **Rosetta 2 translation of the protector's exception-based / self-modifying code** | VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. |
| **2** | **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals** | The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. |
| **3** | **Preferred-base contention specific to CrossOver's macOS address space** | `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. |

> **Note:** Hypothesis 3 is weaker because Linux relocates too.

---

## What This Means for the Implementation Plan

### Stage 2 (dw-proton port) is Staged but Blocked

We still set up the build + patches now, because any Stage 1 fix also requires a rebuildable Wine.

### Stage 1 Becomes the Critical Path

It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction.

### Honest Expectation

Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are:
1. **Get a custom Wine building and swapping cleanly** (toolchain proof)
2. **Bisect whether it's the exception-delivery path or Rosetta** by testing targeted Wine exception/unwind changes

---

## Ruled Out: Not Our Bug

- **`RyuConnor/Arknights_Endfield-Fix`** (GitHub) — a **Windows-side PowerShell** workaround for a *different* access violation (null-pointer crash in Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup). It is **not** our `EndfieldBase.dll` game-process fault.

---

## Sources

| Source | Link |
|--------|------|
| WineHQ Bug 59411 (+ attachment 80378) | <https://bugs.winehq.org/show_bug.cgi?id=59411> |
| dwproton Issue #30 | <https://dawn.wine/dawn-winery/dwproton/issues/30> |
| GE-Proton Issue #433 | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| GamingOnLinux GE-Proton 10-31 | <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/> |
| Wine 5.10 "collided unwind" changelog | <https://www.winehq.org/announce/5.10> |
| TenProtect detection notes | <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md> |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage 1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause |
| [13-working-solution.md](13-working-solution.md) | The complete working solution (Rosetta fixes + dw-proton patches) |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Ranked risk register and contradictions between sources |

---

## Navigation

- **← Previous:** [10-milestone-1-results.md](10-milestone-1-results.md) — Captured failure signature
- **→ Next:** [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — Stage 1 protector fault investigation
- **↑ Up:** [Project History Index](../README.md#project-history--research-phase-archive)

---

*This document is part of the Endfield_FineWine engineering write-ups, preserved as the record of how the project was de-risked. Several claims are superseded by [13-working-solution.md](13-working-solution.md).*
