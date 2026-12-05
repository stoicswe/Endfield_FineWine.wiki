# Linux vs. macOS Failure Comparison: Endfield_FineWine Project History

## Page: Project History > linux_vs_macos_comparison

> **Status:** ✅ Completed (2026-07-14). This is the observation the whole roadmap was gated on. Supersedes the "unknown failure signature" caveat in earlier docs.

---

## Executive Summary

This document captures the **actual failure signature** of Arknights: Endfield on stock CrossOver/macOS, researched on 2026-07-14. The key finding is that the blocker is a **protector (VMProtect/TenProtect) exception-dispatch loop** occurring **before** ACE loads — a user-space-fixable class, not a kernel-driver wall.

**Verdict:** The dw-proton patches are **necessary but not sufficient** for macOS. Our macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.

---

## 1. Linux Failure vs. macOS Failure: The Log-Sample Comparison

### 1.1 Linux Failure Samples (What dw-proton fixes)

| Source | The Linux failure | Stage |
|--------|-------------------|-------|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**On Linux the game gets far:** WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`), **DXVK/Vulkan initializing on the GPU**, and only *then* a **clean** Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg). These are the failures dw-proton's commit `b816be489` fixes: its ntoskrnl **em-backports include `PsGetProcessImageFileName`** (the exact 59411 blocker), and its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage.

### 1.2 Our macOS Failure (CrossOver 26/27)

| | Linux (what dw-proton fixes) | **Our macOS (CrossOver 26/27)** |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen — see [12](12-stage1-protector-fault.md)) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

### 1.3 The Two-Stage Model (The Key Mental Model)

```mermaid
flowchart TD
    STAGE1["STAGE 1 — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)"]
    STAGE2["STAGE 2 — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)"]
    
    STAGE1 -->|PASSES| STAGE2
    STAGE1 -->|FAILS HERE| "STUCK"
    
    style STAGE1 fill:#ffdddd,stroke:#ff0000
    style STAGE2 fill:#ddffdd,stroke:#00aa00
```

**So:** The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *our* fix. See [docs/12](12-stage1-protector-fault.md) (updated: the mechanism is now understood, with a near-exact prior-art analog in WineHQ Bug 45083, and the int3 spoof is the #1 experiment).
- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

### 1.4 Why Stage 1 Passes on Linux but Fails on macOS (Hypotheses)

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs. The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

1. **Rosetta 2 translation of the protector's exception-based / self-modifying code.** VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. *[leading hypothesis]*
2. **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals.** The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS' exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux' signal path recovers. *[leading hypothesis]*
3. **Preferred-base contention specific to CrossOver's macOS address space.** `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS' particular relocation could break it where Linux' doesn't. *[weaker — Linux relocates too]*

These are deep, macOS-specific Wine/Rosetta issues. **This is the frontier of the project and the hard part.** It does *not* make the project impossible (it's a compatibility bug, not a kernel-anti-cheat wall — risk #1 stays downgraded), but it is unsolved and may be difficult.

### 1.5 What This Means for the Plan

- **Stage 2 (dw-proton port) is staged but blocked** behind stage 1. We still set up the build + patches now, because any stage-1 fix also requires a rebuildable Wine.
- **Stage 1 becomes the critical path.** It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction. See [docs/09](09-implementation-roadmap.md) (restructured) and [docs/12-stage1-protector-fault.md](12-stage1-protector-fault.md).
- **Honest expectation:** Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are (a) get a custom Wine building and swapping cleanly (milestone 4), then (b) bisect whether it's the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes.

### 1.6 Not Our Bug (Ruled Out)

`RyuConnor/Arknights_Endfield-Fix` (GitHub) is a **Windows-side PowerShell** workaround for a *different* access violation — a null-pointer crash in the Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup. It is **not** our `EndfieldBase.dll` game-process fault. (Noted in case the Qt backend variable ever becomes relevant to the launcher UI, but it does not address stage 1.)

### 1.7 Sources

- WineHQ bug 59411 (+ attachment 80378) — <https://bugs.winehq.org/show_bug.cgi?id=59411>
- dwproton issue #30 — <https://dawn.wine/dawn-winery/dwproton/issues/30>
- GE-Proton #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- GamingOnLinux GE-Proton 10-31 — <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/>
- Wine 5.10 "collided unwind" changelog — <https://www.winehq.org/announce/5.10>
- TenProtect detection notes — <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md>

---

## 2. The Actual Failure Signature (Captured 2026-07-14)

### 2.1 Setup

| Parameter | Value |
|-----------|-------|
| Hardware | Apple **M3**, macOS **26.5.2** (arm64) |
| CrossOver | **26.3.0** (release) and **27.0 Preview** (`cxpreview-20260702-rc1`) — both tested |
| Wine arch | **x86_64** (`wineserver` is `Mach-O x86_64`) → runs under **Rosetta 2**. ✅ confirms the config where the dw-proton `#ifdef __x86_64__` int3 hack compiles |
| Bottle | `Arknights Endfield`; `ProductName` already spoofed to **`Windows 11 Pro`** |
| Game | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` (loads at `0x140000000`), plus `EndfieldBase.dll` (loads at `0x6FFFFC060000`) |
| Capture | `CX_LOG` + `--wait-children` via `scripts/01-capture-failure.sh` (a plain stderr redirect captures nothing — CrossOver's `bin/wine` is a Perl wrapper that detaches; see below) |

### 2.2 The Verdict

**The blocker is a protector (anti-tamper) exception-handling loop, NOT a kernel-driver wall and NOT a missing `ntoskrnl` function.** This is a **user-space-fixable class of problem** and is squarely on the dw-proton path. Risk #1 (categorical ACE force-quit) is **downgraded** by this evidence.

### 2.3 What Actually Happens (Direct `Endfield.exe` Launch)

1. `Endfield.exe` and `EndfieldBase.dll` load fine (both `native`). **No ACE/`SGuard`/`gsp_core` module ever loads** — the failure precedes ACE bootstrap.
2. `EndfieldBase.dll` (the game's protected/anti-tamper base — VMProtect/TenProtect "tpshell") runs heavy **anti-debug / environment probing** via `NtQueryInformationProcess` (handle `-1`), hundreds of calls:

| Class | Meaning | Hits |
|-------|---------|------|
| `0x07` | **ProcessDebugPort** (anti-debug) | 21 |
| `0x1a` | **ProcessWow64Information** (arch/env detection) | 71 |
| `0x22` | **ProcessExecuteFlags** (DEP state) | 137 |
| `0x0c` | (debug/priority-related) | 350 |
| `0x24`/`0x25` | ProcessCookie / image info | few |

3. Execution then **jumps to an invalid address `0x6CD268` and tries to execute it** → `EXCEPTION_ACCESS_VIOLATION (c0000005)` with `info[0]=8` (an **execute**/DEP fault, not a data read). `rip == 0x6CD268`; the caller unwinds through `EndfieldBase.dll`.
4. The protector's own SEH handler at **`EndfieldBase.dll+0x4b02d0` (`0x6FFFFC5102D0`)** catches it, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over.
5. This loops **273× `c0000005`** on