# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in the shortest time possible.

---

## 🎯 Choose Your Path

| Method | Time | Difficulty | Best For |
|--------|------|------------|----------|
| **[Patcher.app (Recommended)](#method-1-patcherapp---fastest--easiest)** | 10–20 min | ⭐ Easy | Most users — automated, guided, handles code-signing |
| **[Manual Build](#method-2-manual-build--install---advanced)** | 30–60 min | ⭐⭐⭐ Advanced | Developers, auditors, or if Patcher fails |

---

## ✅ Prerequisites (Both Methods)

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) — **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 & 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Disk Space** | ~5 GB for build (manual only); ~2 GB for patched app |
| **Game License** | You must own Arknights: Endfield |

> ⚠️ **MacBook Air is not recommended** — no active cooling causes severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

---

## Method 1: Patcher.app — Fastest & Easiest

### 1. Download the Patcher

Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and download the latest **`FineWine Patcher.app.zip`**.

### 2. Run the Patcher

1. Unzip and open **`FineWine Patcher.app`**
2. Select your **CrossOver 26.3** installation (usually `/Applications/CrossOver.app`)
3. Click **`Automated Setup…`** — this does everything:
  - Creates a patched CrossOver copy (`CrossOver_Endfield_Patch.app`)
  - Optionally installs **Apple GPTK4 / D3DMetal 4** (mount the DMG first — [download from Apple](https://developer.apple.com/games/game-porting-toolkit/))
  - Creates the `Arknights Endfield` bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)
  - Launches the Gryphline installer

### 3. Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In the Patcher's Automated Setup, select the downloaded installer
3. Complete the installation inside the bottle
4. Log in and let the launcher download the game

### 4. Play!

- Open **`CrossOver_Endfield_Patch.app`** (NOT the stock CrossOver)
- Go to the **Arknights Endfield** bottle → **Start**
- Choose **`Launch with DirectX 11`** from the dropdown next to Start

> ✅ **Done!** The game should launch to the login screen.

---

## Method 2: Manual Build & Install — Advanced

### 1. Clone & Build

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash
> Takes ~20–60 min depending on CPU. Logs in `build/*.log`.

### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash
Creates `/Applications/CrossOver_Endfield_Patch.app` with patched modules.

> **Optional GPTK4:** Mount Apple's GPTK DMG first, then:
> ```bash
> GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
> ```

### 3. Create Bottle & Install Game

```bash
./scripts/create-bottle.sh
```bash
Creates `Arknights Endfield` bottle (Win11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe
```python

### 4. Launch

Open `CrossOver_Endfield_Patch.app` → **Arknights Endfield** bottle → **Start** → **Launch with DirectX 11**

---

## 🎮 Launch Options (Important)

| Method | Command | Notes |
|--------|---------|-------|
| **Supported** | Gryphline launcher → **Launch with DirectX 11** | Uses `-force-d3d11` automatically |
| **Unsupported** | `./scripts/launch-endfield.sh` | Direct `Endfield.exe` launch — may black-screen on new builds |

> **Always use the Gryphline launcher.** It sets up the working directory and session correctly.

---

## 🔧 Graphics Backend Quick Reference

| Backend | Flag | Best For | DLSS |
|---------|------|----------|------|
| **DXMT** (recommended) | `-force-d3d11` | Highest FPS, lowest RAM | TAAU/FSR3 on stock; DLSS with NGX fix |
| **D3DMetal** | `-force-metal` | Compatibility fallback | MetalFX DLSS |
| **Vulkan** | `-force-vulkan` | Lower RAM, smoother pacing | TAAU/FSR3 only |

> **Default bottle uses D3DMetal.** For DXMT: set `CX_GRAPHICS_BACKEND=dxmt` in bottle settings or use the Patcher's Automated Setup.

---

## 🚨 Common Issues & Quick Fixes

| Problem | Solution |
|---------|----------|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` — it re-seals the bundle |
| **Launcher opens stock CrossOver** | Delete `~/Applications/CrossOver/` stubs; recreate bottle from patched app |
| **White/black screen** | Game reset to DX12 — use **Launch with DirectX 11** in Gryphline launcher |
| **ACE "driver error 13"** | Patched modules not loading — verify you launched `CrossOver_Endfield_Patch.app` |
| **DLSS black screen (DXMT)** | Use **TAAU** or **AMD FSR3** — stock DXMT 0.80 has NGX bug |
| **Game freezes, sound continues (16 GB Mac)** | Memory pressure — close background apps, lower Texture Quality |

---

## 📚 Next Steps

| Topic | Document |
|-------|----------|
| Full installation details | [installation.md](installation.md) |
| Graphics backends & GPTK4 | [graphics-performance.md](graphics-performance.md) |
| Performance tuning (16 GB Macs) | [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| Troubleshooting guide | [troubleshooting.md](troubleshooting.md) |
| Technical architecture | [technical.md](technical.md) |
| Run via Steam (NotProton) | [notproton.md](notproton.md) |

---

## ⚖️ Legal & Ethics Notice

> **This project does not bypass anti-cheat.** It adjusts the CrossOver environment so Endfield's anti-cheat services run uninterrupted — same category as Valve's Proton on Linux.
>
> - You must own the game
> - No in-game advantage, no modified game logic, no DRM circumvention
> - Running in unsupported config may violate Terms of Service — **risk is yours**
> - Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
>
> See [LICENSE](../LICENSE) for full terms.

---

## 🆘 Need Help?

1. Check [troubleshooting.md](troubleshooting.md)
2. Capture a debug log: `DEBUG=1 ./scripts/launch-endfield.sh` (creates `~/endfield-debug/<timestamp>/`)
3. Open an issue on [GitHub](https://github.com/stoicswe/Endfield_FineWine/issues) with:
  - macOS version (`sw_vers`)
  - CrossOver version (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`)
  - Chip (M1/M2/M3/M4, Pro/Max/Ultra, RAM)
  - Relevant log excerpt

---

*Last updated: 2026-09-23 | Tested on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3)*
