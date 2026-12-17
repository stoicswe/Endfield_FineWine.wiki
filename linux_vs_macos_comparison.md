# Linux vs macOS Comparison: Arknights: Endfield on Wine

## Overview

This document compares the Linux and macOS failure signatures for Arknights: Endfield when running under Wine/CrossOver, establishing the two-stage model that guided the FineWine project's development.

> **Status (2026-12-10):** Historical; both stages are solved. Stage 1 (the protector fault) is fixed in [12-stage1-protector-fault.md](12-stage1-protector-fault.md); stage 2 (the dw-proton port) is in [13-working-solution.md](13-working-solution.md).

---

## The Linux Failure (What dw-proton Fixes)

On Linux, Endfield gets **far** into the launch process before failing. The dw-proton patches address these late-stage failures:

| Source | Linux Failure Signature | Stage |
|--------|------------------------|-------|
| **WineHQ Bug 59411** (Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton Issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton Issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

**Key observations on Linux:**
- ACE's kernel driver **actually loads** (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`)
- **DXVK/Vulkan initializes on the GPU**
- Failure is a **clean** `unimplemented function …, aborting` (single thread → winedbg)
- These are the failures dw-proton commit `b816be489` fixes

---

## The macOS Failure (CrossOver 26/27)

On macOS, the failure occurs **much earlier** and is **fundamentally different**:

| Aspect | Linux (dw-proton fixes) | **macOS (CrossOver 26/27)** |
|--------|------------------------|----------------------------|
| **Where it dies** | After protector runs, after ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows the macOS signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. This is **CrossOver/macOS-x86_64-specific**.

---

## The Two-Stage Model

This comparison revealed the critical mental model for the project:

```text
STAGE 1  — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES. The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE. Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow. ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  Fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```

**Critical insight:** The dw-proton patch set actually **spans both stages**:
- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = Stage 1 protector**. It is therefore a **Stage 1 fix candidate** — possibly *the* fix for macOS.
- The **`ntoskrnl` em-backports** target the **Stage 2** ACE kernel shim — unreached until Stage 1 clears.

---

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers at `0x6FFFFFBFD887` etc.; macOS `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

### macOS-Specific Factors

| # | Hypothesis | Evidence |
|---|------------|----------|
| **1** | **Rosetta 2 translation of protector's exception-based/self-modifying code** | VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. |
| **2** | **Wine-on-macOS exception delivery (Mach exceptions/BSD signals) vs Linux signals** | The `collided unwind` loop is generic Wine ntdll unwind code; macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. |
| **3** | **Preferred-base contention specific to CrossOver's macOS address space** | `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. |

---

## What This Meant for the Plan

1. **Stage 2 (dw-proton port) was staged but blocked** behind Stage 1
2. **Stage 1 became the critical path** — requiring a custom Wine that could be instrumented and patched
3. **The roadmap was restructured** to prioritize:
   - Getting a custom Wine building and swapping cleanly (milestone 4)
   - Bisecting whether it's the exception-delivery path or Rosetta by testing targeted Wine exception/unwind changes

---

## Resolution

The Stage 1 fault was ultimately traced to **Rosetta 2 faulting on a plain `0F 1F` multi-byte NOP** — a Rosetta 2 bug where it raises an illegal-instruction fault on valid NOP instructions emitted pervasively by VMProtect.

The fix (in `patches/x64/stage1-macos/0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch`):
1. **NOP skip**: Decode the `0F 1F` NOP length and advance `RIP` past it (zero side effects)
2. **Privileged instruction fix**: On `mov reg, cr3` faults, deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` (matching Linux behavior)

Once Stage 1 was cleared, the dw-proton patches (Stage 2) applied cleanly and Endfield reached the login screen on macOS.

---

## Related Documentation

- [10-milestone-1-results.md](10-milestone-1-results.md) — First capture of the actual macOS failure signature
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — Deep dive into the Stage 1 protector fault investigation
- [13-working-solution.md](13-working-solution.md) — The complete working solution combining both stages
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — Patch-level inventory of the dw-proton ACE patches
- [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) — Original risk register and open questions

---

## Sources

- WineHQ Bug 59411 — <https://bugs.winehq.org/show_bug.cgi?id=59411>
- dwproton Issue #30 — <https://dawn.wine/dawn-winery/dwproton/issues/30>
- GE-Proton Issue #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- GamingOnLinux GE-Proton 10-31 — <https://www.gamingonlinux.com/2026/02/ge-proton-10-31-brings-fixes-for-arknights-endfield-duet-night-abyss-and-more/>
- Wine 5.10 "collided unwind" changelog — <https://www.winehq.org/announce/5.10>
- TenProtect detection notes — <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md>