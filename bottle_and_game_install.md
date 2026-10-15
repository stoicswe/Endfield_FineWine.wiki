# Endfield_FineWine — Installation Guide

> **Run Arknights: Endfield on Apple Silicon macOS** through a custom-patched CrossOver Wine.
> This guide covers building the patched Wine, deploying it into CrossOver, creating the game bottle, installing the game, and launching it.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Installation Methods](#installation-methods)
  - [Method 1: Using the Patcher.app (Recommended)](#method-1-using-the-patcherapp-recommended)
  - [Method 2: Manual Build and Installation](#method-2-manual-build-and-installation)
4. [Verification Steps](#verification-steps)
5. [Troubleshooting](#troubleshooting)
6. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M3 Pro / M4 Max |
| **macOS** | 15 (Sequoia) | 27.0 (Tahoe) or newer |
| **Rosetta 2** | Required | — |
| **CrossOver** | 26.3 (licensed) | 26.3 |
| **Xcode CLT** | Required | — |
| **Homebrew** | Required | — |
| **Disk Space** | 5 GB (build tree) | 10 GB+ |
| **RAM** | 16 GB | 24 GB+ |

> ⚠️ **Intel Macs are NOT supported.** MacBook Air models are **OFF-LIMITS** due to lack of active cooling.

---

## Prerequisites

### 1. Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2. Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### 3. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 4. Install CrossOver 26.3

Download from [CodeWeavers](https://www.codeweavers.com/crossover) and install. You need a valid license.

---

## Installation Methods

### Method 1: Using the Patcher.app (Recommended)

The easiest way to get started is using the pre-built **FineWine Patcher.app**.

#### Steps:

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

2. **Extract the archive** and open `FineWine Patcher.app`.

3. **Follow the on-screen instructions**:
  - Select your installed `CrossOver.app` (must be version 26.3).
  - Optionally, mount the GPTK4 DMG if you want the D3DMetal upgrade.
  - Click **Patch** to create `CrossOver_Endfield_Patch.app`.

4. **Drop the launcher alias** (`Arknights.Endfield.app.zip`) next to the patched app.

5. **Run the game** by double-clicking `Arknights Endfield.app`.

> 📝 The Patcher.app also installs **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first.

---

### Method 2: Manual Build and Installation

#### Step 1: Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Step 2: Build the Patched Wine

```bash
./scripts/build-wine.sh all
```bash

This single command will:
- Install Homebrew dependencies
- Fetch CrossOver 26.3 Wine source
- Apply all patches
- Configure and build a 64-bit-only Wine

> 🕐 Build time: ~20–60 minutes on a modern Mac.

#### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This will:
- Copy `/Applications/CrossOver.app` to `/Applications/CrossOver_Endfield_Patch.app`
- Swap in the patched Wine modules
- Re-seal the bundle with an ad-hoc signature
- Create a double-clickable `Arknights Endfield.app` launcher

#### Step 4: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle named `Arknights Endfield` with D3DMetal + DLSS + MSync enabled.

#### Step 5: Install the Game

1. Open `CrossOver_Endfield_Patch.app`.
2. In the `Arknights Endfield` bottle, install the Gryphline launcher:
  - Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
  - Use CrossOver → **Install Application into Bottle** → select the `GRYPHLINK_<version>.exe`.
3. Log in and let the launcher download the game.

#### Step 6: Run the Game

**Double-click `Arknights Endfield.app`** (created next to the patched CrossOver app).

Or launch directly:

```bash
./scripts/launch-endfield.sh
```bash

---

## Verification Steps

After installation, verify everything is working:

### 1. Check the Patched App Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "✅ Patched app verifies"
```bash

### 2. Confirm the Bottle Backend

```bash
grep "CX_GRAPHICS_BACKEND" "$HOME/Library/Application Support/Crossover/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Expected output:
```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
```bash

### 3. Launch the Game and Check Logs

```bash
DEBUG=light ./scripts/launch-endfield.sh
```javascript

Look for:
- `using d3dmetal as the graphics backend`
- No `unimplemented function` errors
- The game reaching the login screen

---

## Troubleshooting

### "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install CrossOver 26.3.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

Click **Cancel** (not *Move to Trash*), then re-run:

```bash
./scripts/swap-into-crossover.sh
```bash

If you edited files by hand, re-seal:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### White / Blank Screen

The game likely reset to Vulkan or DirectX 12. **Fix: run in DirectX 11 mode.**

- Use the launcher's **Launch with DirectX 11** (dropdown next to Start), or
- Launch with `-force-d3d11`:

```bash
./scripts/launch-endfield.sh
```bash

### Black Screen with NVIDIA DLSS Enabled

**Do NOT enable NVIDIA DLSS** under DXMT — it causes a black screen. Use **TAAU** or **AMD FSR3** instead.

### The Gryphline Launcher Crashes

The launcher's Chromium renderer (`QtWebEngineProcess.exe`) crashes when started from the CrossOver GUI's Start button. Use the **direct wine path** instead:

- Double-click `Arknights Endfield.app` (created next to the patched app), or
- Use `scripts/launch-endfield.sh` to start the game directly.

### ACE "Driver Error 13" Returns

Verify the swap paths and that you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver.

### Game Stopped Launching After an Update

If the log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`, the game updated its ACE driver. See [docs/14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md) for details.

Capture a failure log:

```bash
WINEDEBUG=+ntoskrnl,+module,+loaddll scripts/01-capture-failure.sh
```bash

### Memory-Pressure Freeze (16 GB Macs)

On 16 GB Macs, the game may freeze with sound still playing after teleporting to large areas. See [docs/14-performance-on-16gb-macs.md](docs/project-information/14-performance-on-16gb-macs.md) for workarounds.

### Leftover Wine Processes

If the launcher crashes and leaves processes behind:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Quick Start](../README.md) | High-level overview and quick start |
| [Technical Architecture](docs/project-information/technical.md) | Deep dive into the patches and how they work |
| [Graphics & Performance](docs/project-information/graphics-performance.md) | Backend selection, GPTK4, and performance tuning |
| [Performance on 16 GB Macs](docs/project-information/14-performance-on-16gb-macs.md) | Memory-constrained Mac optimization |
| [Troubleshooting](docs/project-information/troubleshooting.md) | Common failures and fixes |
| [ACE-CORE Regression](docs/project-information/14-ace-core-regression.md) | Late-2026 ACE driver changes |
| [Launcher Crash Investigation](docs/project-information/15-launcher-qtwebengine-crash.md) | Gryphline launcher Chromium crash |
| [Patch Inventory](patches/README.md) | Full list of Wine patches and licensing |
| [Scripts Reference](scripts/README.md) | All build/swap/launch scripts |
| [Patcher App](patcher-app/README.md) | FineWine Patcher.app GUI documentation |

---

## License

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches:** LGPL-2.1-or-later (Wine's license)
- **dw-proton patches:** Retain upstream authors' rights

See [patches/README.md](patches/README.md) for details.
