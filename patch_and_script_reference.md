# Patch & Script Reference — Endfield_FineWine

> **Section:** How It Works  
> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon  
> **Status:** Reference documentation for the patch set and automation scripts  
> **Related:** [Installation](../installation.md) · [Technical Architecture](../technical.md) · [Troubleshooting](../troubleshooting.md) · [Patches README](../patches/README.md) · [Scripts README](../scripts/README.md)

This page is the consolidated reference for every patch and script in the Endfield_FineWine project. It explains what each patch does, where it lives, how the scripts use it, and how to run, audit, or extend the tooling yourself.

---

## Table of Contents

1. [Patch Reference](#patch-reference)
  - [Stage 1 — macOS / Rosetta 2 fixes](#stage-1-macos--rosetta-2-fixes)
  - [Stage 2 — dw-proton ACE backports](#stage-2--dw-proton-ace-backports)
  - [ACE-CORE regression patches](#ace-core-regression-patches)
  - [Patch licensing & provenance](#patch-licensing--provenance)
2. [Script Reference](#script-reference)
  - [Build pipeline scripts](#build-pipeline-scripts)
  - [Deployment scripts](#deployment-scripts)
  - [Bottle & launch scripts](#bottle--launch-scripts)
  - [Utility & capture scripts](#utility--capture-scripts)
3. [End-to-End Workflow](#end-to-end-workflow)
4. [Running Scripts Step-by-Step](#running-scripts-step-by-step)
5. [Troubleshooting Patches & Scripts](#troubleshooting-patches--scripts)
6. [Related Documentation](#related-documentation)

---

## Patch Reference

The project applies patches to CrossOver's Wine 11.0 source tree. Patches are grouped into **stages** that reflect the order they were discovered and applied:

```javascript
patches/
├── stage1-macos/          # Novel Rosetta 2 signal-handling fixes (this project)
├── stage2-dwproton/       # Ported from dw-proton (Dawn Winery) Linux ACE patches
│   ├── em-backports/      # ntoskrnl.exe kernel function implementations
│   ├── misc/              # int3 dispatcher spoof, QPC timing, etc.
│   └── ace-core/          # ACE-CORE driver regression fixes (Oct 2026)
└── README.md              # Licensing & provenance (LGPL-2.1-or-later)
```javascript

Only **three Wine modules** are ultimately swapped into CrossOver:

| Module | Path in CrossOver | Contains |
|--------|-------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (+ ACE-CORE exports) |

---

### Stage 1 — macOS / Rosetta 2 fixes

**Location:** `patches/stage1-macos/`  
**File:** `dlls/ntdll/unix/signal_x86_64.c`  
**Origin:** Original research by this project (not from dw-proton)

These two fixes live in Wine's x86_64 Unix signal handler and correct bugs in how Apple's Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on Apple Silicon.

#### Fix 1 — Multi-byte NOP (`0F 1F`) skip

**Problem:** VMProtect/TenProtect ("tpshell") in `EndfieldBase.dll` emits hundreds of thousands of multi-byte `0F 1F` NOP instructions (e.g. `0F 1F C1` = `nop ecx`). On real x86 hardware these are harmless no-ops. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH handling and an infinite collided-unwind / stack-overflow loop before the game loads.

**Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (ModR/M, optional SIB, displacement) and advance `RIP` past the instruction. A `0F 1F /0` NOP has zero side effects, so skipping it is semantically exact and safe.

**Result:** VMProtect executes without crashing; the protector runs and ACE loads.

#### Fix 2 — Privileged instruction classification (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 or Linux/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler expects that code and continues. Under Rosetta 2, `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this to `EXCEPTION_ILLEGAL_INSTRUCTION`, ACE failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

> **Upstreaming note:** Both are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and are worth reporting to CodeWeavers.

---

### Stage 2 — dw-proton ACE backports

**Location:** `patches/stage2-dwproton/`  
**Origin:** [dw-proton / Dawn Winery](https://dawn.wine/) — Linux ACE patches ported to CrossOver Wine 11.0

Linux's dw-proton solved ACE anti-cheat execution under Proton. These patches port that work to CrossOver:

#### 1. `ntoskrnl.exe` backports (17 kernel routines)

ACE's user-mode component calls Windows kernel APIs that stock Wine leaves unimplemented. The backports implement or stub:

| Function | Purpose |
|----------|---------|
| `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | Guarded mutex primitives |
| `PsGetProcessSessionId` | Process session metadata |
| `PsGetProcessCreateTimeQuadPart` | Process creation time |
| `PsGetThreadProcess` | Thread → process lookup |
| `PsGetProcessImageFileName` | Process image name |
| `SeLocateProcessImageName` | Security image-name lookup |
| `PsReferencePrimaryToken` | Token & security |
| `KeRegisterBugCheckCallback` / `KeRegisterBugCheckReasonCallback` / `KeDeregisterBugCheckReasonCallback` | Bug-check callbacks |
| `MmGetVirtualForPhysical` | Memory translation |
| `MmGetPhysicalMemoryRanges` | Physical memory ranges |
| `PsGetContextThread` | Thread context |
| `KeCapturePersistentThreadState` | Thread state capture |

#### 2. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub (`0xCC`), satisfying the hook without exposing real dispatcher addresses.

> Patch comment in upstream: `/* workaround for tpshell */` (removed in later dw-proton refactors; the behavior remains).

#### 3. `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

---

### ACE-CORE regression patches

**Location:** `patches/stage2-dwproton/ace-core/`  
**Origin:** Downstream fork [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield), ported into this repo

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that bugchecks during `DriverEntry` (`KeBugCheckEx 0x65636157`). These patches address the new driver:

| Patch | Downstream ID | What it fixes |
|-------|---------------|---------------|
| `ace-core/0003` | `dwproton/0004` (`09a9cb034e`) | **`KeBugCheckEx 0x65636157`** — sets bits 48–63 of the `DriverInit` return address so ACE's "invoked by the kernel?" check passes |
| `ace-core/0007` | `macos/0007` | ACE-CORE scans for `lsass.exe` and fails without it; adds `lsass.exe` stub started from `wineboot` |
| `ace-core/0005` | `dwproton/0006` (`4acd1acf8a`) | `DriverExtension->ServiceKeyName` must be bare service name, not full registry path |
| `ace-core/0004` | `dwproton/0005` (`593daa15ba`) | `MmCopyMemory` export stub + `MM_COPY_ADDRESS` in `wdm.h` |
| `ace-core/0002` | `upstream/0006` | Driver security cookie update after relocation |
| `ace-core/0006` | `macos/0005` | Real `PsGetProcessExitStatus` (was a `@ stub`) |
| `ace-core/0010` | `dwproton/0007` (`84407729bf`) | Keep section views mapped while a locked MDL uses them |
| `ace-core/0014` | `dwproton/0008` (`dac7007ad0`) | `PsGetContextThread` thunk — required before login |
| `ace-core/0008` / `0009` | `upstream/0024` / `0002` | Kernel objects for **Token** and **Directory** types |
| `ace-core/0011` | downstream non-test bits | `FsRtlGetFileSize`, `PsGetProcessPeb`, `PsDereferencePrimaryToken`, `KdChangeOption` stubs |
| `ace-core/0012` | parity stubs | `Inbv*` family, `PsGetProcessExitProcessCalled`, `SeQueryInformationToken`, `IoGetBaseFileSystemDeviceObject` |
| `ace-core/0013` | upstream alignment | Aligns em-backports to current upstream implementations |
| `ace-core/0015` / `0016` | Ob callbacks | `ObRegisterCallbacks` dispatch + `IoThreadToProcess` |
| `ace-core/0017` | notify routines | Process/thread/load-image notify routines |
| `ace-core/0018` / `0019` | server-side routing | Cross-process Ob notifications + load-image notifications |

> **Hardware test status:** Compilation verified; the `0x65636157` entry bugcheck is fixed. A later `0x65636154` ("Tace") watchdog timeout remains cosmetic — gameplay is unaffected because the user-mode ACE path runs in its own process.

---

### Patch licensing & provenance

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) | MIT | Build/deploy/launch automation |
| Documentation (`docs/`) | MIT | Guides and research write-ups |
| Patches (`patches/`) | **LGPL-2.1-or-later** | Modifications to Wine; MIT cannot relicense them |
| `stage2-dwproton/` | Upstream dw-proton authors' rights | Retain original provenance |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later + Apache-2.0 | Patched Wine modules + MoltenVK |

This repo's source does **not** include Wine, CrossOver, Apple's GPTK, or the game. See [patches/README.md](../patches/README.md) for the corresponding-source offer.

---

## Script Reference

All scripts live in `scripts/`. They are designed to be run in order from the repository root:

```yaml
scripts/
├── build-wine.sh          # Build patched Wine (deps → fetch → patch → configure → build)
├── swap-into-crossover.sh # Deploy patched modules into a copy of CrossOver
├── create-bottle.sh       # Create the "Arknights Endfield" bottle
├── launch-endfield.sh     # Launch the game (with debug logging options)
├── make-launcher-app.sh   # Create the double-clickable Arknights Endfield.app alias
├── 01-capture-failure.sh  # Capture failure logs for bug reports
├── build-moltenvk.sh      # Build MoltenVK (optional, for Vulkan renderer)
├── package.sh             # Package patched modules
├── apply-modules.sh       # Apply modules to CrossOver copy
└── README.md              # Full script inventory
```python

---

### Build pipeline scripts

#### `scripts/build-wine.sh`

Builds the patched Wine from CrossOver 26.3 source. Subcommands:

| Subcommand | Purpose |
|------------|---------|
| `deps` | Install Homebrew dependencies (bison ≥3.0, mingw-w64, meson, pkg-config, etc.) |
| `fetch` | Download CrossOver 26.3 Wine source (~142 MB), git-init it |
| `apply` | `git apply` all 24 patches (verified to apply cleanly) |
| `configure` | Configure 64-bit-only Wine under `arch -x86_64` (Rosetta host) |
| `build` | `make -j` |
| `all` | Run deps → fetch → apply → configure → build in one shot |

**Example:**

```bash
cd Endfield_FineWine

# One-shot build (recommended)

./scripts/build-wine.sh all

# Or step-by-step for debugging

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```yaml

**Notes:**
- Builds **64-bit-only** Wine — no `cx-llvm` / `win32on64` needed because Endfield is 64-bit only.
- Build tree needs ~5 GB disk; ~10 min on a 10-core M4, 1.5–2.5 h cold on CI's 3-vCPU runner.
- Output lands in `build/wine-build64/`.

---

### Deployment scripts

#### `scripts/swap-into-crossover.sh`

Copies `/Applications/CrossOver.app`, swaps in the patched modules, re-seals the bundle,
