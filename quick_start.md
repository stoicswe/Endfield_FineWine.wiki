# Quick Start Guide

Get **Arknights: Endfield** running on your Apple Silicon Mac in the shortest time possible.

---

## 🎯 What This Does

This project provides **patches for CrossOver's Wine** that allow Arknights: Endfield's anti-cheat (ACE) and VMProtect/TenProtect protector to run on macOS. It does **not** bypass anti-cheat — it adjusts the CrossOver environment so the game's anti-cheat services run uninterrupted, the same way Valve's Proton does on Linux.

> **Result:** Near-native gameplay on Apple Silicon (M-series) Macs. Tested at **120 FPS on Max settings** on M4 Pro (24 GB, macOS 27, CrossOver 26.3).

---

## ⚡ Fastest Path: FineWine Patcher.app (Recommended)

**Use the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).**

### Option A: Create Patched Copy Only

1. Download and open `FineWine Patcher.app`
2. Select your **CrossOver 26.3** installation
3. Click **Create Patched Copy…**
4. Wait for the progress window to complete
5. Find `/Applications/CrossOver_Endfield_Patch.app` — this is your patched CrossOver

### Option B: Fully Automated Setup (Easiest)

1. Open `FineWine Patcher.app`
2. Select your **CrossOver 26.3** installation
3. Click **Automated Setup…**
4. The patcher will:
  - Create the patched CrossOver copy
  - Optionally install **Apple's GPTK4 / D3DMetal 4** (you provide the DMG — it's never bundled)
  - Ask you to download the Gryphline installer
  - Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)
  - Launch the Gryphline installer inside the bottle
5. Log into the Gryphline launcher and let it download the game
6. **Start the game** from the launcher using **Launch with DirectX 11** (dropdown next to Start button)

---

## 🛠 Manual Build & Installation

If you prefer to build from source or need to audit every step:

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) — Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 & 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk/Time** | ~5 GB, ~10 min build on M4 Pro (1.5–2.5 h cold on 3 vCPU CI) |

### Build Commands

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps → fetch → patch → configure → build (~10-60 min)

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the game bottle

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# 4. Install the game

open /Applications/CrossOver_Endfield_Patch.app

# In CrossOver: select "Arknights Endfield" bottle → Install Application → pick Gryphline installer

# Download from: https://endfield.gryphline.com

```sql

---

## 🎮 Running the Game

### Supported Method (Use This)

1. Open **CrossOver_Endfield_Patch.app** (NOT the stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Click **Start** → choose **Launch with DirectX 11** from the dropdown
4. Log in and play

### Why This Matters

- CrossOver stamps every launcher it creates with the **bundle ID of the CrossOver that created it**
- Bottles/launchers made in stock CrossOver will **always open stock CrossOver**, bypassing your patches
- If you installed the launcher before patching: delete `~/Applications/CrossOver/…` stubs and re-create from the patched app

### Direct Launch (Not Supported)

```bash

# Kept for reference only — can stop at black window on recent builds

./scripts/launch-endfield.sh
```bash
> **Do not use this for normal play.** The Gryphline launcher sets up the game's working directory and session. Direct launches are unsupported.

---

## 📊 Expected Performance

| Mac Tier | Settings | Backend | Expected FPS |
|----------|----------|---------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max | DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M3 Base (8-core, 24 GB) | Custom, 1080p, cap 60 | D3DMetal or DXMT | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low | DXMT + TAAU | ~45–60 FPS |
| **MacBook Air (any)** | ❌ **Not recommended** | — | — |

> **Thermals:** Expect ~90°C on sustained load (actively cooled Macs only). Performance is CPU+RAM bound, not GPU.

---

## 🔧 Graphics Backend Quick Reference

| Backend | Flag | Best For | DLSS Support |
|---------|------|----------|--------------|
| **DXMT** | `-force-d3d11` | **Recommended** — best FPS, lowest RAM | TAAU/FSR3 on stock; DLSS via MetalFX with [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **D3DMetal** | `-force-metal` | Fallback | Yes (MetalFX) |
| **DXVK** | `-force-d3d11` | Not recommended | No |

> **GPTK4 is optional for DXMT.** It upgrades the separate D3DMetal backend only. DXMT has its own D3D11→Metal implementation.

---

## ⚠️ Common Pitfalls (Check These First)

| Symptom | Cause | Fix |
|---------|-------|-----|
| "CrossOver_Endfield_Patch is damaged" | Broken code signature | Re-run `./scripts/swap-into-crossover.sh` (it re-seals the bundle) |
| Launcher opens stock CrossOver | Bottle created before patching | Delete `~/Applications/CrossOver/…` stubs; re-create from patched app |
| White/blank screen after game update | Game reset to DirectX 12 | Use **Launch with DirectX 11** in Gryphline launcher |
| ACE "driver error 13" | Patched modules not loading | Verify you launched **CrossOver_Endfield_Patch.app**, not stock |
| Launcher window closes immediately | QtWebEngine renderer crash | Start launcher via CLI: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |

---

## 📚 Next Steps & Detailed Docs

| Topic | Document |
|-------|----------|
| Full requirements, manual build, bottle setup, launch options | [Installation Guide](installation.md) |
| Graphics backends, GPTK4, DLSS, performance tuning | [Graphics & Performance](graphics-performance.md) |
| Troubleshooting common failures | [Troubleshooting](troubleshooting.md) |
| 16 GB Mac memory constraints & settings | [Performance on 16 GB](14-performance-on-16gb-macs.md) |
| Technical architecture (Rosetta fixes, ACE patches, module swap) | [Technical Deep Dive](technical.md) |
| Running via Steam with NotProton | [NotProton Integration](notproton.md) |
| All scripts reference | [Scripts README](../scripts/README.md) |

---

## 🆘 Need Help?

1. **Check [Troubleshooting](troubleshooting.md)** for your specific error
2. **Capture a failure log:**
   ```bash
   ./scripts/01-capture-failure.sh
```bash
3. **Open an issue** on GitHub with:
  - Your macOS version (`sw_vers`)
  - CrossOver version (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`)
  - The captured log from `~/endfield-debug/<timestamp>/cxlog.txt`

---

## ⚖️ Legal & Ethics Reminder

- **Own the game** — this is compatibility work (like Proton on Linux), not a crack
- **No in-game advantage, no modified game logic, no DRM circumvention**
- Running in an unsupported configuration **may violate the game's Terms of Service** — that risk is yours
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
- See [LICENSE](../LICENSE) for full terms

---

*Last updated: 2026-09-23 | Tested on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3)*
