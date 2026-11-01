# Endfield_FineWine — Quick Start Guide

> **⚠️ Important:** These patches for CrossOver are provided as-is. While the patches allow Endfield's anti-cheat to operate on macOS, you take on the risks associated with using this tool. Own the game; this is compatibility work — no in-game advantage, no modified game logic, no DRM circumvention.

> **Scope & ethics:** This project provides compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience. Own the game; bring your own licensed copies of CrossOver, Wine, and the game. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 📋 Prerequisites

Before you begin, ensure you have the following:

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4 series). Intel Macs are not supported. |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree. |
| **The game** | A licensed copy of Arknights: Endfield from [endfield.gryphline.com](https://endfield.gryphline.com). |

> **⚠️ MacBook Air is OFF-LIMITS** — no active cooling fans. Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling.

---

## 🛠️ Quick Start: Using the Patcher.app (Recommended)

The easiest way to get started is using the **FineWine Patcher.app**, which automates the entire process.

### Step 1: Download and Run the Patcher

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open `FineWine\ Patcher.app` (macOS may show a warning — this is expected for unsigned apps from outside the App Store).
3. Click **Create Patched Copy...** to produce a patched CrossOver with the necessary modifications.

### Step 2: Automated Setup

1. Select **Automated Setup...** from the main patcher page.
2. The patcher will:
  - Create the patched CrossOver copy
  - Optionally install **Apple's GPTK4 / D3DMetal 4** (requires downloading from Apple's developer page)
  - Ask you to download the Gryphline installer
  - Review and configure bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Create the bottle in the patched app
  - Start the Gryphline installer

> **Note:** The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first. It is never bundled or redistributed — only read from the copy you supply.

### Step 3: Launch the Game

1. Once installed, start the game using `scripts/launch-endfield.sh` (or the `wine` command in [docs/installation.md](docs/installation.md#5-run-the-game)).
2. The Gryphline launcher is only needed to install and update the game.
3. After installation, the game has its own login screen — skip the launcher entirely.

---

## 💻 Manual Build and Installation

If you prefer a manual deployment or want to understand the process, follow these steps.

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

```bash

# One-shot build (deps → fetch source → apply patches → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh     # Deploy patched Wine into CrossOver_Endfield_Patch.app
```bash

### Step 4: Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh           # Create "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)
```javascript

Then install the Gryphline launcher into it via CrossOver's GUI:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
3. Keep the default install location, log in, and let the launcher download the game.

> **⚠️ Critical:** CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it. If you created the bottle or launcher in the stock CrossOver app, delete those launchers (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Step 5: Run the Game

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **To install or update the game:** Open the Gryphline launcher from the patched CrossOver's bottle page (**Start**). If its window closes immediately, start it through the direct wine path instead — the launcher's Chromium/QtWebEngine renderer crashes on the GUI path (see [troubleshooting.md](troubleshooting.md)).

---

## 🖥️ Graphics Backend Selection

Once the game is installed, you can configure the graphics backend:

| Backend | Flag | Performance | Notes |
|---|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch. Supports TAAU/FSR3 DLSS via MetalFX with NGX fix. |
| **D3DMetal** | `-force-metal` | 🔶 Slower | Works but noticeably lower FPS than DXMT path. |
| **D3DMetal** | `-force-d3d11` | 🔶 OK | Functional but DXMT outperforms it. |
| **DXVK** | `-force-d3d11` | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load. |

> **Recommended:** Use **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) with `-force-d3d11`. This is the most-tested and highest-performing configuration.

### Setting the Backend via GUI

1. Open CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**
2. Select **D3DMetal** or **DXMT** as needed
3. Enable **MSync** (already configured by `create-bottle.sh`)
4. For DLSS: enable **DLSS (MetalFX)** toggle (requires DXMT build with NGX fix)

### Setting via Command Line

```bash

# DXMT backend with -force-d3d11

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh -force-d3d11

# Or set in cxbottle.conf and launch normally

```yaml

---

## 📦 Performance Tips

### On M4 Pro / M3 Pro (24 GB+)

- **Max Settings, DXMT + `-force-d3d11` + TAAU:** ~120 FPS
- Enable **MSync** in bottle settings (already configured)

### On M3 / M4 (16 GB)

- **Medium/Low settings, DXMT + `-force-d3d11` + TAAU:** ~45–60 FPS
- **Quit background apps** before launching (browsers, Discord, etc.)
- **Cap frame rate** at 60 FPS for steadier pacing

### On MacBook Air (any chip)

- ❌ **Not recommended** — no active cooling, severe thermal throttling

### Memory Management (16 GB Macs)

- **Texture Quality** is the main memory lever — Low or Medium on 16 GB
- **Shadows, Scene Details, Vegetation Density** add draw calls for the main thread
- **Resolution / anti-aliasing** is GPU work — GPU has headroom
- **DLSS works** on D3DMetal with MetalFX; DLAA (native-resolution AA) looked sharpest
- **Close background apps** — every gigabyte another app holds is a gigabyte the compressor has to juggle

---

## 🔧 Troubleshooting Quick Reference

| Issue | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. Click **Cancel** (not *Move to Trash*) on the dialog. |
| **ACE "driver error 13"** | Verify you launched the *patched* app, not stock CrossOver. Ensure all 3 anti-cheat modules are swapped. |
| **Clicking bottle's program opens stock CrossOver** | Delete stock launchers from `~/Applications/CrossOver/…` and re-create from `CrossOver_Endfield_Patch.app`. |
| **White/blank screen after game update** | Game reset renderer to DirectX 12. **Fix:** run in DirectX 11 — use launcher's **Launch with DirectX 11** dropdown or `-force-d3d11`. |
| **DLSS turns scene black** | CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** instead. |
| **Launcher crashes immediately** | Use direct wine path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of GUI Start button. |
| **Game runs but ACE-CORE bugchecks** | Ensure `ace-core` patches are deployed (see [14-ace-core-regression.md](project-information/14-ace-core-regression.md)). |
| **Memory-pressure freeze (16 GB Macs)** | Force-quit, free memory, relaunch. Swap climbing past ~6 GB with free memory near zero is an early warning. |

---

## 📚 Related Documentation

For deeper dives into specific areas, see:

| Document | Topic |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4 upgrade, DLSS/FSR3, backend comparison |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [performance.md](performance.md) | Hardware specs, FPS targets, thermal behavior, optimization tips |
| [technical.md](technical.md) | Technical architecture, Rosetta 2 bug fixes, anti-cheat port, graphics pipeline |
| [notproton.md](notproton.md) | Running Endfield through Steam with NotProton |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behavior on 16 GB Macs, memory-pressure freeze |
| [13-working-solution.md](project-information/13-working-solution.md) | The two Rosetta fixes, full patch set, deploy lessons learned |

---

## 🆘 Need Help?

- **Capture a failure log** with `scripts/01-capture-failure.sh` and open an issue on the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine).
- **Check the #43 issue** for the ACE-CORE regression analysis.
- **Review the roadmap** in [09-implementation-roadmap.md](project-information/09-implementation-roadmap.md) for the project's de-risking plan.
- **Join the community** — the project welcomes contributions to improve build/deploy scripts, testing on more chips/macOS versions, and upstreaming the Rosetta signal fixes.

---

**Last updated:** 2026-09-23

> **Remember:** This is compatibility work in the same category as Valve's Proton on Linux. Own the game, take on the risks, and enjoy bringing Arknights: Endfield to macOS!
