# Endfield_FineWine Installation Documentation

*Arknights: Endfield* can be run on Apple Silicon macOS using a **custom‑patched CrossOver Wine** build. This guide covers every step needed to get the game running, from system requirements to verification and troubleshooting.  

---  

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 2.1 [Pre‑built CrossOver + Patched Wine (scripted)](#pre-built-crossover--patched-wine-scripted)  
  - 2.2 [Build the Patched Wine from Source (recommended)](#build-the-patched-wine-from-source-recommended)  
  - 2.3 [Manual Binary Swap (advanced)](#manual-binary-swap-advanced)  
4. [Step‑by‑Step Installation Guide](#step-by-step-installation-guide)  
5. [Verification & Post‑Installation Checks](#verification--post-installation-checks)  
6. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
7. [Docker Installation (Not applicable)](#docker-installation-not-applicable)  
8. [Related Documentation & Links](#related-documentation--links)  

---  

## Overview

Endfield_FineWine is a **compatibility layer** that patches CrossOver’s Wine binary so that *Arknights: Endfield* (a Unity IL2CPP game protected by VMProtect/TenProtect and the ACE anti‑cheat) can launch on macOS Apple Silicon.  

The workflow is:

1. **Build a patched Wine** (x86_64 under Rosetta 2).  
2. **Swap the patched Wine modules** into a copy of your licensed CrossOver app.  
3. **Create a CrossOver bottle** for *Endfield* (Windows 11 64‑bit, D3DMetal backend).  
4. **Install the Gryphline launcher** into the bottle and download the game.  
5. **Launch** the game with the `-force-d3d11` flag (or via the launcher).  

All required scripts are provided in the repository; no manual code editing of Wine is needed.  

---  

## System Requirements & Prerequisites

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Mac** | Apple Silicon (M1, M2, M3, M4) | Apple Silicon (M4 Pro) |
| **macOS** | 15 (Sequoia) | 15 (Sequoia) or newer |
| **CrossOver** | 26.3 (licensed) | 26.3 or newer |
| **Rosetta 2** | Required (x86_64 Wine under arm64) | Installed (`softwareupdate --install-rosetta`) |
| **Xcode Command‑Line Tools** | `xcode-select --install` | Same |
| **Homebrew** | Installed (`/opt/homebrew` on Apple Silicon) | Same |
| **Git** | Installed | Same |
| **Disk Space** | ~5 GB for the build tree | ~5 GB + extra for bottle data |
| **RAM** | 16 GB (minimum) | 24 GB+ for smoother experience |
| **CPU** | 8‑core (Apple Silicon) | 12‑core (Apple Silicon) |

> **Note:** Intel‑based Macs are **not supported** – the `win32on64` scheme used by CrossOver requires Rosetta 2, which is only available on Apple Silicon.  

### Installing Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Installing Xcode Command‑Line Tools

```bash
xcode-select --install
```bash

### Installing Homebrew (Apple Silicon)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

---  

## Installation Methods

### 2.1 Pre‑built CrossOver + Patched Wine (scripted)

If you already have a licensed **CrossOver 26.3** installation, you can use the provided **`swap-into-crossover.sh`** script to apply the patches and create a ready‑to‑use bottle.  

```bash

# 1️⃣  Clone the repo (or download the release tarball)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣  Run the script – it will:

# • Build the patched Wine (if not already built)

# • Deploy the patched modules into a copy of CrossOver

# • Re‑sign the bundle and remove quarantine attributes

# • Create a bottle named "Arknights Endfield"

./scripts/swap-into-crossover.sh
```text

The script is **fully automated** and follows the exact steps described in the official documentation.  

---  

### 2.2 Build the Patched Wine from Source (recommended)

This method gives you full control and guarantees the correct Wine ABI (Wine 11.0) matches CrossOver 26.3.  

#### 2.2.1 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2.2.2 Install build dependencies

```bash

# Core tools

brew install git bison flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional build helpers

brew install meson
```bash

> **⚠️** Ensure the Homebrew `bison` version is **≥ 3.0** (the system `bison` on macOS is 2.3). If needed, reinstall with `brew reinstall bison`.

#### 2.2.3 Build the patched Wine

```bash

# Build the 64‑bit Wine (the only architecture needed for Endfield)

./scripts/build-wine.sh all
```bash

The script performs:

1. **Fetch** the CrossOver 26.3 source tarball.  
2. **Apply** all 24 patches (including the Rosetta‑2 NOP‑skip and privileged‑instruction fixes).  
3. **Configure** with `--enable-win64 --with-vulkan --disable-tests`.  
4. **Compile** using the standard Clang/LLVM toolchain (no `cx-llvm` required).  

The build typically finishes in **10‑20 minutes** on an M4 Pro (12‑core) machine.  

#### 2.2.4 Verify the build

```bash

# List the three patched modules

ls -l build/wine-build64/dlls/ntdll.so \
   build/wine-build64/dlls/kernel32.dll \
   build/wine-build64/dlls/ntoskrnl.exe
```text

You should see the three files with a size of several hundred kilobytes each.  

---  

### 2.3 Manual Binary Swap (advanced)

If you prefer to **manually** replace the Wine modules inside an existing CrossOver copy:  

```bash

# 1️⃣  Make a copy of your licensed CrossOver app

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣  Replace the three patched modules

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
cp build/wine-build64/dlls/ntdll.so               "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp build/wine-build64/dlls/kernel32.dll           "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp build/wine-build64/dlls/ntoskrnl.exe           "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3️⃣  Add the required rpath so cxcompatdb can find libgnutls

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4️⃣  Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app

# 5️⃣  Remove quarantine attributes (required for SIP)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```html

> **⚠️** Do **not** edit the bundle manually before running the script; the script handles the re‑signing and quarantine removal safely.  

---  

## Step‑by‑Step Installation Guide

### 3.1 Build the Patched Wine (if you chose the source method)

```bash

# From the repository root

./scripts/build-wine.sh all
```bash

The script will:

- Download the CrossOver 26.3 source (`crossover-sources-26.3.0.tar.gz`).  
- Apply all patches (including the Rosetta 2 NOP‑skip and privileged‑instruction fixes).  
- Configure with `CC=clang CXX=clang++` (the default works on Apple Silicon).  
- Produce a **64‑bit‑only** Wine binary (`wine64`) that runs under Rosetta 2.  

If the build fails, check the `build/*.log` files for the exact error and adjust the dependencies (e.g., install a newer `bison`).  

#### 2.2.4 Create the patched CrossOver bundle

```bash

# Run the deployment script (it will copy your licensed CrossOver, swap the modules,

# re‑sign the bundle, and remove quarantine attributes)

./scripts/swap-into-crossover.sh
```text

The script expects the **licensed** CrossOver app to be at `/Applications/CrossOver.app`.  
After it finishes you will have a new bundle:

```bash
/Applications/CrossOver_Endfield_Patch.app
```bash

### 3.2 Create the “Arknights Endfield” bottle

```bash

# The script creates the bottle with the default settings (Win11 64‑bit, D3DMetal, MSync, DLSS)

./scripts/create-bottle.sh
```bash

You can customise the bottle later via the CrossOver GUI (Advanced → Graphics → D3DMetal, etc.).  

### 3.3 Install the Gryphline launcher

1. Open **CrossOver** → select the **Arknights Endfield** bottle → **Install Application into Bottle**.  
2. Download the Windows Gryphline installer (`GRYPHLINK_<version>.exe`) from the official site.  
3. In CrossOver, click **Start** → the installer will launch, log in, and download the game.  

> **Tip:** The launcher’s Chromium renderer may crash; if that happens, start the game directly with `scripts/launch-endfield.sh` (see § 5).  

### 3.4 Launch the game

```bash

# Using the provided launch script (handles wineserver cleanup and debug logging)

./scripts/launch-endfield.sh
```bash

Or launch manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    -force-d3d11
```bash

The `-force-d3d11` flag forces DirectX 11, which is the only renderer that works reliably with the patched Wine.  

---  

## Verification & Post‑Installation Checks

| Check | How to Perform | Expected Result |
|---------|----------------|-----------------|
| **ACE loads** | Look for `ACE-Service64.exe` and `ACE-Setup64.exe` in the CrossOver log (`~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/finewine-run.log`). | ACE services start, no “driver error 13”. |
| **Graphics backend** | In the CrossOver bottle settings, confirm `CX_GRAPHICS_BACKEND = d3dmetal`. | Game renders via Apple D3DMetal; FPS should be ~120 fps on Max settings. |
| **Anti‑cheat integrity** | Run `WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh` and watch for `import_dll` warnings. | No “No implementation for ntoskrnl.exe.*” warnings; all seven required exports are loaded. |
| **Login screen** | Launch the game and verify the login UI appears without a crash. | Game reaches the login screen; you can proceed to the main menu. |
| **Performance** | Enable the **Metal Performance HUD** (`METAL_HUD=1` when creating the bottle) or use `sysctl vm.swapusage`. | Memory usage stays ≤ 12 GB; GPU utilisation ~60‑90 %; no sustained freezes. |

---  

## Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature is broken after a manual edit or after the script runs on a quarantined copy. | Delete the old bundle, re‑run `swap-into-crossover.sh` (it re‑seals the bundle). If you edited files manually, run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **Game crashes immediately after launch** | Missing `-force-d3d11` flag or wrong graphics backend. | Ensure the launch command includes `-force-d3d11`. Verify the bottle’s `CX_GRAPHICS_BACKEND` is set to `d3dmetal` (or `dxmt`). |
| **Black screen / white screen after a game update** | Game switched to DirectX 12 (vkd3d) which fails under CrossOver. | Re‑select **Launch with DirectX 11** in the Gryphline launcher or add `-force-d3d11` to the launch command. |
| **Launcher window closes instantly** | QtWebEngine/Chromium renderer failure (known issue). | Use the direct‑wine launch (`scripts/launch-endfield.sh`) or start the launcher via `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of the GUI “Start” button. |
| **`KeBugCheckEx 0x65636157` (Tace) appears** | ACE‑CORE driver bugcheck (kernel‑image integrity check). | Ensure the `lsass.exe` stub is running (the `ace-core/0007` patch). If the bugcheck persists, capture a log with `WINEDEBUG=+ntoskrnl,+module,+loaddll` and open an issue. |
| **Performance is low (≤ 60 fps) on an M4 Pro** | Memory pressure (16 GB Mac) or high render scale. | Lower render scale, set **Texture Quality → Medium**, disable **Volumetric Fog/Cloud**, and cap FPS at 60 (`D3DM_MAX_FPS=60`). |
| **`d3d11.dll` missing entry point (error 300)** | Wine version does not have the `prefer_native_heuristics` fix (Wine 11.6+). | Upgrade CrossOver to a version that bundles Wine 11.6+ **or** apply the Wine 11.6 patch manually (see [02-dwproton-ace-patches.md](#02-dwproton-ace-patches-md)). |
| **`0xe0000008` crash in the launcher** | Chromium‑under‑Wine OOM in the QtWebEngine compositor. | Launch the game directly via `scripts/launch-endfield.sh` (bypasses the GUI launcher). |

### Debug Logging Tips

- **Full CrossOver log:**  

  ```bash
  CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  ./scripts/launch-endfield.sh
```bash

- **Focused Wine debug (only errors):**  

  ```bash
  ./scripts/launch-endfield.sh DEBUG=1
```bash

- **Process‑level tracing:**  

  ```bash
  CX_LOG=... ./scripts/launch-endfield.sh --debugmsg "+process,+loaddll,+seh"
```bash

---  

## Docker Installation (Not applicable)

> **❌** This project does **not** provide a Docker image. All steps require a native macOS environment with Rosetta 2 and a licensed CrossOver installation.  

---  

## Related Documentation & Links

| Topic | Link |
|-------|------|
| Full installation guide (including graphics & performance) | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting FAQ | [troubleshooting.md](troubleshooting.md) |
| ACE anti‑cheat deep dive | [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) |
| dw‑proton patch inventory | [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| CrossOver bundle layout | [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) |
| Building patched Wine | [04-building-crossover-wine.md](04-building-crossover-wine.md) |
| Swapping Wine into CrossOver | [05-swapping-into-crossover.md](05-swapping-into-crossover.md) |
| Stage‑1 protector fault analysis | [12-stage1-protector-fault.md](12-stage1-protector-fault.md) |
| End‑to‑end working solution | [13-working-solution.md](13-working-solution.md) |
| Performance on 16 GB Macs | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| NotProton integration (Steam) | [notproton.md](notproton.md) |
| Launcher QtWebEngine crash details | [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) |

---  

### Quick Reference Cheat‑Sheet

```bash

# 1️⃣  Build patched Wine (if needed)

./scripts/build-wine.sh all

# 2️⃣  Deploy patches into CrossOver and create bottle

./scripts/swap-into-crossover.sh
./scripts/create-bottle.sh

# 3️⃣  Install the Gryphline launcher (GUI or direct)

# – GUI: CrossOver → Bottle → Install Application

# – Direct:  wine --bottle "Arknights Endfield" \

# --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# 4️⃣  Launch the game

./scripts/launch-endfield.sh          # recommended

# or

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    -force-d3d11
```bash

---  

**You’re now ready to run *Arknights: Endfield* on your Apple Silicon Mac!**  

If you encounter any issues, consult the **troubleshooting** section or the linked docs for detailed guidance. Happy gaming!
