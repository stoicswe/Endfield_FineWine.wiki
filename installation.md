# Endfield_FineWine Installation Guide

*Endfield_FineWine* is a compatibility layer that lets **Arknights: Endfield** run on Apple Silicon macOS (and, with the appropriate setup, on Windows and Linux) by using a custom‑patched version of **CrossOver** (Wine).  
The guide below covers every way you can install the tool, the system requirements, platform‑specific steps, dependencies, verification, and troubleshooting.

---  

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 3.1 [Pip (Python package)](#pip)  
  - 3.2 [Conda (conda‑forge)](#conda)  
  - 3.3 [Source / Build from Git](#source)  
4. [Platform‑Specific Instructions](#platform-specific-instructions)  
  - 3.4 [Windows](#windows)  
  - 3.5 [macOS (Apple Silicon)](#macos)  
  - 3.6 [Linux (x86_64)](#linux)  
5. [Dependency Installation](#dependency-installation)  
6. [Verification Steps](#verification-steps)  
7. [Troubleshooting](#troubleshooting)  
8. [Related Documentation & Links](#related-documentation--links)  

---  

## 1. Overview

Endfield_FineWine is **not** a game; it is a set of patches to **CrossOver** (Wine) plus scripts that:

- Build a patched Wine binary (`wine64` / `wine32on64`) that contains the required anti‑cheat and Rosetta‑2 fixes.  
- Deploy the patched binaries into a copy of the official CrossOver app (`CrossOver_Endfield_Patch.app`).  
- Create a CrossOver bottle named **“Arknights Endfield”**, install the game via the Gryphline launcher, and launch the game with the proper DirectX 11 flag (`-force-d3d11`).  

The repository provides **multiple ways to obtain the tool**:

- **pip** – a pre‑built wheel (if available).  
- **conda** – a conda‑forge package (recommended for Linux/macOS).  
- **source** – clone the repo and run the build scripts yourself (the most flexible, required for macOS Apple Silicon).  

---  

## 2. System Requirements & Prerequisites

| Requirement | Details |
|-------------|---------|
| **OS** | • **macOS** 15 (Sequoia) or newer on **Apple Silicon (M1/M2/M3/M4)**. <br>• **Windows 10/11** (64‑bit) – CrossOver 26.3+ is required. <br>• **Linux** x86_64 (Ubuntu 22.04+, Fedora 38+, etc.). |
| **CPU** | 8‑core (or better) processor. Rosetta 2 on macOS translates x86_64 → arm64, so a strong single‑core performance is essential. |
| **RAM** | Minimum **16 GB** unified memory (macOS) or 8 GB (Windows/Linux). 24 GB is recommended for smooth 120 FPS on max settings. |
| **Disk** | ~5 GB for the build tree + ~2 GB for the patched CrossOver bundle. |
| **CrossOver** | **Version 26.3** (or 27 Preview). A licensed copy must be installed **before** you start the build. |
| **Rosetta 2** | Required on macOS Apple Silicon (install via `softwareupdate --install-rosetta --agree-to-license`). |
| **Xcode Command Line Tools** | `xcode-select --install` (macOS) – provides `make`, `gcc`, `binutils`, etc. |
| **Homebrew** (macOS) or **apt** (Linux) – for installing build tools. |
| **Git** | Any recent version (≥ 2.30). |
| **Python 3.9+** | Required for pip/conda installations. |
| **Additional macOS tools** | `bison` (≥ 3.0), `mingw-w64`, `meson`, `pkg-config`, `git`, `flex`. |
| **Additional Linux tools** | `build-essential`, `cmake`, `flex`, `bison`, `meson`, `pkg-config`. |

> **Note:** The patched Wine must be **64‑bit only** (no `win32on64` needed) because *Endfield* is a 64‑bit application.  

---  

## 3. Installation Methods

### 3.1 Pip (Python package)

If a wheel is published for your platform, the simplest way is:

```bash

# Create a virtual environment (optional but recommended)

python -m venv endfield-env
source endfield-env/bin/activate   # Windows: endfield-env\Scripts\activate

# Install the wheel

pip install endfield-finewine
```python

*If a wheel is not available for your OS, pip will fall back to building from source (see §3.3).*

### 3.2 Conda (conda‑forge)

Conda packages are currently provided for **Linux x86_64** and **macOS arm64** (Apple Silicon). Install with:

```bash
conda install -c conda-forge endfield-finewine
```bash

The conda package bundles the required dependencies (Homebrew‑style on macOS, apt‑style on Linux) and automatically runs the build scripts for you.

### 3.3 Source / Build from Git

> **Use this method on macOS Apple Silicon or any platform where pre‑built wheels are unavailable.**  

```bash

# 1️⃣ Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install system‑level dependencies (see §4)

# (skip if you already have them)

# 3️⃣ Build the patched Wine

./scripts/build-wine.sh all   # deps → fetch → configure → build (≈20‑60 min)

# 4️⃣ Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh   # creates /Applications/CrossOver_Endfield_Patch.app

# 5️⃣ Create the CrossOver bottle

./scripts/create-bottle.sh          # "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

# 6️⃣ Install the game (download the Windows launcher from https://endfield.gryphline.com)

# and use CrossOver → Arknights Endfield → Install Application into Bottle

# 7️⃣ Launch the game

open /Applications/CrossOver_Endfield_Patch.app   # double‑clickable launcher

# or start directly:

./scripts/launch-endfield.sh
```html

> **All scripts are idempotent** – you can re‑run them without breaking a previous installation.

---  

## 4. Platform‑Specific Instructions

### 4.1 Windows

1. **Install CrossOver** (official installer from CodeWeavers).  
2. **Run the installer** (the same script used on macOS/Linux):  

   ```powershell

# From a PowerShell prompt (run as Administrator)

   cd C:\path\to\Endfield_FineWine
   .\scripts\swap-into-crossover.ps1   # PowerShell version of swap-into-crossover.sh
```bash

3. **Create the bottle** (same command as macOS/Linux, but use the Windows‑style path):  

   ```powershell
   .\scripts\create-bottle.ps1 -BottleName "Arknights Endfield"
```bash

4. **Install the game** via the Gryphline launcher inside CrossOver (same steps as macOS).  

5. **Launch** using the double‑clickable `Arknights Endfield.app` that the installer creates next to the patched CrossOver bundle.

> **Windows tip:** If you see “CrossOver_Endfield_Patch is damaged and can’t be opened”, run the re‑sign step from the script (`codesign --force --sign - …`) before launching.

### 4.2 macOS (Apple Silicon)

1. **Install Rosetta 2** (once):  

   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

2. **Install CrossOver 26.3** (or 27 Preview) from the official website.  

3. **Install the build dependencies** (see §5).  

4. **Run the build and deployment scripts** (see §3.3). The scripts automatically:  

  - Build the patched Wine under `arch -x86_64` (Rosetta).  
  - Copy the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into `Contents/SharedSupport/CrossOver/lib/wine/`.  
  - Re‑sign the bundle with an ad‑hoc signature and remove quarantine attributes.  

5. **Create the bottle** and install the game as described in §3.3.  

6. **Launch** the game via the generated `Arknights Endfield.app` (found next to the patched CrossOver bundle).  

> **Important:** The script `swap-into-crossover.sh` will **not** work if you have edited the bundle manually (e.g., changed its identifier). Use the script’s “verified recipe” (see §5) to re‑sign the bundle after any manual edit.

### 4.4 Linux (x86_64)

1. **Install CrossOver** (Linux version) or use a native Wine build if you prefer.  
2. **Install the same build dependencies** as on macOS (apt packages).  
3. **Run the same build and deployment scripts** (`./scripts/build-wine.sh all` → `./scripts/swap-into-crossover.sh` → `./scripts/create-bottle.sh`).  
4. **Launch** the game via the generated launcher or `scripts/launch-endfield.sh`.  

> **Linux note:** The same scripts work because they are pure Bash; the only difference is that you may need `sudo` for the `codesign` step (or use `--deep` with your user’s key).  

---  

## 5. Dependency Installation

### 5.1 macOS (Apple Silicon)

```bash

# 1️⃣ Install Rosetta 2 (if not already present)

softwareupdate --install-rosetta --agree-to-license

# 2️⃣ Install Xcode Command Line Tools

xcode-select --install

# 3️⃣ Install Homebrew (if missing)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4️⃣ Install required packages

brew install bison mingw-w64 meson pkg-config git flex

# 5️⃣ (Optional) Install additional tools used by the build

brew install gnutls freetype sdl2
```yaml

### 5.2 Windows

1. Install **Visual Studio Build Tools** (includes `cl`, `link`, `make`).  
2. Install **Git for Windows**.  
3. Ensure **CrossOver 26.3** is already installed (the script expects the bundled Wine binaries).  

### 5.4 Linux (x86_64)

```bash
sudo apt update
sudo apt install -y build-essential cmake flex bison meson pkg-config git \
    git-core wget curl unzip xz-utils libgnutls-openssl27 libfreetype6 \
    libsdl2-2.0-0 libglib2.0-0
```bash

---  

## 6. Verification Steps

After completing the installation (any method), run the following checks:

1. **Bundle integrity**  

   ```bash

# macOS / Linux

   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
   spctl -a -vv /Applications/CrossOver_Endfield_Patch.app   # should say "accepted"
```text

2. **Launch the game** and confirm the login screen appears (no white/blank screen).  

3. **Check ACE status** – the game should pass the anti‑cheat check. Look for the log line:  

```bash
   info:ntoskrnl:ACE loaded successfully
```bash

4. **Inspect the debug log** (optional but useful):  

   ```bash

# Full CrossOver log (including our debug channels)

   CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt \
   ./scripts/launch-endfield.sh DEBUG=1
```bash

   Search for `ACE` and `0x65636157` – they should **not** appear.  

5. **Performance sanity check** (optional):  

   ```bash

# Show FPS while playing (requires an in‑game overlay or external tool)

# Example using `perf` on Linux or `top` on macOS

```text

If all of the above succeed, the installation is complete.

---  

## 7. Troubleshooting

| Symptom | Likely Cause | Fix |
|-----------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature is broken (macOS quarantine or missing ad‑hoc signature). | Run the re‑sign step from `swap-into-crossover.sh` or manually: <br>`xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` <br>`codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Game crashes immediately after launch** | Wrong graphics backend (e.g., using DX12 instead of DX11). | Ensure the game is launched with `-force-d3d11` (the launcher’s “Launch with DirectX 11” option or the `GFXARGS="-force-d3d11"` argument). |
| **White screen / black screen** | Missing `d3d11` DLL or incorrect backend. | Verify that the patched `ntdll.so` is present in the bottle (`ls -l lib/wine/x86_64-unix/ntdll.so`). If missing, re‑run `swap-into-crossover.sh`. |
| **“Failed to inject d3d11.dll”** (launcher crash) | The launcher is using the GUI “Start” button which triggers the QtWebEngine crash (see §15). | Use the **direct wine path** (`scripts/launch-endfield.sh`) or the double‑clickable `Arknights Endfield.app` created by the installer. |
| **“Library not loaded: @rpath/libgnutls.30.dylib”** | `ntdll.so` lacks the required `@loader_path/../../../lib64` rpath. | Re‑run `swap-into-crossover.sh` (it adds the rpath automatically) or manually: <br>`install_name_tool -add_rpath "@loader_path/../../../lib64" /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so` |
| **Performance is low (≤ 60 FPS)** | Memory pressure on 16 GB machines. | Close browsers, Discord, Creative Cloud, and any other heavy apps before launching. Use the “Low” graphics preset and keep the render scale at 100 % (or lower if needed). |
| **Docker container cannot run** | Docker is **not supported** for this project (the build requires direct access to the host’s CrossOver bundle). | Use the native macOS/Linux installation method instead. |
| **“Operation not permitted” when signing** | The bundle has a `com.apple.provenance` xattr (created by a previous launch). | Delete the quarantine attribute: <br>`xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` <br>Then re‑sign as shown above. |

---  

## 8. Related Documentation & Links

| Topic | Link |
|-------|------|
| Full installation guide (official) | <https://github.com/stoicswe/Endfield_FineWine#installation> |
| CrossOver system requirements | <https://www.codeweavers.com/crossover/system-requirements> |
| macOS Rosetta 2 guide | <https://support.apple.com/en-us/HT204944> |
| dw‑proton ACE patches (source) | <https://dawn.wine/dawn-winery/wine-dwproton> |
| Graphics & GPTK4 overview | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/06-graphics-and-gptk.md> |
| Troubleshooting FAQ | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/troubleshooting.md> |
| Performance measurements on 16 GB Macs | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/14-performance-on-16gb-macs.md> |
| Experiment plan for load‑ordering & chaining | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/07-load-ordering-and-chaining.md> |
| Patch inventory (dw‑proton) | <https://github.com/stoicswe/Endfield_FineWine/blob/main/patches/README.md> |

---  

### Quick‑Start Summary (macOS)

```bash

# 1️⃣ Install Rosetta 2 (once)

softwareupdate --install-rosetta --agree-to-license

# 2️⃣ Install system dependencies

brew install bison mingw-w64 meson pkg-config git flex

# 3️⃣ Clone and build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all

# 4️⃣ Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# 5️⃣ Create the bottle and install the game

./scripts/create-bottle.sh

# → then use CrossOver → Arknights Endfield → Install Application into Bottle

# 6️⃣ Launch

open /Applications/CrossOver_Endfield_Patch.app   # or ./scripts/launch-endfield.sh
```text

You should now see the **Arknights: Endfield** login screen and be able to play.  

---  

**Happy gaming!** If you run into any of the issues listed in the troubleshooting table, refer to the corresponding fix or open an issue on the project’s GitHub page.
