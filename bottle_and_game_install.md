# Endfield_FineWine Installation Documentation

**Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.

> **⚠️ Important:** This project provides **patches and scripts** to build a compatibility layer. It does **not** include, bundle, or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must supply licensed copies of each.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installation Methods](#installation-methods)
  - [Using the Patcher.app (Recommended)](#using-the-patcherapp-recommended)
  - [Manual Build and Installation](#manual-build-and-installation)
3. [Dependencies](#dependencies)
4. [Building the Patched Wine](#building-the-patched-wine)
5. [Deploying into CrossOver](#deploying-into-crossover)
6. [Creating the Bottle and Installing the Game](#creating-the-bottle-and-installing-the-game)
7. [Running the Game](#running-the-game)
8. [Launch Options and Flags](#launch-options-and-flags)
9. [Verification](#verification)
10. [Troubleshooting](#troubleshooting)
11. [Related Documentation](#related-documentation)

---

## 1. System Requirements

| Requirement | Minimum / Recommended |
|-------------|-----------------------|
| **Hardware** | Apple Silicon Mac (M-series). **Intel not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Memory** | 16 GB+ recommended (24 GB tested with 120 FPS) |
| **The game** | A licensed copy of **Arknights: Endfield** (via Gryphline) |
| **GPTK4** *(highly recommended)* | Apple's Game Porting Toolkit 4 for optimal performance (120 FPS, ~50% RAM reduction) |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation generates intense heat (>90 °C) and thermal throttling.

---

## 2. Installation Methods

### 2.1 Using the Patcher.app (Recommended)

The `FineWine Patcher.app` automates the entire build, swap, and deployment process.

1. **Download** the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Mount** the *"Evaluation environment for Windows games …"* DMG if you want GPTK4/D3DMetal support (the app reads the DMG you supply; it never bundles or redistributes it).
3. **Run** `FineWine Patcher.app` — it will:
  - Build the patched Wine
  - Swap modules into a copy of CrossOver
  - Re‑seal the bundle
  - Create the bottle
  - Prompt you to install the Gryphline launcher
4. **Launch** the game from the patched CrossOver app (not the stock CrossOver).

> **Script equivalent:** Running `GPTK_DIR="/path/to/GPTK" ./scripts/swap-into-crossover.sh` performs the same module swap without the GUI.

### 2.2 Manual Build and Installation

Follow these steps if you prefer to audit or customize each stage.

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (≈20–60 min on a 10‑core M4)

./scripts/build-wine.sh all

# 3. Deploy into CrossOver (creates /Applications/CrossOver_Endfield_Patch.app)

./scripts/swap-into-crossover.sh

# 4. Create the bottle and install the game

./scripts/create-bottle.sh   # creates "Arknights Endfield" bottle with D3DMetal + DLSS + MSync

# 5. Install the game via CrossOver GUI:

# - Open CrossOver_Endfield_Patch.app

# - Bottle → Arknights Endfield → Install Application

# - Download the Windows launcher from endfield.gryphline.com

# - Log in, let the launcher download the game

# 6. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# - Select the "Arknights Endfield" bottle

# - Double‑click GRYPHLINK

# - Use the dropdown next to Start → "Launch with DirectX 11"

# (or add `-force-d3d11` flag). Do NOT enable NVIDIA DLSS.

```yaml

> **Step‑by‑step alternatives** are available in the scripts:
> - `./scripts/build-wine.sh deps` → install build dependencies
> - `./scripts/build-wine.sh fetch` → download CrossOver 26.3 Wine source
> - `./scripts/build-wine.sh apply` → apply 24 patches
> - `./scripts/build-wine.sh configure` → configure 64‑bit Wine under Rosetta
> - `./scripts/build-wine.sh build` → `make -j`

---

## 3. Dependencies

| Category | Packages / Tools |
|----------|-----------------|
| **Build tools** | `bison` (≥3.0, via `brew install bison`), `flex`, `mingw-w64`, `meson`, `pkg-config` |
| **Homebrew** | `brew install bison gnutls freetype molten-vk sdl2` |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed install from CodeWeavers |
| **Xcode CLT** | `xcode-select --install` |
| **Git** | `brew install git` |

> ⚠️ **Critical:** Ensure `bison` is on your PATH *before* the system bison (2.3). Verify with `which bison` — it must **not** be `/usr/bin/bison`.

---

## 4. Building the Patched Wine

The build produces a minimal 64‑bit‑only Wine that runs under Rosetta 2. Only three core modules are later swapped into CrossOver.

```bash
cd Endfield_FineWine

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step‑by‑step (useful for troubleshooting)

./scripts/build-wine.sh deps       # install build deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit-only, under `arch -x86_64`
./scripts-build-wine.sh build      # make -j
```yaml

**Notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64‑bit only, so the standard Apple/Homebrew clang + `mingw-w64` toolchain is used.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs). Other libraries remain stock CodeWeavers binaries.
- Patch set and per‑patch descriptions: see `patches/README.md`.

---

## 5. Deploying into CrossOver

### 5.1 Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Adds the `@loader_path/../../../lib64` rpath to `ntdll.so` (required for D3DMetal)
4. Re‑seals the bundle with an ad‑hoc signature
5. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`

### 5.2 Manual

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (backup originals)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# rpath + code‑sign ntdll.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re‑seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re‑seal instead of stripping the seal?** A bundle with a broken signature is flagged as “damaged” and every binary inside is killed (exit 137). The re‑seal preserves CodeWeavers’ entitlements while applying an ad‑hoc signature for the swapped binaries.

---

## 6. Creating the Bottle and Installing the Game

```bash
./scripts/create-bottle.sh   # creates "Arknights Endfield": Windows 11 64‑bit, D3DMetal + DLSS + MSync
```javascript

Then install the game via CrossOver’s GUI:

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).
2. Bottle → **Arknights Endfield** → **Install Application**.
3. Select the Windows launcher executable downloaded from [endfield.gryphline.com](https://endfield.gryphline.com).
4. Log in, let the launcher download the game.
5. Keep the default install location.

> **GUI alternative:** When creating the bottle via the app, you can set Graphics → **D3DMetal**, DLSS → **on**, MSync → **on**. The script `UPDATE=1 ./scripts/create-bottle.sh` re‑applies these settings to an existing bottle.

---

## 7. Running the Game

### 7.1 From the Gryphline Launcher (Recommended)

1. Open **CrossOver_Endfield_Patch.app** (not stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Double‑click **GRYPHLINK**.
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**.  
  - This passes `-force-d3d11` to the game.
  - The plain **Start** button uses the default Vulkan renderer (experimental; needs newer MoltenVK).

### 7.2 Direct `Endfield.exe` Launch

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **⚠️ Do NOT enable NVIDIA DLSS** in the in‑game settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

### 7.3 Debug Logging

```bash

# Light: only Wine errors (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Or, when invoking `wine` yourself:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "path/to/Endfield.exe"
```bash

---

## 8. Launch Options and Flags

| Flag / Setting | Effect |
|----------------|--------|
| `-force-d3d11` | Forces the game into DirectX 11 mode (required; DX12/Vulkan may white‑screen). |
| `CX_GRAPHICS_BACKEND=dxmt` | Use DXMT backend (full D3D11 → Metal, recommended for performance). |
| `CX_GRAPHICS_BACKEND
