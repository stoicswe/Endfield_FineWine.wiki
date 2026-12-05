# Quick Start Guide

Get **Arknights: Endfield** and other Windows games running on your Apple Silicon Mac in minutes. This guide covers both FineWine variants — choose the one that fits your setup.

---

## Choose Your Path

| | **FineWine (Standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | Complete menu-bar app with its own Wine runtime | Patches your licensed CrossOver 26.3 |
| **Games supported** | Many: Endfield, Control Resonant, ZZZ, Genshin, Cities: Skylines II, more | **Arknights: Endfield only** |
| **Requires CrossOver** | ❌ No | ✅ Yes (licensed CrossOver 26.3) |
| **Requires Rosetta 2** | ❌ No (uses FEX for x64) | ✅ Yes |
| **macOS minimum** | 26 (Tahoe) | 15 (Sequoia) |
| **Status** | Beta | Established, recommended for Endfield |
| **Best for** | Trying multiple games, no CrossOver license | Best Endfield experience, existing CrossOver users |

> **Not sure?** Start with **FineWine Patcher** if you own CrossOver 26.3 and only care about Endfield. Choose **FineWine Standalone** if you want to run multiple games without a CrossOver license.

---

## Prerequisites (Both Variants)

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4 series) — Intel Macs not supported |
| **macOS** | FineWine: 26+ \| Patcher: 15+ (tested on 26.5, 27.0) |
| **RAM** | **16 GB minimum**, 24 GB+ recommended (see [16 GB guide](docs/14-performance-on-16gb-macs.md)) |
| **Disk space** | ~5 GB for game + prefix |
| **Game license** | You must own Arknights: Endfield (or other games for FineWine Standalone) |

### For FineWine Patcher Only

```bash

# Install Rosetta 2 (required for x86_64 translation)

softwareupdate --install-rosetta --agree-to-license

# Install CrossOver 26.3 from CodeWeavers (must be licensed)

# https://www.codeweavers.com/crossover

```html

---

## Option A: FineWine Standalone (No CrossOver Needed)

### 1. Download & Install

1. Go to the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Download the latest `FineWine-<version>.zip`
3. Unzip and move `FineWine.app` to `/Applications`
4. Open FineWine from Applications (it lives in the menu bar)

### 2. Create a Prefix

1. Click the FineWine menu bar icon → **Manager**
2. Click **New Prefix** → name it (e.g., "Endfield")
3. Keep **FineWine Defaults** profile selected (applies game-specific fixes automatically)
4. Click **Create**

### 3. Install the Game

1. Right-click your new prefix → **Run Installer…**
2. Select the Windows game installer (`.exe` or `.msi`)
  - For Endfield: download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
3. Complete the installer as you would on Windows
4. Installed programs appear in the prefix's program list

### 4. Launch & Create Shortcuts

- **Launch from menu bar**: Click FineWine icon → your prefix → program
- **Launch from Manager**: Select program → **Run**
- **Create Mac app shortcut**: Right-click program → **Make Shortcut App**
  - Appears in `~/Applications/FineWine`, Launchpad, Dock, Finder

### 5. (Optional) Import Existing CrossOver Bottle

If you already have the game in CrossOver:
1. Manager → **Import CrossOver Bottle…**
2. Select your CrossOver bottle
3. FineWine creates a new prefix from a copy (original unchanged)

---

## Option B: FineWine Patcher (Requires CrossOver 26.3)

> ⚠️ **CRITICAL: Order matters!** Patch CrossOver **first**, then create the bottle and install the game **from the patched app**. CrossOver stamps every launcher with the creating app's bundle ID — anything created in stock CrossOver will keep opening stock CrossOver.

### 1. Prepare

```bash

# 1. Install CrossOver 26.3 (licensed) and Rosetta 2 (see prerequisites)

# 2. Download FineWine Patcher from Releases page

# 3. Open FineWine Patcher.app

```text

### 2. Automated Setup (Recommended)

1. In FineWine Patcher, click **Automated Setup…**
2. The wizard will:
  - Create patched copy at `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally install GPTK4/D3DMetal 4 (mount Apple's DMG when prompted)
  - Ask for Gryphline installer location
  - Create "Arknights Endfield" bottle in the **patched** app
  - Start the game installer
3. Complete the Gryphline launcher installation
4. Let the launcher download the game

### 3. Manual Setup (Advanced)

If you prefer the command line or want to understand each step:

```bash

