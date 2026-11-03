# Endfield_FineWine — Installation Documentation

**Endfield_FineWine** lets you run **Arknights: Endfield** on an Apple Silicon Mac through a custom-patched **CrossOver Wine**. It applies compatibility patches to CrossOver's Wine (LGPL) so the game's VMProtect/TenProtect armor, ACE anti-cheat, and rendering commands run properly on macOS.

> ⚠️ **Important scope notice:** This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must bring your own licensed copies of CrossOver and Arknights: Endfield. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours.

---

## Installation Methods

Endfield_FineWine is **not** a Python package and is **not** installable via `pip`, `conda`, or similar package managers. It is a macOS-specific compatibility tooling project distributed as source code and a GUI patcher application.

Choose one of the following installation methods:

| Method | Best for | Distribution |
|--------|----------|--------------|
| **FineWine Patcher.app** | Most users; GUI-driven setup | GitHub Releases |
| **Manual Build & Install** | Advanced users; auditable, scripted deployment | Git source (`git clone`) |

---

## Method 1 — FineWine Patcher.app (Recommended)

The Patcher.app provides a graphical interface for creating a patched CrossOver copy and performing an automated fresh install.

### Prerequisites

- Apple Silicon Mac (M-series)
- macOS 15 (Sequoia) or newer
- Licensed CrossOver 26.3 installed at `/Applications/CrossOver.app`
- Rosetta 2 installed
- A licensed copy of Arknights: Endfield

### Steps

1. **Download the latest release**
   Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and download the latest `FineWine Patcher.app`.

2. **Launch the Patcher**
   ```bash
   open "FineWine Patcher.app"
```bash

3. **Choose an installation path**
  - **Create Patched Copy…** — Produces a patched CrossOver copy at `/Applications/CrossOver_Endfield_Patch.app` with a progress window. Use this if you already have a bottle or want full control.
  - **Automated Setup…** — Performs the entire fresh install from the CrossOver selected on the main page:
     1. Creates the patched copy.
     2. Optionally installs Apple's GPTK4 / D3DMetal 4 (you supply the DMG; it is never bundled).
     3. Prompts you to download the Gryphline installer.
     4. Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
     5. Creates the bottle in the patched app and starts the installer.

4. **Install GPTK4 (optional but recommended)**
   Mount Apple's *"Evaluation environment for Windows games …"* DMG first. The Patcher can read it and install D3DMetal 4 into the copy it creates. It is never bundled or redistributed.

5. **Launch the game**
   Once installed, start the game from the **Gryphline launcher** inside the patched CrossOver bottle:
  - Open the launcher from the patched CrossOver's bottle page (**Start**).
  - Choose **Launch with DirectX 11** from the dropdown next to Start.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Method 2 — Manual Build and Installation (Source / Scripts)

Use this method if you want to build the patched Wine from source, inspect every step, or deploy without the GUI.

### Step 1 — Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Step 2 — Build the patched Wine

```bash

# One-shot build: deps -> fetch source -> apply patches -> configure -> build (~20–60 min)

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

> The build scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail). Full logs are always written to `build/<step>.log`. Set `NO_UI=1` to force plain log output (useful for piped output / CI).

### Step 3 — Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
3. Optionally installs GPTK4's D3DMetal if `GPTK_DIR` points at a mounted GPTK DMG.
4. Re-seals the bundle with an ad-hoc signature and verifies it.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**Manual deployment** is also documented in `docs/installation.md` if you prefer to audit each file operation by hand.

### Step 4 — Create the bottle and install the game

```bash
./scripts/create-bottle.sh
```bash

This creates the `"Arknights Endfield"` bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher into it:
1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*, or:
   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" \
     --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```python
3. Keep the default install location, log in, and let the launcher download the game.

> [!IMPORTANT]
> Create the bottle **with the patched app, after patching**. CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or launcher created in the stock CrossOver keeps opening the stock app.

### Step 5 — Run the game

Start the game from the Gryphline launcher:

1. Open the launcher from the patched CrossOver's bottle page (**Start**).
2. Choose **Launch with DirectX 11** from the dropdown next to Start.

If the launcher window closes immediately when started from the CrossOver GUI, start it through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Direct game launch (unsupported):** Starting `Endfield.exe` directly (including `scripts/launch-endfield.sh`) is not supported and can stop at a black window on recent game builds. Use the Gryphline launcher.

---

## System Requirements & Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Required for build toolchain |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon (`/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher into a CrossOver bottle |
| **Disk / time** | ~5 GB for build tree | Build ~10 min on a 10-core M4; 1.5–2.5 h cold on CI |
| **GPTK4** | Optional, highly recommended | Apple's Game Porting Toolkit 4 for best performance |

---

## Dependency Installation

### Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Homebrew (Apple Silicon)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```bash

### Build dependencies (via Homebrew)

```bash
brew install bison mingw-w64 meson pkg-config
```bash

### CrossOver 26.3

Purchase and install from [codeweavers.com](https://www.codeweavers.com/crossover). The patched Wine modules must match CrossOver 26.3's Wine 11.0 ABI.

### Apple GPTK4 (optional)

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Download **"Evaluation environment for Windows games 4.x"**.
3. Sign in with an Apple ID (free developer account historically sufficient).
4. Mount the DMG and note the volume name (`ls /Volumes/`).
5. Apply it to your patched CrossOver copy:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
     ./scripts/swap-into-crossover.sh
```bash

---

## Platform-Specific Instructions

### macOS (Apple Silicon) — Supported

This is the **only supported platform**. All installation paths above assume macOS on Apple Silicon with Rosetta 2.

### Windows — Not Supported

Endfield_FineWine is a macOS compatibility layer for CrossOver Wine. It does not run on Windows.

### Linux — Not Supported

While the underlying dw-proton patches originated on Linux, this repository specifically targets CrossOver on Apple Silicon macOS. Linux users should use [dw-proton](https://dawn.wine/) or GE-Proton instead.

---

## Verification Steps

After installation, verify that everything is working:

### 1. Verify the patched app signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

### 2. Verify patched modules are present

```bash
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```bash

### 3. Launch the game

Open `CrossOver_Endfield_Patch.app` (not the stock CrossOver app), select the **Arknights Endfield** bottle, start the Gryphline launcher, and choose **Launch with DirectX 11**. The game should reach the login screen.

### 4. Check graphics backend

Confirm the bottle is using the intended backend:
```bash

# Check cxbottle.conf for the active backend

grep CX_GRAPHICS_BACKEND ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```bash

---

## Troubleshooting — Common Installation Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken bundle code signature seal | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. Do not click *Move to Trash*; click **Cancel**. |
| **ACE "driver error 13"** | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify you launched the **patched** app, not stock CrossOver. Check module swap paths. |
| **Old launcher opens stock CrossOver** | Bundle identifier baked into old launcher stubs | Delete stubs under `~/Applications/CrossOver/…` and re-create the bottle/launcher from `CrossOver_Endfield_Patch.app`. |
| **White / blank screen after game update** | Game reset renderer to DirectX 12 | Launch with **Launch with DirectX 11** (dropdown next to Start) or add `-force-d3d11`. |
| **`unityplayer.dll` missing or corrupt (error 1114)** | D3D DLLs overwritten with `apple_gptk` copies | Restore defaults from stock `CrossOver
