# Endfield_FineWine — Patch and Script Reference

*How It Works*  

> **Purpose** – This page documents how to apply the custom patches to CrossOver’s Wine implementation and how to use the provided scripts to build, deploy, and run **Arknights: Endfield** on Apple Silicon macOS.  
> It assumes you have a working understanding of macOS, Wine, and CrossOver, but it also includes step‑by‑step instructions for newcomers.

---

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
3. [Building the Patched Wine](#building-the-patched-wine)  
4. [Deploying the Patched Wine into CrossOver](#deploying-the-patched-wine-into-crossover)  
5. [Creating and Configuring the Bottle](#creating-and-configuring-the-bottle)  
6. [Launching the Game](#launching-the-game)  
7. [Troubleshooting & Common Issues](#troubleshooting--common-issues)  
8. [References & Further Reading](#references--further-reading)  

---

## Overview

Arknights: Endfield runs on Apple Silicon macOS through a **custom‑patched CrossOver Wine**.  
The project supplies:

- **Patches** that modify Wine’s `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, and other core modules to satisfy the game’s anti‑cheat (ACE) and VMProtect/TenProtect protections.  
- **Scripts** that automate the build, deployment, bottle creation, and launch process.  

The documentation is split into logical sections that follow the workflow:

1. **Build** the patched Wine (section 3).  
2. **Deploy** the patched binaries into a copy of CrossOver (section 4).  
3. **Create** the CrossOver bottle (section 5).  
4. **Run** the game (section 6).  

All steps are reproducible on an Apple Silicon Mac (M‑series) running macOS 26 or newer.

---

## Prerequisites

| Item | Minimum version / notes |
|------|------------------------|
| **macOS** | 26 (Sequoia) or newer. Apple Silicon (M1/M2/M3/M4) required. |
| **CrossOver** | 26.3 or newer (the patched Wine must match the CrossOver version). |
| **Rosetta 2** | Required for x86_64‑under‑Rosetta builds. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). |
| **Git** | Any recent version. |
| **Disk space** | ~5 GB for the build tree; additional space for the CrossOver copy and bottle. |
| **Internet** | Needed to download dependencies and the CrossOver source tarball. |

> **Tip:** Verify your environment before starting:  
> ```bash\n# macOS version\nsw_vers\n\n# Rosetta 2 installed?\nsoftwareupdate --install-rosetta --agree-to-license\n\n# CrossOver version\n/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version\n\n# Wine arch (should be x86_64)\nfile /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver\n```  

If any of the above checks fail, resolve them first.

---

## Building the Patched Wine

### 3.1. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 3.2. Install build dependencies

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
  freetype gnutls molten-vk sdl2
```bash

> **Why these packages?**  
> *bison* ≥ 3.0 is required for the Wine build; `mingw-w64` provides the Windows cross‑compiler; `cx-llvm` supplies the patched clang/LLVM needed for the `win32on64` build (see § 4.2).

### 3.3. Build the patched Wine

The repository ships a helper script that orchestrates the whole process:

```bash
./scripts/build-wine.sh all
```bash

#### What the script does (high‑level)

| Step | Description |
|------|-------------|
| **deps** | Installs any missing Homebrew formulae (e.g., `bison`, `mingw-w64`, `meson`). |
| **fetch** | Downloads the CrossOver source tarball (e.g., `crossover-sources-26.3.0.tar.gz`). |
| **apply** | Applies all 8 patch files (`patches/stage1-macos/` and `patches/stage2-dwproton/`) to the Wine source tree. |
| **configure** | Runs `./configure` with the appropriate flags (64‑bit only, no 32‑bit WoW64, no `win32on64` if you are building a pure x86_64 Wine). |
| **build** | Compiles the Wine binaries (`make -j$(sysctl -n hw.ncpu)`). |

#### Important notes

- **`win32on64` is optional** – Endfield is 64‑bit only, so you can skip the 32‑bit build.  
- The script forces the build to run under **Rosetta 2** (`arch -x86_64 bash`) so the `#ifdef __x86_64__` int3 hack compiles correctly.  
- Build time on an M4 Pro (12‑core) is ~20 minutes; on slower CPUs it can be 1.5–2 hours.  

### 3.4. Verify the build

After the build finishes, run a quick sanity check:

```bash

# Verify the patched ntdll.so contains our NOP‑skip logic

grep -A5 "0F 1F" build/wine64/dlls/ntdll/unix/signal_x86_64.c
```bash

If the patch is present, the build succeeded.

---

## Deploying the Patched Wine into CrossOver

### 4.1. Copy CrossOver and prepare the staging area

```bash

# 1️⃣ Make a copy of the *installed* CrossOver (must match the version you will patch)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

### 4.2. Run the deployment script

```bash
./scripts/swap-into-crossover.sh
```bash

#### What the script does (simplified)

| Step | Action |
|------|----------|
| **Copy** | Moves the original CrossOver bundle to `CrossOver_Endfield_Patch.app`. |
| **Swap modules** | Replaces `x86_64-unix/ntdll.so`, `x86_64-windows/kernel32.dll`, and `x86_64-windows/ntoskrnl.exe` with the patched versions from the build. |
| **Rename & seed** | Renames the bundle identifier to `com.codeweavers.CrossOvEF` and seeds the launcher archives (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`). |
| **Re‑sign** | Removes the quarantine attribute, re‑applies an ad‑hoc code signature (`codesign --force --sign - …`). |
| **Verify** | Runs `codesign --verify --deep --strict` and aborts if verification fails. |

> **Result:** `CrossOver_Endfield_Patch.app` is a fully functional, signed (ad‑hoc) copy of CrossOver that contains the patched Wine modules.

### 4.3. Manual deployment (optional)

If you prefer to do it manually, the steps are:

```bash

# 1. Copy the bundle

ditto --noextattr --noqtn /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Swap the three core modules

for f in \
  x86_64-unix/ntdll.so \
  x86_64-windows/kernel32.dll \
  x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$BUILD/wine64/dlls/…/$f" "$CXR/lib/wine/$f"
done

# 3. Patch ntdll.so rpath (required for cxcompatdb)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re‑sign the bundle (ad‑hoc)

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```yaml

> **Why re‑sign?** macOS will refuse to launch a bundle whose inner executables lack a valid signature. The script’s re‑sign step preserves the original entitlements while adding the necessary ad‑hoc signature.

---

## Creating and Configuring the Bottle

### 5.1. Create the bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a bottle named **`Arknights Endfield`** with the following defaults:

| Setting | Value |
|---------|-------|
| **Graphics backend** | `d3dmetal` (CrossOver’s D3DMetal implementation) |
| **DLSS** | Disabled (use TAAU or FSR3) |
| **MSync** | Enabled |
| **Resolution** | Default (1080p) |
| **V‑Sync** | Off |

You can override any of these later via the CrossOver GUI or by editing `cxbottle.conf`.

### 5.2. Verify the bottle configuration

```bash
cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

Typical output:

```ini
CX_GRAPHICS_BACKEND = d3dmetal
CX_ACTIVE_GRAPHICS_BACKEND = d3dmetal
CX_ENABLE_METALFX = 0
CX_ENABLE_NVEXT = 0
WINEMSYNC = 0
```bash

### 5.3. Optional: Switch to DXMT (recommended for better performance)

If you want to use **DXMT** (the 3Shain/dxmt D3D11→Metal translation layer) instead of D3DMetal:

```bash

# Edit the bottle config

sed -i '' 's/CX_GRAPHICS_BACKEND = d3dmetal/CX_GRAPHICS_BACKEND = dxmt/' \
  ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Re‑run the bottle creation (or just edit the config and restart CrossOver)

```yaml

DXMT works best with **TAAU** or **AMD FSR3** upscaling; DLSS requires the NGX fix (see § 6.2).

---

## Launching the Game

### 6.1. Use the provided launch script

```bash
./scripts/launch-endfield.sh
```bash

The script:

- Starts `wineserver` for the bottle (if not already running).  
- Launches the game with `-force-d3d11` (forces DirectX 11).  
- Enables full Wine debug logging (`DEBUG=1`) for troubleshooting.  

You can also invoke it manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 6.2. Direct launch (bypass the launcher)

If you prefer to skip the Gryphline launcher altogether:

```bash
./scripts/launch-endfield.sh   # same as above, but it also handles wineserver cleanup
```bash

Or run the game directly (after it’s installed):

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 6.3. Debug logging

- **Light** (only CrossOver errors):  

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

- **Full** (all Wine messages):  

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.

---

## Troubleshooting & Common Issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver_Endfield_Patch.app is “damaged and can’t be opened”** | The bundle’s code signature is broken (e.g., after manual edits). | Re‑run `./scripts/swap-into-crossover.sh` (it re‑signs the bundle) or manually re‑sign: <br>`codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Game crashes immediately with a white/blank screen** | Wrong graphics backend or missing `-force-d3d11`. | Ensure the bottle’s `CX_GRAPHICS_BACKEND` is set to `d3dmetal` or `dxmt`. Launch with `-force-d3d11` or select “Launch with DirectX 11” in the Gryphline launcher. |
| **ACE “driver error 13” persists** | Patched `ntoskrnl.exe` not loaded or ACE‑CORE driver not present. | Verify that `patches/stage2-d<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk>\n\n## 14.1.1.2.1.1.1.1.1.1.1.1.1.1.1.1.1.1.1.1\n\n- **1.1.1.1.1** 1.0\n- **1.1.1.1** 0.<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk> 0x0000000000000000\n 0x0000000000000000\n```
