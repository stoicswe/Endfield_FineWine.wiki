# Endfield_FineWine — Installation & Setup Guide

**Arknights: Endfield** can be run on Apple‑Silicon macOS using a custom‑patched CrossOver Wine. This guide walks you through every step, from system prerequisites to launching the game, and includes troubleshooting tips.

> **⚠️ Important:** This project does **not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game. You must supply licensed copies of each. The scripts and patches here are LGPL‑2.1‑or‑later (Wine) and MIT (scripts/docs).

---

## 1. Overview

| What you get | A fully patched CrossOver 26.3 bundle (`CrossOver_Endfield_Patch.app`) that can launch **Arknights: Endfield** on Apple‑Silicon Macs. |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Core components | • Patched Wine 11.0 (Rosetta‑2 signal fixes + dw‑proton anti‑cheat patches) <br>• Three swapped DLLs (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) <br>• Optional GPTK4/D3DMetal upgrade for better performance |
| Tested platforms | macOS 27.0 / 26.5 on Apple M4 Pro (24 GB RAM) – 120 FPS on Max settings (DXMT + `-force-d3d11`) <br>M3/macOS 26.5 – playable <br>Base M4 with 16 GB – playable at Low‑Medium settings (memory‑limited) |
| Known limits | • **MacBook Air** – no active cooling → thermal throttle, **not recommended**. <br>• Game defaults to Vulkan/DX12; **force DirectX 11** (`-force-d3d11`) is required for rendering. <br>• NVIDIA DLSS under DXMT causes a black screen – use TAAU or AMD FSR3 instead. |

---

## 2. System Requirements & Prerequisites

| Category | Minimum | Recommended |
|----------|---------|-------------|
| **Hardware** | Apple Silicon Mac (M‑series) | Mac Pro/Book Pro with **active cooling** (M4 Pro/Max preferred) |
| **macOS** | 15 (Sequoia) or newer | 27.0 (or 26.5) |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | — |
| **CrossOver** | Licensed copy, **v26.3** (matching the patched Wine ABI) | — |
| **Xcode CLT** | `xcode-select --install` | — |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | — |
| **Disk space** | ~5 GB for build tree | — |
| **Time** | Build ~10 min on a 10‑core M4; 1.5–2.5 h on CI runner | ~20–60 min total |
| **The game** | Licensed **Arknights: Endfield** from Gryphline | — |
| **Graphics backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` | GPTK4/D3DMetal for 120 FPS & lower RAM usage |

> **⚠️ GPTK4 note:** GPTK4 is *optional*. It upgrades the separate D3DMetal backend (DX12 → Metal 4) and does **not** affect DXMT rendering. Install only if you want the performance numbers documented in the repo.

---

## 3. Installation Methods

### 3.1 Using the **FineWine Patcher.app** (recommended for macOS)

The `Patcher.app` automates the whole flow: build, swap, bottle creation, and optional GPTK4 install.

```bash

# 1. Download the latest release patcher from the releases page:

# https://github.com/stoicswe/Endfield_FineWine/releases

# 2. Run the app (drag to /Applications)

open /Applications/FineWine\ Patcher.app

# 3. Follow the GUI prompts:

# • Mount Apple's "Evaluation environment for Windows games …" DMG if you want GPTK4

# • The app will build patched Wine, swap modules into CrossOver,

# create the bottle, and launch the game.

```python

> The patcher does all the steps described in the manual guide below, re‑seals the bundle, and handles code‑signing for you.

---

### 3.2 Manual Build & Installation (full control)

If you prefer to audit every step or run on a different configuration, follow the manual pipeline.

#### Step 1 – Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2 – Install build dependencies (macOS)

```bash

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Homebrew + required packages

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install bison flex mingw-w64 pkg-config git make \
               freetype gnutls molten-vk sdl2

# Verify bison version (≥3.0)

bison --version   # must report ≥3.0
```bash

#### Step 3 – Build the patched Wine

```bash

# One‑shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step‑by‑step (useful for debugging)

./scripts/build-wine.sh deps       # install bison, mingw, meson, etc.
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under `arch -x86_64`
./scripts-build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

> **⚠️ Build notes**  
> • The build produces a **64‑bit‑only** Wine (Endfield is 64‑bit only).  
> • No `cx-llvm`/Win32on64 is needed – the standard Apple clang + mingw‑w64 toolchain works.  
> • If `bison` is too old, `brew install bison` and ensure it’s first on `$PATH` (`which bison` must **not** be `/usr/bin/bison`).

#### Step 4 – Deploy patched Wine into CrossOver

```bash

# Script swaps 3 modules into a copy of CrossOver.app and re‑seals the bundle

./scripts/swap-into-crossover.sh
```bash

