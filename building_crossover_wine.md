# Engineering Reference: Endfield FineWine - CrossOver Wine Building Guide

## Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project addresses the "Installs, Will Not Run" limitation that CodeWeavers previously assigned to this title.

## Key Features

- ✅ VMProtect/TenProtect compatibility (tpshell workaround)
- ✅ ACE anti-cheat support (dw-proton patches)
- ✅ Graphics translation (D3DMetal/DXMT/MoltenVK)
- ✅ Rosetta 2 signal handling fixes
- ✅ Kernel driver stubs (ntoskrnl.exe backports)
- ✅ Performance optimizations (120 FPS on M4 Pro)

## Table of Contents

1. [Project Overview](#project-overview)
2. [System Requirements](#system-requirements)
3. [Building CrossOver Wine](#building-crossover-wine)
4. [Module Swapping Architecture](#module-swapping-architecture)
5. [Graphics Backend Selection](#graphics-backend-selection)
6. [Anti-Cheat Compatibility](#anti-cheat-compatibility)
7. [Installation & Setup](#installation--setup)
8. [Troubleshooting](#troubleshooting)
9. [Performance Optimization](#performance-optimization)
10. [Contributing Guidelines](#contributing-guidelines)

---

## Project Overview

### Purpose & Scope

Endfield_FineWine provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. This project is categorized as **compatibility work** (similar to Valve's Proton on Linux) with the following characteristics:

- **No in-game advantages** - purely rendering and compatibility fixes
- **No modified game logic** - preserves original game behavior
- **No DRM circumvention** - respects existing licensing
- **No anti-cheat bypass** - adjusts the environment to allow ACE services to run uninterrupted

### Technical Architecture

The solution combines three core components:

1. **Rosetta 2 Signal Handling Fixes** - Two novel bug fixes for macOS Apple Silicon
2. **dw-proton Anti-Cheat Port** - 17 ntoskrnl.exe kernel backports and dispatcher spoofing
3. **Surgical Module Replacement** - Only 3 Wine modules swapped while preserving CrossOver's ecosystem

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"]
    --> Armor["Protector Armor (VMProtect/TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

---

## System Requirements

### Minimum Hardware & Software

| Requirement | Specification | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M1/M2/M3/M4; Intel not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on 27.0, 26.5, 26.2 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From codeweavers.com |
| **Xcode CLT** | `xcode-select --install` | Required for build tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **Disk Space** | ~5 GB for build tree | ~10 min build on 10-core M4 |
| **Time** | ~20-60 minutes | Build duration varies |

### Recommended Development Environment

```bash

# Create a dedicated workspace

mkdir -p ~/dev/Endfield_FineWine
cd ~/dev/Endfield_FineWine

# Ensure Rosetta is installed

softwareupdate --install-rosetta --agree-to-license

# Install Homebrew if not present

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required packages

brew install bison gcc mingw-w64 meson pkg-config
```bash

---

## Building CrossOver Wine

### Prerequisites

Before building, ensure you have:

1. **A valid CrossOver 26.3 installation** at `/Applications/CrossOver.app`
2. **Rosetta 2** installed and active
3. **Sufficient disk space** (~5 GB for the build tree
4. **Sufficient time** (20-60 minutes)

### Building Process

The build process is intentionally **minimal** and **64-bit-only** (Endfield is 64-bit only):

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build: deps -> fetch -> patch -> configure -> build

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```bash

### Build Script Options

The build script supports several options:

```bash

# Build dependencies only

./scripts/build-wine.sh deps

# Fetch Wine source only

./scripts/build-wine.sh fetch

# Apply patches only

./scripts/build-wine.sh apply

# Configure only

./scripts/build-wine.sh configure

# Build only (after configure)

./scripts/build-wine.sh build
```yaml

### Build Output

After successful build, you'll have:

- `build/wine-build64/` - The built Wine modules
- `build/*.log` - Build logs for troubleshooting
- `build/wine-build64/dlls/ntdll/ntdll.so` - Patched ntdll.so
- `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` - Patched kernel32.dll
- `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` - Patched ntoskrnl.exe

---

## Module Swapping Architecture

### Overview

Instead of compiling and replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Surgical Module Replacement

The swap process is **surgical** - only three core modules are replaced while preserving all other CrossOver functionality:

1. **Backup original modules** with `.cxorig` extensions
2. **Copy patched modules** from the build directory
3. **Apply `LC_RPATH` corrections** to `ntdll.so` for D3DMetal compatibility
4. **Re-sign the bundle** with ad-hoc signature for macOS security

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Graphics Backend Selection

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend-Specific Considerations

#### DXMT (Recommended)

DXMT is independent of the D3DMetal/GPTK payload, so GPTK4 is not required for this path. TAAU is the recommended first upscaler on stock DXMT. DLSS upscaling works through MetalFX when DXMT includes the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

#### D3DMetal (GPTK4 Required)

GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior.

#### Vulkan (Alternative)

Vulkan renders via MoltenVK when using MoltenVK **1.4.2+** (see [KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)). CrossOver 26.2's bundled MoltenVK 1.2.10 has a swapchain recreation bug that causes a black window after an FPS change — upgrading to 1.4.2 (as `swap-into-crossover.sh` now does by default) resolves this.

---

## Anti-Cheat Compatibility

### The Problem

Arknights: Endfield was previously blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### The Solution

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

### Novel Discoveries: Rosetta 2 Bug Fixes

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

#### 1. `ntoskrnl.exe` backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:

- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- Token & security: `PsReferencePrimaryToken`
- Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

#### 2. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

#### 3. `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granulary. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

---

## Installation & Setup

### Quick Start

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on its main page: it creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

### Manual Build and Installation

#### Step 1: Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

#### Step 2: Deploy into CrossOver — scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

#### Step 3: Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it: download the Windows launcher from [endfield.gryphline.com](https://end
