# Endfield_FineWine Installation Guide

**Arknights: Endfield** on Apple Silicon macOS via a custom‑patched CrossOver Wine.
This guide walks you through every installation method, system requirement, and troubleshooting step needed to get the game running.

---

## 1. Overview

Endfield_FineWine is **not** a pip/conda package you install directly. It is a set of scripts, patches, and documentation that let you build a patched Wine, deploy it into a copy of CrossOver, and run Arknights: Endfield with the necessary compatibility layers (ACE anti‑cheat fixes, Rosetta 2 signal handling, D3DMetal graphics).  

The primary installation paths are:

| Method | Description |
|--------|-------------|
| **Using the Patcher.app (GUI)** | A one‑click macOS app that automates the build, module swap, and bundle signing. |
| **Manual Build and Installation** | Full command‑line control: clone the repo, install dependencies, build Wine, swap modules, create a bottle, and launch the game. |

Both paths end with the same result: a launchable `/Applications/CrossOver_Endfield_Patch.app` that can run Endfield in DirectX 11 mode.

---

## 2. System Requirements & Prerequisites

| Category | Requirement |
|----------|-------------|
| **Hardware** | Apple Silicon Mac (M‑series). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer – tested on macOS 27.0 and macOS 26.5. |
| **Rosetta 2** | Required for the x86_64 Wine build. Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed copy of **CrossOver 26.3** (the patched Wine must match this ABI). Download from <https://www.codeweavers.com/crossover>. |
| **Developer tools** | Xcode Command Line Tools: `xcode-select --install` |
| **Package manager** | Homebrew (`/opt/homebrew` on Apple Silicon) for build dependencies. |
| **Disk space** | ~5 GB for the build tree; additional space for the CrossOver copy and bottle. |
| **The game** | A licensed copy of **Arknights: Endfield** (installed via the Gryphline launcher). |
| **Optional for best performance** | Apple’s Game Porting Toolkit 4 (GPTK4) – see [graphics-performance.md](graphics-performance.md). |

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling; sustained Rosetta translation will thermal‑throttle the device.

---

## 3. Installation Methods

### 3.1 Using the Patcher.app (recommended for most users)

The `FineWine Patcher.app` automates the entire pipeline: it builds the patched Wine, swaps the three core modules, re‑signs the bundle, creates the bottle, and launches the game.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Mount the “Evaluation environment for Windows games …” DMG** if you want GPTK4/D3DMetal 4 support (the app reads the DMG you supply; it never bundles or redistributes it).  
3. **Run `FineWine Patcher.app`** – it will:
  - Install Homebrew dependencies (if missing).  
  - Build the patched Wine.  
  - Deploy the patched modules into a copy of your CrossOver app.  
  - Re‑seal the bundle with an ad‑hoc signature.  
  - Create the `Arknights Endfield` bottle (Win11 64‑bit, D3DMetal + DLSS + MSync).  
  - Prompt you to install the Gryphline launcher into the bottle.  
4. **Open `CrossOver_Endfield_Patch.app`** and launch the game via the Gryphline launcher, selecting **“Launch with DirectX 11”** from the dropdown next to the Start button.

> **Note:** The Patcher.app does all the steps described in the manual section below, but you retain full control if you prefer the command‑line route.

---

### 3.2 Manual Build and Installation

Follow these steps if you want auditable, step‑by‑step control or need to troubleshoot specific parts of the pipeline.

#### 3.2.1 Prerequisites

Install the build dependencies via Homebrew:

```bash

# Core build tools

brew install bison flex mingw-w64 pkg-config git make

# Runtime libraries (required by the patched Wine)

brew install freetype gnutls molten-vk sdl2
```python

> **Important:** Homebrew’s `bison` must be ≥ 3.0 and **ahead of** macOS’s system bison (v2.3) on PATH. Verify with `which bison` – it must **not** be `/usr/bin/bison`.

#### 3.2.2 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### 3.2.3 Build the patched Wine

The repo provides a convenience script that orchestrates the whole build:

```bash
./scripts/build-wine.sh all
```bash

*What it does:*  
- Installs any missing deps.  
- Fetches CrossOver 26.3 Wine source (~142 MB).  
- Applies the 24 patches (Rosetta fixes, dw‑proton ACE backports, etc.).  
- Configures a 64‑bit‑only Wine under Rosetta (`arch -x86_64 bash`).  
- Builds with `make -j` (≈ 10 min on a 10‑core M4, longer on fewer cores).

**Step‑by‑step (if you need to inspect each phase):**

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64‑bit only, under Rosetta)

./scripts/build-wine.sh configure   # runs: ./configure --enable-win64 --with-vulkan --disable-tests ...

# 5. Build

./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

> **Why 64‑bit only?** Endfield is a 64‑bit game; building a 64‑bit‑only Wine sidesteps the now‑unavailable `cx-llvm` / `win32on64` compiler and uses the standard Apple/Homebrew clang + `mingw-w64` toolchain.

