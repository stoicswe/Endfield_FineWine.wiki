# Patch & Script Reference — Endfield_FineWine

> **Section:** How It Works  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** ✅ Working (verified on Apple M4 Pro, M3, and base M4 / macOS 26.5–27.0)

This page is the **technical reference** for every patch and script in the repository. It explains what each patch fixes, what each script does, how they fit together, and how to use them — whether you are building from source, deploying into CrossOver, or troubleshooting a failed patch application.

If you are looking for the step-by-step user guide, see **[installation.md](installation.md)**. For the architectural deep dive, see **[technical.md](technical.md)**.

---

## 1. Overview

Endfield_FineWine is not a modified game client. It is a set of:

1. **Patches** to CrossOver's Wine (LGPL-2.1-or-later) that fix Rosetta 2 signal handling and port the Linux dw-proton anti-cheat compatibility patches.
2. **Scripts** (shell + Swift) that build the patched Wine, swap the patched modules into a copy of CrossOver, create the game bottle, and launch the game.

The relationship is linear:

```bash
build-wine.sh  →  swap-into-crossover.sh  →  create-bottle.sh  →  launch-endfield.sh
   (build)          (deploy)                 (configure)          (run)
```yaml

Patches are applied during the build step. Scripts consume the build output and the user's licensed CrossOver installation. Neither the patches nor the scripts redistribute CrossOver, Wine, Apple's GPTK, or the game itself.

---

## 2. Patch Reference

All patches live under `patches/`. They are organized into logical stages that mirror the order in which they must be applied and the problems they solve.

### 2.1 Patch Inventory

| Directory | Contents | Origin | License | Purpose |
|---|---|---|---|---|
| `patches/stage1-macos/` | `signal_x86_64.c` fix | Endfield_FineWine (novel) | LGPL-2.1-or-later | Rosetta 2 NOP-skip + privileged-instruction exception fixes |
| `patches/stage2-dwproton/` | `kernel32`, `ntdll`, `ntoskrnl` patches | dw-proton (Dawn Winery) | Upstream authors' rights | ACE anti-cheat port: int3 spoof, QPC timing, ntoskrnl backports |
| `patches/stage2-dwproton/ace-core/` | `0001`–`0019` | mary-ext / dw-proton forks | Upstream authors' rights | ACE-CORE regression fixes (DriverEntry, lsass, MDL, callbacks, etc.) |
| `patches/moltenvk/` | MoltenVK patches | mary-ext fork | Upstream authors' rights | Vulkan renderer fixes (swapchain recreation, pipeline artifacts) |

> **Licensing note:** Wine patches are modifications to Wine, so they inherit Wine's **LGPL-2.1-or-later**. The `stage2-dwproton/` patches originate from the dw-proton project and retain their upstream authors' rights. MIT (used for scripts and docs) cannot relicense them. See [patches/README.md](../patches/README.md) for the full inventory and provenance.

### 2.2 Stage 1 — macOS / Rosetta 2 Fixes

**Location:** `patches/stage1-macos/`  
**File modified:** `dlls/ntdll/unix/signal_x86_64.c`  
**Origin:** Endfield_FineWine (novel discovery)

These two fixes address bugs in how Apple's Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on Apple Silicon.

#### Fix 1: Multi-byte NOP (`0F 1F`) skip

**Problem:** VMProtect/TenProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`). Rosetta 2 erroneously raises an illegal-instruction fault (`EXC_BAD_INSTRUCTION`) on some forms, triggering Wine's SEH handler and an infinite collided-unwind / stack-overflow loop before the game loads.

**Fix:** In `segv_handler`, when an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (ModR/M, optional SIB, displacement) and advance `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact.

**Result:** The protector runs smoothly; ACE loads.

#### Fix 2: Privileged instruction classification (`mov reg, cr3`)

**Problem:** The ACE kernel driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86 / Linux, this raises `#GP`, which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler expects that code and continues. Under Rosetta 2, the instruction generates an invalid-opcode fault instead, which Wine translated to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE aborted with **driver error 13**.

**Fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

**Result:** ACE's anti-VM check passes completely.

