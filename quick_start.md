# Endfield_FineWine Wiki — Quick Start

## 🏠 Home Section — Quick Start Guide

Welcome to the Endfield_FineWine quick start guide. This page provides the essential steps to get **Arknights: Endfield** running on your Apple Silicon Mac using a custom-patched CrossOver Wine. Follow the steps below to build, deploy, and launch the game.

> **⚠️ Important:** These patches for CrossOver are provided as-is. While they allow the Endfield anti-cheat to operate on macOS, you take on the risks associated with using this tool. Own a licensed copy of the game, CrossOver, and bring your own copies of required software.

---

## 📋 Prerequisites

Before beginning, ensure you have the following:

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon Mac (M-series). Intel Macs are not supported. |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **The game** | A licensed copy of Arknights: Endfield |

---

## 🛠️ Two Paths to Getting Running

### Path 1: Using the Patcher.app (Recommended for Beginners)

The **FineWine Patcher.app** automates the entire process: it builds the patched Wine, deploys it into a copy of CrossOver, creates the bottle, and optionally installs GPTK4/D3DMetal.

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Run the Patcher** and select **Automated Setup…** — this:
  - Creates a patched CrossOver copy as `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (requires mounting the Apple DMG)
  - Creates the `Arknights Endfield` bottle with Windows 11 64-bit, D3DMetal, MSync, and DLSS/TAAU/FSR3 configured
  - Starts the Gryphline installer
3. **Launch the game** via the patched CrossOver app — not the stock CrossOver.

> **⚠️ Order matters:** Patch CrossOver first, then create the bottle and install the Gryphline launcher from the patched app. Stock CrossOver creates launchers stamped with its bundle identifier, so bottles made in the stock app keep opening the stock CrossOver.

### Path 2: Manual Build and Installation

For full control and auditability, follow the manual steps below.

#### 1. Clone and Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step by step:
```bash
./scripts/build-wine.sh deps       # Install Homebrew deps (bison, mingw-w64, meson, pkg-config, ...)
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j (build ~10 min on 10-core M4)
```bash

**Notes:**
- No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
- The build is minimal (no bundled fonts/TLS/graphics libs); we swap only 3 core modules into CrossOver
- Full requirements and dependency details: [docs/installation.md](docs/installation.md)

#### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Re-seals the bundle with an ad-hoc signature
- Moves it to `/Applications/CrossOver_Endfield_Patch.app`

> **Manual alternative:** If you prefer to do it by hand, see the manual deployment steps in [docs/installation.md](docs/installation.md#2-deploy-into-crossover-manual).

#### 3. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
```javascript

Then install the Gryphline launcher:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Log in and let the launcher download the game

> **Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install.

#### 4. Run the Game

Once installed, start the game directly — the game has its own login screen, which skips the launcher entirely:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **To install or update the game**, open the Gryphline launcher from the patched CrossOver's bottle page (**Start**). If its window closes immediately, start it through the direct wine path instead (the launcher's Chromium/QtWebEngine renderer crashes on the GUI path — see [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)).

---

## 📦 Graphics Backend Configuration

After the bottle is created, configure the graphics backend:

| Backend | Flag | When to Use |
|---|---|---|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | `-force-d3d11` | **Recommended.** Best performance, lowest memory usage (~8–12 GB RAM). Use TAAU or FSR3 for upscaling. |
| **D3DMetal** | `-force-metal` or `-force-d3d11` | Good fallback; works with GPTK4 for 120 FPS on M4 Pro+ |
| **DXVK** | `-force-d3d11` | Vulkan→MoltenVK path; works but no DLSS; shader compilation stutters |

**Set the backend** in the bottle's Advanced Settings → Graphics, or via environment variable:
```bash
CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

> **DLSS note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing black screens with DLSS. Use **TAAU** or **AMD FSR3** with that build. DLSS works through MetalFX only with the [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## 🔄 Bottle & Launcher Troubleshooting

### Common Issues & Fixes

| Issue | Fix |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 — the swapped modules must match the build's Wine 11.0 ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. |
| **ACE "driver error 13"** | Verify the swap paths and that you launched the *patched* app. |
| **Bottle/launcher opens stock CrossOver** | Quit both apps, delete stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**. |
| **Game runs but log shows ACE errors** | Run through the patched app's wine from Terminal to see the real error. |
| **Launcher opens then immediately closes** | Start it through the direct `wine --cx-app` path instead of the GUI's Start button. |
| **Game stopped launching after a late-2026 update** | The game replaced `ACE-BASE.sys` with `ACE-CORE*.sys`. Fixed by the `ace-core/0001–0014` patches. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md). |
| **White/blank screen after game update** | Game reset renderer to DirectX 12 → **run in DirectX 11** (launcher dropdown or `-force-d3d11`). |
| **High Resolution Mode gives white screen** | Leave it off — known issue (#2). |
| **Black screen on later launches** | Delete the game's registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\sdk_data\\…`) via CrossOver → *Run Command* → `regedit`, then log in again. |
| **Game runs but log shows `KeBugCheckEx 65636154`** | Harmless for gameplay — ACE-CORE arms its process/thread/image callbacks; the user-mode ACE process stays connected. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md). |

---

## 📚 Related Documentation

| Document | What It Covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends (D3DMetal, DXMT, DXVK), GPTK4 upgrade, upscaling options |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on 16 GB Macs, memory-pressure freeze |
| [13-working-solution.md](13-working-solution.md) | The two Rosetta fixes, full patch set, deploy, and lessons learned |
| [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape |
| [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |

---

## 🛠️ Quick Commands Summary

```bash

# 1. Clone and build

git clone <url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh    # then use CrossOver GUI to install Gryphline launcher

# 4. Launch the game

./scripts/launch-endfield.sh

# 5. Or launch directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## 💡 Pro Tips

- **Close background apps** before launching — Rosetta 2 translation + Unity main thread pegs CPU, and every gigabyte another app holds increases memory-pressure risk.
- **Use TAAU or FSR3** for upscaling on DXMT 0.80 (stock CrossOver 26.3). DLSS requires the NGX fix.
- **Cap the frame rate** at 60 FPS if you experience stutters — at 67–99% GPU utilisation a capped frame loop paces more evenly.
- **Quit everything you're not using** — the launcher's own `Games.exe` (~1 GB) and `PlatformProcess.exe` (~1.16 GB) stay resident alongside Discord, Apple Music, etc.
- **Set `MSYNC=0`** if the launcher crashes under Rosetta with leftover Wine processes: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh`
- **Delete the pipeline cache** if Vulkan mode shows stretched polygons: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"`

---

## 🆘 Need More Help?

- Capture a failure log with `scripts/01-capture-failure.sh` and open an issue.
- For deeper engineering detail, follow the links into the research docs in [docs/](docs/).
- How the capture loop was used to find the original failure: [10-milestone-1-results.md](10-milestone-1-results.md).

---

**Happy gaming!** 🎮 Arknights: Endfield on Apple Silicon is now within reach.
