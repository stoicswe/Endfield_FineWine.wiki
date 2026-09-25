# Quick Start Guide

Welcome to the **Endfield_FineWine** quick start guide. This page will walk you through getting **Arknights: Endfield** running on an Apple Silicon Mac using a custom-patched CrossOver Wine. Follow the steps below — if you prefer a no-build approach, start with the **Patcher.app** method ([Method 1](#method-1-using-the-patcherapp-recommended)); otherwise, see [Method 2](#method-2-manual-build-and-installation) for the full build-from-source workflow.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Method 1: Using the Patcher.app (Recommended)](#method-1-using-the-patcherapp-recommended)
3. [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
  - [Dependencies](#dependencies)
  - [Cloning and Building](#cloning-and-building)
  - [Deploying into CrossOver](#deploying-into-crossover)
  - [Creating the Bottle and Installing the Game](#creating-the-bottle-and-installing-the-game)
  - [Running the Game](#running-the-game)
4. [Troubleshooting](#troubleshooting)
5. [See Also](#see-also)

---

## System Requirements

Before you begin, make sure your Mac meets these requirements:

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series: M1, M2, M3, M4, etc.). **Intel Macs are not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required (needed to run the x86_64 patched Wine). Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **Version 26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI). A licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | Required for building. Install with: `xcode-select --install` |
| **Homebrew** | Required for dependencies. Install from [brew.sh](https://brew.sh). |
| **Disk Space** | ~5 GB for the build tree. |
| **Build Time** | ~10 minutes on a 10-core M4; 1.5–2.5 hours on slower machines or CI runners. |

> ⚠️ **MacBook Air is NOT recommended** — it lacks active cooling and will thermal-throttle under sustained CPU load. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Method 1: Using the Patcher.app (Recommended)

If you want to avoid building from source, use the pre-built **FineWine Patcher.app**. This is the fastest path to get the game running.

### Step 1: Download the Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the latest **FineWine Patcher.app** for your macOS version.
3. Open the downloaded `.dmg` (or `.zip`) and drag the Patcher.app to your Applications folder.

### Step 2: Run the Patcher

1. Launch **FineWine Patcher.app** from your Applications folder.
2. The Patcher will:
  - Detect your installed CrossOver version (must be 26.3).
  - Apply the patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe) into a copy of CrossOver.
  - Re-seal the bundle with an ad-hoc signature.
  - Produce `/Applications/CrossOver_Endfield_Patch.app`.

### Step 3: Create the Game Bottle

1. Open **CrossOver_Endfield_Patch.app** (NOT the stock CrossOver app).
2. Click **Install a Windows Application** or use the bottle manager.
3. Create a new bottle with these settings:
  - **Name:** `Arknights Endfield`
  - **Windows version:** Windows 11 (64-bit)
  - **Graphics backend:** D3DMetal
  - **DLSS:** Enabled
  - **MSync:** Enabled

### Step 4: Install the Game

1. Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver, select the **Arknights Endfield** bottle and click **Install Application into Bottle**.
3. Run the downloaded `GRYPHLINK_<version>.exe` installer.
4. Keep the default install location.
5. Log in with your account and let the launcher download the game files.

### Step 5: Run the Game

1. In **CrossOver_Endfield_Patch.app**, select the **Arknights Endfield** bottle.
2. Double-click **GRYPHLINK** to launch the launcher.
3. From the launcher, use the dropdown next to the **Start** button and select **"Launch with DirectX 11"**.

> ⚠️ **Important:** The plain **Start** button uses the game's default Vulkan renderer, which is experimental and may not work. Always use **"Launch with DirectX 11"**.

---

## Method 2: Manual Build and Installation

For those who prefer full control over the build process, or who need to audit/modify the patches.

### Dependencies

Ensure all dependencies are installed before building:

| Dependency | Installation Command |
|---|---|
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/bin/bash -c "$(curl -fsSL https://brew.sh)"` |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **Build tools** | `brew install bison flex pkg-config meson mingw-w64` |
| **Runtime libs** | `brew install freetype gnutls molten-vk sdl2` |

> ⚠️ **Critical:** Homebrew's `bison` must be version ≥3.0 and ahead of macOS's system bison (2.3). Verify with `which bison` — it must NOT return `/usr/bin/bison`.

### Cloning and Building

```bash

# 1. Clone the repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2. Build the patched Wine (one-shot: deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or run the steps individually for better control:

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build under Rosetta
./scripts/build-wine.sh build      # Compile with make
```bash

### Deploying into CrossOver

Once the build completes, deploy the patched modules into a copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` to a staging folder.
2. Swaps in the 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 kernel backports)
3. Injects the `@loader_path/../../../lib64` rpath into ntdll.so.
4. Re-seals the bundle with an ad-hoc signature.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Creating the Bottle and Installing the Game

```bash
./scripts/create-bottle.sh
```bash

This creates the "Arknights Endfield" bottle with:
- Windows 11 64-bit
- D3DMetal graphics backend
- DLSS enabled
- MSync enabled

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver → **Arknights Endfield** → *Install Application into Bottle*.
3. Run the downloaded `GRYPHLINK_<version>.exe`.
4. Keep the default install location, log in, and let the launcher download the game.

### Running the Game

**Recommended: Via the Gryphline launcher**

1. Open **CrossOver_Endfield_Patch.app** (not stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Double-click **GRYPHLINK**.
4. Use the dropdown next to **Start** → **"Launch with DirectX 11"**.

**Alternative: Direct launch**

```bash
./scripts/launch-endfield.sh
```bash

Or manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. **Click Cancel** (not *Move to Trash*), then re-run:

```bash
./scripts/swap-into-crossover.sh
```bash

If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### White / blank screen after a game update

A game update may have reset the renderer to **Vulkan or DirectX 12**, neither of which works well under CrossOver 26.3.

**Fix:** Run the game in **DirectX 11** mode:
- Use the launcher's **"Launch with DirectX 11"** option, or
- Launch with `-force-d3d11`

### ACE "driver error 13"

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify:
- You launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver.
- The swap paths are correct and the modules were actually replaced.

### `unityplayer.dll` "missing or corrupt" (error 1114)

A DLL-init failure, usually from:
- Overwriting graphics DLLs with GPTK copies (don't do this).
- Launching `Endfield.exe` directly without the launcher's working directory.

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

Leave **High Resolution Mode** off in the bottle's Advanced Settings.

### Two copies of the game running

Direct launches and launcher launches can fight over the same files. Quit both and start only one.

### Performance on 16 GB Macs

If your Mac has only 16 GB of unified memory, you may experience freezes with sound still playing. This is a memory-pressure issue. Force-quit, free memory by closing other apps, and relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed guidance.

### Need more help?

For deeper troubleshooting, see the [troubleshooting.md](troubleshooting.md) page. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in the installation guide.

---

## See Also

| Guide | Description |
|---|---|
| [installation.md](installation.md) | Full installation guide with manual deployment details |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4 upgrade, and rendering guidance |
| [troubleshooting.md](troubleshooting.md) | Common failures and their fixes |
| [13-working-solution.md](13-working-solution.md) | The engineering story of how the fix was found |
| [performance.md](performance.md) | Hardware specs and real-world performance targets |
