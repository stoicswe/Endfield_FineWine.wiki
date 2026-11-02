# Endfield_FineWine Installation Documentation

**Arknights: Endfield** on Apple Silicon macOS via a custom‑patched CrossOver Wine.  
This guide walks you through every step—from system prerequisites to a fully working installation—so you can launch the game with the patched Wine, ACE anti‑cheat support, and the recommended graphics backend.

> **⚠️ Important:** Endfield_FineWine is **not** a pip/conda installable package. It is a set of scripts, patches, and a build pipeline that produces a patched CrossOver application you must deploy yourself. The “installation” therefore consists of building the patched Wine, swapping it into CrossOver, creating a bottle, and installing the game.

---

## 1. Overview

- **Project:** Endfield_FineWine – a compatibility layer that lets *Arknights: Endfield* run on Apple‑Silicon macOS under CrossOver Wine.
- **Goal:** Bypass the VMProtect/TenProtect protector, the ACE anti‑cheat, and configure the graphics pipeline (DXMT / D3DMetal) so the game reaches the login screen and is playable.
- **What you bring:** A licensed copy of *Arknights: Endfield* (via the Gryphline launcher), a licensed copy of **CrossOver 26.3**, and a macOS Apple‑Silicon Mac.
- **What this repo provides:** Patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe), build scripts, a Patcher.app GUI, and comprehensive documentation.

---

## 2. System Requirements & Prerequisites

| Category | Requirement |
|----------|-------------|
| **Hardware** | Apple Silicon Mac (M‑series). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer – tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **Version 26.3** specifically (licensed from CodeWeavers). |
| **Disk space** | ~5 GB for the build tree; additional space for the patched CrossOver app and bottle. |
| **Xcode CLT** | `xcode-select --install` (provides `make`, `clang`, etc.). |
| **Homebrew** | `/opt/homebrew` (Apple‑Silicon Homebrew). |
| **The game** | A legitimate copy of *Arknights: Endfield*, installed through the Gryphline launcher. |
| **Optional for best performance** | Apple’s **Game Porting Toolkit 4 (GPTK4)** – see the “GPTK4 (optional)” section below. |

### GPTK4 (optional, highly recommended)

- GPTK4 upgrades the bundled D3DMetal from 3.0 → 4.0, enabling Metal 4, MetalFX frame‑generation, and HDR.
- **Do not** redistribute GPTK – you must download it yourself from Apple’s developer site.
- The Patcher.app can install it for you if you mount the *“Evaluation environment for Windows games …”* DMG.
- Without GPTK4 you can still run the game, but performance may be lower (see the performance docs).

---

## 3. Installation Methods

Endfield_FineWine has **no pip/conda distribution**; the only supported paths are the manual build/deploy workflow or using the provided Patcher.app GUI.

### 3.1 Using the FineWine Patcher.app (GUI – recommended for first‑time users)

The Patcher.app automates the whole fresh‑install process: it creates a patched CrossOver copy, optionally installs GPTK4, creates the bottle, and starts the Gryphline installer.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Open Patcher.app** and click **“Create Patched Copy…”** – this produces a patched CrossOver application in `/Applications/CrossOver_Endfield_Patch.app`.
3. (Optional) Click **“Automated Setup…”** – this does everything in one go:
  - Creates the patched copy (if you haven’t already).
  - Prompts you to mount Apple’s GPTK4 DMG (if you want GPTK4).
  - Asks you to download the Gryphline installer.
  - Creates the bottle named **“Arknights Endfield”** with Windows 11 64‑bit, D3DMetal + DLSS + MSync.
  - Starts the Gryphline installer inside the bottle.
4. **Launch the game** from the patched CrossOver’s bottle page (**Start** → **Launch with DirectX 11**).
5. If you used the manual path later, delete any launchers the stock CrossOver created (`~/Applications/CrossOver/…`) and re‑create them from the patched app.

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher. CrossOver stamps every launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app will keep opening the stock CrossOver.

### 3.2 Manual Build and Installation (CLI – full control)

Use this if you prefer to audit every step or want to customise the build.

#### Step 1 – Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2 – Build the patched Wine

```bash
./scripts/build-wine.sh all
```bash

*Or step‑by‑step (useful for troubleshooting):*

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, pkg-config, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git‑apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit‑only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j   (≈10 min on a 10‑core M4)
```bash

> **Notes:**
> - No `cx-llvm` / `win32on64` needed – Endfield is 64‑bit only, so a standard toolchain builds a 64‑bit‑only Wine.
> - The build is minimal (no bundled fonts/TLS/graphics libs). Only three core modules will be swapped into CrossOver later.

#### Step 3 – Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` into a staging folder.
- Swaps in the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
- (Optionally) replaces the D3DMetal payload with GPTK4 if you supplied the GPTK DMG path.
- Re‑seals the bundle with an ad‑hoc signature and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

