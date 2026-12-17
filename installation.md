# Installing FineWine

FineWine runs Windows games on Apple Silicon Macs. It is distributed as two components:

| Component | What it is | macOS | Needs CrossOver | Needs Rosetta 2 |
|---|---|---|---|---|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime | 26 or newer | No | No |
| **FineWine Patcher** | Patches a licensed copy of CrossOver 26.3 for Arknights: Endfield | 15 or newer | Yes (26.3) | Yes |

FineWine is **macOS only** and runs on **Apple Silicon (M1/M2/M3/M4)**. Intel Macs are not supported.

> [!WARNING]
> Both components are provided as-is. Neither bypasses anti-cheat; they change the Wine/compatibility environment so the game's own services run. Using them is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## System Requirements

### Hardware

| Requirement | Detail |
|---|---|
| **Processor** | Apple Silicon (M1, M2, M3, M4 or later) |
| **Memory** | 16 GB unified memory recommended; 8 GB absolute minimum |
| **Storage** | ~5 GB for the app and runtime; more for game bottles |

### Software

| Requirement | FineWine Standalone | FineWine Patcher |
|---|---|---|
| **macOS** | 26 or newer | 15 (Sequoia) or newer |
| **Rosetta 2** | Not required | Required |
| **CrossOver** | Not required | 26.3 (licensed) |
| **Xcode Command Line Tools** | Only if building from source | Only if building from source |
| **Homebrew** | Only if building from source | Only if building from source |

> [!NOTE]
> **MacBook Air is supported**, but it has no fan and thermal-throttles under sustained load. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is recommended for play sessions longer than a few minutes.

---

## Installation Methods

FineWine is distributed as pre-built macOS app bundles via GitHub Releases, and as source code for local builds. There is no `pip`, `conda`, or system package manager distribution.

### Method 1: Pre-built Releases (Recommended)

This is the simplest way to install FineWine. No compilation is required.

#### FineWine (standalone)

