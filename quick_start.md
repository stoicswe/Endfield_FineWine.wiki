# Quick Start Guide

Get **Arknights: Endfield** and other Windows games running on your Apple Silicon Mac in minutes.

---

## Choose Your Path

| | **FineWine (Standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | A menu bar app with its own Wine runtime | Patches your licensed CrossOver 26.3 |
| **Games supported** | Many (Endfield, ZZZ, Genshin, Control, Cities: Skylines II, Minecraft, Roblox…) | **Arknights: Endfield only** |
| **Requires CrossOver** | ❌ No | ✅ Yes (licensed CrossOver 26.3) |
| **Requires Rosetta 2** | ❌ No (uses FEX) | ✅ Yes |
| **macOS version** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **Status** | Beta | Established, recommended for Endfield |

> **Not sure which to pick?**
> - **Just want to play Endfield on macOS 15+?** → [FineWine Patcher](#finewine-patcher-quick-start)
> - **Want to run multiple games, on macOS 26+, no CrossOver license?** → [FineWine Standalone](#finewine-standalone-quick-start)

---

## FineWine Standalone Quick Start

### Requirements

- Apple Silicon Mac (M1/M2/M3/M4)
- **macOS 26 (Tahoe) or newer**
- ~2 GB disk space

### Steps

1. **Download** the latest `FineWine.zip` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Unzip** and move `FineWine.app` to `/Applications`
3. **Open FineWine** — it lives in your menu bar (wine glass icon). Click it → **Open Main Window**
4. **Create a prefix**: Click **+ Add New** → **New Prefix**, name it (e.g., "Endfield"), keep **FineWine Defaults**
5. **Install the game**: Right-click your prefix → **Run Installer…** → select the Windows installer (`.exe`/`.msi`)
6. **Play**: Double-click the installed program in the list, or launch from the menu bar
7. **Optional — Make a Dock shortcut**: Right-click the program → **Make Shortcut App** → appears in `~/Applications/FineWine`

> **Already have the game in a CrossOver bottle?**  
> Click **+ Add New** → **Import CrossOver Bottle…** — FineWine creates a prefix from a copy (your original bottle is untouched).

### 32-bit Games & Installers

FineWine runs 32-bit Windows programs too. The NSIS installer interpreter runs most game launchers (GRYPHLINK, HoYoPlay, Battle.net) without any 32-bit Wine layer.

---

## FineWine Patcher Quick Start

### Requirements

- Apple Silicon Mac (M1/M2/M3/M4)
- **macOS 15 (Sequoia) or newer**
- **CrossOver 26.3** (licensed, from [CodeWeavers](https://www.codeweavers.com/crossover))
- **Rosetta 2** — install once:
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- The **Gryphline launcher installer** (download from [endfield.gryphline.com](https://endfield.gryphline.com))

### ⚠️ Critical: Order Matters

**Patch CrossOver FIRST, then create the bottle and install the launcher.**  
CrossOver stamps every launcher it creates with the bundle ID of the CrossOver that created it. If you create the bottle in stock CrossOver, it will keep opening the *unpatched* CrossOver.

> **Fresh install? Use Automated Setup (step 3 below).**  
> **Already patched but need to redo the bottle?** Delete `~/Applications/CrossOver/Arknights Endfield*` first.

### Steps

1. **Download** the latest `FineWine Patcher.zip` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it
2. **(Optional) Prepare GPTK 4** — for best D3DMetal performance on macOS 27:
  - Download "Evaluation environment for Windows games 4.x" from [Apple Developer](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
  - Mount the `.dmg` (leave it mounted)
3. **Click "Automated Setup…"** in the Patcher window. It will:
  - Create `/Applications/CrossOver_Endfield_Patch.app` (your patched CrossOver)
  - Optionally install GPTK 4 / D3DMetal 4 from your mounted DMG
  - Create the "Arknights Endfield" bottle with optimal settings
  - Launch the Gryphline installer you select
4. **In the Gryphline launcher**: Log in, let it download the game, then click the **dropdown next to Start** → **Launch with DirectX 11**
5. **Play!** The game runs through the patched CrossOver with ACE anti-cheat working.

### Manual Script Alternative

If you prefer Terminal over the GUI:
```bash

# 1. Build patched Wine modules

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle & install launcher

./scripts/create-bottle.sh

# 4. Launch the patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app

# Then start the game from the Gryphline launcher → "Launch with DirectX 11"

```sql

---

## First Launch Checklist

| ✅ | Action |
|---|---|
| | **DirectX 11 selected** in the Gryphline launcher (dropdown → "Launch with DirectX 11") |
| | **MSync enabled** (default in both paths; fixes stutter) |
| | **DLSS/TAAU/FSR3** chosen in-game (DLSS via MetalFX on D3DMetal; TAAU/FSR3 on DXMT) |
| | **Background apps closed** (browsers, Discord, etc. — saves 2–4 GB RAM) |
| | **Game Mode on** (automatic for full-screen games in FineWine standalone) |

---

## Performance Expectations

| Mac Tier | Settings | Expected FPS (Endfield) |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| **Base M1 / M2 / M3 / M4** (16 GB) | Medium/Low, DXMT + TAAU | **45–60 FPS** |
| **MacBook Air** (any chip) | Not recommended (no fan → thermal throttling) | — |

> **16 GB Mac?** See [Performance on 16 GB Macs](docs/14-performance-on-16gb-macs.md) for memory tuning.
> **M3 8-core measured:** ~45–60 FPS at 1080p, Custom settings, capped at 60 FPS.

---

## Troubleshooting Quick Links

| Problem | Solution |
|---|---|
| **White/blank screen after game update** | Game reset to DirectX 12 → Use launcher's **"Launch with DirectX 11"** |
| **Launcher opens then immediately closes** | Start via `wine --cx-app` instead: see [Launcher QtWebEngine Crash](docs/troubleshooting.md#the-gryphline-launcher-opens-and-immediately-closes) |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `swap-into-crossover.sh` or click **Repair D3DMetal** in Patcher |
| **Clicking shortcut opens stock CrossOver** | Delete `~/Applications/CrossOver/…` stubs, recreate from patched app |
| **Freeze with sound still playing (16 GB Mac)** | Memory pressure freeze → force-quit, close apps, relaunch |
| **ACE "driver error 13"** | Patched modules not loading → verify you launched the *patched* CrossOver |

Full troubleshooting: [docs/troubleshooting.md](docs/troubleshooting.md)

---

## Next Steps

- **FineWine Standalone deep dive** → [finewine-app/README.md](finewine-app/README.md)
- **Patcher details & building** → [patcher-app/README.md](patcher-app/README.md)
- **Graphics backend tuning** → [docs/graphics-performance.md](docs/graphics-performance.md)
- **Performance tuning** → [docs/performance.md](docs/performance.md)
- **Steam / NotProton integration** → [docs/notproton.md](docs/notproton.md)
- **Technical architecture** → [docs/technical.md](docs/technical.md)

---

## Support & Community

- **Issues & bug reports**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Project website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **Documentation index**: [docs/README.md](docs/README.md)

> **⚠️ Disclaimer**: FineWine is provided as-is. It does not bypass anti-cheat — it makes the game's own anti-cheat run uninterrupted on macOS. Running games in unsupported configurations may violate Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
