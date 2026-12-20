# Linux vs macOS Comparison — FineWine Project History

## Overview

This page documents the comparative analysis of running Windows games (specifically Arknights: Endfield) on Linux vs macOS using the FineWine compatibility layer. It traces the evolution of the project from initial Linux successes to macOS-specific challenges and their resolution.

> **Status (2026-12-10):** Both stages are solved. Stage 1 (protector fault) fixed in [12](12-stage1-protector-fault.md); Stage 2 (dw-proton port) in [13](13-working-solution.md).

## The Two-Stage Model

The project follows a two-stage approach to get Arknights: Endfield running:

```mermaid
flowchart TD
    STAGE1["Stage 1 — Protector Fault (tpshell / EndfieldBase.dll)"]
    STAGE2["Stage 2 — ACE Init (ntoskrnl / KiUser dispatcher)"]
    
    STAGE1 -->|Fixed| PLAYABLE["Game reaches login screen"]
    STAGE2 -->|Fixed| FULL["Full gameplay"]
    
    style STAGE1 fill:#ffcccc,stroke:#ff0000
    style STAGE2 fill:#ffcccc,stroke:#ff0000
```bash

### Stage 1 — Protector Fault (tpshell)

**Linux:** PASSES — The relocated protector executes its exception-based control flow correctly and proceeds to ACE init.

**macOS:** FAILS HERE — Execute-fault at `0x6CD268` → collided-unwind loop → stack overflow. ← WE ARE STUCK HERE. Not fixed by dw-proton.

### Stage 2 — ACE Init

**Linux:** Fails on stock Wine (missing ntoskrnl export / KiUser detection / timing) → THIS is what dw-proton b816be489 fixes.

**macOS:** UNREACHED — we never get here until Stage 1 clears.

## Linux vs macOS Failure Comparison

| Aspect | Linux (dw-proton) | macOS (CrossOver 26/27) |
|--------|-------------------|-------------------------|
| **Where it dies** | After the protector runs and **after** ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | `EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen — see [12](12-stage1-protector-fault.md)) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |
| **Public Linux/Proton report shows our signature** | ❌ No — it's CrossOver/macOS-x86_64-specific | ❌ |

> **No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

### The Linux Log Samples That Prompted the Fix

| Source | The Linux failure | Stage |
|--------|-------------------|-------|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

On Linux the game gets **far**: WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`), **DXVK/Vulkan initializing on the GPU**, and only *then* a **clean** Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg). These are the failures dw-proton's commit `b816be489` fixes: its ntoskrnl **em-backports include `PsGetProcessImageFileName`** (the exact 59411 blocker), and its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage.

## Our macOS Failure Is a *Different, Earlier* Fault

| | Linux (what dw-proton fixes) | **Our macOS (CrossOver 26/27)** |
|---|---|---|
| **Where it dies** | **After** the protector runs and **after** ACE loads | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen — see [12](12-stage1-protector-fault.md)) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

### Why does Stage 1 pass on Linux but fail on macOS? (hypotheses)

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs. The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

1. **Rosetta 2 translation of the protector's exception-based / self-modifying code.** VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. *[leading hypothesis]*

2. **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals.** The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. *[leading hypothesis]*

3. **Preferred-base contention specific to CrossOver's macOS address space.** `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. *[weaker — Linux relocates too]*

These are deep, macOS-specific Wine/Rosetta issues. **This is the frontier of the project and the hard part.** It does *not* make the project impossible (it's a compatibility bug, not a kernel-anti-cheat wall — risk #1 stays downgraded), but it is unsolved and may be difficult.

## The Two-Stage Model — Key Mental Model

```mermaid
flowchart TD
    STAGE1["Stage 1 — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)"]
    STAGE2["Stage 2 — ACE init (ace-base.sys shim + KiUser dispatcher detection + timing)"]
    
    STAGE1 -->|Linux: PASSES| STAGE2
    STAGE1 -->|macOS: FAILS HERE| STUCK["STUCK — Not fixed by dw-proton"]
    
    STAGE2 -->|Linux: fails on stock Wine| FIXED["FIXED — THIS is what dw-proton b816be489 fixes"]
    STAGE2 -->|macOS: UNREACHED| UNREACHED["UNREACHED — we never get here"]
    
    style STAGE1 fill:#ffcccc,stroke:#ff0000
    style STAGE2 fill:#ffcccc,stroke:#ff0000
```bash

### So: The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix candidate** — possibly *our* fix. See [docs/12](12-stage1-protector-fault.md) (updated: the mechanism is now understood, with a near-exact prior-art analog in WineHQ Bug 45083, and the int3 spoof is the #1 experiment).

- The **`ntoskrnl` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

So it is **no longer certain** our blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (Bug 45083 class). Applying the int3 spoof discriminates — that's the plan in [docs/12](12-stage1-protector-fault.md).

## Practical Experiments — Roadmap Milestones

### Milestone 1 — Capture the REAL failure signature ⭐ (cheapest, most decisive)

**Result:** see [docs/10-milestone-1-results.md](10-milestone-1-results.md). The failure is a **protector (VMProtect/TenProtect) exception-dispatch loop in `EndfieldBase.dll`** (repeated execute-`c0000005` → colliding unwind → stack overflow), *before* ACE loads — a user-space-fixable class, not a kernel wall. Two follow-ups remain: **1b** (run the faithful launcher path, not direct `Endfield.exe`) and confirming the exact patch that fixes it (milestones 3/6).

**Original procedure** (use `scripts/01-capture-failure.sh`, which now uses `CX_LOG` + `--wait-children`; pass channels with `--debugmsg` — CrossOver's wrapper overwrites an exported `WINEDEBUG`, which is why a plain `WINEDEBUG=… wine … &> log` captured nothing, see [10](10-milestone-1-results.md#practical-finding-how-to-capture-logs-on-crossover)):

```bash

# In a dedicated bottle, launch the launcher/game with Wine debug logging

<CrossOver wine> --bottle <bottle> --debugmsg +loaddll,+module,+ntoskrnl,+seh,+relay \\\n  "C:/Program Files/GRYPHLINK/Launcher.exe" &> ~/endfield-launch.log

# also watch the macOS side:

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info
```javascript

**Decision:**
- If you see `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` → **fixable**; `<X>` names the load-bearing patch family ([02](02-dwproton-ace-patches.md)). Proceed.
- If you see `unimplemented function msimg32.dll.AlphaBlend` → note it; may be co-occurring (see [01](01-ace-anticheat-and-endfield.md)).
- If ACE **force-quits with no unimplemented-function abort** (matches CodeWeavers' 1-frame observation) → **likely categorical**; this is the **kill signal** (risk #1). Investigate whether ACE logged an environment verdict before deciding to continue.

### Milestone 2 — Free user-space spoofs (no rebuild)

Isolate "environment detection" from "kernel-API surface" for free ([07](07-rosetta-and-windows-spoofing.md)):

```bash

# set Windows 10/11 for the bottle

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)

# hide Wine exports

<CrossOver wine> reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# or per-app:

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f

# retest, compare to milestone-1 baseline

```json

**Decision:** ACE gets further → blocker is environment detection (spoofs help). Aborts identically → blocker is the kernel-API surface (need [02](02-dwproton-ace-patches.md) patches). Either way you've narrowed it for free.

### Milestone 3 — Linux baseline + patch bisect (no macOS compilation)

Prove the fix on the platform where it
