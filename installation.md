# Endfield_FineWine – Installation Guide

> **Endfield_FineWine** provides a custom‑patched CrossOver Wine build that lets **Arknights: Endfield** run on Apple Silicon macOS. The guide covers all supported installation methods, system requirements, dependencies, verification, and troubleshooting.

---

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 3.1. Using **Patcher.app** (GUI)  
  - 3.2. **Manual Build & Install** (source)  
4. [Creating the Game Bottle](#creating-the-game-bottle)  
5. [Launching the Game](#launching-the-game)  
6. [Verification Steps](#verification-steps)  
7. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
8. [Related Documentation](#related-documentation)  

---

## Overview

Endfield_FineWine is a **set of patches** to CrossOver’s Wine, plus scripts and documentation to build, deploy, and run Arknights: Endfield on an Apple Silicon Mac.  
- **You must provide** a licensed copy of CrossOver (26.2), the game, and Apple’s Game Porting Toolkit (optional).  
- The repository **does not distribute** CrossOver, Wine, GPTK, or the game.  

---

## System Requirements & Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M‑series) | Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer (tested on 26.5 / 27.0) | Older versions may lack required APIs. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`) | The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **26.2** (licensed) | Version 26.2 is the only supported base for the swap. |
| **Xcode Command‑Line Tools** | `xcode-select --install` | Provides `make`, `gcc`, etc. |
| **Homebrew** | Installed (`brew`) | Apple Silicon Homebrew lives in `/opt/homebrew`. |
| **Disk Space** | ~5 GB for the build tree | Build time ≈ 20–60 min on an M‑series Mac. |
| **Optional – GPTK 4** | Apple Game Porting Toolkit 4 (macOS 27+) | Improves graphics performance; see [graphics-performance.md](graphics-performance.md). |

### Quick Checklist

```bash

# Verify macOS version

sw_vers -productVersion

# Verify Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```text

---

## Installation Methods

### 3.1. Using **Patcher.app** (GUI) – *Recommended for most users*

The **FineWine Patcher.app** automates the patch‑swap and re‑signing steps.

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Open **Patcher.app** → click **“Apply Patches”**.  
3. The app will:  
  - Download the CrossOver 26.2 source bundle.  
  - Apply all required patches (int3 hack, ntoskrnl em‑backports, QPC timing fix, etc.).  
  - Re‑compile the patched Wine (x86_64 under Rosetta 2).  
  - Swap the patched binaries into a copy of `CrossOver.app`.  
  - Re‑sign the bundle and remove quarantine attributes.  

> **Result:** a new app named `CrossOver_Endfield_Patch.app` appears in `/Applications`.  

**Pros**  
- No manual compilation required.  
- Handles code‑signing and quarantine removal automatically.  

**Cons**  
- Requires a working internet connection for the initial download.  
- Less transparent than a pure source build (useful for learning, but not for audit).  

---

### 3.2. **Manual Build & Install** (source) – *Full control*

> Use this method if you want to inspect every step, need a custom build environment, or the Patcher.app is unavailable.

#### 3.2.1. Prerequisites (install once)

```bash

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Xcode command‑line tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core dependencies

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
               freetype gnutls molten-vk sdl2

# Additional tools (optional but recommended)

brew install git wget
```bash

> **Note:** `gcenx/wine/cx-llvm` provides the patched clang/LLVM needed for `win32on64`. If this bottle is unavailable (see issue #51), you must compile the bundled clang/llvm from the CrossOver source tarball (see step 3.2.3).

#### 3.2.2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 3.2.3. Build the patched Wine

The repository ships a helper script that orchestrates the whole build:

```bash

# Build deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

If you prefer a step‑by‑step approach:

```bash

# 1. Install build dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.2 source (≈142 MiB)

./scripts/build-wine.sh fetch

# 3. Apply all patches (24 patches verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure for a 64‑bit only build (Rosetta host)

./scripts/build-wine.sh configure

# 5. Compile (adjust -j for your CPU count)

./scripts/build-wine.sh build
```python

**Important notes**

- The build runs **under `arch -x86_64`** (Rosetta) because the patched Wine is x86_64.  
- The resulting binaries (`wine64`, `wine32on64`) land in `build/wine-build64/usr/local/bin/`.  
- No `cx-llvm` bottle is required if you compile the bundled clang/LLVM; otherwise install the `cx-llvm` cask from Homebrew.

#### 3.2.4. Deploy into CrossOver (scripted – **recommended**)

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies your installed `CrossOver.app` to a staging folder (`CrossOver_patched.app`).  
2. Replaces the three critical Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the freshly built ones.  
3. Re‑signs each swapped file and the outer bundle.  
4. Removes quarantine attributes (`xattr -drs com.apple.quarantine`).  

**Result:** `CrossOver_Endfield_Patch.app` lives alongside the original `CrossOver.app`.

#### 3.2.5. Manual deployment (optional)

If you prefer to do it by hand:

```bash

# 1. Make a copy of the original CrossOver app (must be 26.2)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the three patched modules (keep originals as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
  cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
  cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
done

# Add the required rpath to ntdll.so (required for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re‑seal the outer bundle (preserve entitlements)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

**Why re‑seal instead of stripping the signature?**  
A bundle with a broken code signature is flagged as “damaged” and every binary inside is killed (exit 137). Stripping the signature removes the protection that macOS uses to enforce integrity.

---

## Creating the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

- The script creates a **Windows 11 64‑bit** bottle named **“Arknights Endfield”**.  
- It configures the bottle for **D3DMetal**, **DLSS**, and **MSync** (the recommended graphics stack).  
- If you already have a bottle, run `UPDATE=1 ./scripts/create-bottle.sh` to re‑apply the settings.

**Manual alternative** – create a bottle via the CrossOver GUI:

1. Open `CrossOver_Endfield_Patch.app`.  
2. Click **“Create New Bottle”** → **Windows 11 64‑bit**.  
3. Name it **“Arknights Endfield”**.  
4. In **Advanced Settings → Graphics**, select **D3DMetal**.  
5. Enable **DLSS (MetalFX)** and **MSync**.  
6. Save and close.

---

## Launching the Game

### 5.1. Preferred method – via the **Gryphline launcher**

1. Open `CrossOver_Endfield_Patch.app`.  
2. In the **Bottles** list, select **“Arknights Endfield”**.  
3. Click **GRYPHLINK** (the launcher) → **Install** the game if it isn’t already present.  
4. Once installed, the launcher shows a **Start** button and a dropdown next to it.  
5. **Select “Launch with DirectX 11”** from the dropdown.  
6. Click **Start** – the game should reach the login screen.

### 5.2. Direct launch (command line)

```bash

# Using the wrapper script (recommended)

./scripts/launch-endfield.sh

# Or invoke wine directly (adjust paths as needed)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

- `-force-d3d11` forces the Unity engine to use DirectX 11 → D3DMetal, which works under CrossOver 26.2.  
- The plain **Start** button uses the default Vulkan renderer, which results in a white screen under CrossOver 26.2.

---

## Verification Steps

1. **Check the patched bundle**  
   ```bash
   codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app
   spctl -a -vv /Applications/CrossOver_Endfield_Patch.app   # should show “accepted”
```bash
2. **Confirm the correct Wine version is used**  
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash
   Should report **Wine 11.0** (the version bundled with CrossOver 26.2).  
3. **Run a quick debug log** (light mode) to verify the game starts:  
   ```bash
   DEBUG=light ./scripts/launch-endfield.sh
```bash
   Look for lines like `set_graphics_backend using d3dmetal as the graphics backend`.  
4. **Reach the login screen** – if you see the Gryphline login UI, the installation succeeded.

---

## Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature missing or broken after manual swap. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) **or** execute the manual re‑sign commands from section 3.2.5. |
| **White / blank screen after a game update** | Game reverted to default Vulkan/DX12 renderer. | In the launcher, select **“Launch with DirectX 11”** (dropdown next to Start). Do **not** replace `d3d11.dll` with GPTK copies – that breaks `unityplayer.dll` init (error 1114). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs loaded (e.g., overwritten `d3d11.dll`). | Restore the original `d3d11.dll` from a stock CrossOver bundle and launch via the Gryphline launcher. |
| **High‑Resolution Mode causes white screen** | Known bug – leave High‑Resolution Mode **off**. | Disable it in the bottle’s **Advanced Settings**. |
| **Black screen on later launches** | Corrupted in‑game settings/registry data. | Delete the game’s registry keys (`HKCU\Software\Gryphline\Endfield` and related `sdk_data` entries) using CrossOver → *Run Command* → `regedit`. Then log in again. |
| **Two copies of the game running** | Two processes fighting over the same files. | Ensure only one launch method is used (either the launcher **or** a direct `Endfield.exe` call). |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (swap exhaustion). | Quit other apps, free memory, then relaunch. |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. | Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`) and not the stock CrossOver. |
| **GRYPHLINK not listed in the bottle** | Launcher shortcuts not registered with CrossOver’s menus. | Re‑register them: `./scripts/create-bottle.sh` (re‑runs the bottle creation) or run `cxmenu --bottle "Arknights Endfield" --install` from the bottle’s shared support folder. |
| **Graphics backend not applied** | `cxbottle.conf` missing or outdated. | Ensure the bottle’s `cxbottle.conf` contains `CX_GRAPHICS_BACKEND=d3dmetal` (or the desired backend). The script `create-bottle.sh` writes this automatically. |
| **`cxlog.txt` is empty** | CrossOver’s wrapper overwrites `WINEDEBUG`; use `--debugmsg` or set `CX_LOG` environment variable. | Use `./scripts/01-capture-failure.sh` (it sets up proper logging) or launch with `CX_LOG=1 ./scripts/launch-endfield.sh`. |

### Quick Diagnostic Commands

```bash

# Show which Wine binary is being used

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Show the graphics backend currently active

CX_LOG=1 ./scripts/launch-endfield.sh 2>&1 | grep "set_graphics_backend"

# Verify the patched ntdll.so has the required rpath

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```sql

---

## Related Documentation

- **[installation.md](installation.md)** – Full step‑by‑step guide (the source of this document).  
- **[graphics-performance.md](graphics-performance.md)** – Backend selection, GPTK 4 upgrade, and performance tips.  
- **[troubleshooting.md](troubleshooting.md)** – Detailed FAQ for common failures.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – Measured resource usage on low‑memory Macs.  
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** – Deep dive into the build process.  
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** – Code‑signing, SIP, and quarantine handling.  

---

*End of Installation Guide*
