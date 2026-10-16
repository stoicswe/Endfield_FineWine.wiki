# Patch and Script Reference

This reference covers the complete set of **Wine patches** and **automation scripts** that make up the Endfield_FineWine project. It is the authoritative guide for understanding what each patch does, how the build and deployment scripts work, and how to troubleshoot common issues. For the end‑user quick start, see the [README](../README.md); for full installation instructions, see [installation.md](installation.md); for the deep engineering rationale, see [technical.md](technical.md).

---

## 1. Patch Inventory

All patches live under [`patches/`](../patches). They are organised into families, each targeting a specific layer of the compatibility stack. The table below gives a high‑level overview; the sections that follow explain every patch in detail.

| Directory | Purpose | Origin |
|-----------|---------|--------|
| `stage1-macos/` | Two novel Rosetta 2 signal‑handling fixes | Endfield_FineWine original |
| `stage2-dwproton/` | ACE anti‑cheat port from dw‑proton (Linux) | dw‑proton / Dawn Winery |
| `stage2-dwproton/ace-core/` | Late‑2026 `ACE‑CORE*.sys` driver regression fixes | mary‑ext / upstream |
| `moltenvk/` | Patched MoltenVK for the experimental Vulkan renderer | mary‑ext fork |

> **Licensing note:** Patches that modify Wine are **LGPL‑2.1‑or‑later** (Wine’s license). The dw‑proton‑origin patches retain their upstream authors’ rights. See [patches/README.md](../patches/README.md) for the full provenance.

---

## 2. Stage 1 — macOS Rosetta Fixes

These two patches are the original discoveries of the project. They live in `patches/stage1-macos/` and modify **only** `dlls/ntdll/unix/signal_x86_64.c`.

### 2.1 Multi‑byte NOP (`0F 1F`) skip

**Problem:** VMProtect/TenProtect emits vast numbers of multi‑byte `0F 1F` NOPs (e.g. `0F 1F C1` = `nop ecx`). Under Rosetta 2 some forms of `0F 1F` erroneously raise an illegal‑instruction exception (`EXC_BAD_INSTRUCTION`), triggering an infinite SEH recursive fault loop and stack overflow before the game loads.

**Fix:** In `segv_handler`, when an illegal‑instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB, displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact.

**Patch file:** `patches/stage1-macos/0001-handle_cet_nop-0F-1F.patch`

### 2.2 Privileged instruction (`mov cr3`) classification

**Problem:** The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti‑VM probe. On real x86 or Linux this causes a General Protection Fault (`#GP`) → Wine delivers `EXCEPTION_PRIV_INSTRUCTION`, which ACE’s SEH handler expects. Under Rosetta 2 the same instruction generates an *invalid opcode* fault, which Wine translates to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE receives the wrong exception code and aborts with “driver error 13”.

**Fix:** Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine’s existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behaviour.

**Patch file:** `patches/stage1-macos/0002-privileged-instruction-except-code.patch`

> Both fixes are **general CrossOver‑on‑Apple‑Silicon bugs** (they affect any VMProtect/TenProtect‑protected title) and are worth upstreaming to CodeWeavers (referencing WineHQ Bug 45083).

---

## 3. Stage 2 — dw‑proton Anti‑Cheat Patches