#### 3.2.4 Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

*What this script does (high‑level):*

1. Copies `/Applications/CrossOver.app` into a staging folder.  
2. Swaps **three** patched modules into the copy:
  - `ntdll.so` (Rosetta signal fixes + QPC timing)  
  - `kernel32.dll` (int3 dispatcher spoof)  
  - `ntoskrnl.exe` (17 em‑backports for ACE)  
3. Adds the `@loader_path/../../../lib64` rpath to `ntdll.so` so D3DMetal can load.  
4. Re‑signs the outer bundle ad‑hoc and verifies it.  
5. Moves the sealed app to `/Applications/CrossOver_Endfield_Patch.app`.

> **Manual alternative:** If you prefer to do it by hand, the script’s logic is reproduced in the documentation under “Manual Deploy into CrossOver”.

#### 3.2.5 Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # creates "Arknights Endfield": Win11 64‑bit, D3DMetal + DLSS + MSync
```javascript

Then install the game via CrossOver’s GUI:

1. Open `CrossOver_Endfield_Patch.app`.  
2. Go to **Arknights Endfield** bottle → **Install Application into Bottle**.  
3. Point it at the Windows launcher executable you downloaded from <https://endfield.gryphline.com>.  
4. Keep the default install location, log in, and let the launcher download the game.

> **Tip:** The script also supports `UPDATE=1` to re‑apply graphics settings to an existing bottle.

#### 3.2.6 Run the game

**From the Gryphline launcher (recommended):**  

1. Open `CrossOver_Endfield_Patch.app` (not the stock CrossOver).  
2. Select the **Arknights Endfield** bottle.  
3. Double‑click **GRYPHLINK**.  
4. Use the **dropdown next to the Start button → “Launch with DirectX 11”**.  
  - This passes `-force-d3d11` to the game, which is required for a stable render path.  

**Or launch `Endfield.exe` directly:**  

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 4. Verification Steps

After installation, confirm everything is working:

| Check | Command / Action |
|-------|------------------|
| **Patched app verifies** | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` should print `patched app verifies`. |
| **Bottle graphics backend** | In CrossOver → *Arknights Endfield* → **Advanced Settings → Graphics**, verify `CX_GRAPHICS_BACKEND = d3dmetal`. |
| **Game launches** | Open `CrossOver_Endfield_Patch.app` → select the bottle → click **Launch with DirectX 11**. The game should reach the login screen. |
| **Debug log capture** | Run `DEBUG=1 ./scripts/launch-endfield.sh` to capture a full CrossOver log (useful for troubleshooting). |
| **Performance check** | See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for expected FPS and thermal behaviour. |

If any check fails, consult the [troubleshooting.md](troubleshooting.md) section below.

---

## 5. Troubleshooting

Common failures and their fixes (excerpt; full list in `troubleshooting.md`):

| Issue | Fix |
|-------|-----|
| **“CrossOver.app is version X, expected 26.3”** | Install CrossOver 26.3 exactly; the swap script checks the ABI version. |
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | The bundle’s signature seal is broken. Run `./scripts/swap-into-crossover.sh` again – it re‑seals the app. If you edited files manually, re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13”** | Verify the module swap paths and that you launched the *patched* app (`CrossOver_Endfield_Patch.app`), not stock CrossOver. |
| **White / blank screen after a game update** | The update may have reset the renderer to Vulkan/DX12. **Force DirectX 11**: use the launcher’s “Launch with DirectX 11” dropdown or pass `-force-d3d11`. |
| **Vulkan mode goes black after changing FPS/V‑Sync** | Upgrade to MoltenVK 1.4.2 (the script’s default) or play in DX11. If using patched MoltenVK, delete the pipeline cache: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"`. |
| **“unityplayer.dll missing or corrupt” (error 1114)** | Restore CrossOver’s default `d3d11/d3d12/dxgi.dll` and launch via the Gryphline launcher, not directly. |
| **High Resolution Mode yields white screen** | Leave **High Resolution Mode off** (known issue, #2). |
| **Freeze with sound still playing on a 16 GB Mac** | Quit background apps, free memory, and relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for details. |

For a deeper dive, see the **Troubleshooting** doc linked in the project’s README.

---

## 6. Related Documentation

| Doc | Topic |
|-----|-------|
| **[installation.md](installation.md)** | Full requirements, building, deploying, bottle creation, launch options, debug logging. |
| **[graphics-performance.md](graphics-performance.md)** | D3DMetal, DXMT, DXVK backends, GPTK4 upgrade, DLSS, MSync. |
| **[troubleshooting.md](troubleshooting.md)** | Common failures and fixes (damaged bundle, white screen, error 1114, etc.). |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured FPS, memory pressure, thermal behaviour, settings that play well. |
| **[13-working-solution.md](13-working-solution.md)** | The two Rosetta fixes, full patch set, and lessons learned after the game launched. |
| **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** | Technical architecture of the graphics pipeline, backend selection. |
| **[mod-injection/README.md](../mod
