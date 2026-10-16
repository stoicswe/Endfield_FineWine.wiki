# Building the Patched CrossOver Wine

*Endfield_FineWine – Engineering Reference*  

---  

## Overview

This page documents how to **build**, **deploy**, and **run** a custom‑patched version of **CrossOver** (Wine) that enables **Arknights: Endfield** to run on Apple Silicon macOS.  

- The patched Wine contains the **Rosetta 2 signal fixes**, **dw‑proton ACE back‑ports**, and the **module swaps** required for Endfield to launch.  
- You bring your own licensed copies of **CrossOver**, **Wine**, **Apple Game Porting Toolkit (GPTK)**, and the game.  
- The repository provides scripts, a step‑by‑step guide, and a full engineering write‑up of the solution.  

> **⚠️** These patches are provided **as‑is**. Use at your own risk – you assume all legal and technical risks associated with running an unsupported configuration.  

---  

## Quick Start

### 1. Using the Patcher.app

The **FineWine Patcher.app** (bundled with the repository) automates the entire workflow:

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. The app also ships `Arknights.Endfield.app.zip` – a double‑clickable launcher alias. Drop this zip next to the patched CrossOver bundle after the app finishes.  
3. Run the Patcher.app – it will:  

  - Build the patched Wine (deps → fetch → apply patches → configure → build).  
  - Deploy the patched modules into a copy of your CrossOver.app.  
  - Re‑sign the bundle and remove quarantine attributes.  
  - Create a double‑clickable `Arknights Endfield.app` launcher.  

> **Tip:** The Patcher.app works on macOS 15 (Sequoia) or newer and requires **CrossOver 26.3** (or newer) as the base.

### 2. Manual Build and Installation

If you prefer a manual approach (or want to audit the steps), follow the detailed instructions below.

---  

## 1. Dependencies

| Category | Requirement | Notes |
|----------|-------------|-------|
| **Mac** | Apple Silicon (M‑series) | Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer (tested on 26.5, 27.0) | Rosetta 2 is required. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`) | The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **26.3** (licensed) | The swapped Wine modules must match the CrossOver Wine ABI (11.0). |
| **Xcode Command Line Tools** | `xcode-select --install` | Provides `make`, `gcc`, `clang`, etc. |
| **Homebrew** | `brew` (Apple Silicon) | Installs bison, mingw‑w64, meson, pkg‑config, … |
| **Disk space** | ~5 GB for the build tree | Build time: ~10 min on a 10‑core M4, longer on fewer cores. |
| **Optional – GPTK4** | Apple Game Porting Toolkit 4 (macOS 27) | Highly recommended for performance (≈120 FPS, ~50 % RAM reduction). |

---  

## 2. Cloning and Building Locally

```bash

# 1️⃣ Clone your fork (or the official repo)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install build dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
    freetype gnutls molten-vk sdl2

# 3️⃣ Build the patched Wine (one‑shot)

./scripts/build-wine.sh all
```bash

### Step‑by‑step (useful for debugging)

```bash

# a) Install build tools

./scripts/build-wine.sh deps

# b) Download CrossOver 26.3 source (the version that matches your installed CrossOver)

./scripts/build-wine.sh fetch

# c) Apply all patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# d) Configure for a 64‑bit only build (Rosetta host)

./scripts/build-wine.sh configure

# d) Build the Wine binary

./scripts/build-wine.sh build
```python

> **Note:** The build script forces an **x86_64** build (the only architecture that can compile the dw‑proton int3 hack). This is intentional – a native arm64 build would not contain the required `#ifdef __x86_64__` guard.

---  

## 3. Deploy into CrossOver

### 3.1 Scripted deployment (recommended)

```bash

# Ensure you are in the repository root

./scripts/swap-into-crossover.sh
```javascript

The script:

1. Copies your installed `CrossOver.app` to `CrossOver_Endfield_Patch.app`.  
2. Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into the CrossOver bundle.  
3. Re‑signs the bundle and removes quarantine attributes.  
4. Creates a double‑clickable `Arknights Endfield.app` launcher next to the patched CrossOver.  

> **Result:** `CrossOver_Endfield_Patch.app` is a fully functional, signed copy of CrossOver that contains the patched Wine modules.

### 3.2 Manual deployment (audit‑friendly)

```bash

# 1️⃣ Make a copy of the original CrossOver.app (keep the original untouched)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Define variables (adjust paths as needed)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"   # CrossOver's shared support folder
BUILD_ROOT="$(pwd)/build/wine-build64"          # where the patched Wine lives

# 3️⃣ Copy the three patched modules into CrossOver's lib/wine directory

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"   # keep a backup
    cp "$BUILD_ROOT/dlls/$f" "$CXR/lib/wine/$f"
done

# 4️⃣ Add the required rpath to ntdll.so (so cxcompatdb can find libgnutls)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5️⃣ Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# 6️⃣ Remove quarantine attributes (prevents “damaged” warnings)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# 7️⃣ Verify the bundle

codesign --verify --deep --strict "$APP" && echo "✅ Patched bundle verifies"
```bash