These patches are ported from the Linux [dw‑proton (Dawn Winery)](https://dawn.wine/) project. They are stored in `patches/stage2-dwproton/` (excluding the `ace-core` sub‑directory, which is described in §4). All of them were verified against dw‑proton release `11.0‑7`.

### 3.1 `KiUser*Dispatcher` int3 spoof

**Purpose:** tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

**Files modified:** `dlls/kernel32/module.c`  
**Arch guard:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build (i.e. the Rosetta‑translated CrossOver).  
**Gate:** matches processes named `Endfield.exe` or `EM‑Win64‑Shipping.exe`; can be force‑enabled with `PROTON_ENABLE_INT3_HACK=1`.

**Patch file:** `patches/stage2-dwproton/misc/0009-int3-stub-spoof.patch` (and the gating patch `0010`).

### 3.2 `NtDelayExecution` via QPC timing

**Purpose:** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high‑resolution QueryPerformanceCounter (QPC) spin loops avoids anti‑cheat timeouts.

**File modified:** `dlls/ntdll/unix/sync.c`  
**Note:** Validated on Linux x86_64; under Rosetta 2 + CrossOver MSync the busy‑wait timing may diverge.

**Patch file:** `patches/stage2-dwproton/misc/0004-ntdelayexecution-qpc.patch`

### 3.3 `ntoskrnl.exe` em‑backports (17 kernel routines)

**Purpose:** ACE communicates with its Windows kernel driver (`ACE‑BASE.sys`) which expects standard NT kernel exports. The backports implement or stub the missing functions.

**Files modified:** `dlls/ntoskrnl.exe/ntoskrnl.c`, `ntoskrnl.exe.spec`, `sync.c`  
**Full list:** `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`, `MmGetVirtualForPhysical`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `PsGetContextThread`, `KeCapturePersistentThreadState`, `MmGetPhysicalMemoryRanges`, `PsGetProcessPeb`, plus a `create_process_object` fix.

**Patch directory:** `patches/stage2-dwproton/em-backports/` (files `0001`–`0017`).

### 3.4 Additional dw‑proton misc patches

The `misc/` directory also contains several smaller patches that are part of the dw‑proton set:

| Patch | Description |
|-------|-------------|
| `0001` | `mmdevapi` allow winealsa under `PROTON_USE_WINE…` |
| `0005`–`0007` | `wdfldr.sys` stubs (WDF loader binding for `ace‑base.sys`) |
| `0008` | `ntoskrnl.exe` stub `KeGetCurrentIrql` |
| `0009` | `win32u` fix `NtUserEnableMouseInPointer` |
| `0010` | `kernelbase` delay return for `VersionService.exe` (timing) |
| `0011` | `ntdll` stop unwinding on access violation |
| `0012` | `winex11` skip some overlay windows (X11‑only, macOS‑irrelevant) |

---

## 4. ACE‑CORE Patches (Late‑2026 Regression)

In October 2026 Endfield updated its kernel driver from `ACE‑BASE.sys` to a hardened `ACE‑CORE*.sys`. The new driver bug‑checks (`KeBugCheckEx 0x65636157`) unless two conditions are met:

1. The `DriverInit` return address must have bits 48–63 set (kernel‑space indicator).  
2. A running `lsass.exe` process must exist.

The patches in `patches/stage2-dwproton/ace-core/` address these requirements. They are ported from the downstream fork [`mary‑ext/crossover‑wine‑endfield`](https://github.com/mary-ext/crossover-wine-endfield).

| Patch | Downstream ID | What it fixes |
|-------|---------------|---------------|
| `0001` | — | Implement the seven new `ntoskrnl.exe` imports requested by `ACE‑CORE*.sys` (e.g. `KeTryToAcquireGuardedMutex`, `KeIpiGenericCall`, `KeGetProcessorNumberFromIndex`). |
| `0002` | `upstream/0006` | Update the driver security cookie after relocation. |
| `0003` | `dwproton/0004` (`09a9cb034e`) | **The `0x65636157` fix** — sets bits 48‑63 of the `DriverInit` return address on the stack. |
| `0004` | `dwproton/0005` | `MmCopyMemory` export (stub) + `MM_COPY_ADDRESS` in `wdm.h`. |
| `0005` | `dwproton/0006` | `DriverExtension->ServiceKeyName` must be the bare service name. |
| `0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was a `@ stub`). |
| `0007` | `macos/0007` | **`lsass.exe` requirement** — adds a stub `lsass.exe` and starts it from `wineboot`. |
| `0008`–`0009` | `upstream/0024`, `0002` | Kernel object constructors for tokens and directories (needed by `wineserver`). |
| `0010`–`0014` | Various | MDL/section‑view implementations, `PsGetContextThread` thunk, parity stubs. |

> **Hardware test status:** The `0x65636157` bug‑check is fixed and verified. A residual, cosmetic `KeBugCheckEx 0x65636154` (“Tace”) remains from a watchdog thread; gameplay is unaffected. See [14‑ace‑core‑regression.md](project-information/14-ace-core-regression.md) for the full analysis.

---

## 5. Script Reference

All automation scripts live in [`scripts/`](../scripts). They are designed to be run from the root of the repository.

### 5.1 `build-wine.sh`

Builds the patched Wine from source. This is a one‑shot script that chains several phases.

**Usage:**
```bash
./scripts/build-wine.sh all          # deps → fetch → apply patches → configure → build
```bash

**Phases (can be run individually):**
```bash
./scripts/build-wine.sh deps        # Homebrew dependencies (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch       # Download CrossOver 26.3 Wine source (~142 MB), git‑init it
./scripts/build-wine.sh apply       # git apply all patches (stage1 + stage2 + ace‑core)
./scripts/build-wine.sh configure   # 64‑bit‑only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build       # make -j
```yaml

**Key environment variables:**
- `WINE_VERSION` – defaults to the pinned CrossOver 26.3 source.
- `JOBS` – number of parallel make jobs (default: `sysctl -n hw.ncpu`).
- `SKIP_*` – skip individual phases (e.g. `SKIP_FETCH=1`).

**Output:** a minimal 64‑bit Wine build tree under `build/wine-build64/`.

### 5.2 `swap-into-crossover.sh`

Deploys the patched Wine modules into a copy of CrossOver, creating `/Applications/CrossOver_Endfield_Patch.app`.

**Usage:**
```bash
./scripts/swap-into-crossover.sh
```bash

**What it does:**
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps the three core patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 spoof)
  - `lib
