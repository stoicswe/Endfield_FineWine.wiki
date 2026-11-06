# Quick Start — Endfield_FineWine

> **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.  
> This page gets you from a fresh macOS install to the game's login screen as quickly as possible.  
> For the full engineering write-up, see [Technical Architecture](docs/technical.md). For complete step-by-step deployment, see [Installation & Setup](docs/installation.md).

---

## 1. Overview

Endfield_FineWine is a set of **patches to CrossOver's Wine** plus **scripts and documentation** to build and deploy them. It allows Arknights: Endfield — previously rated *"Installs, Will Not Run"* by CodeWeavers — to run on Apple Silicon Macs.

### What this is

- A set of patches to CrossOver's (LGPL) Wine, including two novel Rosetta 2 signal-handling fixes and a port of the Linux dw-proton anti-cheat patches.
- Scripts to build the patched Wine, swap it into a copy of CrossOver, create the game bottle, and launch.
- Documentation covering the entire workflow.

### What this is NOT

- It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit (GPTK), or the game.
- It does **not** bypass anti-cheat; it adjusts the CrossOver environment so Endfield's ACE anti-cheat services can run uninterrupted.
- It is **not** affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

> [!WARNING]  
> **Risk notice:** These patches are provided as-is. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE). You must own licensed copies of CrossOver and Arknights: Endfield.

---

## 2. Prerequisites

### Hardware

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | M1, M2, M3, M4, etc. |
| **Architecture** | Intel **not supported** | The patched Wine is x86_64 under Rosetta 2 |
| **Memory** | 16 GB unified memory minimum | 24 GB+ recommended for Max settings |
| **Cooling** | Actively cooled Mac required | **MacBook Air is off-limits** — no active cooling leads to severe thermal throttling |

### Software

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Installed | `xcode-select --install` |
| **Homebrew** | Installed | [brew.sh](https://brew.sh) |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | Depends on your Mac's core count |

### Game

- A licensed copy of **Arknights: Endfield**, installed via the Gryphline launcher into a CrossOver bottle.

---

## 3. Option 1: Using the Patcher.app (Recommended)

The **FineWine Patcher.app** provides a GUI workflow that handles patching, optional GPTK4 installation, bottle creation, and launcher setup.

### Step 1: Download the Patcher

Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Step 2: Create the Patched Copy

1. Open **FineWine Patcher.app**.
2. Select your installed **CrossOver.app** (must be version 26.3).
3. Click **Create Patched Copy…**  
   This produces the patched CrossOver at `/Applications/CrossOver_Endfield_Patch.app` with a progress window.
4. Wait for completion. The script builds the patched Wine modules and swaps them into a copy of CrossOver.

### Step 3: Automated Setup (Fresh Install)

1. Click **Automated Setup…** on the main page.
2. The patcher will:
  - Create the patched CrossOver copy.
  - Optionally install **Apple's GPTK4 / D3DMetal 4** (you must supply the DMG from Apple; it is never bundled).
  - Ask you to download the **Gryphline installer** from [endfield.gryphline.com](https://endfield.gryphline.com).
  - Let you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
  - Create the bottle in the patched app and start the installer.

> [!IMPORTANT]  
> **Order matters for fresh installs:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Step 4: Install GPTK4 (Optional but Recommended)

The patcher can install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first. It is never bundled or redistributed — only read from the copy you supply.

- Download GPTK4 from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
- Mount the DMG and point the patcher at it during setup.

---

## 4. Option 2: Manual Build and Installation

If you prefer full control or want to audit the build, use the command-line scripts.

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

```bash

# One-shot build: deps -> fetch -> apply patches -> configure -> build (~10–60 min)

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

> [!TIP]  
> The build scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail). Full logs are always written to `build/<step>.log`. For piped output or CI, set `NO_UI=1` to force plain log output.

### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
3. Optionally installs GPTK4's D3DMetal if `GPTK_DIR` points at a mounted DMG.
4. Re-seals the bundle with an ad-hoc signature and verifies it.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the **"Arknights Endfield"** bottle:
- Windows 11 64-bit
- D3DMetal backend
- DLSS enabled
- MSync enabled

> [!NOTE]  
> `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to an existing bottle.  
> To disable MSync for a bottle: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh`  
> To enable Apple's Metal Performance HUD: `METAL_HUD=1 ./scripts/create-bottle.sh`

---

## 5. Install the Game

### Install the Gryphline Launcher

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).
3. Select the **Arknights Endfield** bottle.
4. Use **Install Application into Bottle** (or run via command line):
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```python
5. Keep the default install location, log in, and let the launcher download the game.

> [!IMPORTANT]  
> Create the bottle and install the launcher **from the patched app**. If you previously created launchers with the stock CrossOver, delete them from `~/Applications/CrossOver/` and re-create them from `CrossOver_Endfield_Patch.app`.

---

## 6. Run the Game

### Supported Method: Gryphline Launcher

1. Open **CrossOver_Endfield_Patch.app**.
2. Go to the **Arknights Endfield** bottle page.
3. Click **Start** to open the Gryphline launcher.
4. From the dropdown next to Start, choose **Launch with DirectX 11**.

This passes `-force-d3d11` to the game, which is required because Endfield defaults to DirectX 12 (which does not work under CrossOver 26.3).

### Unsupported Method: Direct Launch

> **Not supported:** Starting `Endfield.exe` directly (including `scripts/launch-endfield.sh`) is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash
./scripts/launch-endfield.sh
```bash

Or directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Debug Logging

To capture a debug log:

```bash

# Lightweight: Wine errors only (cheap enough to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```yaml

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.

> [!NOTE]  
> CrossOver's `bin/wine` is a Perl wrapper that overwrites exported `WINEDEBUG`. Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), not `WINEDEBUG`.

---

## 7. Graphics Configuration

### Recommended Setup (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT); DLSS via MetalFX with the NGX fix |
| **GPTK4** | Optional — upgrades the separate D3DMetal backend, not DXMT |

### Backend Comparison

| Backend | Flag | Rendering | Performance | Notes |
|---------|------|-----------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | Recommended. Thinner translation layer. |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Works but lower FPS than DXMT. |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | 🔶 OK | Functional but DXMT outperforms it. |
| **DXMT** | *(no flag)* | ⚠️ 2D only | N/A | Black/grey screen — no 3D without `-force-d3d11`. |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader stutter; EFMI mods won't load. |
| **DirectX 12** | N/A | ❌ Broken | N/A | `Cannot load DXIL conversion library` — white screen. |

### DLSS Notes

- **CrossOver 26.3's bundled DXMT 0.80** has an NGX resource-parameter bug causing a black screen with DLSS. Use **TAAU** or **AMD FSR3** with that build.
- **DXMT with the NGX fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) enables DLSS upscaling through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`).
- **GPTK4** does not affect the DXMT path; it upgrades the separate D3DMetal backend.

---

## 8. Important Notes

| Topic | Detail |
|-------|--------|
| **Rosetta 2** | Required. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **MacBook Air** | Off-limits — no active cooling. Expect ~90 °C thermals on actively cooled Macs. |
| **Bottle identifier** | CrossOver stamps launchers with the creating app's bundle ID. Always use the patched app for bottle/launcher creation. |
| **DirectX 12** | Do not use. It causes a white screen. Always launch with DirectX 11 (`-force-d3d11`). |
| **Game updates** | A game update can reset the renderer back to DirectX 12. If you get a white screen, re-select DirectX 11 in the launcher. |
| **GPTK4** |