# 1. Build patched Wine (20-60 min)

./scripts/build-wine.sh all

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle & configure

./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle with D3DMetal + DLSS + MSync

# 4. Install Gryphline launcher into the bottle

# Use CrossOver_Endfield_Patch.app → Install Application into Bottle

# Or from terminal:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```bash

### 4. Launch the Game

1. Open **CrossOver_Endfield_Patch.app** (not the original CrossOver!)
2. Select "Arknights Endfield" bottle
3. Click **Start** → choose **Launch with DirectX 11** from dropdown
  - This passes `-force-d3d11` (required — game defaults to DX12 which doesn't work)

> **Launcher crashes immediately?** The QtWebEngine renderer crashes on the GUI path. Use the direct wine command instead:
> ```bash
> "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
>   --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
> ```

---

## Verify It's Working

| Check | Expected Result |
|---|---|
| Game launches | Gryphline launcher opens, login works |
| Graphics render | Login screen visible, no white/black screen |
| Anti-cheat passes | No "driver error 13" or ACE dialogs |
| Performance | 45-120 FPS depending on Mac (see [Performance](#performance-expectations)) |

---

## Performance Expectations

| Mac Tier | Settings | Expected FPS |
|---|---|---|
| M4 Pro / Max (24 GB+) | Max, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M3 Pro / M4 Pro (16 GB) | Medium/Low, DXMT + TAAU | 45-60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Low, DXMT + TAAU | 45-60 FPS |
| MacBook Air (any) | ⚠️ Not recommended — thermal throttling | — |

> **16 GB Macs:** See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) for memory tuning, the memory-pressure freeze, and settings that work.

### Recommended Graphics Settings (DXMT + `-force-d3d11`)

- **Upscaling**: TAAU or AMD FSR3 (DLSS broken on stock DXMT 0.80 — see [technical.md](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds))
- **Backend**: DXMT (`CX_GRAPHICS_BACKEND=dxmt`) — uses half the RAM of D3DMetal
- **MSync**: On (default in `create-bottle.sh`)
- **Resolution**: 1080p or 70-80% render scale if VRAM constrained

---

## Common First-Run Issues

| Problem | Solution |
|---|---|
| "CrossOver.app is version X, expected 26.3" | Install CrossOver 26.3 exactly |
| "CrossOver_Endfield_Patch is damaged" | Re-run `swap-into-crossover.sh` (re-seals the bundle) |
| Game opens stock CrossOver instead of patched | Delete `~/Applications/CrossOver/…` launchers, re-create from patched app |
| White/black screen | Game reset to DX12 — use **Launch with DirectX 11** in launcher |
| Launcher opens then closes | Use direct `wine --cx-app` command (see [troubleshooting](docs/troubleshooting.md)) |
| "driver error 13" | Patched modules not loading — verify swap paths, launch patched app |
| Freeze on 16 GB Mac | Memory pressure — see [16 GB guide](docs/14-performance-on-16gb-macs.md) |

---

## Next Steps

- **Fine-tune graphics**: [graphics-performance.md](docs/graphics-performance.md) — backend comparison, GPTK4, upscaling
- **Troubleshoot issues**: [troubleshooting.md](docs/troubleshooting.md) — comprehensive failure guide
- **Run via Steam**: [notproton.md](docs/notproton.md) — NotProton integration for Steam Play
- **Understand the tech**: [technical.md](docs/technical.md) — Rosetta fixes, ACE patches, graphics pipeline
- **Performance deep-dive**: [performance.md](docs/performance.md) — FPS targets, thermals, tuning

---

## Getting Help

- **Logs for bug reports**: [installation.md#debug-logging](docs/installation.md#debug-logging)
- **Capture failure script**: `scripts/01-capture-failure.sh`
- **GitHub Issues**: [Report a problem](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions**: [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)

---

## Important Notes

> ⚠️ **Both tools are provided as-is.** Neither bypasses anti-cheat — they modify the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> 📜 **Scope & ethics:** Own the game; this is compatibility work (like Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

> 🔄 **Game updates may reset renderer to DX12.** If white screen returns, re-select **Launch with DirectX 11** in the Gryphline launcher.

---

*Last updated: 2026 — FineWine 1.2+ / FineWine Patcher 1.1+*
