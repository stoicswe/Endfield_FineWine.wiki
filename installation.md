# Endfield_FineWine Installation Guide

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS (and other platforms) via a custom‑patched CrossOver Wine.  
The repository contains **patches**, **scripts**, and **documentation** – it does **not** ship CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself. You must provide your own licensed copies of each.

---

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites & System Requirements](#prerequisites--system-requirements)  
3. [Installation Methods](#installation-methods)  
  - 3.1. [Source (recommended)](#source-recommended)  
  - 3.2. [Conda (optional)](#conda-optional)  
  - 3.3. [Pip (if available)](#pip-if-available)  
4. [Platform‑Specific Instructions](#platform-specific-instructions)  
  - 4.1. [macOS (Apple Silicon)](#macos-apple-silicon)  
  - 4.2. [Windows](#windows)  
  - 4.3. [Linux](#linux)  
5. [Dependency Installation](#dependency-installation)  
6. [Verification Steps](#verification-steps)  
7. [Troubleshooting](#troubleshooting)  
8. [Related Documentation](#related-documentation)  

---

## Overview

Endfield_FineWine is a **compatibility layer** that patches CrossOver’s Wine build to satisfy the anti‑cheat (ACE) and VMProtect protections of Arknights: Endfield. The workflow is:

1. **Build a patched Wine** (x86_64 under Rosetta 2 on macOS).  
2. **Swap the patched binaries** into a copy of CrossOver.  
3. **Create a dedicated bottle** (`Arknights Endfield`) with the proper graphics backend (D3DMetal/DXMT).  
4. **Install the game** via the Gryphline launcher into that bottle.  
5. **Launch** the game using the “Launch with DirectX 11” option (or the provided `launch-endfield.sh` script).

All steps are scripted in `scripts/` – see the **Installation** section for details.

---

## Prerequisites & System Requirements

| Requirement | Details |
|-------------|---------|
| **OS** | macOS 15 (Sequoia) or newer **Apple Silicon (M‑series)**. Intel Macs are **not supported**. |
| **CrossOver** | Version **26.3** (or 27‑Preview) – a licensed copy from <https://www.codeweavers.com/crossover>. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64 and runs under Rosetta. |
| **Xcode Command‑Line Tools** | `xcode-select --install`. |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree; ~10 min (M4) to ~2.5 h (low‑core) for a full build. |
| **Game** | A licensed copy of **Arknights: Endfield** (downloaded from <https://endfield.gryphline.com>) and installed via the Gryphline launcher into the CrossOver bottle. |
| **Optional (recommended)** | Apple Game Porting Toolkit 4 (GPTK 4) for Metal 4 and DLSS‑style frame generation. |

> **Note:** The project does **not** redistribute any of the above components. You must obtain them from their official sources and respect their licenses.

---

## Installation Methods

### 3.1. Source (recommended)

The source distribution contains the patch set, build scripts, and deployment helpers.

```bash

# 1️⃣ Clone the repository (replace <your-fork-url> with your own fork or the official URL)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Install build dependencies (macOS example)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config meson \
    freetype gnutls molten-vk sdl2

# 3️⃣ Build the patched Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all   # runs deps → fetch → apply patches → configure → build
```yaml

**What the script does**  

| Step | Description |
|------|-------------|
| `deps` | Installs missing Homebrew formulae (bison, mingw‑w64, etc.). |
| `fetch` | Downloads CrossOver 26.3 source tarball (≈142 MiB) and extracts it. |
| `apply` | Applies all 24 patches (verified to apply cleanly). |
| `configure` | Runs `./configure` with `--enable-win64` (64‑bit only) under `arch -x86_64` to force Rosetta. |
| `build` | Compiles the patched Wine (`make -j$(sysctl -n hw.ncpu)`). |

> **Tip:** If you prefer a step‑by‑step approach, run the individual sub‑scripts (`deps`, `fetch`, `apply`, `configure`, `build`) in order.

### 3.2. Conda (optional)

If you prefer an isolated environment, you can create a Conda environment that already contains the required Homebrew packages (via `conda-forge` or `mamba`). The exact commands are not documented in the upstream repo, but the same `./scripts/build-wine.sh` works inside a Conda‑activated shell.

```bash
conda create -n endfield-finewine python=3.11
conda activate endfield-finewine

# Install Homebrew‑style dependencies via mamba (or brew if you have it in PATH)

mamba install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# Then continue with the source build as above

```python

### 3.3. Pip (if available)

At the time of writing there is **no pip‑installable package** for Endfield_FineWine. The project relies on building native binaries, so a source‑based installation is required.

---

## Platform‑Specific Instructions

### 4.1. macOS (Apple Silicon)

#### 4.1.1. Prerequisites

```bash

# Install Rosetta 2 (only needed once)

softwareupdate --install-rosetta --agree-to-license

# Verify you are on an Apple‑Silicon Mac

uname -m   # should output arm64
```bash

#### 4.1.2. Install system dependencies

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config meson \
    freetype gnutls molten-vk sdl2
```bash

#### 4.1.3. Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

*The build produces two binaries:*  

- `wine64` (64‑bit) – placed in `usr/local/bin/` (or the install prefix you chose).  
- `wine32on64` – optional 32‑bit support (not needed for Endfield).

#### 4.1.4. Deploy into CrossOver

```bash

# Make a copy of your licensed CrossOver.app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# Run the deployment script (it swaps the three patched modules and re‑signs)

./scripts/swap-into-crossover.sh
```python

The script:

1. Copies `CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
2. Replaces `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, and `lib/wine/x86_64-windows/ntoskrnl.exe`.  
3. Re‑signs the bundle (`codesign --force --sign -`) and removes quarantine attributes.  

> **Important:** Do **not** edit files inside the patched app manually; re‑run `swap-into-crossover.sh` if you need to adjust anything.

#### 4.1.5. Create the game bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a bottle named **“Arknights Endfield”** with:

- Windows 11 64‑bit  
- Graphics backend **D3DMetal** (default)  
- DLSS (MetalFX) enabled  
- MSync enabled  

You can re‑run the script with `UPDATE=1` to apply the same settings to an existing bottle.

#### 4.1.6. Install the game

1. Download the Windows launcher from <https://endfield.gryphline.com>.  
2. In CrossOver, select **Arknights Endfield** → **Install Application into Bottle** → point to the downloaded launcher.  
3. Log in, let the launcher download the game, and let it install into the bottle.

#### 4.1.6. Launch the game

```bash

# Option A – use the provided launcher script (recommended)

./scripts/launch-endfield.sh

# Option B – launch directly (adds -force-d3d11)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Key launch option:** In the CrossOver GUI, click the **dropdown next to the Start button** and choose **“Launch with DirectX 11”**. The plain **Start** button uses Vulkan/DX12, which fails on CrossOver 26.3.

#### 4.1.7. Debug logging (optional)

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```html

---

### 4.2. Windows

> **Note:** The official Endfield_FineWine workflow is targeted at macOS. Running on Windows requires a separate CrossOver installation and the same Wine‑swap steps, but the repository does not provide Windows‑specific build scripts. If you need Windows instructions, consult the CrossOver documentation and adapt the `swap-into-crossover.sh` logic accordingly.

#### 4.2.1. Prerequisites

- Windows 10/11 (64‑bit)  
- CrossOver 26.3 (or newer)  
- Rosetta 2 **not** required (native x86_64).  

#### 4.2.2. Build & Deploy

Follow the same **source build** steps as macOS, but run the scripts **without** `arch -x86_64` (i.e., on a native Windows machine you would use the regular `wine` environment). The `swap-into-crossover.sh` script works unchanged; just point it at a Windows‑installed CrossOver copy.

#### 4.2.3. Launch

Use the CrossOver GUI to select **“Launch with DirectX 11”** or run the provided `launch-endfield.sh` (Windows‑compatible version) with the `-force-d3d11` flag.

---

### 4.3. Linux

> **Note:** Endfield_FineWine is primarily a macOS compatibility solution. Linux support is **not** part of the official workflow, but the same patched Wine can be built and used with any Linux CrossOver or native Wine installation.

#### 4.4.1. Prerequisites

- Any recent Linux distribution (Ubuntu 22.04+, Fedora 38+, etc.)  
- CrossOver 26.3 (or newer) **or** a native Wine installation.  
- Build tools: `gcc`, `make`, `bison`, `flex`, `meson`, `pkg-config`, `git`.  

#### 4.4.2. Build & Deploy

The same `./scripts/build-wine.sh all` works on Linux (no Rosetta needed). After building, run `swap-into-crossover.sh` on a copy of your CrossOver installation (or on a native Wine prefix).

#### 4.4.3. Launch

The same “Launch with DirectX 11” option in the CrossOver GUI applies. The Linux version of the game will use the native Linux graphics stack (DXVK/MoltenVK) unless you force DirectX 11.

---

## Dependency Installation

| Dependency | macOS (Homebrew) | Windows | Linux |
|------------|------------------|---------|-------|
| **bison** | `brew install bison` | Install via MSYS2 or Chocolatey (`pacman -S mingw-w64-bison`) | `sudo apt install bison` |
| **mingw‑w64** | `brew install mingw-w64` | Install via MSYS2 (`pacman -S mingw-w64-x86_64-toolchain`) | `sudo apt install mingw-w64` |
| **meson** | `brew install meson` | Use MSYS2 (`pacman -S meson`) | `sudo apt install meson` |
| **pkg-config** | `brew install pkg-config` | Included with MSYS2 | `sudo apt install pkg-config` |
| **flex** | `brew install flex` | MSYS2 (`pacman -S mingw-w64-flex`) | `sudo apt install flex` |
| **freetype** | `brew install freetype` | MSYS2 (`pacman -S mingw-w64-x86_64-freetype`) | `sudo apt install libfreetype6-dev` |
| **gnutls** | `brew install gnutls` | MSYS2 (`pacman -S mingw-w64-x86_64-gnutls`) | `sudo apt install libgnutls-openssl27` |
| **molten‑vk** | `brew install molten-vk` | MSYS2 (`pacman -S mingw-w64-x86_64-molten-vk`) | `sudo apt install molten-vk` |
| **sdl2** | `brew install sdl2` | MSYS2 (`pacman -S mingw-w64-x86_64-sdl2`) | `sudo apt install libsdl2-dev` |

> **Tip:** The `scripts/build-wine.sh` script automatically detects missing dependencies and aborts with a clear message if any are missing.

---

## Verification Steps

1. **Confirm the patched Wine runs**  

   ```bash
   wine64 --version   # should show Wine 11.0 (or newer) built from your patched source
```bash

2. **Check that the three patched modules are present**  

   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Expect:

# x86_64-unix/ntdll.so

# x86_64-windows/kernel32.dll

# x86_64-windows/ntoskrnl.exe

```bash

3. **Launch a trivial Windows app** (e.g., Notepad) from the patched CrossOver to verify that the Wine environment works:

   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine notepad.exe
```bash

   The app should start without “missing DLL” errors.

4. **Run the game launcher**  

  - Open **CrossOver_Endfield_Patch.app**.  
  - Select the **Arknights Endfield** bottle.  
  - Click **GRYPHLINK** → **Launch**.  
  - Verify that the **login screen** appears (the game has progressed past the anti‑cheat block).

5. **Check the debug log** (optional)  

   ```bash
   DEBUG=light ./scripts/launch-endfield.sh
```bash

   Look for lines such as `set_graphics_backend using d3dmetal as the graphics backend` and `DX11 device creation succeeded`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature is broken (quarantine or missing ad‑hoc signature). | Run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. Re‑run `swap-into-crossover.sh`. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12; CrossOver 26.3 cannot handle those backends. | In the launcher, select **“Launch with DirectX 11”** (dropdown next to Start). Do **not** replace `d3d11.dll`/`dxgi.dll` with Apple‑provided D3DMetal copies – that breaks `unityplayer.dll`. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | DLLs were overwritten with the wrong D3DMetal copies. | Restore the original `d3d11.dll`, `d3d12.dll`, `dxgi.dll` from a clean CrossOver installation, then re‑sign the bundle. |
| **High‑Resolution Mode causes white screen** | Known bug (issue #2). | Disable **High Resolution Mode** in the bottle’s Advanced Settings. |
| **Black screen on later launches** | Corrupted in‑game registry data. | Use CrossOver → **Run Command** → `regedit` and delete `HKCU\Software\Gryphline\Endfield*` and related `sdk_data` keys, then log in again. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (see [14‑performance‑on‑16gb‑macs.md](#14-performance-on-16gb-macs-md)). | Quit all background apps, free memory, then relaunch. |
| **Two copies of the game running** | Two processes fighting over the same files (`Player.log` errors). | Ensure only one instance is running; quit both and start one. |
| **`CX_LOG` not captured** | Using a plain `WINEDEBUG` redirect (CrossOver’s wrapper overwrites `WINEDEBUG`). | Use the provided `scripts/01-capture-failure.sh` or set `CX_LOG` environment variable and pass `--debugmsg` channels. |
| **`PROTON_ENABLE_INT3_HACK` not recognized** | The process name gate (`Endfield.exe` or `EM-Win64-Shipping.exe`) does not match. | Verify the exact executable name in the bottle (`winecfg` → Wine Explorer). If needed, set `PROTON_ENABLE_INT3_HACK=1` in the bottle’s environment variables. |

### Common Build‑Related Issues

| Issue | Cause | Remedy |
|-------|-------|--------|
| `bison` version too old | Homebrew’s default `bison` is 2.3 (macOS system). | Install the newer `bison` via Homebrew (`brew install bison`) and ensure `/opt/homebrew/bin/bison` is first on `$PATH`. |
| `configure` fails with “cannot find `wine/include/distversion.h`” | Missing header generated by the build system. | Manually create the file (its contents are in the repo’s `patches/README.md`). |
| Build stalls for > 2 h on low‑core CPUs | Insufficient parallelism; the build is single‑threaded in some steps. | Run `./scripts/build-wine.sh all` with `MAKEFLAGS="-j$(sysctl -n hw.ncpu)"` or edit the script to increase parallelism. |
| `codesign` fails after swapping modules | The bundle’s inner code signature is invalidated. | Use the **verified recipe** (see 05‑swapping‑into‑crossover.md): strip only the outer bundle’s signature, keep the inner signatures, then re‑sign the outer bundle ad‑hoc (`codesign --force --sign -`). |

---

## Docker

**Docker is not supported** for this project (`Docker: False`). All installation steps must be performed on the host OS.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| **[installation.md](installation.md)** | Full step‑by‑step guide (requirements, build, swap, bottle, launch). |
| **[graphics-performance.md](graphics-performance.md)** | Details on backend selection (D3DMetal, DXMT, DXVK) and optional GPTK 4 upgrade. |
| **[troubleshooting.md](troubleshooting.md)** | Common failure modes and their fixes (white screen, error 1114, etc.). |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured performance on a 16 GB Mac, memory‑pressure freeze, and recommended settings. |
| **[13-working-solution.md](13-working-solution.md)** | The final, verified solution (patch set, deployment, launch). |
| **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** | Deep dive into the stage‑1 `EndfieldBase.dll` protector fault and its resolution. |
| **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** | Scripted and manual methods for swapping patched Wine into CrossOver, including code‑signing and quarantine handling. |
| **[04-building-crossover-wine.md](04-building-crossover-wine.md)** | Full source‑build instructions, toolchain setup, and dependency list. |
| **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** | Inventory of the dw‑proton patches that make Endfield launch on Linux (the core of the fix). |
| **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** | Explanation of Rosetta 2 detection surface and OS‑spoofing levers (useful for macOS). |

---

### Quick‑Start Summary (macOS)

```bash

# 1️⃣ Install Rosetta 2 and dependencies

softwareupdate --install-rosetta --agree-to-license
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config meson \
    freetype gnutls molten-vk sdl2

# 2️⃣ Clone & build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 3️⃣ Deploy into CrossOver

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
./scripts/swap-into-crossover.sh

# 4️⃣ Create the bottle

./scripts/create-bottle.sh

# 5️⃣ Install the game via the Gryphline launcher (GUI)

# 6️⃣ Launch (choose “Launch with DirectX 11”)

./scripts/launch-endfield.sh   # or use the CrossOver GUI
```text

If everything is set up correctly, the **login screen** will appear and you’ll be ready to play. Happy gaming!
