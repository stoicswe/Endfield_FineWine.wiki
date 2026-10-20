# Endfield_FineWine – Installation & Setup Guide

**Endfield_FineWine** is a compatibility layer that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on Apple Silicon macOS via a custom‑patched **CrossOver** Wine build. This document covers all supported installation methods, system requirements, platform‑specific steps, and troubleshooting.

---

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 1️⃣ Pip (Python package)  
  - 2️⃣ Conda (Anaconda/Miniconda)  
  - 3️⃣ Source build (recommended for full control)  
4. [Platform‑Specific Instructions](#platform-specific-instructions)  
  - Windows  
  - macOS (Apple Silicon)  
  - Linux  
5. [Dependency Installation](#dependency-installation)  
6. [Verification Steps](#verification-steps)  
6. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
7. [Docker (Not applicable)](#docker-not-applicable)  
8. [Related Documentation](#related-documentation)  

---

## Overview

Endfield_FineWine is a **compatibility layer** that:

- Patches **CrossOver** (Wine) to support the **ACE anti‑cheat** and the **VMProtect/TenProtect** protector used by Endfield.  
- Provides a **D3DMetal** graphics backend (via Apple’s Game Porting Toolkit or DXMT) so the game can render on macOS.  
- Supplies scripts and configuration files to **build**, **swap**, **sign**, and **launch** the patched Wine bundle.

> **Important:** The game itself is **not** redistributed. You must own a licensed copy of **Arknights: Endfield** and a **licensed CrossOver** installation (26.3 or newer) to use this project.

---

## System Requirements & Prerequisites

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | Apple Silicon (M1/M2/M3/M4) or Intel x86_64 (via Rosetta 2) | Apple Silicon M4 Pro (12‑core) |
| **GPU** | Integrated GPU (Metal‑compatible) | Apple GPU M4 Pro (24 GB unified memory) |
| **RAM** | 8 GB | 16 GB – 24 GB (for 16 GB‑class Macs) |
| **macOS** | 15 (Sequoia) or newer | 15 (Sequoia) / 16 (Ventura) |
| **CrossOver** | 26.3 (or 27 Preview) | 26.3 / 27 Preview |
| **Rosetta 2** | Required for x86_64 builds | Installed via `softwareupdate --install-rosetta` |
| **Xcode Command Line Tools** | `xcode-select --install` | Same |
| **Homebrew** (macOS) or appropriate package manager (Linux) | – | – |
| **Internet** | Required for downloading dependencies | – |

### Additional notes for each platform

| Platform | Special notes |
|----------|---------------|
| **Windows** | Must run **CrossOver 26.3** (or newer). No Rosetta needed. |
| **macOS (Apple Silicon)** | Use **native arm64** CrossOver if possible; otherwise run the **x86_64** build under Rosetta 2. |
| **Linux** | Use a native **x86_64** CrossOver build (no Rosetta). The `win32on64` scheme is **not** needed. |

---

## Installation Methods

### 1️⃣ Pip (Python package)

> **Use only if you already have a working Python environment** and want a quick, non‑compiled install.  

```bash

# 1. Create a virtual environment (optional but recommended)

python3 -m venv endfield-env
source endfield-env/bin/activate   # Windows: endfield-env\Scripts\activate

# 2. Install Endfield_FineWine from PyPI (if available)

pip install endfield-finewine
```python

*If the package is not on PyPI, skip to the **Source build** section.*

---

### 2️⃣ Conda (Anaconda/Miniconda)

```bash

# 1. Create a new conda environment

conda create -n endfield-finewine python=3.11 -y
conda activate endfield-finewine

# 2. Install the package (if on conda‑forge)

conda install -c conda-forge endfield-finewine
```text

*If the conda package does not exist, proceed to the source build.*

---

### 3️⃣ Source Build (recommended)

The **source build** gives you full control over the patched Wine version, the exact modules to swap, and the ability to sign the bundle correctly.

#### 3.1 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 3.2 Install build‑time dependencies

| OS | Command |
|----|---------|
| **macOS** | ```bash\nbrew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2\n# If you need the patched clang/llvm, see the “cx-llvm” bottle (see §04).\n``` |
| **Windows** | Install **Visual Studio 2022** (Desktop development with C++), **MSYS2** (for mingw‑w64), and **Git**. Then run the installer script that pulls the required packages. |
| **Linux** | ```bash\nsudo apt update && sudo apt install -y build-essential meson ninja-build pkg-config libfreetype6-dev libgnutls-openssl27-dev libvulkan-dev libsdl2-dev\n``` |

#### 3.3 Configure & Build the patched Wine

```bash

# 1. Export the compiler (use the patched clang if you have it)

export CC=clang
export CXX=clang++

# 2. Configure the 64‑bit build (adjust paths as needed)

mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local \
  -DCMAKE_C_FLAGS="-O2 -march=native" \
  -DCMAKE_CXX_FLAGS="-O2 -march=native"

# 3. Build (adjust -j to your core count)

make -j$(nproc)
```bash

> **Tip:** The `scripts/build-wine.sh` helper script automates the above steps and also applies the required patches (`patches/stage1-macos/`, `patches/stage2-dwproton/`, etc.).

#### 3.4 Swap the patched Wine into CrossOver

```bash

# Assuming you have a copy of CrossOver 26.3 at /Applications/CrossOver.app

./scripts/swap-into-crossover.sh \
  --crossover-dir "/Applications/CrossOver.app" \
  --wine-build-dir "$PWD/build/wine64" \
  --bottle-name "Arknights Endfield"
```bash

The script:

1. Copies the original CrossOver bundle to a new location (`CrossOver_Endfield_Patch.app`).  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑signs the bundle with an ad‑hoc signature (`codesign --force --sign -`).  
4. Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

> **Result:** You now have a **double‑clickable** `Arknights Endfield.app` next to the patched CrossOver bundle.

#### 3.5 Create the game bottle

```bash

# Inside the patched CrossOver bundle

./scripts/create-bottle.sh \
  --bottle-name "Arknights Endfield" \
  --backend "dxmt" \
  --graphics-backend "dxmt" \
  --dlss "taau" \
  --msync "1"
```javascript

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with the **DXMT** backend (the recommended D3D11→Metal path) and enables TAAU upscaling.

#### 3.6 Install the game

1. Launch the **`Arknights Endfield.app`** (the double‑clickable alias).  
2. The Gryphline launcher will download the game files into the bottle.  
3. Log in, let the launcher finish installing, and you’re ready to play.

---

## Platform‑Specific Instructions

### Windows

1. **Install CrossOver 26.3** (or newer) from the official site.  
2. **Run the installer** and create a new bottle named `Arknights Endfield`.  
3. Follow the **source‑build** steps (Section 3) **on a Windows machine** (use MSYS2 + mingw‑w64).  
4. Run `./scripts/swap-into-crossover.sh` with the appropriate `--crossover-dir` and `--wine-build-dir` arguments.  
5. Create the bottle with `./scripts/create-bottle.sh` (same options as macOS).  
4. Launch via the **`Arknights Endfield.app`** alias.

---

### macOS (Apple Silicon)

1. **Install Rosetta 2** (if you plan to use an x86_64 build):  

   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

3. **Install Homebrew** (if not present):  

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

4. **Install dependencies** (see §5).  

5. **Build the patched Wine** (Section 3.3) **under Rosetta** (run the terminal under Rosetta, e.g. `arch -x86_64 zsh`).  

6. **Swap the modules** using `./scripts/swap-into-crossover.sh` (see 3.4).  

7. **Create the bottle** with `./scripts/create-bottle.sh` (DXMT backend, TAAU, MSync).  

8. **Launch** the game via the `Arknights Endfield.app` alias.  

> **Note:** The macOS‑specific “off‑limits” warning for **MacBook Air** (no active cooling) applies – use a MacBook Pro, Mac mini, or Mac Studio for sustained performance.

---

### Linux

1. Install the required packages (see §5).  
2. Build the patched Wine as described in §3.3 (no Rosetta needed).  
3. Run `./scripts/swap-into-crossover.sh` pointing at your CrossOver installation.  
4. Create the bottle with `./scripts/create-bottle.sh` (choose `dxmt` or `dxvk` as needed).  
5. Launch the game via the Gryphline launcher or the `Arknights Endfield.app` alias.

---

## Dependency Installation

| Dependency | macOS (Homebrew) | Windows | Linux |
|----------|----------------|---------|-------|
| **bison** | `brew install bison` | Install via MSYS2 (`pacman -S mingw-w64-x86_64-bison`) | `sudo apt install bison` |
| **mingw-w64** (Windows) | – | `pacman -S mingw-w64-x86_64-toolchain` (via MSYS2) | `sudo apt install mingw-w64` |
| **meson** | `brew install meson` | `pacman -S mingw-w64-x86_64-meson` | `sudo apt install meson` |
| **pkg-config** | `brew install pkg-config` | – | `sudo apt install pkg-config` |
| **freetype** | `brew install freetype` | – | `sudo apt install libfreetype6-dev` |
| **gnutls** | `brew install gnutls` | – | `sudo apt install libgnutls-openssl27-dev` |
| **moltenvk** (Metal Vulkan) | `brew install molten-vk` | – | `sudo apt install moltenvk` |
| **sdl2** | `brew install sdl2` | – | `sudo apt install libsdl2-dev` |
| **cross‑over** (CrossOver binary) | Download from <https://www.codeweavers.com/crossover> | Same | – |
| **Xcode Command Line Tools** (macOS) | `xcode-select --install` | – | – |

> **Tip:** Keep a `requirements.txt` (or `environment.yml` for conda) in the repo root; the CI scripts use it to verify the environment.

---

## Verification Steps

1. **Check the patched Wine version**  

   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine64 --version

# Expected: Wine 11.0 (or later) – the exact version printed by the script.

```bash

2. **Confirm the bottle configuration**  

   ```bash
   cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Verify CX_GRAPHICS_BACKEND = dxmt, CX_ACTIVE_GRAPHICS_BACKEND = dxmt, etc.

```bash

3. **Run a quick test launch**  

   ```bash
   ./scripts/launch-endfield.sh   # uses WINEDEBUG=light by default
```bash

   *If the game reaches the login screen and you can see the “Enter your account” prompt, the installation succeeded.*

4. **Check logs for errors**  

   ```bash
   tail -n 20 ~/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt
```bash

   Look for lines containing `err:` or `warning:` that indicate a failure.

---

## Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature is broken (missing quarantine removal or ad‑hoc signing). | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **Game crashes immediately after launch** | Wrong graphics backend (e.g., Vulkan instead of DX11). | In the launcher, select **“Launch with DirectX 11”** or start with the flag `-force-d3d11`. |
| **White / blank screen** | DX12/Vulkan not supported by the bundled MoltenVK, or missing DXMT fix. | Use the **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`) and ensure you have the **DXMT NGX resource‑parameter fix** (see [graphics-performance.md](graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds)). |
| **“Failed to inject d3d11.dll”** (XXMI Launcher) | Module‑name collision – Wine is loading its own builtin `d3d11.dll` before the mod. | Add `WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b"` to the bottle’s `cxbottle.conf` or set the environment variable `WINEDEBUG=+loaddll` to see which DLL is actually loaded. |
| **ACE “driver error 13” returns** | Patched `ntoskrnl.exe` not loaded or missing `lsass.exe` stub. | Ensure `scripts/build-wine.sh` includes the **`ace-core/0007`** patch (adds the `lsass.exe` stub) and that the bottle’s `cxbottle.conf` has `CX_GRAPHICS_BACKEND=dxmt`. |
| **High CPU usage / stutter** | Rosetta 2 translation overhead or memory pressure on 16 GB Macs. | Close background apps, cap FPS to 60 (`D3DM_MAX_FPS=60`), and consider lowering texture quality. |
| **“Operation not permitted” when signing** | The bundle still carries a `com.apple.quarantine` xattr. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` before re‑signing. |
| **Launcher crashes (QtWebEngineProcess.exe)** | Chromium renderer incompatibility under Wine. | Use the **direct wine path** (`scripts/launch-endfield.sh`) or the **double‑clickable `Arknights Endfield.app`** that bypasses the GUI launcher. |

---

## Docker (Not applicable)

> **Docker is not supported** for this project. The installation relies on native macOS system libraries, SIP, and code‑signing that Docker containers cannot provide.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| **[installation.md](installation.md)** | Full step‑by‑step guide (mirrors this page) with additional screenshots. |
| **[graphics-performance.md](graphics-performance.md)** | Detailed performance tuning, backend selection, and DLSS/FSR options. |
| **[troubleshooting.md](troubleshooting.md)** | In‑depth FAQ for common failure modes. |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured resource usage on 16 GB Macs, memory‑pressure freeze detection, and optimal settings. |
| **[13-working-solution.md](13-working-solution.md)** | The complete “working solution” – the exact patch set, build steps, and launch commands that got Endfield running. |
| **[04-building-crossover-wine.md](04-building-crossover-wine.md)** | Detailed build instructions for the patched Wine source. |
| **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** | How to safely replace CrossOver’s binaries and sign the bundle. |
| **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** | How to spoof Windows version and hide Wine exports without rebuilding. |
| **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** | Full inventory of the dw‑proton ACE patches (int3 hack, ntoskrnl backports, QPC timing). |

---

## Quick‑Start Cheat Sheet

```bash

# 1️⃣  Install dependencies (macOS example)

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# 2️⃣  Build patched Wine

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all   # builds, applies patches, produces wine64

# 4️⃣  Swap into CrossOver (adjust paths if needed)

./scripts/swap-into-crossover.sh \
  --crossover-dir "/Applications/CrossOver.app" \
  --wine-build-dir "$PWD/build/wine64"

# 5️⃣  Create the bottle

./scripts/create-bottle.sh \
  --bottle-name "Arknights Endfield" \
  --backend "dxmt" \
  --graphics-backend "dxmt" \
  --dlss "taau" \
  --msync "1"

# 6️⃣  Launch the game

open /Applications/CrossOver_Endfield_Patch.app   # or double‑click the alias
```text

---

**End of Guide**  

*For any further questions, open an issue on the repository or consult the linked documentation.*