### 2.3 Stage 2 — dw-proton ACE Ports

**Location:** `patches/stage2-dwproton/`  
**Origin:** dw-proton / Dawn Winery (Linux)  
**Applied to:** CrossOver 26.3 / Wine 11.0

These ports make the ACE anti-cheat run under Wine by implementing missing kernel exports and spoofing dispatcher probes.

| Patch | File(s) | What it does |
|---|---|---|
| int3 dispatcher spoof | `dlls/kernel32/module.c` | `GetProcAddress` for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` returns a 4×`int3` (`0xCC`) stub instead of the real address, defeating tpshell's dispatcher hook. Gated by `needs_int3_hack()` (process name `Endfield.exe` / `EM-Win64-Shipping.exe`, or `PROTON_ENABLE_INT3_HACK=1`). x86_64 only. |
| QPC timing | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` relative waits use `NtQueryPerformanceCounter` + `select()` busy-wait instead of system time, avoiding ACE timing timeouts. |
| ntoskrnl backports (17 routines) | `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,sync.c}` | Implements/stubs kernel exports ACE's driver expects: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `KeRegisterBugCheckCallback*`, `KeDeregisterBugCheckReasonCallback`, `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`, and others. |

### 2.4 ACE-CORE Regression Patches

**Location:** `patches/stage2-dwproton/ace-core/`  
**Files:** `0001` through `0019`  
**Origin:** mary-ext / dw-proton forks (ported into this repo)

A late-2026 Endfield update replaced `ACE-BASE.sys` with a hardened `ACE-CORE*.sys` driver that bugchecked during `DriverEntry` (`KeBugCheckEx 0x65636157`). These patches address the regression:

| Patch | Fixes |
|---|---|
| `0002`–`0003` | `DriverInit` return-address kernel bits (bits 48–63 set so ACE's "invoked by kernel?" check passes); `instr.c` vectored-handler `RIP` fixup |
| `0007` | `lsass.exe` stub + `wineboot` integration (ACE-CORE scans for `lsass.exe` and fails without it) |
| `0004` | `MmCopyMemory` stub + `MM_COPY_ADDRESS` in `wdm.h` |
| `0005` | `DriverExtension->ServiceKeyName` must be bare service name, not full registry path |
| `0006` | Real `PsGetProcessExitStatus` (was a `@ stub`) |
| `0010` | MDL implementations (`MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, etc.) + `dwproton/0007` section-view mapping |
| `0014` | `PsGetContextThread` thunk |
| `0008` / `0009` | Token and directory kernel-object constructors for `wineserver` |
| `0011` | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` stubs |
| `0012` | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` parity stubs |
| `0013` | em-backports aligned to current upstream (`PsGetContextThread`, `PsReferencePrimaryToken`, `SeLocateProcessImageName`, `MmGetPhysicalMemoryRanges`, guarded mutex `FASTCALL`) |
| `0015`–`0019` | `ObRegisterCallbacks`, `IoThreadToProcess`, process/thread notify routines, load-image notifications, cross-process Ob routing (experimental; `Tace` watchdog remains cosmetic) |

> **Note:** The `0x65636157` ("Wace") entry bugcheck is fixed by `0003`. The later `0x65636154` ("Tace") watchdog is a timed notify-routine handshake; gameplay is unaffected because the user-mode ACE path runs in its own process. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md).

### 2.5 MoltenVK Patches

**Location:** `patches/moltenvk/`  
**Origin:** mary-ext's fork (`mary-ext/crossover-wine-endfield`)

Fixes Vulkan renderer issues:
- Swapchain recreation black screen after FPS/V-Sync changes (MoltenVK #2722)
- GPU hang on teleport to Snowy Forest
- TAAU/FSR3 artifacts near Recycling Stations
- Pipeline cache staleness after module updates

Build with `scripts/build-moltenvk.sh` (requires full Xcode), then apply via `scripts/package.sh` and `scripts/apply-modules.sh`.

---

## 3. Script Reference

All scripts live under `scripts/`. They are bash scripts unless noted. Most accept environment variables to override defaults.

### 3.1 Build Scripts

#### `scripts
