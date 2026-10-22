# Linux vs macOS Comparison

> **Status:** Historical analysis from the research phase. Documents the key finding that the dw-proton Linux fix was **necessary-but-not-sufficient** for macOS — our macOS blocker was an earlier, macOS-specific failure that dw-proton does not address. See [13-working-solution.md](13-working-solution.md) for the final solution.

## Overview

This document compares the failure signatures of Arknights: Endfield on Linux (under dw-proton/Proton) versus macOS (under CrossOver on Apple Silicon). The comparison was critical to determining whether the known Linux fix would also work on macOS, and ultimately revealed that macOS had a **different, earlier failure point** that required novel fixes.

## Linux Failure Signature (what dw-proton fixes)

On Linux, Endfield gets **far** before failing. The failure occurs **after** the protector runs and **after** ACE loads:

### Key Evidence

| Source | Failure Point | Stage |
|--------|--------------|-------|
| **WineHQ bug 59411** (2026-02-14, Ubuntu 25.04, wine-11.2-staging) | `wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.PsGetProcessImageFileName, aborting` | Late (ACE loaded) |
| **dwproton issue #30** (Endfield CN) | `wine: Call from 00006FFFFFBFD917 to unimplemented function ntoskrnl.exe.PsGetProcessExitStatus, aborting` | Late |
| **GE-Proton issue #433** | `wine: Call from 00006FFFFFC0D1F7 to unimplemented function msimg32.dll.AlphaBlend, aborting` + ACE dialog "driver error code (13-131104-257)" | ACE init |

### Linux Log Characteristics

On Linux, the game:
1. Loads `EndfieldBase.dll` (tpshell) successfully
2. ACE loads — `ntoskrnl:IoCreateDeviceSecure … L"\\Device\\ACE-BASE"` appears in logs
3. DXVK/Vulkan initializes on the GPU
4. **Then** fails with a **clean** `unimplemented function …, aborting` (single thread → winedbg)

These are the failures dw-proton's commit `b816be489` fixes:
- The **int3 `KiUser*Dispatcher` spoof** defeats the tpshell Wine-detection stage
- The **`ntoskrnl` em-backports** provide the missing kernel functions ACE calls

## Our macOS Failure Signature

On macOS (CrossOver 26/27, Apple Silicon), the failure is **fundamentally different** and occurs **much earlier**:

### Key Differences