> The script:  
> 1. Copies `/Applications/CrossOver.app` into a staging folder.  
> 2. Moves the original `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` aside.  
> 3. Copies the freshly built patched modules in.  
> 4. Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so` (so `cxcompatdb.so` can find `libgnutls`).  
> 5. Re‑signs the outer bundle with an ad‑hoc signature and removes quarantine attributes.  
> 6. Moves the sealed app to `/Applications/CrossOver_Endfield_Patch.app`.

> **If you prefer the GUI:** the `FineWine Patcher.app` performs the same operations.

#### Step 5 – Create the bottle and install the game

```bash

# Create a Windows‑11‑64‑bit bottle named "Arknights Endfield"

# with D3DMetal backend, DLSS (MetalFX) toggle, and MSync enabled.

./scripts/create-bottle.sh
```bash

Then install the game via CrossOver’s GUI:

```bash

# In CrossOver_Endfield_Patch.app:

# Arknights Endfield → Install Application into Bottle

# Download the Windows launcher from https://endfield.gryphline.com

# Point to the .exe, keep default install location,

# log in, let the launcher download the game.

```javascript

> **Alternative (manual):**  
> ```bash
> /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
>   --bottle "Arknights Endfield" --wait-children \
>   ~/Downloads/GRYPHLINK_<version>.exe
> ```

#### Step 6 – Launch the game

**From the Gryphline launcher (recommended):**

```bash

# Open the patched CrossOver, not the stock one

open /Applications/CrossOver_Endfield_Patch.app

# In the CrossOver window:

# • Select the "Arknights Endfield" bottle

# • Double‑click GRYPHLINK

# • Use the dropdown next to the **Start** button → "Launch with DirectX 11"

# (this passes -force-d3d11)

# • Or, if you prefer TAAU/FSR3 upscaling, keep DLSS **off**.

```bash

**Or launch `Endfield.exe` directly:**

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine yourself:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **⚠️ Critical launch flags**  
> • Always use `-force-d3d11` (or the launcher’s “Launch with DirectX 11”).  
> • Do **not** enable NVIDIA DLSS in‑game – it causes a black screen under DXMT.  
> • Use TAAU or AMD FSR3 for upscaling.  
> • If you experience a white screen after a game update, re‑select DirectX 11 in the launcher.

---

## 4. Platform‑Specific Instructions

| Platform | What to do | Special notes |
|----------|------------|---------------|
| **macOS (Apple Silicon)** | Follow the manual steps above **or** use `FineWine Patcher.app`. | • Rosetta 2 required.<br>• CrossOver **must be v26.3** (matching the patched Wine ABI).<br>• GPTK4 is optional – install from Apple’s DMG if desired.<br>• MacBook Air **off‑limits** (no active cooling). |
| **Linux** | Not directly supported by this repo, but the same Wine patches (dw‑proton) work under Proton. | If you want to experiment, install dw‑proton on a Linux box and use `wine` + `dxmt`/`d3dmetal` as you would on macOS. |
| **Windows** | Not applicable – the project is macOS‑focused. | The game runs natively on Windows; no compatibility layer needed. |

---

## 5. Dependency Installation Checklist

| Dependency | Install command (macOS) | Verify |
|------------|------------------------|--------|
| `bison` (≥3.0) | `brew install bison` | `bison --version` |
| `flex` | `brew install flex` | `flex --version` |
| `mingw-w64` | `brew install mingw-w64` | `x86_64-w64-mingw32-gcc --version` |
| `pkg-config` | `brew install pkg-config` | `pkg-config --version` |
| `git` | `brew install git` | `git --version` |
| `make` | `brew install make` (or use Xcode `make`) | `make --version` |
| `freetype` | `brew install freetype` | `freetype-config --version` |
| `gnutls` | `brew install gnutls` | `gnutls-cli --version` |
| `molten-vk` | `brew install --cask molten-vk` (or fetch from Apple) | `vkinfo` |
| `sdl2` (optional) | `brew install sdl2` | `sdl2-config --version` |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | `sysctl -n sysctl.proc_translated` (should return `1`) |
| **CrossOver 26.3** | Purchase/license from CodeWeavers | `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version` → `wine-26.3.0` |

---

## 6. Verification Steps

After you’ve completed the installation, run these checks:

1. **Bundle verification** – ensure the patched app is not “damaged”:

   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "patched app verifies"

```bash

2. **Quarantine removal** (if you see the “damaged” dialog):

   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

3. **Bottle backend check** – confirm the bottle uses DXMT:

   ```bash
   defaults read "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf" CX_GRAPHICS_BACKEND

# Expected: "dxmt"

```bash

4. **Game launch test** – launch via the Gryphline launcher and verify you reach the login screen. The first launch may take a minute while shader caches warm up.

5. **Performance check (optional)** – enable `DEBUG=light ./scripts/launch-endfield.sh` and monitor FPS; you should see ~120 FPS on M4 Pro with Max settings (DXMT + `-force-d3d11` + TAAU).

---

## 7. Troubleshooting – Common Issues & Fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **"CrossOver_Endfield_Patch is damaged and can’t be opened"** | Quarantine xattr or broken code‑sign seal. | Run `./scripts
