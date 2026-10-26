# Endfield_FineWine Installation Documentation

## Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables *Arknights: Endfield* to run on Apple Silicon macOS. This documentation covers all supported installation methods, system requirements, dependency setup, verification, and troubleshooting.

> **⚠️ Important:** This project builds and deploys a patched Wine binary into a copy of CrossOver. You must own a licensed copy of CrossOver and Arknights: Endfield. The scripts and documentation are provided under the GNU GPL-3.0-or-later license; the patched Wine modules remain LGPL-2.1-or-later.

---

## System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **Hardware** | Apple Silicon (M-series) Mac | M4 Pro / M3 Pro or better |
| **macOS** | 15 (Sequoia) or newer | 27.0+ |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | Installed & active |
| **CrossOver** | Licensed copy, version **26.3** | 26.3 (matched to patched Wine) |
| **Disk space** | ~5 GB for build tree | ~5 GB + bottle space |
| **Memory** | 16 GB+ | 24 GB+ for near‑native performance |
| **Game** | Licensed Arknights: Endfield | Latest release |

> **Note:** Intel‑based Macs are **not supported**. The patched Wine is x86_64 and runs under Rosetta 2.

---

## Prerequisites

### macOS

1. **Rosetta 2** – install via terminal:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. **Homebrew** – install from [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`).
3. **Xcode Command Line Tools**:
   ```bash
   xcode-select --install
```bash
4. **Dependencies** (install via Homebrew):
   ```bash
   brew install bison flex mingw-w64 pkg-config git make
   brew install freetype gnutls molten-vk sdl2
```bash

### Linux (if building from source on Linux)

1. **Ubuntu/Debian** packages:
   ```bash
   sudo apt update
   sudo apt install build-essential bison flex git pkg-config libfreetype6-dev libpng-dev libjpeg-dev libtiff-dev libsdl2-dev libgles2-mesa-dev libx11-dev libxext-dev libxrandr-dev libxml2-dev libxslt1-dev
```bash
2. **Fedora**:
   ```bash
   sudo dnf install gcc bison flex git pkg-config libffi-devel SDL2-devel mesa-libGL-devel libxml2-devel libxslt-devel
```bash
3. **Optional**: `mingw-w64` for 32‑on‑64 support (not required for Endfield, which is 64‑bit only).

### Windows

- Not supported as a build platform. The project targets macOS only. If you need Windows, use the official CrossOver release (no patches).

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (GUI)

The **FineWine Patcher** provides a graphical one‑click installer that automates the full workflow: builds patched Wine, swaps modules, creates the bottle, and optionally installs Apple’s Game Porting Toolkit 4 (GPTK4).

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Run `FineWine Patcher.app`** and choose **Automated Setup…**.
3. The patcher will:
  - Create a patched copy of CrossOver (`CrossOver_Endfield_Patch.app`).
  - Optionally install GPTK4/D3DMetal 4 (you must mount Apple’s *"Evaluation environment for Windows games …"* DMG first; the app reads it but never bundles it).
  - Create a bottle named **Arknights Endfield** with Windows 11 64‑bit, D3DMetal + DLSS + MSync.
  - Prompt you to download the Gryphline installer and start the game installation.
4. Once installed, launch the game via the patched app **or** run:
   ```bash
   ./scripts/launch-endfield.sh
```bash

> **✅ Advantage:** No manual command line; the app handles code‑signing, rpath, and bundle sealing.

### Method 2: Manual Build and Installation via Scripts

Use this method if you prefer to audit every step or run on a custom setup.

#### Step 1: Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### Step 2: Build the patched Wine

Run the full build (fetches source, applies 24 patches, configures, and compiles):
```bash
./scripts/build-wine.sh all
```bash
> **Or step‑by‑step** (useful for debugging):
```bash
./scripts/build-wine.sh deps       # install Homebrew deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts-build-wine.sh configure  # configure 64‑bit only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

#### Step 3: Deploy patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
This script:
- Copies your installed `CrossOver.app` into a staging folder.
- Swaps in the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
- Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`.
- Re‑seals the bundle with an ad‑hoc signature and removes quarantine attributes.
- Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.

> **⚠️ Manual alternative** (if you prefer hand‑editing):
```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Swap the three patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$BUILD_DIR/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD_DIR/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD_DIR/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath and re‑sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 4: Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # creates "Arknights Endfield" bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```javascript
Then install the Gryphline launcher:
- Open the patched CrossOver app.
- Navigate to **Arknights Endfield** bottle → **Install Application into Bottle**.
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com) and select it.
- Log in and let the launcher download the game.

