# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in the shortest time possible. This guide covers both available methods — choose the one that fits your setup.

---

## Choose Your Path

| | **FineWine (Standalone)** | **FineWine Patcher** |
|---|---|---|
| **Best for** | Users without CrossOver, or who want a self-contained solution | Users who already own CrossOver 26.3 |
| **Requires CrossOver** | ❌ No | ✅ Yes (licensed CrossOver 26.3) |
| **Requires Rosetta 2** | ❌ No (uses FEX for x64) | ✅ Yes |
| **macOS Version** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **Status** | Beta | Established, production-ready |
| **Anti-cheat** | ✅ Works | ✅ Works |

> **Not sure which to pick?** If you already have a licensed CrossOver 26.3, use **FineWine Patcher**. Otherwise, use **FineWine (Standalone)**.

---

## Prerequisites (Both Methods)

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4 series) |
| **macOS** | 15+ for Patcher, 26+ for Standalone |
| **Rosetta 2** | Required for Patcher only: `softwareupdate --install-rosetta --agree-to-license` |
| **Game License** | You must own Arknights: Endfield |
| **Disk Space** | ~10 GB free for game + prefixes |

---

## Method 1: FineWine (Standalone) — No CrossOver Needed

### 1. Download & Install

```bash

# 1. Download the latest FineWine release

# Go to: https://github.com/stoicswe/Endfield_FineWine/releases

# Download FineWine-<version>.zip

# 2. Unzip and move to Applications

unzip FineWine-*.zip
mv FineWine.app /Applications/
```text

### 2. Create a Prefix

1. Open **FineWine.app** from `/Applications` (it lives in the menu bar)
2. Click the menu bar icon → **Manager**
3. Click **New Prefix**
4. Choose profile: **Arknights: Endfield** (recommended) or **Standard**
5. Name it (e.g., `Endfield`)

### 3. Install the Game

1. Download the Windows installer from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In FineWine Manager: right-click your prefix → **Run Installer…**
3. Select the downloaded `GRYPHLINK_*.exe`
4. Follow the installer (default location is fine)
5. The launcher (`Games.exe`) appears in the prefix's program list

### 4. Play

- **From FineWine:** Click the menu bar icon → your prefix → `Games.exe` → **Launch with DirectX 11**
- **From Dock/Launchpad:** Right-click the prefix → **Make Shortcut App** → find it in `~/Applications/FineWine`

> **Already have the game in CrossOver?** Right-click a prefix → **Import CrossOver Bottle…** to convert it (original bottle unchanged).

---

## Method 2: FineWine Patcher — Patch Your CrossOver

### 1. Prepare CrossOver

```bash

# Install Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Install CrossOver 26.3 from https://www.codeweavers.com/crossover

# Activate your license

```text

### 2. Download & Run Patcher

1. Download **FineWine Patcher** from [releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Open `FineWine Patcher.app`
3. Click **Automated Setup…** (recommended for fresh installs)

### 3. Automated Setup Does Everything

The wizard will:
1. ✅ Create patched CrossOver at `/Applications/CrossOver_Endfield_Patch.app`
2. ✅ (Optional) Install GPTK4/D3DMetal 4 from your downloaded Apple DMG
3. ✅ Create the `Arknights Endfield` bottle with optimal settings
4. ✅ Launch the Gryphline installer you provide
5. ✅ Start the launcher in the **patched** app

> ⚠️ **Critical:** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps launchers with the creating app's bundle ID — launchers made in stock CrossOver will open stock CrossOver.

### 4. Play

1. Open **CrossOver_Endfield_Patch.app**
2. Select the `Arknights Endfield` bottle
3. Click **Start** next to `Games.exe` → choose **Launch with DirectX 11**

---

## Command-Line Alternative (Patcher)

If you prefer the terminal over the GUI:

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Install Gryphline launcher into the bottle

# (download GRYPHLINK_*.exe first)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe

# 5. Play

open /Applications/CrossOver_Endfield_Patch.app
```bash

---

## Recommended Settings (Both Methods)

| Setting | Value | Why |
|---|---|---|
| **Renderer** | DirectX 11 (`-force-d3d11`) | DX12 fails; Vulkan works but DX11 is most tested |
| **Graphics Backend** | DXMT (Standalone) / D3DMetal (Patcher) | Best performance/compatibility |
| **Upscaling** | TAAU or AMD FSR3 | DLSS needs DXMT NGX fix (see below) |
| **MSync** | Enabled | Lower latency, better frame pacing |
| **Frame Cap** | 60 FPS (in-game) | Reduces CPU/thermal pressure |

> **DLSS Note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS. Use **TAAU** or **AMD FSR3** until fixed. See [DLSS Compatibility](../technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Quick Troubleshooting

| Problem | Solution |
|---|---|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` — it re-seals the bundle |
| **Launcher opens stock CrossOver** | Delete `~/Applications/CrossOver/…` stubs, re-create from patched app |
| **White/black screen on launch** | Game reset to DX12 — use **Launch with DirectX 11** in launcher dropdown |
| **ACE "driver error 13"** | Verify you're launching from the **patched** app/bottle |
| **Game freezes, sound continues** | Memory pressure (16 GB Macs) — see [16 GB Guide](../14-performance-on-16gb-macs.md) |
| **Launcher window closes instantly** | Start via command line: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |

---

## Performance Expectations

| Mac Tier | Settings | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + TAAU | 45–60 FPS |
| MacBook Air (any) | ❌ Not recommended | — |

> **MacBook Air:** No active cooling → severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

---

## Next Steps

- **Detailed installation:** [Installation Guide](../installation.md)
- **Graphics tuning:** [Graphics & Performance](../graphics-performance.md)
- **Troubleshooting:** [Troubleshooting Guide](../troubleshooting.md)
- **16 GB Macs:** [Performance on 16 GB](../14-performance-on-16gb-macs.md)
- **Steam/NotProton:** [NotProton Integration](../notproton.md)

---

## Support & Issues

- **Bug reports:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Capture logs for reports:** `DEBUG=1 ./scripts/launch-endfield.sh` or use `scripts/01-capture-failure.sh`
- **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

> ⚠️ **Disclaimer:** This is compatibility work (like Valve's Proton) — no anti-cheat bypass, no game modification, no DRM circumvention. Running in an unsupported configuration may violate the game's Terms of Service. Use at your own risk. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
