# Building Crossover Wine for Endfield_FineWine

Arknights: Endfield runs on Apple Silicon macOS under a **custom-patched CrossOver Wine**. This guide walks you through building the patched Wine, deploying it into CrossOver, creating the game’s bottle, and launching Endfield. It covers both the automated patcher workflow and a full manual build.

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites & Requirements](#prerequisites--requirements)
3. [Quick Start – Using the Patcher App](#quick-start--using-the-patcher-app)
  - [Using the Latest Release Patcher](#using-the-latest-release-patcher)
  - [Manual Build and Installation](#manual-build-and-installation)
4. [Cloning and Building Locally](#cloning-and-building-locally)
5. [Swapping Modules into CrossOver](#swapping-modules-into-crossover)
6. [Creating the Bottle and Installing the Game](#creating-the-bottle-and-installing-the-game)
7. [Graphics Backends & Upscaling](#graphics-backends--upscaling)
8. [Technical Architecture (Under the Hood)](#technical-architecture--under-the-head)
9. [Performance Benchmarks](#performance-benchmarks)
10. [Troubleshooting](#troubleshooting)
11. [License & Ethics](#license--ethics)
12. [Related Documentation](#related-documentation)

---

## 1. Overview

Arknights: Endfield was rated *"Installs, Will Not Run"* on macOS because three layers blocked it:

1. **VMProtect / TenProtect ("tpshell") protector** (`EndfieldBase.dll`)
2. **ACE Anti-Cheat Expert** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

This project provides **patches to CrossOver's LGPL Wine**, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game—you bring your own licensed copies.

> ⚠️ These patches allow Endfield's anti-cheat to operate uninterrupted. Running the game in unsupported configurations may violate its Terms of Service; take on the risks yourself.

---

## 2. Prerequisites & Requirements

| Component          | Requirement                                                                                              | Notes                                                                                          |
|--------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| **Mac**            | Apple Silicon (M-series); **Intel not supported**                                               | Tested on M4 Pro (12-core, 24 GB), M3, base M1/M2/M3/M4 (16 GB)                            |
| **macOS**          | 15 (Sequoia) or newer — tested on 27.0 / 26.5                                                   | Rosetta 2 required: `softwareupdate --install-rosetta --agree-to-license`                     |
| **CrossOver**      | 26.3, licensed, from [CodeWeavers](https://www.codeweavers.com/crossover)                       |                                                                                      |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh)                                           |                                                                  |
| **Disk / time**    | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on CI runner) |                                                                                      |

---

## 3. Quick Start – Using the Patcher App

Use the **latest available release patcher** found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases):

### Option A: Automated Setup (Recommended)

1. **Download** the patcher from the releases page.
2. Open `/Applications/CrossOver_Endfield_Patch.app`.
3. Choose **Automated Setup…**:
  - Creates the patched CrossOver copy.
  - Optionally installs **Apple's GPTK4 / D3DMetal 4**.
  - Offers to download the Gryphline installer.
  - Creates the bottle named **"Arknights Endfield"** (Windows 11 64-bit, D3DMetal + DLSS + MSync).
  - Starts the installer.

   > **Important:** Fresh installs order matters. Patch CrossOver first, then create the bottle and install from the patched app. Delete stock launcher files (`~/Applications/CrossOver/…`) and re-create from the patched copy.

4. Once the game is installed, start it from the **Gryphline launcher** with **Launch with DirectX 11**.

### Option B: Manual Build and Installation

See **Section 4** for step-by-step instructions.

---

## 4. Manual Build and Installation

### 4.1 Dependencies

| Type | Details                                                                                             |
|------|-----------------------------------------------------------------------------------------------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported**                                                |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5                                                    |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license`                                    |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)                   |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh)                                            |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on CI runner) |

### 4.2 Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh deps        # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

**Notes:**
- No `cx-llvm` / `win32on64` needed. Endfield is 64-bit only, so this builds a 64-bit-only Wine with standard toolchain.
- The patch set applies automatically.
- Full output of every step is written to `build/*.log`. Piped output: set `NO_UI=1` to force plain log.

### 4.3 Swap-into-Crossover

Deploy the built patched Wine into a fresh copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle, verifies, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### 4.4 Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it:

- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*.
- Or run the command-line version:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" -force-d3d11
```bash

Prefer the GUI? The patcher's **Automated Setup…** does everything automatically.

---

## 5. Swapping Modules into CrossOver (Detailed)

Only **three core modules** are swapped:

| Module                | Location in CrossOver | Responsibility                                                                 |
|-----------------------|-----------------------|-------------------------------------------------------------------------------|
| `ntdll.so`           | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing                         |
| `kernel32.dll`       | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof                                                  |
| `ntoskrnl.exe`       | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports (ACE kernel service stubs)                      |

All other libraries remain stock CodeWeavers binaries.

###
