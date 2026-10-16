# Endfield_FineWine — Installation Documentation

**Run Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine.**

> ⚠️ **Important:** These patches for CrossOver are provided as-is. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, using this tool is your choice, and you take on the risks associated with that. This project does **NOT** bypass anti-cheat; it adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

---

## Table of Contents

1. [Overview](#overview)
2. [Supported Platforms](#supported-platforms)
3. [System Requirements](#system-requirements)
4. [Installation Methods](#installation-methods)
5. [Prerequisites & Dependency Installation](#prerequisites--dependency-installation)
6. [Step-by-Step Installation](#step-by-step-installation)
7. [Verification](#verification)
8. [Platform-Specific Notes](#platform-specific-notes)
9. [Troubleshooting](#troubleshooting)
10. [Related Documentation](#related-documentation)
11. [License & Ethics](#license--ethics)

---

## Overview

Endfield_FineWine is a set of **patches to CrossOver's (LGPL) Wine**, plus **scripts and documentation** to build and deploy them. It enables Arknights: Endfield to run on Apple Silicon Macs by fixing:

- Two novel **Rosetta 2** signal-handling bugs (multi-byte `0F 1F` NOP faults and privileged `mov cr3` classification)
- A port of the Linux **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing)
- Surgical module swapping into CrossOver with correct `LC_RPATH` injection for D3DMetal

**What this repository does NOT contain or redistribute:** CrossOver, Wine, Apple's Game Porting Toolkit (GPTK), or the game itself. You must bring your own licensed copies of each.

---

## Supported Platforms

| Platform | Supported | Notes |
|----------|-----------|-------|
| **macOS (Apple Silicon / M-series)** | ✅ Yes | Required. M1/M2/M3/M4 family. |
| macOS (Intel) | ❌ No | Intel is not supported. The patched Wine is x86_64 running under Rosetta 2. |
| Windows | ❌ No | This is a macOS compatibility layer. |
| Linux | ❌ No | The underlying patches originate from [dw-proton](https://dawn.wine/) on Linux, but this repository targets macOS/CrossOver only. |
| Docker | ❌ No | Not applicable. This is a native macOS desktop application workflow. |

---

## System Requirements

### Hardware

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **Cooling** | Actively cooled Mac required (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is off-limits** — no active cooling causes severe thermal throttling. |
| **RAM** | 16 GB minimum; 24 GB+ recommended (tested on M4 Pro with 24 GB). |

### Software

| Component | Requirement |
|-----------|-------------|
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required. The patched Wine is x86_64. |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed copy of Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle. |
| **GPTK4** | Optional, highly recommended. Apple's Game Porting Toolkit 4 for best performance. Never bundled; you supply it from your own downloaded DMG. |

### Disk & Time

| Item | Requirement |
|------|-------------|
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10–60 min on Apple Silicon M-series (1.5–2.5 h cold on limited CI runners) |

---

## Installation Methods

Endfield_FineWine is **not a Python package**, so `pip` and `conda` installation methods are **not applicable**. The project provides the following installation methods instead:

### Method A: Pre-built Release (Recommended)

Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

Releases (and nightlies) ship:
- **`FineWine Patcher.app`** — GUI patcher that performs the module swap and re-seal
- **`Arknights.Endfield.app.zip`** — the double-clickable launcher alias, which you can drop next to the patched app

The patcher can also install Apple's GPTK4 / D3DMetal if you mount the *"Evaluation environment for Windows games …"* DMG first (it is never bundled or redistributed, only read from your copy).

### Method B: Manual Source Build

Clone the repository and build the patched Wine from source, then deploy it into a copy of CrossOver.

### Method C: Scripted Installation

Use the provided shell scripts (`scripts/build-wine.sh`, `scripts/swap-into-crossover.sh`, `scripts/create-bottle.sh`, `scripts/launch-endfield.sh`) for a repeatable, auditable deployment.

---

## Prerequisites & Dependency Installation

### 1. Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Install Homebrew

If you don't have Homebrew installed:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Then add Homebrew to your PATH (Apple Silicon):

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```bash

### 4. Install Build Dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** macOS system `bison` is version 2.3, but the build requires ≥ 3.0. Ensure Homebrew's `bison` is first on your PATH:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> ```

### 5. Install CrossOver 26.3

Download and install a licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).

> The patched modules must match CrossOver 26.3's Wine 11.0 ABI. Other versions are not supported.

### 6. Obtain the Game

Purchase and download Arknights: Endfield from [endfield.gryphline.com](https://endfield.gryphline.com). You will install the Gryphline launcher into a CrossOver bottle during setup.

---

## Step-by-Step Installation

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

**One-shot build** (deps → fetch → apply patches → configure → build, ~20–60 min):

```bash
./scripts/build-wine.sh all
```bash

**Or step-by-step** (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.

### Step 3: Deploy into CrossOver (Scripted, Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Optionally applies GPTK4's D3DMetal if `GPTK_DIR` points at a mounted GPTK DMG
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the signature
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
7. Creates a double-clickable **`Arknights Endfield.app`** beside it

**With GPTK4 (optional):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Step 4: Deploy into CrossOver (Manual)

If you prefer to audit the process manually:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath, then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle and verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

| Patched Module | Location | Responsibility |
|----------------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Step 5: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh
```bash

This creates the **"Arknights Endfield"** bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher into it:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or via command line:
   ```bash
