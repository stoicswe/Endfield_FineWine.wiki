# Endfield_FineWine — Arknights: Endfield on Apple Silicon

*Getting Started → Requirements*

---

## Table of Contents

- [Overview](#overview)  
- [Hardware Specifications](#hardware-specifications)  
- [Operating System & macOS]  
- [Software Components & Versions](#software-components--versions)  
- [Licensing & Ethical Scope]  
- [Prerequisite Toolchain](#prerequisite-toolchain)  
- [Building the Patched Wine]  
- [Deploying into CrossOver]  
- [Creating the Bottle & Installing the Game]  
- [Running the Game]  
- [Troubleshooting Common Issues]  
- [Related Documentation]

---

## Overview

Arknights: Endfield runs on Apple Silicon macOS under a custom-patched **CrossOver Wine**. The goal is to bring *Endfield* to a near-native macOS gaming experience by applying compatibility edits (anti‑cheat, graphics translation, Rosetta fixes) to CrossOver’s Wine layer.

This repository provides:
- The **patched cross‑over wine** (minimal 64‑bit Wine built from source),
- Three surgical module swaps inside a copy of CrossOver,
- Scripts to build, deploy, bottle, and launch the game,
- Documentation of the underlying architecture (Rosetta 2 bugs, ACE anti‑cheat port, DXMT/D3DMetal pipeline).

⚠️ These patches are provided as‑is. They do **not** bypass anti‑cheat; they adjust the Crossover environment so Endfield’s ACE services operate uninterrupted. Running an unsupported configuration may violate its Terms of Service – take your own risks.

---

## Hardware Specifications

| Component | Requirement | Notes |
|---|---|---|
| **CPU** | Apple **M‑series** (M1/M2/M3/M4). Intel is **not supported**. | Tested on Apple **M4 Pro** (12‑core, 24 GB), M3 (8‑core, 24 GB). |
| **Memory** | Minimum **16 GB** unified memory recommended. Base models may struggle. | On 16 GB machines the game is memory‑limited, not GPU‑bound. |
| **Unified Memory** | Shared between system RAM and GPU VRAM (~5–6 GB GPU allocation). | Expect sustained CPU load; swap pressure is high. |
| **Storage** | ~5 GB free disk space for the build tree. | Build takes ~10 min on a 10‑core M4; longer on fewer cores (1.5–2.5 h cold on 3‑vCPU CI runner). |
| **Thermal** | Actively cooled machine required. MacBook Air has no active fans – expect overheating and stuttering. | Target MacBook Pro, Mac Studio, Mac mini. |
| **macOS** | **15 (Sequoia)** or newer. Tested on macOS **27.0** and **26.5**. | Rosetta 2 is mandatory. |

---

## Operating System & macOS

- **macOS**: 15 (Sequoia) or newer.  
- **Rosetta 2**: Required. Install with:  
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Architecture**: x86_64 Wine translated by Rosetta 2 → ARM64 host.  
- **Apple Silicon only** (M‑series chips). Native arm64 builds are a separate effort and currently require native ARM64 Wine + FEX.

---

## Software Components & Versions

| Component | Version / Requirement | Details |
|---|---|---|
| **CrossOver** | **26.3** (licensed from [CodeWeavers](https://www.codeweavers.com/crossover)). Must match Wine v11.0. | Obtained from CodeWeavers; ensure `bin/wineserver` matches. |
| **Wine** | Upstream Wine **11.0** (forked by CodeWeavers). Our minimal build uses **x86_64** under Rosetta 2. | See [04-building-crossover-wine.md](04-building-crossover-wine.md). |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh). | Needed for building the patched Wine. |
| **Game** | Licensed **Arknights: Endfield** (installed via Gryphline launcher into a CrossOver bottle). | Source: [endfield.gryphline.com](https://endfield.gryphline.com). |
| **Apple Game Porting Toolkit (GPTK)** | **v4** (optional but highly recommended). Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → “Evaluation environment for Windows games 4.x”. Mount the DMG if needed. | Improves Metal shader compilation and reduces RAM usage by ~50%. |
| **NotProton** | Installed for Steam integration (optional). Default path: `~/Library/Application Support/notproton`. | Register finewine via `./scripts/notproton-register.sh`. |
| **Build dependencies** | `bison ≥3.0`, `mingw-w64`, `meson`, `pkg-config`, `git`, `make`, `flex`. | Install via Homebrew. |

---

## Licensing & Ethical Scope

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL‑3.0‑or‑later](LICENSE).
- **Patches (`patches/`):** Modifications to **Wine**, hence **LGPL‑2.1‑or‑later** (Wine’s license). Cannot be relicensed by this project. Stage‑2 patches come from **dw‑proton** (Dawn Winery) and retain their upstream authors’ rights.
- **Source exclusions:** This repo does **not** contain CrossOver, Wine, Apple’s GPTK, or the game. Built artifacts bundle only the patched Wine modules and MoltenVK – never redistributed.
- **Ethics:** Compatibility work only. No in-game advantage, no modified game logic, no DRM circumvention. Running in an unsupported config violates the game’s ToS – risk is yours.

---

## Prerequisite Toolchain

```bash

# Check current versions

brew list bison mingw-w64 meson pkg-config git make flex

# Install Rosetta 2 (required for Apple Silicon)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode CLT / Homebrew

xcode-select --install
brew tap gcenx/wine/cx-llvm   # optional (prebuilt clang/LLVM)
```python

> **Note:** The DIY FOSS build produces an **x86_64 Wine under Rosetta 2** – exactly where the known fix compiles. Native arm64 builds would lose the `#ifdef __x86_64__` int3 hack.

---

## Step‑by‑Step Installation Flow

### 1. Fresh Install Order (Critical)

> ⚠️ **Order matters.**  
> - **Patch CrossOver FIRST** using the latest release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
> - **Then** create the bottle and install the Gryphline launcher from the patched application.

#### Create Patched Copy

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh deps      # Homebrew deps
./scripts/build-wine.sh fetch     # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply    # apply patches
./scripts/build-wine.sh configure # 64-bit-only, arch -x86_64
./scripts/build-wine.sh build     # make -j
```bash

#### Automated Setup (Recommended)

```bash
./scripts/swap-into-crossover.sh   # creates patched CrossOver copy
./scripts/create-bottle.sh         # creates "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal+DLSS+MSync)
open /Applications/CrossOver_Endfield_Patch.app   # run game – NOT stock CrossOver!
```bash

#### Manual Build & Swap (Auditable)

```bash
cp -a /Applications/CrossOver.app build/CrossOver_patched.app
mkdir build
cd build

# 1. Copy patched modules into lib/wine/

cp -a "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"  "$BUILD/dlls/ntdll.so"
cp -a "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll" "$BUILD/dlls/kernel32.dll"
cp -a "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe" "$BUILD/dlls/ntoskrnl.exe"

# Add @loader_path rpath for cxcompatdb.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$BUILD/dlls/ntdll.so"
codesign --force --sign - "$BUILD/dlls/ntdll.so"

# Re-seal outer bundle (ad-hoc signature)

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re‑seal?** A broken seal kills every binary in the bundle. Never delete the seal; re‑sign ad‑hoc.

---

## Building the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # 1. build the patched Wine (deps → fetch → patch → configure → build)
./scripts/swap-into-crossover.sh    # 2. deploy into a copy of CrossOver → /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Windows 11 64‑bit, D3DMetal + DLSS + MSync)
```bash

Full output of every step is written to `build/*.log`. Set `NO_UI=1` to force plain logs for CI.

---

## Deploying into CrossOver

- **Scripted (recommended):**
  ```bash
  ./scripts/swap-in