| Aspect | Linux (dw-proton fixes) | macOS (our failure) |
|--------|------------------------|---------------------|
| **Where it dies** | After protector runs and after ACE loads | **Before ACE loads at all** — inside `EndfieldBase.dll` (tpshell) |
| **Failure type** | Clean `unimplemented function …, aborting` (single thread → winedbg) | **`EXCEPTION_ACCESS_VIOLATION` (c0000005) execute-fault** at constant `0x6CD268` → protector SEH re-enters itself → `detected collided unwind` ×273 → `virtual_setup_exception stack overflow` |
| **`KiUser*Dispatcher` GetProcAddress** | Reached (that's what the int3 hack intercepts) | **Not observed** — but NOT logged (needs `+relay`; may well happen — see [12-stage1-protector-fault.md](12-stage1-protector-fault.md)) |
| **`unimplemented function` abort** | Yes (the whole failure) | **Never emitted** |
| **Missing ntoskrnl export** | `PsGetProcessImageFileName` / `PsGetProcessExitStatus` | **N/A — we die before any ntoskrnl call** |

### macOS Failure Trace

```javascript
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
dispatch_exception  rip=00000000006cd268 rsp=...  # executing at the bad address
process:NtQueryInformationProcess (0x00000022,...)   # DEP/anti-debug probe
seh:unwind_exception_handler detected collided unwind
seh:call_seh_handlers calling handler 00006FFFFC5102D0 ... returned 1   # EndfieldBase.dll handler, re-entered
err:virtual:virtual_setup_exception stack overflow 1984 bytes addr 0x6ffffff95a3d stack 0x10840 (0x10000-0x11000-0x110000)
```bash

## The Two-Stage Model

This comparison revealed a crucial insight — the failure occurs in **two distinct stages**:

```bash
STAGE 1  — protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
           ├─ Linux:  PASSES.  The relocated protector executes its exception-based
           │          control flow correctly and proceeds to ACE init.
           └─ macOS:  FAILS HERE.  Execute-fault at 0x6CD268 → collided-unwind loop
                      → stack overflow.  ← WE ARE STUCK HERE. Not fixed by dw-proton.

STAGE 2  — ACE init (ace-base.sys shim + KiUser* dispatcher detection + timing)
           ├─ Linux:  fails on stock Wine (missing ntoskrnl export / KiUser detection / timing)
           │          → THIS is what dw-proton b816be489 fixes.
           └─ macOS:  UNREACHED — we never get here.
```bash

## Why Stage 1 Passes on Linux but Fails on macOS

Both platforms relocate the protector into the `0x6FFFxxxx` region (Linux abort callers are at `0x6FFFFFBFD887` etc.; our `EndfieldBase.dll` lands at `0x6FFFEE950000`). So **"it got relocated" is not the differentiator** — Linux relocates it too and the protector still runs.

The macOS-specific factors that could break the protector's execute-fault/exception-trampoline scheme:

1. **Rosetta 2 translation of the protector's exception-based / self-modifying code.** VMProtect/tpshell deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not. **[leading hypothesis]**

2. **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals.** The `collided unwind` loop is generic Wine ntdll unwind code (Wine 5.10 changelog); macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers. **[leading hypothesis]**

3. **Preferred-base contention specific to CrossOver's macOS address space.** `EndfieldBase.dll` preferred base `0x180000000` is never granted under CrossOver (Wine builtins default to image base `0x180000000` via winegcc); if the constant `0x6CD268` is derived from an assumption that holds only at the preferred base, macOS's particular relocation could break it where Linux's doesn't. **[weaker — Linux relocates too]**

## What This Means for the Port

### The dw-proton patches span both stages

The dw-proton set actually **spans both stages** — a distinction that took a second research pass to see:

- The **int3 `KiUser*Dispatcher` spoof** (`misc/0009+0010`) targets **tpshell = `EndfieldBase.dll` = our stage-1 protector**. It is therefore a **stage-1 fix *candidate*** — possibly *our* fix. See [12-stage1-protector-fault.md](12-stage1-protector-fault.md) (updated: the mechanism is now understood, with a near-exact prior-art analog in WineHQ Bug 45083, and the int3 spoof is the #1 experiment).

- The **`ntoskrnl.exe` em-backports** target the **stage-2** ACE kernel shim — unreached until stage 1 clears.

### The int3 hack is arch-fragile

The int3 hack is guarded by `#ifdef __x86_64__`:

| Build | Compiles? | Notes |
|-------|-----------|-------|
| x86_64 CrossOver under Rosetta 2 | ✅ | The hack exists |
| Native arm64 CrossOver | ❌ | The hack vanishes entirely; would need a `brk #0`-style ARM equivalent |

This is compatible with today's DIY x86_64 build but collides with CrossOver's native-arm64 direction.

## Resolution

The stage-1 protector fault was ultimately solved by **two novel Rosetta 2 bug fixes** in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Rosetta faults on a plain NOP** — VMProtect emits multi-byte `0F 1F` NOPs pervasively; Rosetta raises an illegal-instruction fault on them and CrossOver's `handle_cet_nop` had no `0F 1F` case. Fixed by decoding the NOP length and skipping it.

2. **Rosetta mis-classifies a privileged instruction** — ACE's driver reads `mov rbx, cr3` as an anti-VM probe. On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta it arrives as an invalid-opcode fault, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION`. Fixed by delivering `EXCEPTION_PRIV_INSTRUCTION` on the Rosetta path.

These fixes, combined with the dw-proton stage-2 patches, allowed Endfield to reach the login screen on macOS. See [13-working-solution.md](13-working-solution.md) for the complete solution.

## Related Documentation

- [13-working-solution.md](13-working-solution.md) — The complete working solution
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) — Detailed investigation of the stage-1 protector fault
- [10-milestone-1-results.md](10-milestone-1-results.md) — The actual failure signature captured on stock CrossOver
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) — Patch-level inventory of the dw-proton fix
- [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) — ACE anti-cheat specifics

## Sources

- WineHQ bug 59411 — <https://bugs.winehq.org/show_bug.cgi?id=59411>
- dwproton issue #30 — <https://dawn.wine/dawn-winery/dwproton/issues/30>
- GE-Proton issue #433 — <https://github.com/GloriousEggroll/proton-ge-custom/issues/433>
- Wine 5.10 "collided unwind" changelog — <https://www.winehq.org/announce/5.10>
- TenProtect detection notes — <https://github.com/SteamDatabase/FileDetectionRuleSets/blob/main/descriptions/AntiCheat.TenProtect.md>