1. Go to the [FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the newest **FineWine** zip (e.g. `FineWine-3.x.x.zip`).
3. Unzip the archive.
4. Move `FineWine.app` to `/Applications`.
5. Open `FineWine.app` from `/Applications` or Launchpad.
  - On first launch, macOS may show a gatekeeper dialog. If so, right-click the app and choose **Open**, or go to **System Settings → Privacy & Security → Open Anyway**.
6. FineWine lives in the menu bar. Its main window opens from there.

#### FineWine Patcher

1. Go to the [FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the newest **FineWine Patcher** zip.
3. Unzip the archive.
4. Move `FineWine Patcher.app` to `/Applications`.
5. Open it. The Patcher's main window appears with options such as **Automated Setup…**, **Create Patched Copy…**, and **Tools**.

---

### Method 2: Building from Source

Use this method if you want to modify FineWine, contribute to the project, or need a build from a specific commit.

#### Prerequisites

Install the developer tools first:

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Homebrew dependencies for building

brew install bison mingw-w64 pkgconf ccache
```bash

#### Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Build FineWine (standalone app)

```bash

# Build the app bundle

scripts/build-finewine.sh app
```bash

The resulting `FineWine.app` is produced under `finewine-app/build/`. Move it to `/Applications` to use it.

#### Build the patched Wine modules (for the Patcher)

```bash

# One-shot: dependencies, fetch, apply patches, configure, build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps
./scripts/build-wine.sh fetch
./scripts/build-wine.sh apply
./scripts/build-wine.sh configure
./scripts/build-wine.sh build
```bash

This builds the patched 64-bit Wine modules that the Patcher swaps into CrossOver.

#### Build the FineWine Patcher app

```bash
scripts/build-finewine.sh patcher
```bash

The resulting `FineWine Patcher.app` is produced under `patcher-app/build/`.

> [!TIP]
> Don't want to build? Use the pre-built releases instead. The Patcher app can perform steps 1–4 from a GUI with pre-built modules.

---

### Method 3: FineWine Patcher (Arknights: Endfield via CrossOver)

This path is specifically for running **Arknights: Endfield** through a patched copy of CrossOver 26.3.

#### Step 1: Install CrossOver 26.3

1. Purchase and download [CrossOver 26.3](https://www.codeweavers.com/crossover) from CodeWeavers.
2. Install it and activate your license.
3. Verify the version:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```bash

It must report `26.3`. The swapped Wine modules must match this exact ABI.

#### Step 2: Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 3: Install and run the FineWine Patcher

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip and move `FineWine Patcher.app` to `/Applications`.
3. Open it.

#### Step 4: Run Automated Setup

1. In the Patcher window, click **Automated Setup…**.
2. It will:
  - Create the patched copy at `/Applications/CrossOver_Endfield_Patch.app`;
  - Optionally install Apple's GPTK4 / D3DMetal 4 (you must download the GPTK DMG yourself from Apple);
  - Ask for the Gryphline installer, create the bottle in the patched app, and start the installer.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the stock CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

#### Step 5: Launch the game

Start the game from the Gryphline launcher in the **patched** app using **Launch with DirectX 11**.

---

## Dependency Installation

### FineWine Standalone

FineWine standalone is self-contained. It ships its own Wine runtime (Wine 12, FEX, DXMT, KosmicKrisp/MoltenVK, vkd3d/vkd3d-proton, WineD3D/DXVK/mtld3d). No external dependencies are required at runtime.

### FineWine Patcher

| Dependency | Purpose | How to install |
|---|---|---|
| CrossOver 26.3 | Base application to patch | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Rosetta 2 | Runs x86_64 Wine under translation | `softwareupdate --install-rosetta --agree-to-license` |
| Xcode Command Line Tools | Building from source | `xcode-select --install` |
| Homebrew | Build dependencies | [brew.sh](https://brew.sh) |
| GPTK4 *(optional)* | Upgrades D3DMetal backend (DXMT does not use it) | Download from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |

#### Optional: Installing GPTK4

GPTK4 is Apple's evaluation-only software. You must download it yourself; FineWine cannot redistribute it.

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Download **"Evaluation environment for Windows games 4.x"**.
3. Mount the DMG.
4. In the Patcher, use the optional **GPTK4 / D3DMetal** step, or run:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

> [!NOTE]
> GPTK4 requires macOS 27 and Metal 4. On macOS 26, stay on CrossOver's bundled D3DMetal 3.0. DXMT does not use GPTK4, so it is not needed for the DXMT path.

---

## Verification

After installation, verify that FineWine is working correctly.

### Verify FineWine Standalone

1. Open `FineWine.app` from `/Applications`.
2. Confirm the FineWine icon appears in the menu bar.
3. Click the menu bar icon and open the main window.
4. Click **Add New (+)** → **New Prefix** and create a prefix.
5. Right-click the prefix → **Run Installer…** and select a Windows installer.
6. Confirm the installed program appears in the prefix's list.
7. Start a program from the list or menu bar.
8. (Optional) Right-click a program → **Make Shortcut App** and confirm it appears in `~/Applications/FineWine`.

### Verify FineWine Patcher

1. Open `FineWine Patcher.app`.
2. Confirm `/Applications/CrossOver_Endfield_Patch.app` exists after patching.
3. Verify the patched app's bundle identifier:

```bash
defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier
```bash

It should report `com.codeweavers.CrossOvEF`.

4. Verify code signing:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

5. Open the patched CrossOver and confirm the **Arknights Endfield** bottle exists.
6. Launch the game from the Gryphline launcher in the patched app with **Launch with DirectX 11**.

---

## Troubleshooting

### "FineWine.app is damaged and can't be opened"

The app's code signature seal may be broken or macOS may have quarantined it.

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine /Applications/FineWine.app

# Right-click the app and choose Open, or use:

spctl --add --label "FineWine" /Applications/FineWine.app
```bash

If you rebuilt the app yourself, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/FineWine.app
codesign --verify --deep --strict /Applications/FineWine.app
```bash

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken.

1. Click **Cancel** (not *Move to Trash*).
2. Re-run the swap script, which re-seals the bundle:

```bash
./scripts/swap-into-crossover.sh
```bash

3. If you edited files inside the patched app by hand, re-seal it yourself:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### "CrossOver.app is version X, expected 26.3"

The patched Wine modules must match CrossOver 26.3 exactly. Install CrossOver 26.3 from CodeWeavers and do not use a different version.

### Clicking a bottle program opens the stock CrossOver

CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching stays bound to the stock app.

1. Quit both apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher from `CrossOver_Endfield_Patch.app`.

### Rosetta 2 not installed

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify it is installed:

```bash
pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto
```bash

### Game fails to launch or shows a white screen

Endfield defaults to Vulkan/Direct