> **✅ GUI alternative:** The Patcher’s **Automated Setup…** does the whole fresh install (see Method 1).

#### Step 5: Run the game

After installation, start the game directly (bypasses the launcher):

```bash
./scripts/launch-endfield.sh
```python
Or invoke wine manually:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **⚠️ Important:** The Gryphline launcher’s Chromium/QtWebEngine renderer may crash under Rosetta. If the launcher window closes immediately, use the direct wine path above, or start the game via `scripts/launch-endfield.sh`.

---

## Dependency Installation

| Dependency | macOS (Homebrew) | Linux (apt/dnf) | Notes |
|------------|------------------|------------------|-------|
| `bison` | `brew install bison` (must be ≥ 3.0) | `sudo apt install bison` | Required for Wine configure; old system bison (2.3) will cause failures. |
| `flex` | `brew install flex` | `sudo apt install flex` | Needed for Wine build. |
| `mingw-w64` | `brew install mingw-w64` | `sudo apt install mingw-w64` | Not strictly required for Endfield (64‑bit only) but included in the dependency list. |
| `pkg-config` | `brew install pkg-config` | `sudo apt install pkg-config` | Used by Wine configure. |
| `git` | `brew install git` | `sudo apt install git` | For cloning the repo. |
| `make` | `brew install make` (usually pre‑installed) | `sudo apt install make` | Build driver. |
| `clang` / `llvm` | `brew install gcenx/wine/cx-llvm` (if available) **or** compile bundled clang/LLVM from the CrossOver source tarball. | `sudo apt install clang llvm` | The DIY FOSS build produces x86_64 Wine under Rosetta 2. |
| `freetype` | `brew install freetype` | `sudo apt install libfreetype6-dev` | Wine graphics support. |
| `gnutls` | `brew install gnutls` | `sudo apt install libgnutls28-dev` | Required for cxcompatdb.so. |
| `molten-vk` | `brew install molten-vk` | `sudo apt install libmolten-vk-dev` | Vulkan‑on‑Metal layer. |
| `sdl2` | `brew install sdl2` | `sudo apt install libsdl2-dev` | Optional, used by some Wine tests. |

> **⚠️ Critical:** Verify `bison` version after install: `bison --version` should report **3.x** or newer. If the system default (2.3) is on PATH, prepend the Homebrew path: `export PATH="/opt/homebrew/opt/bison/bin:$PATH"`.

---

## Verification Steps

After installation, run these checks to confirm everything is working:

1. **Verify the patched CrossOver app launches:**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
  - It should open without the “damaged” dialog.

2. **Check the bottle configuration:**
   ```bash
   defaults read "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash
  - Expected keys: `CX_GRAPHICS_BACKEND = "d3dmetal"` (or `"dxmt"`), `CX_ACTIVE_GRAPHICS_BACKEND`, `WINEMSYNC = "0"` (or `"1"`).

3. **Launch the game and verify it reaches the login screen:**
   ```bash
   ./scripts/launch-endfield.sh
```bash
  - Look for the message `set_graphics_backend using d3dmetal as the graphics backend` in the terminal output.
  - The game should present the Arknights: Endfield login screen.

4. **Confirm ACE anti‑cheat is active:**
  - In the game’s log (`~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/finewine-run.log` or the bottle’s `Player.log`), you should see ACE modules loading (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`).
  - No `driver error 13` or `KeBugCheckEx` messages.

5. **Graphics backend verification:**
  - With `CX_GRAPHICS_BACKEND=dxmt` and `-force-d3d11`, expect ~120 FPS on Max settings (M4 Pro) or ~60 FPS on Medium (M3).
  - With `CX_GRAPHICS_BACK
