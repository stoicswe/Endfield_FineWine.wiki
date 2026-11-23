# Endfield_FineWine Installation Guide

Complete installation documentation for running **Arknights: Endfield** on Apple Silicon Macs using FineWine.

---

## 📋 Table of Contents

- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Installation Methods](#installation-methods)
  - [Method 1: FineWine Standalone (Recommended)](#method-1-finewine-standalone-recommended)
  - [Method 2: FineWine Patcher for CrossOver](#method-2-finewine-patcher-for-crossover)
  - [Method 3: Building from Source](#method-3-building-from-source)
  - [Method 4: Steam Integration via NotProton](#method-4-steam-integration-via-notproton)
- [Post-Installation Setup](#post-installation-setup)
- [Verification Steps](#verification-steps)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## 🎯 Overview

Endfield_FineWine provides two ways to run **Arknights: Endfield** on Apple Silicon Macs:

| Component | Description | Requires CrossOver | Requires Rosetta 2 |
|-----------|-------------|-------------------|-------------------|
| **FineWine (Standalone)** | Menu bar app with built-in Wine runtime (ARM64 Wine + FEX for x64) | ❌ No | ❌ No |
| **FineWine Patcher** | Patches your licensed CrossOver 26.3 for Endfield compatibility | ✅ Yes | ✅ Yes |

**Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
**Releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

---

## 💻 System Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, M4 series)
- **16 GB RAM minimum** (24 GB+ recommended for optimal performance)
- **Active cooling recommended** (MacBook Pro, Mac Studio, Mac mini) — *MacBook Air not recommended due to thermal throttling*

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | macOS 26+ for FineWine Standalone |
| **Rosetta 2** | Required for Patcher method | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 exactly (licensed) | Only for FineWine Patcher method |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest (ARM64) | [brew.sh](https://brew.sh) |

### Game Requirements

- Licensed copy of **Arknights: Endfield**
- Gryphline launcher (downloaded from [endfield.gryphline.com](https://endfield.gryphline.com))

---

## 📦 Installation Methods

### Method 1: FineWine Standalone (Recommended)

**Best for:** Users who want a self-contained solution without CrossOver.

#### Prerequisites

- macOS 26 (Tahoe) or newer
- No CrossOver license needed
- No Rosetta 2 needed

#### Steps

1. **Download the latest release**
   ```bash

# Visit the releases page and download FineWine-<version>.zip

# https://github.com/stoicswe/Endfield_FineWine/releases

```bash

2. **Install the app**
   ```bash

# Unzip and move to Applications

   unzip FineWine-*.zip
   mv FineWine.app /Applications/
```text

3. **Launch FineWine**
  - Open `FineWine.app` from `/Applications`
  - FineWine appears in the menu bar (wine glass icon)
  - Click the menu bar icon → **Open Manager**

4. **Create a Wine prefix**
  - In the Manager window: **New Prefix**
  - Choose profile: **Arknights: Endfield** (or Standard)
  - Name your prefix (e.g., "Endfield")

5. **Install the game**
  - Right-click your prefix → **Run Installer…**
  - Select the downloaded Gryphline launcher installer (`GRYPHLINK_*.exe`)
  - Complete the launcher installation
  - Launch the game from the launcher within FineWine

6. **Create a shortcut (optional)**
  - Right-click the installed game in the prefix → **Make Shortcut App**
  - Creates a macOS app in `~/Applications/FineWine/` for Dock/Launchpad access

#### Import Existing CrossOver Bottle

If you already have Endfield installed in CrossOver:
- In FineWine Manager: **Import CrossOver Bottle…**
- Select your CrossOver bottle
- FineWine creates a new prefix from a copy (original unchanged)

---

### Method 2: FineWine Patcher for CrossOver

**Best for:** Users with a licensed CrossOver 26.3 who want to patch their existing installation.

#### Prerequisites

- **CrossOver 26.3** (licensed) installed from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Rosetta 2** installed
- macOS 15 (Sequoia) or newer

#### Quick Start (Automated Setup)

1. **Install prerequisites**
   ```bash

# Install Rosetta 2

   softwareupdate --install-rosetta --agree-to-license
   
# Install CrossOver 26.3 from CodeWeavers website

```bash

2. **Download FineWine Patcher**
   ```bash

# Download from releases page

# https://github.com/stoicswe/Endfield_FineWine/releases

# Look for FineWine-Patcher-<version>.zip

```html

3. **Run Automated Setup**
  - Open `FineWine Patcher.app`
  - Click **Automated Setup…**
  - The wizard will:
    - Create patched CrossOver copy at `/Applications/CrossOver_Endfield_Patch.app`
    - Optionally install GPTK4/D3DMetal 4 (mount Apple's DMG when prompted)
    - Create the "Arknights Endfield" bottle
    - Launch the Gryphline installer

4. **Launch the game**
  - Open `CrossOver_Endfield_Patch.app`
  - Select the **Arknights Endfield** bottle
  - Click **Start** → Choose **Launch with DirectX 11** from dropdown

#### Manual Setup (Advanced)

If you prefer manual control:

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh

# 4. Launch patched CrossOver

open /Applications/CrossOver_Endfield_Patch.app
```python

> ⚠️ **Important:** Create the bottle **after** patching CrossOver. CrossOver stamps launchers with the creating app's bundle ID. Bottles created in stock CrossOver will open the stock app.

---

### Method 3: Building from Source

**Best for:** Developers, contributors, or users who want to customize the build.

#### Prerequisites

```bash

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git

# Ensure bison 3.0+ is first in PATH

echo 'export PATH="$(brew --prefix bison)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```bash

#### Build Steps

```bash

# Clone repository

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# Full build (20-60 minutes)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build
./scripts/build-wine.sh build      # Compile (make -j)
```bash

#### Deploy to CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# With GPTK4 (mount GPTK DMG first)

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Manual Module Swap (Audit-Friendly)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath and sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

---

### Method 4: Steam Integration via NotProton

**Best for:** Users who want to launch Endfield through Steam.

#### Prerequisites

- Steam for macOS installed
- NotProton installed ([github.com/NotProtonNot/NotProton](https://github.com/NotProtonNot/NotProton))
- FineWine-patched CrossOver already built (Method 2 or 3)

#### Register FineWine with NotProton

```bash

# From repository root

./scripts/notproton-register.sh

# Custom options

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"
```yaml

#### Configure Steam

1. **Restart Steam** completely (⌘Q → relaunch)
2. **Set compatibility tool:**
  - Right-click Arknights: Endfield in Steam Library → **Properties**
  - **Compatibility** tab → Check **Force the use of a specific Steam Play compatibility tool**
  - Select **CrossOver 26.3 - Endfield FineWine - Rosetta**
3. **Set launch options:**
  - **General** tab → **Launch Options**
  - Enter **only**: `-force-d3d11`
  - ⚠️ Do NOT add `%command%` or environment variables
4. **Launch** from Steam

#### Unregister

```bash
./scripts/notproton-register.sh --unregister
```bash

---

## 🔧 Post-Installation Setup

### Graphics Configuration

For optimal performance, configure the graphics backend:

| Backend | Launch Flag | Best For |
|---------|-------------|----------|
| **DXMT** (Recommended) | `-force-d3d11` | Best performance, lowest memory |
| **D3DMetal** | `-force-d3d11` | Good compatibility |
| **Vulkan** | `-force-vulkan` | Alternative, uses MoltenVK |

**In CrossOver bottle settings:**
- Advanced Settings → Graphics → **DXMT**
- Enable **MSync**
- For DLSS: Enable **DLSS (MetalFX)** (requires DXMT with NGX fix)

### GPTK4 Installation (Optional but Recommended)

For best performance (120 FPS, ~50% less RAM):

1. Download **Game Porting Toolkit 4** from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG ("Evaluation environment for Windows games 4.x")
3. Run with GPTK_DIR:
   ```bash
   GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
4. Or use FineWine Patcher's **GPTK4 / D3DMetal** step in Automated Setup

---

## ✅ Verification Steps

### 1. Verify Installation

**FineWine Standalone:**
```bash

# Check app is in Applications

ls -la /Applications/FineWine.app

# Launch from Terminal to see logs

/Applications/FineWine.app/Contents/MacOS/FineWine
```bash

**FineWine Patcher:**
```bash

# Verify patched app exists

ls -la /Applications/CrossOver_Endfield_Patch.app

# Verify modules are patched

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```javascript

### 2. Test Game Launch

1. Open the patched CrossOver or FineWine Manager
2. Start the Gryphline launcher
3. Log in and let the game download
4. Click **Launch with DirectX 11**
5. Verify you reach the login screen and can enter the game world

### 3. Performance Baseline

On M4 Pro (24 GB), expect:
- **120 FPS** on Max settings with DXMT + `-force-d3d11`
- **8-12 GB RAM** usage
- **~90°C** under sustained load (normal for Apple Silicon)

On 16 GB Macs:
- **45-60 FPS** on Medium/Low settings
- Monitor swap pressure: `sysctl vm.swapusage`

---

## 🛠 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| **Game opens stock CrossOver instead of patched** | Delete `~/Applications/CrossOver/` launchers, recreate from patched app |
| **White/black screen on launch** | Ensure **Launch with DirectX 11** is selected; game defaults to DX12 which fails |
| **Launcher window closes immediately** | Launch via Terminal: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **ACE "driver error 13"** | Verify patched modules are loaded; check you're using the patched CrossOver copy |
| **DLSS causes black screen** | Use **TAAU** or **AMD FSR3** instead (CrossOver 26.3 DXMT 0.80 has NGX bug) |
| **Out of memory on 16 GB Mac** | Close background apps; lower Texture Quality; see [16 GB Guide](docs/14-performance-on-16gb-macs.md) |

### Debug Logging

```bash

# Light debug (playable)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom wine debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Capture Failure Logs

```bash

# Automated capture script

./scripts/01-capture-failure.sh

# Manual capture with specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/
