# Endfield_FineWine Installation Guide

> **Endfield_FineWine** is a set of patches to CrossOver’s (LGPL) Wine, plus scripts and documentation, that enables **Arknights: Endfield** to run on Apple Silicon macOS (and other platforms) with near‑native performance.  
> This guide covers **all supported installation methods**, system requirements, dependencies, verification, and troubleshooting.

---

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 3.1. [Using the Patcher.app (GUI)](#using-the-patcherapp-gui)  
  - 3.2. [Manual Build & Install (Source)](#manual-build--install-source)  
4. [Step‑by‑Step Installation (All Platforms)](#step‑by‑step-installation)  
5. [Dependency Installation](#dependency-installation)  
6. [Verification](#verification)  
7. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
8. [Related Documentation & Links](#related-documentation--links)  

---

## Overview

Endfield_FineWine provides:

- **Patched Wine binaries** (x86_64 under Rosetta 2 on Apple Silicon) that bypass the VMProtect/TenProtect protector and the ACE anti‑cheat.  
- **Scripts** to build the patched Wine, swap the required modules into a copy of CrossOver, re‑sign the bundle, and create the game bottle.  
- **No redistribution** of CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game – you must supply your own licensed copies.

---

## System Requirements & Prerequisites

| Requirement | Details |
|-------------|---------|
| **OS** | macOS 15 (Sequoia) or newer (tested on 27.0). Intel Macs are **not supported**. |
| **CPU** | Apple Silicon (M1/M2/M3/M4) – Rosetta 2 is required for x86_64 Wine. |
| **RAM** | Minimum **16 GB** unified memory (24 GB recommended). |
| **Disk Space** | ~5 GB for the build tree; additional space for the CrossOver copy and game data. |
| **CrossOver** | **Licensed** version **26.3** (or 26.2) from <https://www.codeweavers.com/crossover>. |
| **Rosetta 2** | Must be installed: `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command‑Line Tools** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon). |
| **Git** | Any recent Git client. |
| **Python 3.9+** (for scripts) | Usually bundled with macOS; otherwise install via Homebrew. |
| **Apple Game Porting Toolkit (optional)** | GPTK 4 (macOS 27) for improved graphics; see [graphics-performance.md](graphics-performance.md). |

> **Note:** The project does **not** bundle CrossOver, Wine, GPTK, or the game. You must obtain those yourself and keep them licensed.

---

## Installation Methods

### 3.1. Using the Patcher.app (GUI)

The **FineWine Patcher.app** automates the entire workflow:

1. **Download** the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Mount** the “Evaluation environment for Windows games …” DMG (provided by Apple) if you want GPTK 4 support.  
3. **Run** `Patcher.app` → it will:
  - Build the patched Wine (if not already built).  
  - Swap the three required modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
  - Re‑sign the CrossOver bundle and remove quarantine attributes.  
  - Create the “Arknights Endfield” bottle with the correct graphics backend (D3DMetal) and optional GPTK 4 integration.  

**Pros:** No manual command‑line work, handles code‑signing and quarantine removal automatically.  
**Cons:** Requires the Apple‑provided DMG for GPTK 4; the app is not open‑source, so you must trust the binary.

**Command‑line alternative (if you prefer scripting):**  

```bash

# Example: run the patcher with GPTK4 support

./Patcher.app --gptk-dir ~/Downloads/GPTK_4/redist/lib/external
```bash

Refer to the [patcher-app/README.md](patcher-app/README.md) for detailed CLI options.

---

### 3.2. Manual Build & Install (Source)

If you prefer a fully scripted, reproducible build, follow the steps below. This method works on **macOS** (Apple Silicon) and on **Linux** (x86_64) – the same scripts are used for both platforms.

#### 3.2.1. Prerequisite Setup (common to all OSes)

```bash

# 1. Install Homebrew (macOS) or your distro’s package manager (Linux)

# macOS:

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Linux (Ubuntu/Debian example):

sudo apt update && sudo apt install -y git build-essential cmake pkg-config \
    bison flex libncurses5-dev libssl-dev libelf-dev libz-dev \
    python3 python3-pip
```python

```bash

# 2. Install required Python packages (scripts use subprocess)

pip3 install --user tqdm
```python

#### 3.2.2. Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 3.2.3. Build the Patched Wine

```bash

# Build deps (Homebrew on macOS, apt on Linux)

./scripts/build-wine.sh deps

# Fetch the CrossOver 26.3 source (the version that matches your installed CrossOver)

./scripts/build-wine.sh fetch

# Apply all patches (24 patches verified to apply cleanly)

./scripts/build-wine.sh apply

# Configure for a 64‑bit‑only build under Rosetta (x86_64)

./scripts/build-wine.sh configure

# Compile (adjust -j for your core count)

./scripts/build-wine.sh build
```bash

> **Tip:** The build may take 20‑60 minutes on an M4 Pro; on a slower machine expect 1.5‑2.5 hours.

#### 3.2.4. Deploy the Patched Wine into CrossOver

```bash

# Make a copy of your licensed CrossOver.app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# Run the deployment script (it swaps the three modules, re‑signs, and removes quarantine)

./scripts/swap-into-crossover.sh
```text

The script performs:

- Copies `CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
- Replaces `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, and `lib/wine/x86_64-windows/ntoskrnl.exe` with the freshly built patched versions.  
- Adds the required `LC_RPATH` (`@loader_path/../../../lib64`) to `ntdll.so`.  
- Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
- Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

#### 3.2.4. Create the Game Bottle

```bash

# Create a Windows 11 64‑bit bottle named "Arknights Endfield"

./scripts/create-bottle.sh
```bash

The script sets the graphics backend to **D3DMetal**, enables **DLSS (MetalFX)**, and turns on **MSync** – the recommended configuration for Endfield.

#### 3.2.5. Launch the Game

```bash

# Open the patched CrossOver bundle

open /Applications/CrossOver_Endfield_Patch.app

# In the CrossOver UI:

# • Select the "Arknights Endfield" bottle.

# • Use the dropdown next to the Start button → "Launch with DirectX 11".

# • Click GRYPHLINK → the game will start.

```bash

Or launch directly from the terminal:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Step‑by‑Step Installation (All Platforms)

Below is a **concise checklist** that works for both macOS and Linux. Adjust the OS‑specific commands where noted.

1. **Verify System Requirements** – ensure you have a supported macOS version or a recent Linux distro, enough RAM, and the required CrossOver license.  
2. **Install Rosetta 2 (macOS only).**  
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
3. **Install CrossOver 26.3** (licensed) from CodeWeavers.  
4. **Install system dependencies** (see the *Dependency Installation* section).  
5. **Clone the repository** and run the build scripts (`./scripts/build-wine.sh …`).  
6. **Deploy the patched Wine** into a copy of CrossOver (`swap-into-crossover.sh`).  
7. **Create the Endfield bottle** (`create-bottle.sh`).  
8. **Launch the game** using the Gryphline launcher and select “Launch with DirectX 11”.  

---

## Dependency Installation

| Platform | Packages | Command |
|----------|----------|---------|
| **macOS** | `bison`, `flex`, `mingw-w64`, `meson`, `pkg-config`, `freetype`, `gnutls`, `molten-vk`, `sdl2` | `brew install bison gcenx/wine/cx-llvm flex mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2` |
| **Linux (Ubuntu/Debian)** | `build-essential`, `cmake`, `pkg-config`, `bison`, `flex`, `libncurses5-dev`, `libssl-dev`, `libelf-dev`, `libz-dev`, `python3`, `git` | `sudo apt update && sudo apt install -y build-essential cmake pkg-config bison flex libncurses5-dev libssl-dev libelf-dev libz-dev python3 git` |
| **CrossOver** | Licensed CrossOver 26.3 (download from CodeWeavers). | — |
| **Optional GPTK 4** | Apple’s Game Porting Toolkit 4 (macOS 27) – download from Apple Developer portal. | — |

> **Important:** The `cx-llvm` Homebrew tap (`gcenx/wine/cx-llvm`) is **currently unavailable** (issue #51). If you cannot install it, compile the bundled `clang/llvm` from the CrossOver source tarball (see `scripts/build-wine.sh deps`).

---

## Verification

After completing the steps above, run the following to confirm the installation works:

```bash

# Verify the patched Wine binary is being used

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected output: wine-11.0 (or similar) – indicates the patched version.

# Run a tiny test program (e.g., notepad) inside the bottle

"$CXR/bin/wine" --bottle "Arknights Endfield" \
    "$(which notepad.exe)"   # replace with any Windows exe you have
```javascript

If the test program launches without errors, the Wine environment is functional.

**Game‑specific check:** launch Endfield via the Gryphline launcher, select “Launch with DirectX 11”, and confirm you reach the **login screen** (the game should not crash immediately).

---

## Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature is broken (quarantine or missing ad‑hoc signature). | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **White/blank screen after launch** | Game is using Vulkan/DX12 instead of DirectX 11. | In the launcher, choose **“Launch with DirectX 11”** (dropdown next to Start) or start with `-force-d3d11`. |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | Swapchain recreation bug in bundled MoltenVK 1.2.10. | Upgrade MoltenVK to **1.4.2** (the script `swap-into-crossover.sh` now does this automatically) or run with the patched MoltenVK from `patches/moltenvk`. |
| **`unimplemented function ntoskrnl.exe.<name>` abort** | Missing `ntoskrnl` back‑ports (dw‑proton patches). | Ensure the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are correctly swapped into CrossOver. Re‑run `swap-into-crossover.sh`. |
| **`c0000005` execute‑fault loop (protector fault)** | Rosetta 2 rejects a plain NOP (`0F 1F`). | Ensure you are using the **patched `ntdll.so`** that contains the NOP‑skip fix (the `swap-into-crossover.sh` script applies it). |
| **`codesign` fails with “resource fork not allowed”** | The bundle still carries quarantine or an extra `com.apple.macl` attribute. | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` and re‑sign. |
| **Performance is far below expected (e.g., <30 FPS)** | Memory pressure on a 16 GB Mac; background apps consuming RAM. | Close browsers, chat apps, and other heavy processes before launching. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed tuning tips. |
| **`CX_LOG` file is empty** | You are launching via the plain `wine` binary instead of CrossOver’s wrapper. | Always launch through the **CrossOver_Endfield_Patch.app** or use the provided `launch-endfield.sh` script, which sets the proper `CX_LOG` environment variable. |

---

## Docker Installation

> **Not applicable** – the project does not provide a Docker image and Docker is explicitly disabled (`Docker: False`). Use the native installation methods described above.

---

## Related Documentation & Links

| Topic | Link |
|-------|------|
| Full project README & quick‑start | <https://github.com/stoicswe/Endfield_FineWine#readme> |
| Installation guide (this document) | — |
| Build & dependency details | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/installation.md> |
| Graphics & GPTK4 upgrade | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/graphics-performance.md> |
| Troubleshooting FAQ | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/troubleshooting.md> |
| Performance measurements on 16 GB Macs | <https://github.com/stoicswe/Endfield_FineWine/blob/main/docs/14-performance-on-16gb-macs.md> |
| Source code & patch inventory | <https://github.com/stoicswe/Endfield_FineWine/tree/main/patches> |
| CrossOver official docs (bottle management, signing) | <https://support.codeweavers.com> |
| Apple Game Porting Toolkit (GPTK) | <https://developer.apple.com/games/game-porting-toolkit/> |

---

### Final Note

Endfield_FineWine is a **community‑driven compatibility layer**. While the steps above have been tested on an M4 Pro (macOS 27) and on an M3 (macOS 26), results may vary on other hardware or OS versions. Always keep a **clean copy of your licensed CrossOver** untouched; work only on the `CrossOver_Endfield_Patch.app` clone.

Happy gaming! 🎮