> **Why re‑sign?** macOS blocks execution of bundles whose inner Mach‑O files lack a valid code signature. The script preserves the original entitlements while adding an ad‑hoc signature to the swapped binaries.

---  

## 4. Create the Bottle and Install the Game

### 4.1 Create a new bottle

```bash

# Create a bottle named "Arknights Endfield" (Windows 11 64‑bit)

./scripts/create-bottle.sh "Arknights Endfield"
```bash

The script:

- Sets the bottle’s graphics backend to **D3DMetal** (the default for Endfield).  
- Enables **MSync**, **DLSS**, and other recommended options.  
- Optionally disables MSync for problematic bottles (`MSYNC=0 BACKEND=d3dmetal UPDATE=1`).  

### 4.2 Install the Gryphline launcher

1. Download the Windows launcher from <https://endfield.gryphline.com>.  
2. In CrossOver (using the **patched** CrossOver app) open the **Arknights Endfield** bottle → **Install Application into Bottle** → point to the downloaded launcher.  
3. Follow the in‑game prompts to log in and let the launcher download the game assets.  

> **Alternative:** you can launch the game directly with `scripts/launch-endfield.sh` after the bottle is created (see § 5).

---  

## 5. Run the Game

### 5.1 Using the generated launcher app

```bash
open /Applications/Arknights_Endfield.app   # double‑click the launcher
```bash

The launcher opens the **Gryphline** UI, which then starts the game via the direct `wine --cx-app` path (avoids the QtWebEngine crash that occurs when launched from the CrossOver *Start* button).

### 5.2 Launching directly (bypass the launcher)

If you prefer to start the game without the launcher:

```bash

# Path to the patched CrossOver bundle

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch Endfield with DirectX 11 (required for proper rendering)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    -force-d3d11
```bash

- `-force-d3d11` tells the game to use DirectX 11, which maps cleanly to D3DMetal/DXMT.  
- You can also add debug logging: `DEBUG=1` for a full CrossOver log, or `DEBUG=light` for minimal output.

### 5.3 Debug logging

To capture a detailed log for troubleshooting:

```bash

# Light logging (CrossOver errors only)

./scripts/launch-endfield.sh DEBUG=light

# Full CrossOver log (heavy)

./scripts/launch-endfield.sh DEBUG=1
```html

Logs are written to `~/endfield-debug/<timestamp>/` and can be inspected with `cat` or a log viewer.

---  

## 6. Troubleshooting Tips

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **CrossOver.app is “damaged and can’t be opened”** | Bundle signature is broken after module swap. | Re‑run `swap-into-crossover.sh` (it re‑seals the bundle) or manually run the signing commands from § 3.2. |
| **Game crashes immediately after launch** | Wrong graphics backend or missing `-force-d3d11`. | Ensure the bottle’s `CX_GRAPHICS_BACKEND` is set to `d3dmetal` or `dxmt` and launch with `-force-d3d11`. |
| **White/blank screen after an update** | Game reverted to Vulkan/DX12. | Re‑select **Launch with DirectX 11** in the Gryphline launcher or add `-force-d3d11` to the launch command. |
| **Game freezes with sound still playing** | Memory‑pressure freeze (common on 16 GB machines). | Quit background apps, free memory, and relaunch. |
| **Launcher crashes (QtWebEngine) when using CrossOver’s Start button** | Chromium renderer under Wine crashes on the GUI path. | Use the generated `Arknights Endfield.app` launcher (direct `wine --cx-app` path) or run `scripts/launch-endfield.sh`. |
| **`err:ntoskrnl:KeBugCheckEx 65636157`** | New ACE‑CORE driver bugcheck (fixed in downstream fork). | Ensure you have the latest `ace-core` patches (see [14‑ace-core-regression.md](14-ace-core-regression.md)). |

---  

## 7. See Also

- **[installation.md](installation.md)** – full requirements, build, and deployment guide.  
- **[graphics-performance.md](graphics-performance.md)** – detailed FPS targets, thermal behaviour, and performance‑tuning tips.  
- **[troubleshooting.md](troubleshooting.md)** – common failures and their fixes.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured numbers for memory‑constrained Macs.  
- **[13-working-solution.md](13-working-solution.md)** – the complete end‑to‑end solution that got Endfield running.  

---  

*Document generated from the Endfield_FineWine Engineering Reference documentation.*
