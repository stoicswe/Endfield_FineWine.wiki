# Linux vs macOS Comparison — Endfield_FineWine Project History

> **Status:** Historical research document (2026-07-14). This comparison was the key evidence that restructured the project roadmap. The working solution is documented in [13-working-solution.md](13-working-solution.md).

---

## Executive Summary

This document answers the critical question: **Was there a log that prompted the dw-proton fix, and does that fix address OUR macOS crash?**

**Verdict:** The dw-proton patches are **necessary-but-not-sufficient** — our macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## The Linux Failure (What dw-proton Fixes)

On Linux, Endfield gets **far** into the launch sequence before failing. The dw-proton commit `b816be489` ("4 misc patches imported from upstream wine") addresses these specific failures:

| Source | Failure Signature | Stage |
|--------|-------------------|-------|
| **WineHQ Bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton Issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton Issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Key observation:** On Linux, the game gets **past the protector and past ACE driver load** (`\\Device\\ACE-BASE` created, DXVK/Vulkan initializing on GPU) before hitting a **clean** Wine "unimplemented function … aborting" — a graceful missing-export relay abort → winedbg.

The dw-proton patches fix exactly this:
- **ntoskrnl.exe em-backports** include `PsGetProcessImageFileName` (the exact WineHQ 59411 blocker)
- **int3 KiUser*Dispatcher spoof** handles the tpshell Wine-detection stage
- **NtDelayExecution QPC reimplementation** addresses timing sensitivity

---

## Our macOS Failure (A Different, Earlier Fault)

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|--------|-------------------------|----------------------------|
| **Where it dies** | After protector runs, after ACE loads | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (what int3 hack intercepts) | **Not observed** — but NOT logged (needs `+relay`; may well happen) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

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

**Critical insight:** The dw-proton set actually **spans both stages**:
- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

---

## Why Stage 1 Passes on Linux but Fails on macOS (Hypotheses)

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

### Hypothesis 1: Rosetta 2 Translation of Exception-Based Code (Leading)

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### Hypothesis 2: Wine-on-macOS Exception Delivery (Leading)

The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### Hypothesis 3: Preferred-Base Contention (Weaker)

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. **But Linux relocates too.**

---

## Prior Art: WineHQ Bug 45083

A near-exact, documented-but-UNFIXED analog exists:

- **WineHQ Bug 45083** — A VMProtect-3.x 64-bit app (MetaTrader 5) that **runs fine on Linux Wine but faults on macOS Wine** with the **identical exception family**: recursive `c0000005` + `RtlUnwindEx` + "setup_exception stack overflow."
- Status: **NEW**, empty "Fixed by" field
- Analyst conclusion: *"incompatibility of the software protection scheme with Wine on macOS."*

This confirms our fault is a **known class** (VMProtect exception recursion under Wine-on-macOS), genuinely macOS-specific, and **never solved publicly**.

---

## What This Means for the Project

### Stage 2 (dw-proton port) is Staged but Blocked

We still set up the build + patches now, because any stage-1 fix also requires a rebuildable Wine.

### Stage 1 Becomes the Critical Path

It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction.

### Honest Expectation

Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are:

1. **Get a custom Wine building and swapping cleanly** (milestone 4)
2. **Bisect whether it's the exception-delivery path or Rosetta** by testing targeted Wine exception/unwind changes

---

## Ruled Out: Not Our Bug

- **`RyuConnor/Arknights_Endfield-Fix`** (GitHub) — A Windows-side PowerShell workaround for a *different* access violation (null-pointer crash in Qt launcher `PlatformProcess.exe`), fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup. **Not** our `EndfieldBase.dll` game-process fault.

---

## Sources

| Source | Link |
|--------|------|
| WineHQ Bug 59411 (+ attachment 80378) | <https://bugs.winehq.org/show_bug.cgi?id=59411> |
| dwproton Issue #30 | <https://dawn.wine/dawn-winery/dwproton/issues/30> |
| GE-Proton #433 | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| GamingOnLinux GE-Proton 10-31 | <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/> |
| Wine 5.10 "collided unwind" changelog | <https://www.winehq.org/announce/5.10> |
| TenProtect detection rules | <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md> |
| WineHQ Bug 45083 | <https://bugs.winehq.org/show_bug.cgi?id=45083> |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [13-working-solution.md](13-working-solution.md) | ✅ The working solution — two Rosetta fixes, full patch set, deploy, and graphics/rpath lessons |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP) |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan |

---

## Navigation

- **← Previous:** [10-milestone-1-results.md](10-milestone-1-results.md) — The actual failure signature
- **→ Next:** [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — Stage-1 protector fault investigation
- **↑ Up:** [Project History Index](README.md#project-history--research-phase-archive)
