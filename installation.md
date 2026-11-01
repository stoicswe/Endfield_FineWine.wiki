# Endfield_FineWine Installation Documentation

## 📋 Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS. This documentation covers all installation methods, system requirements, dependency setup, verification, and troubleshooting.

> **⚠️ Important:** You must own a licensed copy of Arknights: Endfield and CrossOver. This project provides compatibility patches only — it does not include, redistribute, or bypass any proprietary software or anti-cheat measures.

---

## 🖥️ System Requirements

| Category | Requirements |
|----------|------------|
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4 series). **Intel-based Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **Version 26.3** specifically (licensed from [CodeWeavers](https://www.codeweavers.com/crossover)). |
| **Command-line tools** | `xcode-select --install` (CLT), [Homebrew](https://brew.sh) (Apple Silicon, `/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree; additional space for the patched CrossOver app and bottle. |
| **The game** | A licensed copy of **Arknights: Endfield**, installed via the Gryphline launcher. |
| **Graphics backend** | Recommended: `DXMT` (`-force-d3d11`) or `D3DMetal` with GPTK4 optional. |

---

## 🛠️ Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended GUI)

The **FineWine Patcher** provides an automated setup that handles building, deployment, and bottle creation.

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Run `Automated Setup…`** — this:
  - Creates a patched CrossOver copy
  - Optionally installs **Apple's GPTK4 / D3DMetal 4** (requires mounting Apple's "Evaluation environment for Windows games" DMG)
  - Asks you to download the Gryphline installer
  - Creates the bottle with recommended settings (Windows 11 64-bit, D3DMetal + DLSS + MSync)
  - Starts the Gryphline installer
3. **Launch the game** via the patched CrossOver app (`CrossOver_Endfield_Patch.app`), **not** the stock CrossOver.

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. Stock launchers keep opening the stock CrossOver.

### Method 2: Manual Build and Installation via Scripts

Use this method if you prefer auditing the build process or customizing steps.

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, …
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts-build-wine.sh build      # make -j

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh   # creates /Applications/CrossOver_Endfield_Patch.app

# 4. Create the bottle and install the game

./scripts/create-bottle.sh         # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

# Then install Gryphline launcher via CrossOver GUI:

# CrossOver → Arknights Endfield → Install Application into Bottle

# 5. Launch the game

./scripts/launch-endfield.sh       # or: CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# "$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

```bash

### Method 3: NotProton/Steam Integration (Optional)

If you use Steam, you can register the patched CrossOver with NotProton:

```bash
./scripts/notproton-register.sh    # auto-registers FineWine in NotProton

# Then in Steam: right-click Arknights: Endfield → Properties → Compatibility

# Force the use of a specific Steam Play compatibility tool → select "CrossOver 26.3 - Endfield FineWine - Rosetta"

# Launch options: -force-d3d11

```bash

---

## 📦 Dependency Installation

### macOS Prerequisites

```bash

# Install Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison flex mingw-w64 pkg-config git make

# Optional: GPTK4 for D3DMetal 4 (advanced)

# Download from developer.apple.com/games/game-porting-toolkit/

# Mount the "Evaluation environment for Windows games 4.x" DMG

```text

### Build Dependencies (via `scripts/build-wine.sh`)

The build script handles most dependencies, but ensure these are available:

- `bison` (≥ 3.0; Homebrew's system bison is 2.3 — verify with `which bison`)
- `flex`
- `mingw-w64`
- `meson`
- `pkg-config`
- `git`
- `make`
- `sysctl` (for `hw.ncpu`)

---

## 🔍 Verification Steps

After installation, verify the setup:

1. **Launch the game** via `./scripts/launch-endfield.sh` or the Gryphline launcher.
2. **Check FPS and backend** — expected ~120 FPS on M4 Pro Max settings with DXMT + `-force-d3d11`.
3. **Capture a debug log** to confirm modules loaded:
   ```bash
   DEBUG=1 ./scripts/launch-endfield.sh > ~/endfield-launch.log 2>&1
```bash
4. **Verify patched modules** are present in the CrossOver app:
   ```bash
   ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Should show: ntdll.so, kernel32.dll, ntoskrnl.exe

```bash
5. **Confirm backend setting** in the bottle:
  - CrossOver → Arknights Endfield → Advanced Settings → Graphics
  - Should show `CX_GRAPHICS_BACKEND = dxmt` or `d3dmetal`.

---

## 🛠️ Troubleshooting

| Issue | Likely Cause | Fix |
|-------|-------------|-----|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken code-signature seal | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If you manually edited files, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **White/blank screen after game update** | Game reset renderer to DirectX 12 | Run game with `-force-d3d11`: either select "Launch with DirectX 11" in the Gryphline launcher dropdown, or launch with `./scripts/launch-endfield.sh`. |
| **DLSS turns scene black** | DXMT 0.80 NGX resource-parameter bug | Use **TAAU** or **AMD FSR3** on stock DXMT. For DLSS, need a DXMT build with the [NGX fix](https://github.com/3Shain/dxmt/pull/235). |
| **Game crashes immediately on launch** | ACE anti-cheat not initialized | Ensure you launched from `CrossOver_Endfield_Patch.app`, not stock CrossOver. Delete any stock launchers in `~/Applications/CrossOver/`. |
| **Launcher crashes (QtWebEngine)** | Chromium renderer incompatibility | Use the **direct wine path** instead of the GUI Start button: `./scripts/launch-endfield.sh` or `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`. |
| **Memory-pressure freeze on 16 GB Mac** | Unified memory competition | Quit background apps (browsers, Discord, Creative Cloud). Lower in-game texture quality. Cap FPS at 60 via `D3DM_MAX_FPS=60` or in-game settings. |
| **`0x6CD268` protector loop (stage 1)** | Rosetta 2 NOP handling gap | This is fixed by the stage-1 Rosetta fixes in the patched Wine. Ensure you used the patched build, not stock CrossOver. |

> **💡 General tip:** Always launch from the patched app (`CrossOver_Endfield_Patch.app`). The patched app stamps bottle launchers with its bundle identifier, ensuring they always use the patched Wine.

---

## 📚 Related Documentation

- **[installation.md](installation.md)** — Full step-by-step installation and setup guide.
- **[graphics-performance.md](graphics-performance.md)** — Backend selection, GPTK4 upgrade, DLSS/FSR3 configuration.
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes.
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Mac behavior and settings.
- **[13-working-solution.md](13-working-solution.md)** — The engineering write-up of how the fix was found.
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** — Building CrossOver Wine from source.
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** — Deploying patched modules into CrossOver.
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** — Graphics architecture and backend comparison.
- **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** — Rosetta 2 detection surface and spoofing levers.
- **[project-information/README.md](project-information/README.md)** — Consolidated project references and sources.

---

## 🐳 Docker

**Docker installation is not applicable** for this project, as the build and runtime depend on Apple-specific technologies (Rosetta 2, CrossOver, GPTK) that do not run inside containers.

---

## 📄 License

- **Original project tooling, scripts, documentation, and patcher UI:** [GNU GPL-3.0-or-later](LICENSE).
- **Patches (`patches/`):** LGPL-2.1-or-later (modifications to Wine).
- **This repo's source does not include Wine, CrossOver, Apple's GPTK, or the game.** Built artifacts bundle patched Wine modules and MoltenVK — see [patcher-app/README.md](patcher-app/README.md) for corresponding-source offers.

> **Own the game; this is compatibility work (the same category as Valve's Proton on Linux).** Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

*Generated from the Endfield_FineWine project documentation. For the latest updates, visit the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine).*
