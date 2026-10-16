# Endfield_FineWine Installation Guide

**Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
This document describes **how to install and run the compatibility layer** (the patched Wine build) that lets the game start.  
The game itself is **not included** – you must provide a licensed copy of *Arknights: Endfield* (installed via the Gryphline launcher).

---

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - [Method 1: Pre‑built CrossOver with patched Wine (recommended)](#method-1-pre-built-crossover-with-patched-wine)  
  - [Method 2: Build the patched Wine from source](#method-2-build-the-patched-wine-from-source)  
  - [Method 3: Conda environment (optional)](#method-3-conda-environment-optional)  
  - [Method 4: pip (if a wheel is available)](#method-4-pip-if-a-wheel-is-available)  
4. [Step‑by‑step verification](#verification-steps)  
5. [Troubleshooting common issues](#troubleshooting-common-issues)  
6. [Related documentation](#related-documentation)  

---

## Overview

Endfield_FineWine is a **custom‑patched CrossOver Wine** that:

- Bypasses the VMProtect/TenProtect anti‑tamper (`EndfieldBase.dll`).  
- Implements the dw‑proton anti‑cheat patches (kernel‑mode back‑ports, int3‑stub, QPC timing).  
- Uses Apple’s **D3DMetal** (via DXMT or GPTK4) for rendering.  

The installation process therefore consists of **building or obtaining a patched Wine binary**, **deploying it into a copy of CrossOver**, **signing the bundle**, and finally **launching the game** through the Gryphline launcher.

---

## System Requirements & Prerequisites

| Requirement | Details |
|-------------|---------|
| **Hardware** | Apple Silicon Mac (M1, M2, M3, or M4). Intel Macs are **not supported**. |
| **macOS** | 12 (Monterey) or newer. macOS 13 (Ventura) and macOS 14 (Sonoma) are fully tested. |
| **CrossOver** | Version 26.3 or newer (26.3.0 is the baseline). A licensed copy of CrossOver must be installed. |
| **Rosetta 2** | Required for the x86_64‑under‑Rosetta Wine build. Install with: <br>`softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | `brew` (Apple Silicon `/opt/homebrew`). |
| **Git** | Any recent version (for cloning the repository). |
| **Apple Game Porting Toolkit (GPTK4)** | Optional but **highly recommended** for better performance. Download from Apple’s developer site. |
| **Apple Game Porting Toolkit 4 (GPTK4)** | Optional; provides D3DMetal 4 and MetalFX frame‑generation. |
| **Disk space** | ~5 GB for the build tree + ~2 GB for the patched CrossOver bundle. |
| **Time** | Build on an M4/M3 Mac: ~20‑60 min (cold start). |

> **Note:** The patched Wine is **x86_64** (Intel) and runs under **Rosetta 2** on Apple Silicon. A native arm64 CrossOver is not yet supported.

---

## Installation Methods

### Method 1: Pre‑built CrossOver with patched Wine (recommended)

If you already have a **licensed CrossOver** installation, you can apply the patched Wine without rebuilding it.

1. **Download the latest release** (or nightly) from the official releases page:  
   <https://github.com/stoicswe/Endfield_FineWine/releases>

2. The release contains:
  - `Arknights.Endfield.app.zip` – the double‑clickable launcher alias.  
  - `FineWine Patcher.app` – the GUI that automates the Wine swap and signing.

3. **Run the Patcher** (GUI):
   ```bash
   open /path/to/Arknights.Endfield.app.zip   # unzip if needed
   open FineWine\ Patcher.app
```bash
   Follow the on‑screen steps:
  - Choose the **CrossOver.app** you want to patch (must be 26.3.x).  
  - The patcher will:
    - Copy CrossOver into a staging folder.  
    - Swap the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
    - Re‑sign the bundle (`codesign --force --sign -`).  
    - Create the `Arknights Endfield.app` launcher.  

4. **Launch the game**:
   ```bash
   open /Applications/Arknights.Endfield.app
```bash
   The launcher will start the Gryphline installer, download the game, and then launch it.

> **Why this method?**  
> *No compilation required.* The patcher handles code‑signing, SIP quarantine removal, and bundle verification automatically.

---

### Method 2: Build the patched Wine from source

Use this method when you need a **clean, reproducible build** or when the pre‑built patcher is unavailable.

#### 2.1 Prerequisites (install once)

```bash

# Rosetta 2 (if not already present)

softwareupdate --install-rosetta --agree-to-license

# Xcode CLI tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config freetype gnutls molten-vk sdl2
```bash

#### 2.2 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2.3 Build the patched Wine

```bash

# One‑shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

*What the script does* (see `scripts/build-wine.sh` for details):
- Installs missing Homebrew formulae.  
- Downloads CrossOver 26.3 source (the Wine base).  
- Applies all 24 patches (including the Rosetta‑2 NOP and privileged‑instruction fixes).  
- Configures a 64‑bit‑only Wine build under `arch -x86_64`.  
- Compiles with the patched clang/LLVM.

The build produces:
- `wine64` (64‑bit) and `wine32on64` (32‑on‑64) binaries in `build/wine64/` and `build/wine32on64/`.  

#### 2.4 Deploy the patched Wine into CrossOver

```bash

# Assuming you have a licensed CrossOver.app at /Applications/CrossOver.app

./scripts/swap-into-crossover.sh
```bash

The script:
- Copies `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
- Replaces the three patched modules in `Contents/SharedSupport/CrossOver/lib/wine/`.  
- Re‑signs the bundle (`codesign --force --sign -`).  
- Removes quarantine attributes (`xattr -drs com.apple.quarantine`).  

#### 2.5 Launch the game

```bash
open /Applications/Arknights.Endfield.app   # the double‑clickable launcher created by the patcher
```bash

or directly:

```bash
./scripts/launch-endfield.sh
```python

---

### Method 3: Conda environment (optional)

If you prefer a **conda‑managed Python environment** for the launcher scripts (e.g., to isolate dependencies), you can do:

```bash
conda create -n endfield-finewine python=3.11
conda activate endfield-finewine

# Install any Python‑only tools you need (e.g., for log parsing)

pip install -r requirements.txt   # if a requirements file exists
```python

The Conda step does **not** affect the Wine build; it only isolates the *launcher* scripts.

---

### Method 4: pip (if a wheel is available)

As of the current release, **no official pip wheel** exists for the patched Wine.  
If a wheel becomes available in the future, you can install it with:

```bash
pip install endfield-finewine
```python

(Replace with the actual package name when it appears.)

---

## Verification Steps

After completing any installation method, run the following checks:

1. **Bundle integrity**  
   ```bash
   spctl -a -vv /Applications/Arknights.Endfield.app

# Should report “accepted”

```bash

2. **Code signing**  
   ```bash
   codesign --verify --deep --strict /Applications/Arknights.Endfield.app

# Should output “valid on disk”

```bash

3. **Run a quick test** (the game should reach the login screen):
   ```bash
   open /Applications/Arknights.Endfield.app
```bash
   *Success criteria*:  
  - The Gryphline launcher window appears and stays open.  
  - The game loads, shows the login screen, and you can log in.  
  - No “bundle is damaged” or “cannot be opened” dialogs appear.

4. **Check the debug log** (optional but useful):
   ```bash
   ./scripts/launch-endfield.sh DEBUG=light

# Look for lines containing “set_graphics_backend using d3dmetal” or “DXMT” and verify no “collided unwind” errors.

```bash

---

## Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature is broken (quarantine or missing ad‑hoc signature). | 1. Delete the quarantine attribute: `xattr -drs com.apple.quarantine /Applications/Arknights.Endfield_Patch.app` <br>2. Re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/Arknights.Endfield_Patch.app` |
| **Game crashes immediately after launch** | Wrong CrossOver version (needs 26.3.x) or missing Rosetta 2. | Verify CrossOver version (`CrossOver.app/Contents/Info.plist CFBundleShortVersionString`). Install Rosetta 2 if missing. |
| **White/blank screen** | Game is still set to Vulkan/DX12 instead of DirectX 11. | In the Gryphline launcher, select **“Launch with DirectX 11”** (dropdown next to Start). |
| **“Failed to inject d3d11.dll”** (launcher error) | The launcher cannot find the patched `d3d11.dll` because the bottle’s `dosdevices/z:` mapping is missing or the app bundle path is wrong. | Ensure the patched CrossOver is launched **directly** (`wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`). |
| **“Operation not permitted” when signing** | The bundle still carries a `com.apple.provenance` xattr (created by a previous launch). | Remove it before signing: `xattr -drs com.apple.quarantine /Applications/Arknights.Endfield_Patch.app` then re‑sign. |
| **Performance is very low (≤30 FPS)** | Memory pressure on a 16 GB Mac. | Close heavy background apps (browsers, Discord, Creative Cloud). Reduce in‑game texture quality to **Medium** or **Low**. |
| **Launcher crashes (QtWebEngineProcess.exe) repeatedly** | Known QtWebEngine‑under‑Wine issue; not fixable by Wine patches. | Use the **direct wine path** workaround: <br>`./scripts/launch-endfield.sh` (bypasses the CrossOver GUI Start button). |
| **“Permission denied” when running `swap-into-crossover.sh`** | The script needs write access to `/Applications`. | Run the script with `sudo` **only if** you understand the security implications, or move CrossOver to a directory you own (e.g., `~/Applications`). |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| **[installation.md](installation.md)** | Full requirements, build steps, and deployment details. |
| **[graphics-performance.md](graphics-performance.md)** | Backend selection (D3DMetal, DXMT, DXVK), optional GPTK4 upgrade, and performance tuning. |
| **[troubleshooting.md](troubleshooting.md)** | In‑depth guide to common failures and their fixes. |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured performance on 16 GB Macs, memory‑pressure freeze, and optimisation tips. |
| **[13-working-solution.md](13-working-solution.md)** | The complete, verified solution that got Endfield past the protector and ACE. |
| **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** | Detailed analysis of the stage‑1 `EndfieldBase.dll` fault and the NOP‑skip fix. |
| **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** | How Rosetta 2 detection works and which Wine‑environment spoofs are applicable. |
| **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** | Verified recipe for swapping a custom Wine into CrossOver, including code‑signing and SIP handling. |

---

## Quick Reference Cheat‑Sheet

```bash

# 1️⃣ Install Rosetta 2 (once)

softwareupdate --install-rosetta --agree-to-license

# 2️⃣ Install CrossOver (if you don’t have it)

brew install --cask crossover   # or download from codeweavers.com

# 3️⃣ Build patched Wine (Method 2)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all          # ~20‑60 min

# 4️⃣ Deploy into CrossOver (Method 2)

./scripts/swap-into-crossover.sh

# 5️⃣ Sign & verify

codesign --force --sign - --preserve-metadata=entitlements /Applications/Arknights.Endfield_Patch.app
xattr -drs com.apple.quarantine /Applications/Arknights.Endfield_Patch.app
codesign --verify --deep --strict /Applications/Arknights.Endfield_Patch.app

# 6️⃣ Launch

open /Applications/Arknights.Endfield.app

# or

./scripts/launch-endfield.sh
```text

---

### Final Note

Endfield_FineWine is **compatibility work** – it does **not** modify the game binary, does not bypass DRM, and does not give any in‑game advantage. Use it responsibly, respect the game’s Terms of Service, and enjoy a near‑native macOS gaming experience!  

---

*For deeper engineering details, see the full technical documentation in the `docs/` directory of the repository.*
