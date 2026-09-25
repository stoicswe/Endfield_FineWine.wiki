# Endfield_FineWine – Installation Documentation

**Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
This guide covers **all** ways to install the project, from the GUI Patcher.app to a full source build, and includes system requirements, dependencies, verification, and troubleshooting.

---

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 1. [Patcher.app (GUI)](#patcherapp-gui)  
  - 2. [Manual Build & Install (source)](#manual-build--install-source)  
  - 3. [Conda (optional)](#conda-optional)  
  - 5. [Pip (optional)](#pip-optional)  
4. [Step‑by‑Step Walkthrough](#step‑by‑step-walkthrough)  
5. [Verification](#verification)  
6. [Troubleshooting](#troubleshooting)  
7. [Related Documentation](#related-documentation)  

---

## Overview

Endfield_FineWine is a **set of patches to CrossOver’s Wine** plus scripts and documentation that let you run **Arknights: Endfield** on an Apple Silicon Mac.  
You must provide your own licensed copies of:

- **CrossOver** (v 26.3)  
- **Arknights: Endfield** (licensed from Gryphline)  

The project does **not** redistribute any of these components.

---

## System Requirements & Prerequisites

| Component | Minimum / Recommended | Notes |
|-----------|----------------------|-------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) | Earlier versions may lack required APIs. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **26.3** (licensed) | Must match the Wine ABI used by the patched build. |
| **Xcode Command‑Line Tools** | `xcode-select --install` | Provides `make`, `gcc`, `git`, etc. |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) | Used for installing build tools. |
| **Disk space** | ~5 GB for the build tree + ~10 GB for the final CrossOver bundle | Build time ≈ 10 min on an M4 (10‑core) or 1.5‑2.5 h on a 3‑vCPU CI runner. |
| **Game** | Licensed Arknights: Endfield (downloaded via the Gryphline launcher) | The launcher installs the game into the CrossOver bottle. |

### Required Homebrew Packages

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
             freetype gnutls molten-vk sdl2 \
             gphoto2 gst-plugins-base krb5 sane-backends

# Additional optional tools

brew install meson glslang
```python

> **⚠️ Important:** Homebrew’s `bison` must be **≥ 3.0** and **must be first on `$PATH`** (otherwise the build will abort with “Your bison version is too old”). Verify with `which bison`.

---

## Installation Methods

### 1. Patcher.app (GUI) – *Recommended for most users*

The **FineWine Patcher.app** automates the entire process:

1. **Download** the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Run** `Patcher.app`.  
3. The app will:  
  - Clone the repository (or use a pre‑downloaded source).  
  - Build the patched Wine (`./scripts/build-wine.sh all`).  
  - Deploy the patched modules into a copy of **CrossOver** (`./scripts/swap-into-crossover.sh`).  
  - Create the **Arknights Endfield** bottle (`./scripts/create-bottle.sh`).  
  - Re‑sign and verify the bundle.  
4. **Launch** the game through `CrossOver_Endfield_Patch.app`.  

> **Tip:** The GUI handles code‑signing, quarantine removal, and rpath injection automatically. No manual terminal commands are required.

---

### 2. Manual Build & Install (source)

> Use this method if you want full control, need to audit the build, or the Patcher.app is unavailable.

#### 2.1 Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2.2 Install build dependencies (Homebrew)

```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
             freetype gnutls molten-vk sdl2 \
             gphoto2 gst-plugins-base krb5 sane-backends \
             meson glslang
```bash

#### 2.3 Build the patched Wine

The script `scripts/build-wine.sh` performs the whole build:

```bash
./scripts/build-wine.sh all
```bash

*What the script does*  

| Step | Description |
|------|-------------|
| **deps** | Installs missing Homebrew packages. |
| **fetch** | Downloads CrossOver 26.3 source (`crossover-sources-26.3.0.tar.gz`). |
| **apply** | Applies all 24 patches (verified to apply cleanly). |
| **configure** | Runs `./configure` with `--enable-win64` (64‑bit only) under `arch -x86_64`. |
| **build** | Compiles `wine64` and `wine32on64` using the patched clang/LLVM. |

> **Note:** The build produces a **64‑bit‑only** Wine (no `win32on64` needed for Endfield).  

#### 2.4 Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies the original `CrossOver.app` to `CrossOver_Endfield_Patch.app`.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) in `Contents/SharedSupport/CrossOver/lib/wine/`.  
3. Re‑applies the `LC_RPATH` (`@loader_path/../../../lib64`) to `ntdll.so`.  
4. Strips quarantine attributes and re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  

> **Verification:** After the script finishes, run `codesign -dv --entitlements :- CrossOver_Endfield_Patch.app` – it should report a valid ad‑hoc signature.

#### 2.5 Create the game bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with the following settings:

- **Graphics backend:** `d3dmetal` (Apple D3DMetal)  
- **DLSS:** enabled (`D3DM_ENABLE_METALFX=1`)  
- **MSync:** enabled (`WINEMSYNC=1`)  

You can re‑run the script with `UPDATE=1` to apply changes to an existing bottle.

#### 2.6 Install the Gryphline launcher

1. Download the Windows launcher from <https://endfield.gryphline.com>.  
2. In CrossOver, select **Arknights Endfield → Install Application into Bottle** (or use the CLI):  

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

3. Log in, let the launcher download the game, and keep the default install location.

#### 2.6 Launch the game

- **From the Gryphline launcher** – select the bottle, then use the **dropdown next to the Start button → “Launch with DirectX 11”**.  
- **Or directly** (recommended for debugging):  

```bash
./scripts/launch-endfield.sh

# or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

The game should reach the **login screen** and become playable.

---

### 3. Conda (optional)

If you prefer a Conda environment, you can create a dedicated environment for the build tools:

```bash
conda create -n endfield-finewine python=3.11 -y
conda activate endfield-finewine

# Then follow the manual build steps (2‑4) – Conda does not affect the Wine build.

```python

> **Caveat:** The Wine build still requires the system‑wide Homebrew tools; Conda only isolates the Python runtime.

---

### 4. Pip (optional)

A pip‑installable wheel is **not** provided because the project depends on a custom‑built Wine binary. Use the manual source method instead.

---

## Step‑by‑Step Walkthrough

Below is a concise checklist that mirrors the official documentation.

1. **Install Rosetta 2**  
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

2. **Install CrossOver 26.3** (licensed) from <https://www.codeweavers.com/crossover>.  

3. **Clone the repo** (or download the Patcher.app).  

4. **Run the build script**  
   ```bash
   ./scripts/build-wine.sh all
```bash

5. **Deploy into CrossOver**  
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

6. **Create the bottle**  
   ```bash
   ./scripts/create-bottle.sh
```bash

7. **Install the Gryphline launcher** (via GUI or CLI).  

8. **Launch the game** – either from the launcher (choose “Launch with DirectX 11”) or via `scripts/launch-endfield.sh`.  

9. **Verify** that the game reaches the login screen and you can play a few minutes.

---

## Verification

| Check | Command / Observation |
|-------|-----------------------|
| **CrossOver version** | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString` → should be `26.3`. |
| **Patched modules present** | `ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/` → `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` should exist. |
| **Bundle verification** | `codesign -dv --entitlements :- CrossOver_Endfield_Patch.app` → “valid signature”. |
| **Game launch** | The game should display the login screen without a white/blank screen. |
| **Debug log (optional)** | Run with `DEBUG=light ./scripts/launch-endfield.sh` to capture Wine messages. |

If the game shows a **white screen**, ensure you are launching with **DirectX 11** (`-force-d3d11` or the launcher dropdown).

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature is broken or `com.apple.quarantine` xattr remains. | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then re‑sign: `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **Exit 137 (SIGKILL) on launch** | Bundle missing ad‑hoc signature or quarantine flag. | Ensure you re‑signed the bundle (see above) and removed quarantine (`xattr -cr`). |
| **White / blank screen** | Game is using Vulkan/DX12 instead of DirectX 11. | Launch with **DirectX 11** (`-force-d3d11`) or select “Launch with DirectX 11” in the Gryphline launcher. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs were swapped (e.g., Apple‑GPTK DLLs placed in the wrong location). | Restore the original `d3d11/d3d12/dxgi.dll` files from a clean CrossOver install, then re‑run the game via the launcher. |
| **High CPU usage / stutter on 16 GB Mac** | Memory pressure from background apps or insufficient free RAM. | Close browsers, chat apps, Creative Cloud, etc., before launching. Use low graphics settings (Very Low quality, lower resolution). |
| **`cxcompatdb.so` fails to load** | `ntdll.so` lacks the required `@loader_path/../../../lib64` rpath. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑applies the rpath) or manually: `install_name_tool -add_rpath "@loader_path/../../../lib64" <path>/ntdll.so`. |
| **Build fails with “bison version too old”** | Homebrew’s `bison` is older than 3.0. | `brew uninstall bison && brew install bison@3.8` (or the latest) and ensure `which bison` points to the new binary. |
| **CrossOver won’t start after swapping modules** | The swapped binaries are not signed correctly or the bundle seal is broken. | Follow the **Verified recipe** in [05-swapping-into-crossover.md](05-swapping-into-crossover.md): remove quarantine, re‑sign the outer bundle, verify with `codesign --verify`. |

---

## Docker

> **False** – Docker is **not** supported for this project. All steps require a native macOS environment with Rosetta 2 and CrossOver.

---

## Related Documentation

| Topic | Link |
|-------|------|
| Full installation guide (including troubleshooting) | [docs/installation.md](docs/installation.md) |
| Graphics backend & optional GPTK4 upgrade | [docs/graphics-performance.md](docs/graphics-performance.md) |
| Common failure fixes | [docs/troubleshooting.md](docs/troubleshooting.md) |
| Performance on 16 GB Macs | [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| Technical deep‑dive (Rosetta bugs, dw‑proton patches) | [docs/technical.md](docs/technical.md) |
| Roadmap & milestone details | [docs/09-implementation-roadmap.md](docs/09-implementation-roadmap.md) |

---

### Quick Reference Cheat‑Sheet

```bash

# 1️⃣ Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2️⃣ Install CrossOver 26.3 (licensed)

# 3️⃣ Clone & build

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
             freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base \
             krb5 sane-backends meson glslang
./scripts/build-wine.sh all

# 4️⃣ Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# 5️⃣ Create bottle & install launcher

./scripts/create-bottle.sh

# (download Gryphline launcher, then install via CrossOver GUI)

# 6️⃣ Launch

./scripts/launch-endfield.sh   # or use the launcher → “Launch with DirectX 11”
```text

---  

**You now have everything needed to install and run Arknights: Endfield on an Apple Silicon Mac.**  
If you encounter any issues, consult the **troubleshooting** section or the linked docs for deeper guidance. Happy gaming!
