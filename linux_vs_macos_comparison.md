# Linux vs macOS Comparison — Endfield_FineWine Project History

> **Status:** Historical research document (2026-07-14). This analysis established why the dw-proton patches were **necessary but not sufficient** for macOS, and identified the macOS-specific Stage 1 fault that became the critical path. The working solution is documented in [13-working-solution.md](13-working-solution.md).

---

## Executive Summary

| Aspect | Linux (dw-proton) | macOS (CrossOver 26/27) |
|--------|-------------------|-------------------------|
| **Failure Stage** | Stage 2 — ACE init (after protector passes) | **Stage 1 — Protector fault** (before ACE loads) |
| **Failure Type** | Clean `unimplemented function ntoskrnl.exe.X, aborting` | `EXCEPTION_ACCESS_VIOLATION (c0000005)` execute-fault at constant `0x6CD268` → collided unwind loop → stack overflow |
| **ACE Driver** | Loads (`\\Device\\ACE-BASE` created) | **Never loads** |
| **DXVK/Vulkan** | Initializes on GPU | N/A — dies earlier |
| **Fix Applied** | dw-proton `b816be489` (int3 spoof + em-backports + QPC) | **Requires Stage 1 fix first** (Rosetta NOP handling), then Stage 2 |

**Verdict:** The dw-proton patches address Stage 2 only. Our macOS blocker is an **earlier, macOS-specific Stage 1 failure** that no public Linux report shows and that dw-proton does not fix.

---

## Log Sample Comparison

### Linux — What dw-proton Fixes (Stage 2)

| Source | Failure Signature | Stage |
|--------|-------------------|-------|
| **WineHQ Bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton Issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton Issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Key observation:** On Linux the game gets **far** — WineHQ 59411's log shows ACE's kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`), **DXVK/Vulkan initializing on the GPU**, and only *then* a clean Wine "unimplemented function … aborting" (graceful missing-export relay abort → winedbg). These are exactly the failures dw-proton's commit `b816be489` fixes.

### macOS — Our Actual Failure (Stage 1)

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|--------|-------------------------|----------------------------|
| **Where it dies** | After protector runs, after ACE loads | **Before ACE loads** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION (c0000005)` execute-fault** at constant `0x6CD268` → protector SEH re-enters → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (int3 hack intercepts this) | **Not observed** — but NOT logged (needs `+relay`) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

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

**Critical insight:** The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our Stage 1 protector**. It is therefore a **Stage 1 fix candidate** — possibly *our* fix.
- The **`ntoskrnl` em-backports** target the **Stage 2** ACE kernel shim — unreached until Stage 1 clears.

So it is **no longer certain** our blocker is "novel and unsolved": it may be the missing tpshell int3 patch (which vanilla/GE-Proton Linux also needs), or a genuinely macOS-specific residual (Bug 45083 class). Applying the int3 spoof discriminates — that's the plan in [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

---

## Why Does Stage 1 Pass on Linux but Fail on macOS? (Hypotheses)

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

### 1. Rosetta 2 Translation of Exception-Based / Self-Modifying Code **[Leading Hypothesis]**

VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

### 2. Wine-on-macOS Exception Delivery (Mach Exceptions / BSD Signals) vs Linux Signals **[Leading Hypothesis]**

The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

### 3. Preferred-Base Contention Specific to CrossOver's macOS Address Space **[Weaker]**

`EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. *But Linux relocates too.*

---

## What This Means for the Project Plan

1. **Stage 2 (dw-proton port) is staged but blocked** behind Stage 1. We still set up the build + patches now, because any Stage 1 fix also requires a rebuildable Wine.

2. **Stage 1 becomes the critical path.** It needs a custom Wine we can instrument and patch: test exception-handling behavior, image-base changes, and Rosetta interaction. See [09-implementation-roadmap.md](09-implementation-roadmap.md) (restructured) and [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

3. **Honest expectation:** Stage 1 may be harder than the entire dw-proton port. The next decisive, cheap-ish experiments are:
  - (a) Get a custom Wine building and swapping cleanly (milestone 4)
  - (b) Bisect whether it's the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes

---

## Ruled Out: Not Our Bug

- **`RyuConnor/Arknights_Endfield-Fix`** (GitHub) — a **Windows-side PowerShell** workaround for a *different* access violation: a null-pointer crash in the Qt launcher `PlatformProcess.exe`, fixed with `QT_QUICK_BACKEND=d3d11`, plus ACE kernel-trace cleanup. It is **not** our `EndfieldBase.dll` game-process fault.

---

## Sources

| Source | Link |
|--------|------|
| WineHQ Bug 59411 (+ attachment 80378) | <https://bugs.winehq.org/show_bug.cgi?id=59411> |
| dwproton Issue #30 | <https://dawn.wine/dawn-winery/dwproton/issues/30> |
| GE-Proton Issue #433 | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| GamingOnLinux GE-Proton 10-31 | <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/> |
| Wine 5.10 "collided unwind" changelog | <https://www.winehq.org/announce/5.10> |
| TenProtect detection rules | <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md> |
| WineHQ Bug 45083 (near-exact analog) | <https://bugs.winehq.org/show_bug.cgi?id=45083> |
| vinegar Issue #382 (Roblox/Hyperion) | <https://github.com/vinegarhq/vinegar/issues/382> |
| dawn Issue #12 (macOS detected as VM) | <https://dawn.wine/dawn-winery/dwproton/issues/12> |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | Stage 1 investigation: hypotheses, experiments, root cause |
| [13-working-solution.md](13-working-solution.md) | ✅ The working solution (Rosetta NOP fix + full patch set) |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | Ordered milestone plan with concrete commands |

---

## Navigation

- **← Previous:** [10-milestone-1-results.md](10-milestone-1-results.md) — Captured failure signature
- **→ Next:** [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — Stage 1 root cause investigation
- **↑ Up:** [Project History Index](README.md#project-history--research-phase-archive)
