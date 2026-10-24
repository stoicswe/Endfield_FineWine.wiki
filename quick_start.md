# Endfield_FineWine Wiki — Quick Start

## Overview

This guide provides step-by-step instructions for getting **Arknights: Endfield** running on Apple Silicon macOS using the Endfield_FineWine patched CrossOver build. The project enables running the game through a custom-patched CrossOver Wine that bypasses VMProtect/TenProtect protection and ACE anti-cheat, rendering through Apple's D3DMetal/DXMT graphics backends.

**Status (2026-09-23): ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable with memory management).

> ⚠️ **Important:** You must own a licensed copy of Arknights: Endfield and CrossOver. This project provides compatibility patches only — you bring your own licensed copies of CrossOver, the game, and Apple's Game Porting Toolkit (optional).

---

## 🛠️ Prerequisites

### Hardware

- **Apple Silicon Mac** (M-series chips: M1, M2, M3, M4, Pro, Max)
- **macOS 15 (Sequoia) or newer** — tested on macOS 27.0 and 26.5
- **Active cooling required** — MacBook Air is **off-limits** (no active cooling; expect ~90°C thermals)

### Software

- **CrossOver 26.3** specifically (licensed from [CodeWeavers](https://www.codeweavers.com/crossover))
- **Rosetta 2** — required for x86_64 Wine under Apple Silicon
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Xcode Command Line Tools**
  ```bash
  xcode-select --install
```bash
- **Homebrew** — package manager for dependencies
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Game & Licensing

- A **licensed copy of Arknights: Endfield** from [Gryphline](https://endfield.gryphline.com)
- CrossOver license from [CodeWeavers](https://www.codeweavers.com/crossover)

### Disk & Time

- **~5 GB** for the build tree
- **Build time**: ~10 minutes on a 10-core M4, 1.5–2.5 hours on fewer cores (cold CI runner)
- GPTK4 (optional but highly recommended for 120 FPS performance)

---

## 📦 Quick Start Methods

Choose one of two paths:

### Path 1: Using the Patcher.app (Recommended for most users)

The **FineWine Patcher.app** automates the entire process: builds patched Wine, deploys it to CrossOver, creates the bottle, and optionally installs GPTK4/D3DMetal.

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Run the Patcher.app** and follow the GUI prompts:
  - It creates a patched CrossOver copy as `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally installs Apple's GPTK4/D3DMetal (requires mounting the evaluation DMG)
  - Creates the `Arknights Endfield` bottle with optimal settings
  - Starts the Gryphline installer
3. **Launch the game** via the patched CrossOver app — **not** the stock CrossOver

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher. Stock CrossOver creates launchers stamped with its bundle identifier, so bottles made in the stock app keep opening the stock CrossOver.

### Path 2: Manual Build and Installation

For full control, auditability, or troubleshooting.

#### Step 1: Clone and Build Patched Wine

```bash

# Clone your fork (or the main repository)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step-by-step:
```bash
./scripts/build-wine.sh deps       # Install Homebrew deps (bison, mingw-w64, meson, etc.)
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only under `arch -x86_64`
./scripts/build-wine.sh build      # make -j (build ~10 min on 10-core M4)
```bash

#### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

#### Step 3: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

Creates the `Arknights Endfield` bottle with Windows 11 64-bit, D3DMetal + DLSS + MSync settings.

> **Alternative:** Use the Patcher's **Automated Setup…** which does the whole fresh install: creates the patched copy, offers optional GPTK4, creates the bottle, and starts the installer.

#### Step 4: Install the Game

1. Download the Gryphline Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In the patched CrossOver, go to **Arknights Endfield** → *Install Application into Bottle*
3. Select the downloaded launcher, keep default install location, log in, and let it download the game

> **⚠️ Stock launcher stubs:** Delete any launchers the stock CrossOver created (`~/Applications/CrossOver/…`) and re-create from the patched app.

#### Step 5: Run the Game

**Option A — Launch script (recommended):**
```bash
./scripts/launch-endfield.sh
```bash

**Option B — Direct wine command:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **⚠️ Gryphline launcher crash:** The launcher's Chromium/QtWebEngine renderer crashes on the GUI path. Use the direct `wine --cx-app` path instead, or skip the launcher entirely with `launch-endfield.sh` once the game is installed.

---

## 🖥️ Graphics Backend Selection

After installation, configure the graphics backend:

| Backend | Flag | Performance | Notes |
|---------|------|-------------|-------|
| **DXMT** | `-force-d3d11` | ⭐ Best (120 FPS on M4 Pro) | Recommended. Thinner translation layer. GPTK4 synergy. Lower memory usage (~8–12 GB). |
| **D3DMetal** | `-force-metal` | 🔶 Slower | Works but noticeably lower FPS than DXMT. |
| **D3DMetal** | `-force-d3d11` | 🔶 OK | Functional but DXMT outperforms it. |
| **DXVK** | `-force-d3d11` | 🔴 Slow | Heavy shader compilation stutter. EFMI mods won't load. |
| **DirectX 12** | N/A | ❌ Broken | White screen — `vkd3d` can't compile DXIL/SM6 shaders. |

### Recommended Configuration

- **Backend:** `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`)
- **Launch flag:** `-force-d3d11`
- **Upscaler:** TAAU or AMD FSR3 (DLSS requires NGX fix in DXMT)
- **MSync:** Enabled (already configured by `create-bottle.sh`)

### GPTK4 (Optional but Highly Recommended)

- Apple's Game Porting Toolkit 4 upgrades D3DMetal 3.0 → 4.0
- Performance gains: ~120 FPS, ~50% RAM reduction
- **Not a DXMT dependency** — DXMT has its own D3D11→Metal path
- Install via: mount Apple's "Evaluation environment for Windows games" DMG, then run:
  ```bash
  GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
- Or use the Patcher.app's optional GPTK4 step

---

## 📋 Step-by-Step: Manual Deployment (Full Control)

### 1. Build Patched Wine

```bash
git clone <url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all
```bash

### 2. Deploy to CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

### 3. Create Bottle with Specific Settings

```bash

# Create bottle with DXMT backend, TAAU upscaler, MSync enabled

UPDATE=1 ./scripts/create-bottle.sh
```javascript

### 4. Install Game via Gryphline Launcher

- In patched CrossOver: **Arknights Endfield** → *Install Application*
- Select Gryphline launcher `.exe`
- Log in, let it download the game

### 5. Launch the Game

```bash
./scripts/launch-endfield.sh

# Or directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 🛡️ Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

- Install CrossOver 26.3. The swap script requires matching Wine ABI.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

- Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.
- If you edited files by hand: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### "ACE 'driver error 13' comes back"

- Verify the swap paths and that you launched the **patched** app, not stock CrossOver.

### "Clicking a bottle's program opens the *stock* CrossOver"

- Quit both apps, delete stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

### "Game runs, but log shows `KeBugCheckEx 65636157`"

- This is the ACE-CORE regression (Oct 2026). Ensure the `ace-core` patches are deployed — see [14-ace-core-regression.md](14-ace-core-regression.md).

### "White/blank screen after game update"

- Game update may reset renderer to DirectX 12. **Fix:** Set renderer to DirectX 11 via launcher dropdown or `-force-d3d11` flag.

### "Black screen on later launches"

- Delete game's registry data (`HKCU\Software\Gryphline\Endfield` and `...\sdk_data\…`) via CrossOver → *Run Command* → `regedit`, then log in again.

### "Launcher opens then immediately closes"

- The launcher's Chromium/QtWebEngine renderer crashes on the GUI path. **Workaround:** Run via direct wine path:
  ```bash
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
- Or skip the launcher entirely and use `scripts/launch-endfield.sh` once installed.

### "Game runs but log shows `err:ntoskrnl:KeBugCheckEx 65636154`"

- Harmless for gameplay — decodes to `"Tace"`. ACE-CORE arms process/thread/image callbacks and a background watchdog times out after 1s. Gameplay continues normally.

### "MacBook Air thermal throttle"

- **Not supported** — MacBook Air has no active cooling. Sustaind Rosetta translation generates intense heat, causing severe thermal throttling. Actively cooled Mac (Pro, Studio, mini) required.

---

## 📚 Related Documentation

| Document | Topic |
|----------|-------|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4 upgrade, backend selection, DLSS/FSR3 details |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behavior on 16 GB Macs, memory-pressure freeze, playable settings |
| [14-ace-core-regression.md](14-ace-core-regression.md) | ACE-CORE regression (Oct 2026), kernel-image integrity checks, `lsass.exe` requirement |
| [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) | Gryphline launcher crash (QtWebEngine renderer) — unresolved, workaround documented |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The de-risking milestone plan (milestones 0–7) |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risk register and contradictions between sources |

---

## 💡 Tips for Best Performance

1. **Close background apps** — browsers, Discord, heavy apps free up unified memory
2. **Cap frame rate** — set in-game 60 FPS or export `D3DM_MAX_FPS=60` for steadier pacing
3. **Lower render load** — 1080p-class resolution or 70–80% render scale reduces GPU memory pressure
4. **Lower texture quality** — main memory lever on 16 GB Macs
5. **Disable Volumetric Fog/Cloud** — most expensive GPU effects
6. **Use TAAU or FSR3** — DLSS broken on stock DXMT 0.80; NGX fix
