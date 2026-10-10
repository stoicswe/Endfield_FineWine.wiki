# 11 — Linux failure vs. our macOS failure: the log-sample comparison

> **This answers the key question: was there a log that prompted the dw-proton fix, and does that fix address OUR macOS crash?** Researched 2026-07-14 from primary sources (one agent solved WineHQ\'s anti-bot wall to recover the actual bug + attached log). **Verdict: the dw-proton patches are NECESSARY-BUT-NOT-SUFFICIENT — our macOS blocker is an earlier, macOS-specific failure that no public Linux report shows and that dw-proton does not fix.**

## Yes — the log samples that prompted the fix exist

| Source | The Linux failure | Stage |
|---|---|---|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

On Linux the game gets **far**: WineHQ 59411\'s log shows ACE\'s kernel driver actually loading (`ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"`), **DXVK/Vulkan initializing on the GPU**, and only *then* a **clean** Wine "unimplemented function … aborting" (a graceful missing-export relay abort → winedbg). These are the failures dw-proton\'s commit `b816be489` fixes: its ntoskrnl **em-backports include `PsGetProcessImageFileName`** (the exact 59411 blocker), and its int3 `KiUser*Dispatcher` spoof handles the tpshell Wine-detection stage.

## Our macOS failure is a *different, earlier* fault

| | Linux (what dw-proton fixes) | **Our macOS (CrossOver 26/27)** |
|---|---|---|
| Where it dies | **After** the protector runs and **after** ACE loads (`\\Device\\ACE-BASE` created, DXVK up) | **Before** ACE loads at all — inside `EndfieldBase.dll` (tpshell) |
| Failure type | **Clean** `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| `KiUser*Dispatcher` GetProcAddress | Reached (that\'s what the int3 hack intercepts) | **Not observed — but NOT logged** (needs `+relay`; may well happen — see [12](12-stage1-protector-fault.md)) |
| `unimplemented function` abort | Yes (the whole failure) | **Never emitted** |
| Missing ntoskrnl export | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

**No public Linux/Proton report shows our signature** — no `EndfieldBase.dll` jump to `0x6CD268`, no `collided unwind`, no `stack overflow` loop. It is **CrossOver/macOS-x86_64-specific**.

## The two-stage model (the key mental model going forward)

```mermaid
flowchart TD
    STAGE1["STAGE 1  — protector self-check (tpshell / EndfieldBase.dll, VMProtect/T