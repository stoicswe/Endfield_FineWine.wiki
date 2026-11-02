# Endfield_FineWine – Installation Guide

> **Endfield_FineWine** is a set of patches and scripts that enable **Arknights: Endfield** to run on Apple Silicon macOS through a custom‑patched **CrossOver** Wine build.  
> This guide covers all supported installation methods, system requirements, step‑by‑step setup, verification, and troubleshooting.

---

## Table of Contents

1. [Overview](#overview)  
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)  
3. [Installation Methods](#installation-methods)  
  - 3.1 [Source‑only (DIY) Build](#31-source-only-diy-build)  
  - 3.2 [Pre‑built Binaries (pip‑style)](#32-pre-built-binaries-pip-style)  
  - 3.3 [Conda Environment (conda‑only)](#33-conda-environment-conda-only)  
4. [Step‑by‑Step Setup (common to all methods)](#step‑by‑step-setup)  
5. [Verification](#verification)  
6. [Troubleshooting](#troubleshooting)  
7. [Related Documentation](#related-documentation)  

---

## 1. Overview

Endfield_FineWine consists of:

- **Patched Wine** (64‑bit, built under Rosetta 2 on Apple Silicon)  
- **CrossOver** 26.3 (or newer) with the patched Wine swapped into its bundle  
- **Scripts** (`scripts/…`) that automate the build, swap, bottle creation, and game launch  
- **XXMI Launcher** + **EFMI** package for installing and launching the game  

The goal is to have the game **launch**, **pass the ACE anti‑cheat**, and **render** through Apple’s **D3DMetal** backend.

---

## 2. System Requirements & Prerequisites

| Requirement | Details |
|-------------|---------|
| **OS** | macOS **26.5** (Sequoia) or newer on **Apple Silicon** (M1/M2/M3/M4). |
| **CPU** | Apple Silicon (Rosetta 2 required for x86_64 Wine). |
| **CrossOver** | **26.3** (or newer) – licensed copy from CodeWeavers. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`). |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) – used for most dependencies. |
| **Python** | 3.9 – 3.12 (for pip/conda methods). |
| **Git** | Latest stable (`git clone`). |
| **Disk Space** | ~10 GB free (build artefacts + bottle). |
| **Network** | Required to download CrossOver source, dependencies, and the game. |

> **Note:** The DIY build method (Section 3.1) is the only way to obtain a **fully patched** Wine that works with the current CrossOver version. Pre‑built binaries are only available for the *game* (XXMI) and are not a substitute for the Wine build.

---

## 3. Installation Methods

### 3.1 Source‑only (DIY) Build

This method builds the patched Wine from source, swaps it into a copy of CrossOver, and creates the game bottle.

#### Prerequisites

```bash

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config clang llvm freetype gnutls molten-vk sdl2
```bash

#### Build Steps

```bash

# 1️⃣ Clone the repository (replace <your-fork-url> with your own fork or the official repo)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Build the patched Wine (64‑bit only)

./scripts/build-wine.sh all   # deps → fetch → configure → build (≈20‑60 min on M4)

# 3️⃣ Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh   # creates /Applications/CrossOver_Endfield_Patch.app

# 4️⃣ Verify the bundle is signed and notarized (see verification steps below)

```python

**Important notes**

- The script forces the build to run under `arch -x86_64` so the resulting Wine is **x86_64** (the only architecture the dw‑proton int3 hack supports).  
- The build uses the **standard Homebrew clang/llvm** – no `cx-llvm` bottle is required.  
- After the swap, the bundle must be **re‑signed** and **quarantine removed** (see verification steps).

---

### 3.2 Pre‑built Binaries (pip‑style)

If you prefer not to compile Wine yourself, you can use a pre‑built **pip‑style** package that bundles a pre‑patched Wine binary and the required scripts.

> **⚠️** This method is **experimental** and may lag behind the latest CrossOver release. Use only if you cannot compile locally.

#### Installation

```bash

# 1️⃣ Install the package (requires Python 3.9+)

pip install endfield-finewine

# 2️⃣ The package installs:

# • A pre‑built patched Wine (x86_64) under $HOME/.endfield_finewine/

# • All helper scripts under $HOME/.endfield_finewine/bin/

# • A small “installer” wrapper that runs the full DIY steps for you.

```bash

#### Usage

```bash

# Run the installer (it will download CrossOver 26.3, build the patched Wine, and create the bottle)

endfield-finewine install --crossover-version 26.3
```bash

The installer performs the same steps as the DIY method, but automates the download and build.

---

### 3.3 Conda Environment (conda‑only)

A Conda environment bundles the patched Wine, CrossOver, and all dependencies, making the setup reproducible on any macOS machine with Conda.

#### Create the environment

```bash
conda create -n endfield-finewine python=3.11 -y
conda activate endfield-finewine

# Install system‑level dependencies (run once)

brew install bison mingw-w64 meson pkg-config clang llvm freetype gnutls molten-vk sdl2
```bash

#### Build & Deploy (same as DIY)

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all
./scripts/swap-into-crossover.sh
```python

All steps are identical to the DIY method; the only difference is that the Conda environment isolates the Python runtime and can be destroyed/re‑created easily.

---

## 4. Step‑by‑Step Setup (common to all methods)

1. **Create a dedicated bottle** for Endfield  

   ```bash
   ./scripts/create-bottle.sh "Arknights Endfield"

# The script asks for:

# • Bottle name (default: Arknights Endfield)

# • Graphics backend (choose d3dmetal, dxmt, or dxvk)

# • Enable DLSS / TAAU / FSR3 as desired

# • Set MSync = on (default)

```sql

2. **Install the Gryphline launcher and EFMI package**  

   *Download the Windows installer from* `https://endfield.gryphline.com` *and run it inside the bottle* (the XXMI Launcher will handle this automatically once the bottle is created).

3. **Launch the game**  

  - Open **CrossOver_Endfield_Patch.app** → select the **Arknights Endfield** bottle → click **Start** → choose **Launch with DirectX 11** from the dropdown.  
  - The game should reach the login screen and become playable.

4. **(Optional) Enable the mod‑chain**  

   If you want to use 3DMigoto/XXMI mods, run the **mod‑chain** step (Section 8 of the patcher‑integration plan) – see the “Integration plan” documentation for details.

---

## 5. Verification

| Check | Command / Action | Expected Result |
|-------|------------------|-----------------|
| **Patched CrossOver runs** | `open /Applications/CrossOver_Endfield_Patch.app` | The app opens, shows the “CrossOver” splash, and the **bottle list** includes **Arknights Endfield**. |
| **Bottle exists** | `ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield` | Directory exists, contains `cxbottle.conf`, `d3dx.ini`, and the `drive_c` folder. |
| **Game launches** | Click **Start** → **Launch with DirectX 11** in the launcher | The game window appears, the login screen renders, and FPS is ≥ 60 fps on the reference M4 Pro. |
| **Log verification** | `cat ~/endfield-debug/*/cxlog.txt | grep "set_graphics_backend"` | Log shows `using d3dmetal as the graphics backend`. |
| **Mod chain (optional)** | Run `./scripts/08-mod-chain.sh` with `--mod-chain` | `d3dx.ini` contains a `[System] proxy_d3d11=…` line; `EFMI/d3d11_log.txt` shows “Proxy loading active, Forcing load_library_redirect=0”. |

If any of the above fails, see the **Troubleshooting** section.

---

## 6. Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **CrossOver crashes on launch** | Missing Rosetta 2, wrong CrossOver version, or corrupted bundle seal. | Re‑install CrossOver 26.3, ensure Rosetta is enabled, run `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`. |
| **`cxbottle.conf` missing or empty** | Bottle creation failed. | Re‑run `./scripts/create-bottle.sh "Arknights Endfield"` and follow the prompts. |
| **Game shows a white/blank screen** | Wrong graphics backend (DX12 instead of DX11). | In the bottle settings set **Graphics → Launch with DirectX 11** (or add `-force-d3d11` to the launch command). |
| **`LoadLibrary` fails with “missing entry point”** | Module‑name collision (native vs. builtin `d3d11.dll`). | Ensure **no** `d3d11.dll` from the game folder is present; use the `WINEDLLOVERRIDES="d3d11=n,b"` override or the `d3d11=n,b;dxgi=n,b` combo. |
| **Mods do not load** | Wrong backend (e.g., `d3dmetal` instead of `dxmt`). | Switch the bottle backend to **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) and re‑run the game. |
| **`0xe0000008` crash (renderer OOM)** | Incompatible Chromium/QtWebEngine version in the launcher. | Use the **direct wine path** (`wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`) instead of the GUI Start button. |
| **Code signing / quarantine errors** | Bundle not re‑signed after swapping Wine binaries. | Run the verified re‑sign steps: <br>`codesign --force --deep --sign - /Applications/CrossOver_Endfield_Patch.app` <br>`xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app` |
| **Build fails because of old bison** | Homebrew’s default `bison` is < 3.0. | `brew install bison@3.8 && export PATH="/opt/homebrew/opt/bison@3.8/bin:$PATH"` before running the build script. |

### Common Build‑time Errors

| Error | Explanation | Remedy |
|-------|-------------|--------|
| `configure: error: your bison version is too old` | Homebrew’s default `bison` is < 3.0. | Install a newer bison (`brew install bison@3.8`) and ensure it is first on `$PATH`. |
| `error: cannot find -lclang` | LLVM/Clang not installed or not on PATH. | `brew install llvm` and add `export PATH="/opt/homebrew/opt/llvm/bin:$PATH"` (or use the Homebrew `llvm` formula). |
| `ld: library not found for -lgnutls` | `gnutls` not installed. | `brew install gnutls`. |
| `error: 'arch -x86_64' failed` | Running the script on an Intel Mac without Rosetta. | Install Rosetta (`softwareupdate --install-rosetta`) and re‑run. |

---

## 7. Related Documentation

| Document | What it Covers |
|----------|----------------|
| **installation.md** | Full requirements, building the patched Wine, creating the bottle, and launching the game. |
| **graphics-performance.md** | Backend selection (D3DMetal / DXMT / DXVK), performance tuning, and memory‑constrained Mac tips. |
| **troubleshooting.md** | Detailed FAQ for common failures (damaged bundle, white screen, error 1114, etc.). |
| **14-performance-on-16gb-macs.md** | Measured performance on 16 GB Macs, memory‑pressure freeze, and recommended settings. |
| **08-patcher-integration-plan.md** | How the mod‑chain (`[System] proxy_d3d11`) is wired into the patcher tools. |
| **06-experiment-plan.md** | Runtime experiments to verify the injection chain and backend compatibility. |

All of the above are located in the repository’s `docs/` directory and are referenced throughout this guide.

---

## 8. Quick‑Start Cheat Sheet

```bash

# 1️⃣ Install system deps (once)

brew install bison mingw