#### Step 4 – Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # creates “Arknights Endfield”: Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher:

```bash

# Example using the CrossOver GUI

# CrossOver → Arknights Endfield → Install Application into Bottle

# or from the command line:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Log in, let the launcher download the game, and you’re ready to play.

#### Step 5 – Run the game

- **Via the launcher:** Open the patched CrossOver, go to the bottle page, click **Start**, then choose **Launch with DirectX 11** from the dropdown next to **Start**.
- **Direct launch (unsupported):** `./scripts/launch-endfield.sh` or invoking `wine` directly with `-force-d3d11`. These are kept for reference only and may stop at a black window on recent game builds.

---

## 4. Dependency Installation

If you are running the manual CLI path, ensure the following Homebrew packages are installed **before** building:

```bash

# Core build tools

brew install bison flex mingw-w64 pkg-config git make

# Runtime libraries (used by the patched Wine)

brew install freetype gnutls molten-vk sdl2

# Optional – if you want GPTK4 integration later

# (you’ll mount the DMG yourself; no brew install needed)

```bash

Also ensure **Rosetta 2** is installed:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

---

## 5. Verification Steps

After installation, confirm everything works:

1. **Launch the game** from the patched CrossOver’s bottle page using **Launch with DirectX 11**.
2. **Check the FPS** – on an M4 Pro (24 GB) you should see ~120 FPS on Max settings with DXMT + `-force-d3d11` + TAAU.
3. **Verify the graphics backend** – in the bottle’s Advanced Settings → Graphics, it should read `CX_GRAPHICS_BACKEND = dxmt` (or `d3dmetal` if you kept the default).
4. **Check ACE anti‑cheat** – the game should reach the login screen without “driver error 13” or “unimplemented function” aborts.
5. **Inspect the log** (optional): run with `DEBUG=light ./scripts/launch-endfield.sh` to see only Wine errors; or `DEBUG=1` for a full log (heavy).

If the game launches to the login screen and you can move the camera, the installation is successful.

---

## 6. Troubleshooting – Common Issues & Fixes

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken or quarantine xattr present. | Run the verified re‑seal commands (see below) or re‑run `./scripts/swap-into-crossover.sh`. |
| **Game stops at a black window** | Wrong renderer flag or missing `-force-d3d11`. | Ensure you launch via the launcher’s **Launch with DirectX 11** dropdown, **not** by double‑clicking `Endfield.exe`. |
| **DLSS turns the scene black** (DXMT 0.80) | Stock DXMT 0.80 has an NGX resource‑parameter bug. | Use **TAAU** or **AMD FSR3** on stock DXMT. For DLSS, you need a DXMT build with the NGX fix (not provided by FineWine 1.2.3). |
| **White/blank screen after a game update** | Game reset renderer to DirectX 12, which fails under CrossOver. | Re‑select **DirectX 11** in the launcher’s dropdown, or launch with `-force-d3d11`. |
| **Launcher crashes immediately (QtWebEngine)** | Chromium renderer incompatibility under Wine. | Use the **direct `wine` path**: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of the GUI **Start** button. |
| **Memory‑pressure freeze on 16 GB Mac** | Game’s GPU allocations share unified memory; swap climbs. | Quit background apps, lower texture quality, cap FPS at 60, and consider GPTK4 for ~50 % RAM reduction. |
| **“Operation not permitted” when code‑signing** | macOS App Management blocks manual signing of launched apps. | Use the **scripted** `swap-into-crossover.sh` path, which builds a fresh copy outside the launched bundle, or re‑sign after moving the app to `/Applications` (never launch it first). |

### Verified re‑seal recipe (2026‑09, CrossOver 26.3 / macOS 27.0 / M4)

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app

# Re‑sign the outer bundle (ad‑hoc, preserves inner CodeWeavers signatures)

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```sql

If the bundle already carries a `com.apple.provenance` xattr, stripping only fails; the full re‑seal above works regardless.

---

## 7. Links to Related Documentation

- **[installation.md](installation.md)** – Full step‑by‑step build/deploy guide (the source of this doc).
- **[graphics-performance.md](graphics-performance.md)** – Backend selection, GPTK4, DLSS/FSR/TAAU tuning, per‑chip FPS targets.
- **[troubleshooting.md](troubleshooting.md)** – Detailed
