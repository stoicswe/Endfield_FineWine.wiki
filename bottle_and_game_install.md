# Endfield_FineWine Installation Documentation

**Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine**

---

## 📋 Table of Contents

- [System Requirements](#-system-requirements)
- [Installation Methods Overview](#-installation-methods-overview)
- [Method 1: FineWine Patcher.app (Recommended)](#-method-1-finewine-patcherapp-recommended)
- [Method 2: Manual Build & Installation](#-method-2-manual-build--installation)
- [Method 3: Using Pre-built Release Artifacts](#-method-3-using-pre-built-release-artifacts)
- [Post-Installation Setup](#-post-installation-setup)
- [Verification Steps](#-verification-steps)
- [Troubleshooting](#-troubleshooting)
- [Related Documentation](#-related-documentation)

---

## 🖥️ System Requirements

### Hardware

| Requirement | Specification |
|-------------|---------------|
| **Architecture** | Apple Silicon (M-series: M1, M2, M3, M4, Pro/Max/Ultra) |
| **Memory** | 16 GB minimum (24 GB+ recommended for comfortable gameplay) |
| **Storage** | ~15 GB free space (5 GB build + 8 GB game + overhead) |

### Software

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 & 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** exactly | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Game** | Arknights: Endfield | Licensed copy via Gryphline launcher |

### Optional (for Enhanced Graphics)

| Component | Purpose |
|-----------|---------|
| **Game Porting Toolkit 4 (GPTK4)** | D3DMetal 4.0 (Metal 4, DLSS/MetalFX frame gen) — macOS 27+ only |

---

## 📦 Installation Methods Overview

| Method | Difficulty | Time | Best For |
|--------|------------|------|----------|
| **FineWine Patcher.app** | ⭐ Easy | 5 min | Most users; no CLI experience needed |
| **Manual Build & Install** | ⭐⭐⭐ Advanced | 30–60 min | Developers; auditing; customization |
| **Pre-built Release** | ⭐ Easy | 10 min | Quick start if artifacts available |

> **⚠️ Important**: This project **does not** redistribute CrossOver, Wine, GPTK, or the game. You must own licensed copies of each.

---

## 🎯 Method 1: FineWine Patcher.app (Recommended)

The easiest way — a GUI application that patches your CrossOver installation automatically.

### Prerequisites

- CrossOver 26.3 installed in `/Applications/CrossOver.app`
- Downloaded FineWine Patcher.app from [Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

### Steps

1. **Download the latest Patcher**
   ```bash

# Or download manually from GitHub Releases page

   open https://github.com/stoicswe/Endfield_FineWine/releases/latest
```bash

2. **Run FineWine Patcher.app**
  - Open the downloaded `FineWine Patcher.app`
  - It will detect your CrossOver 26.3 installation
  - Click **"Patch CrossOver"** — this creates `/Applications/CrossOver_Endfield_Patch.app`

3. **(Optional) Add GPTK4 for Better Performance**
  - Download GPTK4 from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
  - Mount the DMG
  - In Patcher: enable **"Integrate GPTK4"** and point to the mounted volume
  - Click **"Patch CrossOver"** again

4. **Launch the Patched CrossOver**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

---

## 🔧 Method 2: Manual Build & Installation

For users who want full control, auditability, or need to customize patches.

### 2.1 Install Dependencies

```bash

# Install Rosetta 2 (required for x86_64 Wine build)

softwareupdate --install-rosetta --agree-to-license

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install build dependencies

brew install bison mingw-w64 meson pkg-config git make flex

# Ensure Homebrew bison is first on PATH (macOS ships 2.3, need ≥3.0)

echo 'export PATH="/opt/homebrew/opt/bison/bin:$PATH"' >> ~/.zprofile
source ~/.zprofile
```bash

### 2.2 Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 2.3 Build Patched Wine (One Command)

```bash

# Full build: deps → fetch source → apply patches → configure → build (~20–60 min)

./scripts/build-wine.sh all
```bash

**Or step-by-step for debugging:**

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # Configure 64-bit-only build under Rosetta
./scripts/build-wine.sh build      # Compile (make -j)
```bash

> **Note**: Build produces a **minimal 64-bit-only Wine** (no fonts/TLS/graphics libs) — we only swap 3 core modules into CrossOver.

### 2.4 Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh
```javascript

**What this does:**
1. Copies `/Applications/CrossOver.app` → staging area
2. Swaps 3 patched modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta signal fixes + QPC timing)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (17 kernel function backports)
3. Adds required rpath to `ntdll.so` for D3DMetal loading
4. Re-seals bundle with ad-hoc signature (preserves CodeWeavers entitlements)
5. Moves to `/Applications/CrossOver_Endfield_Patch.app`

**With GPTK4 (optional):**
```bash
GPTK_DIR="/Volumes/<GPTK4-volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### 2.5 Manual Deployment (Audit-Friendly)

```bash

# 1. Copy CrossOver 26.3 (keep original intact)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Backup & swap the 3 modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix ntdll.so rpath (critical for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal outer bundle (CRITICAL — do NOT just strip signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

> **Why re-seal instead of strip?** On macOS 26+, a stripped bundle with `com.apple.provenance` gets SIGKILL'd on every binary. Re-sealing preserves nested CodeWeavers signatures and entitlements. See [05-swapping-into-crossover.md](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

## 📥 Method 3: Using Pre-built Release Artifacts

If pre-built patched modules or Patcher.app are available on the [Releases page](https://github.com/stoicswe/Endfield_FineWine/releases):

1. Download the latest release assets
2. Follow the included `INSTALL.txt` or use the Patcher.app
3. Skip to [Post-Installation Setup](#-post-installation-setup)

---

## 🎮 Post-Installation Setup

### 1. Create the Game Bottle

```bash

# Automated (sets Windows 11, D3DMetal, DLSS, MSync)

./scripts/create-bottle.sh
```bash

**Or manually in CrossOver_Endfield_Patch.app:**
- Create new bottle: **Windows 11 64-bit**, name: `Arknights Endfield`
- Advanced Settings → Graphics: **D3DMetal**
- Enable: **DLSS (MetalFX)** + **MSync**
- Disable: **High Resolution Mode** (causes white screen)

### 2. Install Gryphline Launcher

1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In CrossOver_Endfield_Patch.app → Bottle `Arknights Endfield` → **Install Application**
3. Select downloaded `GRYPHLINK_<version>.exe`
4. Keep default install location
5. Launch launcher, log in, let it download the game

### 3. Register Launcher Shortcuts (if missing)

```bash

# If GRYPHLINK doesn't appear in bottle programs list:

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```text

---

## 🚀 Running the Game

### ⚠️ Critical: Use DirectX 11 Mode

Endfield **defaults to Vulkan/DX12** which **white-screens** under CrossOver 26.3. You **must** run in DirectX 11.

#### Option A: Via Gryphline Launcher (Recommended)

1. Open **CrossOver_Endfield_Patch.app** (NOT stock CrossOver)
2. Select bottle `Arknights Endfield`
3. Double-click **GRYPHLINK**
4. In launcher: **dropdown next to Start button → "Launch with DirectX 11"**

#### Option B: Direct Launch Script

```bash

# Handles wineserver cleanup, graphics args, debug logging

./scripts/launch-endfield.sh

# With debug logging:

DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (lightweight)
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log (heavy)
```bash

#### Option C: Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## ✅ Verification Steps

### 1. Verify Patched CrossOver Signature

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Should output: "valid on disk" / "satisfies its Designated Requirement"

```bash

### 2. Verify Patched Modules Load

```bash

# Launch with process logging

CX_LOG=/tmp/cx.log /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --debugmsg +process --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Check for D3DMetal backend selection

grep "set_graphics_backend" /tmp/cx.log

# Should show: "using d3dmetal as the graphics backend"

```text

### 3. Verify Game Reaches Login

- Game window opens → shows Gryphline login screen → **SUCCESS**
- If white screen: verify `-force-d3d11` is being used
- If "damaged app" dialog: re-run `swap-into-crossover.sh`

### 4. Quick Health Check

```bash

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep -E "CX_GRAPHICS_BACKEND|D3DM_ENABLE_METALFX|WINEMSYNC"

# Expected:

# CX_GRAPHICS_BACKEND=d3dmetal

# D3DM_ENABLE_METALFX=1

# WINEMSYNC=1

```text

---

## 🛠️ Troubleshooting

### Setup & Deployment Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| `"CrossOver.app is version X, expected 26.3"` | Wine ABI mismatch | Install **CrossOver 26.3** exactly |
| `"CrossOver_Endfield_Patch is damaged"` (repeated) | Broken code signature seal | Click **Cancel**, re-run `./scripts/swap-into-crossover.sh` |
| `ACE "driver error 13"` returns | Patched modules not loading | Verify swap paths; ensure launching **patched** app |
| GRYPHLINK not listed in bottle | Shortcuts not registered | Run `cxmenu --bottle "Arknights Endfield" --install` |
| Binaries killed (exit 137) | Bundle seal broken after edit | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |

### Graphics Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to Vulkan/DX12 after update | Use **Launch with DirectX 11** in launcher dropdown |
| `unityplayer.dll` error 1114 | Swapped D
