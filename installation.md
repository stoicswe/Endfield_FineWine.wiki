# Endfield_FineWine Installation Guide

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

> **Status (2026‑09‑23):** ✅ Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.2.0), M3/macOS 26.5, and a base M4 with 16 GB (playable, memory‑limited — see [14‑performance-on‑16gb‑macs.md](14-performance-on-16gb-macs.md)).

This guide covers the two supported installation paths: the **Quick‑Start Patcher.app** and the **Manual Build & Deploy** method. Choose the one that matches your comfort level and hardware.

---

## 1. Overview

| Aspect | Details |
|---|---|
| **Project** | Endfield_FineWine – a set of patches to CrossOver’s (LGPL) Wine, plus scripts and documentation to build and deploy them. |
| **Goal** | Run **Arknights: Endfield** on an Apple‑Silicon Mac with near‑native macOS gaming experience. |
| **What you provide** | Licensed copy of CrossOver (26.2), the game (via Gryphline launcher), and macOS 15 (Sequoia) or newer. |
| **What this repo provides** | Patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe), build scripts, bottle creation, and launch helpers. |
| **License** | Scripts & docs: MIT. Patches: LGPL‑2.1‑or‑later (Wine’s license). |

> **Important:** This repository **does not** distribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game. You must obtain each from its own source and under its own license.

---

## 2. System Requirements & Prerequisites

| Category | Minimum / Recommended |
|---|---|
| **Mac hardware** | Apple Silicon (M‑series). **Intel not supported.** |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.2** specifically (licensed, from <https://www.codeweavers.com/crossover>). The swapped Wine modules must match CrossOver’s Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon, `/opt/homebrew`). |
| **Disk / time** | ~5 GB for the build tree; build ~20–60 min on a 10‑core M4. |
| **The game** | A licensed **Arknights: Endfield**; installed via the Gryphline launcher into a CrossOver bottle. |
| **Optional for graphics** | Apple Game Porting Toolkit 4 (GPTK4) for D3DMetal 4 / DLSS‑MetalFX – see [graphics-performance.md](graphics-performance.md). |

### Dependencies (build‑time, Homebrew)

```bash

# toolchain

brew install bison flex mingw-w64 pkg-config

# runtime libs (bundled by CrossOver, but nice to have)

brew install freetype gnutls sdl2
```yaml

> **⚠️ Critical:** `bison` version must be **≥ 3.0** and **ahead of macOS’s system bison (2.3)** on PATH, or `configure` will die with “Your bison version is too old.”

---

## 3. Installation Methods

### 3.1 Quick‑Start: Using the Patcher.app

The easiest path if you already have CrossOver 26.2 installed.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Run `Patcher.app` – it will:
  - Swap the three patched modules into a copy of CrossOver.
  - Re‑sign the bundle.
  - Move it to `/Applications/CrossOver_Endfield_Patch.app`.
3. Launch **CrossOver_Endfield_Patch** (not the stock CrossOver).
4. Create a bottle named **“Arknights Endfield”** (Windows 11 64‑bit, D3DMetal + DLSS + MSync).
5. Install the Gryphline launcher into the bottle (via CrossOver’s GUI or `wine` command).
6. Open the bottle, select **GRYPHLINK**, and use the **dropdown next to Start → “Launch with DirectX 11”**.

> **Result:** The game reaches the login screen, past ACE and the VMProtect protector.

---

### 3.2 Manual Build & Installation (full control)

Use this if you want to audit every step, or if the Patcher.app is unavailable.

#### 3.2.1 Clone the repo

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### 3.2.2 Install build dependencies

```bash

# Homebrew packages needed to compile CrossOver’s Wine from source

brew install bison flex mingw-w64 pkg-config git make

# Optional: if you want GPTK4 later

brew install --cask xquartz   # not strictly required but helpful
```bash

#### 3.2.3 Build the patched Wine

The repo provides a single‑shot script, or you can run the steps individually.

**One‑shot (recommended):**

```bash
./scripts/build-wine.sh all
```bash

This fetches CrossOver 26.2 Wine source, applies all 24 patches, configures (64‑bit only under `arch -x86_64`), and builds.

**Step‑by‑step (if you need to troubleshoot):**

```bash
./scripts/build-wine.sh deps       # install bison, mingw-w64, meson, etc.
./scripts/build-wine.sh fetch      # download CrossOver 26.2 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git‑apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j  (≈20‑60 min)
```python

> **Note:** The build produces an **x86_64 Wine under Rosetta 2** – this is exactly where the `#ifdef __x86_64__` int3 hack compiles (see [08‑risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md), risk #2).

#### 3.2.4 Deploy the patched Wine into CrossOver

**Scripted (recommended):**

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
3. Adds the required rpath to `ntdll.so` (`@loader_path/../../../lib64`).
4. Re‑seals the bundle with an ad‑hoc signature.
5. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.

**Manual (audit‑friendly):**

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# rpath + code‑sign ntdll.so

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# re‑seal the outer bundle (preserves CodeWeavers entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re‑seal instead of stripping?** A bundle with a broken seal gets macOS‑reported as “damaged” and every binary is killed (exit 137). The verified recipe (2026‑09, CrossOver 26.2.0 / macOS 27.0 / M4) re‑seals the outer bundle ad‑hoc while keeping nested CodeWeavers signatures intact.

#### 3.2.5 Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # creates “Arknights Endfield”: Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher:

```bash

# Using CrossOver GUI:

# Arknights Endfield → Install Application into Bottle

# Select the GRYPHLINK installer from endfield.gryphline.com

# Or via command line:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Keep the default install location, log in, and let the launcher download the game.

> **Graphics backend note:** The bottle is configured for **DirectX 11** (the only renderer that works under CrossOver 26.2). If you later want to try GPTK4, run the swap script with `GPTK_DIR` pointing at the GPTK 4 DMG’s `redist/lib/external` folder.

#### 3.2.6 Run the game

**From the Gryphline launcher (recommended):**

1. Open **CrossOver_Endfield_Patch** (not the stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Double‑click **GRYPHLINK**.
4. Use the **dropdown next to Start → “Launch with DirectX 11”**. This passes `-force-d3d11`; the plain **Start** button uses the default Vulkan renderer, which white‑screens under CrossOver 26.2.

**Or launch `Endfield.exe` directly:**

```bash
./scripts/launch-endfield.sh          # easy script (handles wineserver cleanup, graphics args, debug logging)

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 4. Verification Steps

After installation, run these checks to confirm everything is working:

| Step | Command / Action | Expected outcome |
|---|---|---|
| **1. Bundle verification** | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | Passes (no “damaged” warning). |
| **2. Bottle backend** | In CrossOver → *Arknights Endfield* → *Advanced Settings → Graphics* → ensure **D3DMetal** is selected (or `CX_GRAPHICS_BACKEND=d3dmetal` in `cxbottle.conf`). | Backend set correctly. |
| **3. Launch with DX11** | Click **Launch with DirectX 11** from the launcher, or run `./scripts/launch-endfield.sh`. | Game reaches the login screen; no white/blank screen. |
| **4. Debug log (optional)** | `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only) or `DEBUG=1 ./scripts
