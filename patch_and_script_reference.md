# Patch & Script Reference — Endfield_FineWine

> **Section:** How It Works  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Working (verified on Apple M4 Pro, macOS 27.0, CrossOver 26.3)

This page is the **technical reference** for every patch and script in the Endfield_FineWine repository. It explains what each patch does, how the build/deploy scripts work, and how to use them step by step. If you are looking for the quick-start guide, see the [README](../README.md) and [installation guide](installation.md).

---

## Table of Contents

1. [Overview](#overview)
2. [Patch Reference](#patch-reference)
  - [Patch Architecture](#patch-architecture)
  - [Stage 1: macOS Rosetta 2 Fixes](#stage-1-macos-rosetta-2-fixes)
  - [Stage 2: dw-proton ACE Patches](#stage-2-dw-proton-ace-patches)
  - [ACE-CORE Patches](#ace-core-patches)
  - [Patch Inventory Table](#patch-inventory-table)
  - [How Patches Are Applied](#how-patches-are-applied)
3. [Script Reference](#script-reference)
  - [Script Inventory](#script-inventory)
  - [`scripts/build-wine.sh`](#scriptsbuild-winesh)
  - [`scripts/swap-into-crossover.sh`](#scriptsswap-into-crossover-sh)
  - [`scripts/create-bottle.sh`](#scriptscreate-bottle-sh)
  - [`scripts/launch-endfield.sh`](#scriptslaunch-endfield-sh)
  - [`scripts/make-launcher-app.sh`](#scriptsmake-launcher-app-sh)
  - [`scripts/01-capture-failure.sh`](#scripts01-capture-failure-sh)
  - [Supporting Scripts](#supporting-scripts)
4. [End-to-End Build & Deploy Workflow](#end-to-end-build--deploy-workflow)
5. [Troubleshooting Patches & Scripts](#troubleshooting-patches--scripts)
6. [Related Documentation](#related-documentation)
7. [License & Ethics](#license--ethics)

---

## Overview

Endfield_FineWine is a set of **patches to CrossOver's Wine** (LGPL-2.1-or-later), plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield — you bring your own licensed copies of each.

The patches solve three independent layers that previously blocked Endfield on macOS:

| Layer | Component | Problem | Patch Stage |
|-------|-----------|---------|-------------|
| 1 | VMProtect / TenProtect ("tpshell") | Rosetta 2 faults on multi-byte `0F 1F` NOPs; mis-classifies `mov cr3` | Stage 1 |
| 2 | ACE Anti-Cheat | Missing `ntoskrnl.exe` exports, dispatcher probes, timing checks | Stage 2 |
| 3 | ACE-CORE (late-2026 driver) | New `ACE-CORE*.sys` driver bugchecks on `DriverInit` return address | ACE-CORE |

Only **three Wine modules** are surgically swapped into CrossOver; everything else (graphics, audio, fonts, TLS) remains stock CodeWeavers binaries.

---

## Patch Reference

### Patch Architecture

The patch set is split into three logical groups stored under `patches/`:

```javascript
patches/
├── stage1-macos/          # Novel Rosetta 2 signal-handling fixes (this project)
├── stage2-dwproton/       # Ported from dw-proton / Dawn Winery (ACE anti-cheat)
│   ├── em-backports/      # ntoskrnl.exe kernel function implementations
│   ├── misc/              # int3 dispatcher spoof, NtDelayExecution QPC, etc.
│   └── ace-core/          # ACE-CORE regression fixes (lsass stub, MDL impls, etc.)
└── README.md              # Patch inventory + licensing (LGPL, dw-proton provenance)
```javascript

The build script applies them in order: **stage2-dwproton → ace-core → stage1-macos** (as verified by `scripts/build-wine.sh apply`).

### Stage 1: macOS Rosetta 2 Fixes

**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Origin:** Endfield_FineWine (novel discoveries)  
**License:** LGPL-2.1-or-later

These are the two fixes that cleared the stage-1 protector fault (`EndfieldBase.dll` / VMProtect/TenProtect "tpshell"):

#### Fix 1: Skip multi-byte `0F 1F` NOP faults

**Problem:** VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`). Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) on some forms, triggering Wine's SEH handler and an infinite collided-unwind / stack-overflow loop before the game loads.

**Fix:** In `segv_handler`, when an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (ModR/M, optional SIB, displacement) and advance `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

**Result:** `c000001d` faults drop to zero; the protector runs and ACE loads.

#### Fix 2: Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged instructions

**Problem:** The ACE kernel driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real hardware / Linux, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION` — the code ACE's SEH handler expects. Under Rosetta 2, the same instruction generates an *invalid opcode* fault, which Wine translated to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE failed verification and aborted with **"driver error 13"**.

**Fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

> Both fixes are **general CrossOver-on-Apple-Silicon bugs** and are worth upstreaming to CodeWeavers (see WineHQ Bug 45083 as reference).

### Stage 2: dw-proton ACE Patches

**Origin:** [dw-proton / Dawn Winery](https://dawn.wine/)  
**License:** Retains upstream authors' rights (see `patches/README.md`)

Ported from Linux dw-proton to CrossOver's Wine 11.0. These patches make the ACE anti-cheat's user-mode component run under Wine:

| Patch | File | Purpose |
|-------|------|---------|
| int3-stub spoof | `dlls/kernel32/module.c` | `GetProcAddress` for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` returns a naked `int3` (`0xCC`) stub, defeating tpshell's dispatcher-hook / environment probe. Gated by `#ifdef __x86_64__` and process name (`Endfield.exe` / `EM-Win64-Shipping.exe`), force-enabled via `PROTON_ENABLE_INT3_HACK=1`. |
| `NtDelayExecution` QPC | `dlls/ntdll/unix/sync.c` | Replaces relative waits with high-resolution `QueryPerformanceCounter` spin loops for ACE's timing-sensitive checks. |
| `ntoskrnl.exe` backports (17 functions) | `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | Implements/stubs kernel exports ACE's driver calls: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `KeRegisterBugCheckCallback`, etc. |

> **Architecture note:** The int3 hack only compiles into an **x86_64** Wine build. Endfield_FineWine builds 64-bit-only Wine under Rosetta 2, so the guard is satisfied. A future native arm64 CrossOver would compile this patch out.

### ACE-CORE Patches

**Origin:** `mary-ext/crossover-wine-endfield` (downstream fork)  
**Purpose:** Fix the late-2026 `ACE-CORE*.sys` regression where the game stopped launching with `KeBugCheckEx 0x65636157` ("Wace") and later `0x65636154` ("Tace").

| Patch | Downstream ID | What It Fixes |
|-------|---------------|---------------|
| `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | Sets bits 48–63 of the `DriverInit` return address so ACE-CORE's "invoked by the kernel?" check passes. Also patches `instr.c` vectored-handler kernel-bit `Rip` fixup. |
| `ace-core/0007` | `macos/0007` | ACE-CORE scans for `lsass.exe` and fails `DriverInit` without one. Adds `programs/lsass` + starts it from `wineboot`; ships `lsass.exe` + patched `wineboot.exe`. |
| `ace-core/0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` passed to `DriverInit` must be the bare service name, not the full registry path. |
| `ace-core/0004` | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` export stub + `MM_COPY_ADDRESS` in `wdm.h`. |
| `ace-core/0002` | `upstream/0006` | Updates the driver security cookie after relocation. |
| `ace-core/0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was a `@ stub`). |
| `ace-core/0010` | `dwproton/0007` (`84407729bf`) | Keeps section views mapped while a locked MDL uses them. |
| `ace-core/0014` | `dwproton/0008` (`dac7007ad0`) | `PsGetContextThread` thunk; without it ACE-CORE bugchecks before login. |
| `ace-core/0008` | `upstream/0024` + `0002` | Token kernel-object constructor for `wineserver` (`server/token.c`, `server/change.c`). |
| `ace-core/0009` | `upstream/0002` | Directory kernel-object constructor for `wineserver`. |
| `ace-core/0011` | downstream parity | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` stubs. |
| `ace-core/0012` | downstream parity | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject`. |
| `ace-core/0013` | upstream reorg | Aligns em-backports to current upstream (calling conventions, `PsReferencePrimaryToken`, `SeLocateProcessImageName`, `MmGetPhysicalMemoryRanges` byte base address, etc.). |
| `ace-core/0015` | new | Real `ObRegisterCallbacks` / `ObUnRegisterCallbacks` + dispatch from `ObReferenceObjectByHandle`. |
| `ace-core/0016` | new | `IoThreadToProcess` (`PETHREAD → PEPROCESS`). |
| `ace-core/0017` | new | Real process/thread notify routines (`PsSetCreateProcessNotifyRoutineEx`, etc.). |
| `ace-core/0019` | new | User-mode load-image notifications (`PsSetLoadImageNotifyRoutineEx`) with wineserver-side replay. |

> **Hardware test status:** Compilation verified; the `0x65636157` entry bug check is fixed and hardware-verified. The `0x65636154` ("Tace") watchdog remains cosmetic — gameplay is unaffected because the user-mode ACE path runs in its own process.

### Patch Inventory Table

| Module | Location in CrossOver | Contains |
|--------|----------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Stage 1 Rosetta fixes (NOP skip, privileged-instr), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 dw-proton em-backports + ACE-CORE imports |
| `lsass.exe` | `
