# Running the Game (Getting Started)

> **Arknights: Endfield** can be run on Apple Silicon macOS using a custom‑patched CrossOver Wine build.  
> This guide walks you through everything you need to get the game up and running – from installing the required tools, building a patched Wine binary, deploying it into CrossOver, creating the game bottle, installing the game, and finally launching it.

---

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Quick Start](#quick-start)  
3. [Detailed Setup](#detailed-setup)  
  - 1. Install system dependencies  
  - 2. Clone the repository  
  - 3. Build the patched Wine  
  - 4. Deploy the patched Wine into CrossOver  
  - 6. Create the game bottle  
  - 7. Install the game  
  - 8. Run the game  
  - 8.1. Debug logging  
4. [Common Issues & Troubleshooting](#common-issues--troubleshooting)  
5. [Performance & Real‑World Results](#performance--real-world-results)  
6. [Technical Architecture (Under the Hood)](#technical-architecture-under-the-hood)  
7. [FAQ](#faq)  

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) – Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 26.5 and 27.0. |
| **CrossOver** | **26.3** (the exact version used in the build scripts). A licensed copy from <https://www.codeweavers.com/crossover>. |
| **Homebrew** | <https://brew.sh> (Apple Silicon, `/opt/homebrew`). |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Git** | Any recent version (installed via Homebrew or Xcode). |
| **Internet connection** | Required to download the CrossOver source tarball and other dependencies. |
| **Disk space** | ~5 GB for the build tree (the build itself may take 20‑60 min). |
| **Time** | Expect ~10 min for the build on an M4 Pro (12‑core) and longer on machines with fewer cores. |

> **⚠️ Note:** The build scripts assume you are using **Homebrew** for `bison`, `meson`, `mingw-w64`, and `pkg-config`. If you have a custom Homebrew prefix, adjust the `PATH` accordingly.

---

## Quick Start

> **TL;DR** – Run the following commands (adjust paths as needed) and follow the on‑screen prompts:

```bash

# 1️⃣ Install system dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# 2️⃣ Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 3️⃣ Build the patched Wine (this will take ~10‑60 min)

./scripts/build-wine.sh all

# 4️⃣ Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 5️⃣ Create the game bottle (DXMT backend, D3DMetal enabled)

./scripts/create-bottle.sh

# 6️⃣ Install the game (download the Gryphline launcher, then install via XXMI)

# (see the “Install the game” section below)

# 7️⃣ Run the game

./scripts/launch-endfield.sh   # launches with DirectX 11
```python

> **Important:** The order matters – **patch CrossOver first**, then **create the bottle**, then **install the game**.

---

## Detailed Setup

### 1. Install system dependencies

```bash

# System tools

softwareupdate --install-rosetta --agree-to-license   # Rosetta 2 (required for x86_64 Wine)

# Homebrew (Apple Silicon)

brew install \
    bison \
    mingw-w64 \
    meson \
    pkg-config \
    freetype \
    gnutls \
    molten-vk \
    sdl2 \
    git \
    python3   # needed for some scripts

# Xcode Command Line Tools (if not already installed)

xcode-select --install
```python

> **⚠️** Verify that `bison` is at least version 3.0 (`bison --version`). Homebrew’s system `bison` is often too old.

---

### 2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

> The repository contains:
> - Build scripts (`scripts/…`)  
> - Patch source (`patches/`)  
> - Documentation (`docs/`)  
> - The patched CrossOver app (`patcher-app/`)  

---

### 3. Build the patched Wine

The build process creates a **64‑bit‑only** Wine binary that runs under Rosetta 2 on Apple Silicon.

```bash

# One‑shot build (deps → fetch → configure → build)

./scripts/build-wine.sh all
```bash

> **What the script does**  
> 1. Installs missing Homebrew packages (`bison`, `mingw-w64`, `meson`, …).  
> 2. Downloads the CrossOver 26.3 source tarball (the exact version used in the official release).  
> 3. Configures the build with `--enable-win64 --with-vulkan --disable-tests` (no DXVK, no DX12).  
> 4. Compiles `wine64` (and `wine32on64` – not needed for Endfield).  

> **Tip:** If you see “Your bison version is too old”, reinstall bison (`brew reinstall bison`) or ensure `/opt/homebrew/bin` is first on your `$PATH`.

---

### 4. Deploy the patched Wine into CrossOver

The **swap‑into‑crossover.sh** script copies the newly built Wine binaries into a copy of the CrossOver app, re‑signs the bundle, and removes the quarantine flag.

```bash

# Make a copy of your existing CrossOver app (keep the original untouched)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# Deploy the patched Wine

./scripts/swap-into-crossover.sh
```html

#### What the script does (high‑level)

1. **Copies** `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`.  
2. **Replaces** the Wine binaries (`wine64`, `wine64-preloader`, `wineserver`, `wineloader`) with the freshly built ones.  
3. **Adds** the required `@loader_path/../../../lib64` rpath to `ntdll.so` so that `cxcompatdb.so` can find `libgnutls.30.dylib`.  
4. **Re‑signs** the bundle ad‑hoc (`codesign --force --sign - …`) and removes the quarantine flag (`xattr -drs com.apple.quarantine`).  

> **⚠️** Do **not** edit the original `CrossOver.app`; always work on the copy (`CrossOver_Endfield_Patch.app`).  

#### Verifying the swap

```bash

# Check that the patched ntdll.so contains the added rpath

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep libgnutls

# Should show the rpath entry

```bash

---

### 5. Create the game bottle

The **create‑bottle.sh** script creates a new CrossOver bottle named `Arknights Endfield` with the optimal settings for Endfield.

```bash
./scripts/create-bottle.sh
```bash

#### Settings applied (as of 2026‑09‑21)

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Bottle name** | `Arknights Endfield` | Appears in CrossOver UI. |
| **Graphics backend** | `d3dmetal` | Uses Apple’s D3DMetal framework (the recommended backend). |
| **DXMT** | enabled (`CX_GRAPHICS_BACKEND=dxmt`) | DirectX 11 → Metal translation; works with DXMT’s MetalFX DLSS support. |
| **MSync** | enabled (`WINEMSYNC=1`) | Keeps the game’s frame‑timing in sync with the OS. |
| **DLSS (MetalFX)** | enabled (`DXMT_ENABLE_NVEXT=1`) | Allows MetalFX‑based DLSS upscaling (requires the DXMT NGX fix). |
| **High Resolution Mode** | disabled | Keeps the game at a lower pixel count, reducing memory pressure. |

> **⚠️** If you need a different backend (e.g., DXVK), edit `cxbottle.conf` after creation or re‑run `create-bottle.sh` with the desired options.

---

### 6. Install the game

1. **Download the Gryphline launcher**  
  - Visit <https://endfield.gryphline.com> and download the Windows installer (`GRYPHLINK_<version>.exe`).  
2. **Install the launcher into the bottle**  
  - Open CrossOver (the patched app) → select **Arknights Endfield** → **Install Application into Bottle**.  
  - Choose the downloaded installer, keep the default install path, and let the launcher download the game assets.  

> **Alternative (CLI)** – If you prefer the terminal, you can run:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note:** The launcher’s Chromium/QtWebEngine renderer crashes when started via the CrossOver GUI “Start” button. Use the **direct `wine` command** shown above to avoid the crash.

---

### 7. Run the game

The **supported** way to launch Endfield is through the Gryphline launcher with the **DirectX 11** flag.

```bash

# Using the launcher (recommended)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Or, if you prefer the direct (unsupported) method:

```bash

# Direct launch – may stop at a black screen on recent builds

./scripts/launch-endfield.sh
```bash

> **⚠️** The direct launch (`Endfield.exe` without the launcher) is **not supported** and can fail with a black screen on recent game builds. Always start via the launcher unless you are debugging.

---

### 8. Debug logging

#### 8.1. Enable CrossOver’s built‑in log (`CX_LOG`)

```bash
export CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt"
./scripts/launch-endfield.sh   # or any other launch command
```bash

- The log contains timestamps, PID, and detailed messages from every Wine component.  
- It is the **primary source** for troubleshooting.

#### 8.2. Use `WINEDEBUG` for finer control

```bash
export WINEDEBUG=+loaddll,+seh,+process   # show module loads, SEH, and process events
./scripts/launch-endfield.sh
```bash

- `+loaddll` – every DLL load (including the patched `d3d11.dll`).  
- `+seh` – SEH exception handling (useful for the protector fault).  
- `+process` – process creation/termination events.

#### 8.3. Capture a failure log (recommended)

```bash
./scripts/01-capture-failure.sh
```bash

- The script creates a timestamped directory under `~/endfield-debug/` containing:
  - `cxlog.txt` – full CrossOver log (including `+loaddll` output).  
  - `wine.log` – a concise stderr capture of the launch.  
  - `failure.log` – a summary of the failure mode.

> **Tip:** When submitting a bug report, attach the **entire** `cxlog.txt` and note the exact command line you used.

---

## Common Issues & Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | The bundle’s code signature is broken (usually after editing binaries). | Re‑run `swap-into-crossover.sh` (it re‑signs and removes quarantine). If the app was launched before the failure, delete the quarantine flag: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`. |
| **Game crashes immediately after launch (black screen)** | Direct launch (`Endfield.exe`) without `-force-d3d11` or missing DXMT NGX fix. | Always launch via the Gryphline launcher with **Launch with DirectX 11** or add `-force-d3d11` to the launch command. |
| **White/blank screen after a game update** | The game switched its renderer to DirectX 12 (vkd3d) which fails under CrossOver 26.3. | Re‑select **Launch with DirectX 11** in the launcher, or set `GFXARGS=-force-d3d11` in `scripts/launch-endfield.sh`. |
| **“Failed to inject d3d11.dll” (error 300)** | Module‑name collision – the game tried to load a native `d3d11.dll` that is already present (e.g., the stock wined3d copy). | Ensure **no** `d3d11` override in `WINEDLLOVERRIDES` and that the bottle’s `CX_GRAPHICS_BACKEND` is set to `dxmt` (DXMT) or `d3dmetal`. |
| **Performance is low (≤ 30 FPS) on an M4 Pro** | Memory pressure (16 GB Mac) or background apps consuming RAM. | Close browsers, Discord, Creative Cloud, and any heavy apps before launching. Set the in‑game **FPS cap** to 60 FPS. |
| **Game freezes after teleporting to a large area (memory‑pressure freeze)** | Unified memory is exhausted; the OS starts swapping. | Reduce texture quality, lower render scale, or lower the resolution. Quit background apps. |
| **Launcher crashes with `0xe0000008`** | Chromium/QtWebEngine OOM under Wine (renderer fails to allocate shared memory). | Use the **direct `wine` launch** (`--cx-app` flag) instead of the GUI “Start” button. This bypasses the faulty renderer initialization. |
| **Game fails to start after a CrossOver update** | The patched bundle was not re‑signed after the update. | Re‑run `swap-into-crossover.sh` to
