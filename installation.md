# Endfield_FineWine Installation Documentation

## 📋 Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. This project provides the necessary compatibility edits to bring the game to near-native macOS gaming experience, supporting the anti-cheat system and graphics translation.

> ⚠️ **Important:** This is compatibility work (similar to Valve's Proton on Linux). You must own a licensed copy of the game. Running in unsupported configurations may violate Terms of Service.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## 🖥️ System Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, or M4 series)
- **Intel-based Macs are NOT supported**

### macOS

- **macOS 15 (Sequoia) or newer** recommended
- Tested on macOS 27.0 and macOS 26.5

### Additional Requirements

- **Rosetta 2** must be installed:
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Licensed CrossOver 26.3** from [CodeWeavers](https://www.codeweavers.com/crossover)
- **Xcode Command Line Tools:**
  ```bash
  xcode-select --install
```bash
- **Homebrew** package manager: [brew.sh](https://brew.sh)

### Disk & Time

- **~5 GB** for the build tree
- **Build time:** ~20–60 minutes (varies by hardware)
- **Game:** Licensed Arknights: Endfield

---

## 📦 Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The FineWine Patcher provides a graphical interface for the entire setup process.

1. **Download the Patcher:**
  - Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest `FineWine Patcher.app`

2. **Run the Patcher:**
  - Open `FineWine Patcher.app`
  - The patcher will guide you through:
    - Creating a patched CrossOver copy
    - Optional GPTK4/D3DMetal 4 installation
    - Bottle creation
    - Game installation via Gryphline launcher

3. **Launch the Game:**
  - Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`)
  - Start the game from the Gryphline launcher
  - Select "Launch with DirectX 11" from the dropdown

### Method 2: Manual Build and Installation

For full control or automation:

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine
./scripts/build-wine.sh build      # Build Wine

# 3. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle

./scripts/create-bottle.sh

# 5. Open the patched app and launch

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Method 3: NotProton + Steam Integration

If using Steam:

```bash

# Register FineWine in NotProton

./scripts/notproton-register.sh

# Then in Steam:

# 1. Right-click Arknights: Endfield → Properties → Compatibility

# 2. Force compatibility tool: "CrossOver 26.3 - Endfield FineWine - Rosetta"

# 3. Set launch options: -force-d3d11

# 4. Launch the game

```bash

---

## 🔧 Dependency Installation

### Homebrew Packages

```bash

# Core build dependencies

brew install bison flex mingw-w64 pkg-config git make

# Graphics and runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies (may be needed)

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

### Verifying Dependencies

```bash

# Check Rosetta 2

softwareupdate --list-rosetta

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Check macOS version

sw_vers
```bash

---

## 🛠️ Step-by-Step Setup Guide

### Step 1: Build Patched Wine

```bash
cd Endfield_FineWine

# Build with UI (default)

./scripts/build-wine.sh all

# Or without UI for CI/piping

NO_UI=1 ./scripts/build-wine.sh all
```python

**Build output:** Live dashboard showing step checklist, progress bars, and logs.
**Logs:** Full output written to `build/*.log`

### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Re-seals the bundle with ad-hoc signature
- Moves to `/Applications/CrossOver_Endfield_Patch.app`

### Step 3: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

**Bottle configuration options:**
- **Backend:** D3DMetal (default), DXMT, or DXVK
- **DLSS:** TAAU or FSR3 (stock DXMT), DLSS via MetalFX (with NGX fix)
- **MSync:** On (recommended) or Off
- **GPTK4:** Optional upgrade for best performance

### Step 4: Install the Game

1. **Download Gryphline launcher** from [endfield.gryphline.com](https://endfield.gryphline.com)
2. **In CrossOver:**
  - Navigate to the `Arknights Endfield` bottle
  - Select *Install Application into Bottle*
  - Point to the Gryphline installer
  - Log in and let the launcher download the game

### Step 5: Run the Game

**Primary method (recommended):**
- Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`)
- Click the `Start` button next to `Arknights Endfield`
- Select **Launch with DirectX 11** from the dropdown

**Alternative direct launch:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**Debug logging:**
```bash

# Light logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log

DEBUG=1 ./scripts/launch-endfield.sh
```yaml

---

## 📊 Graphics Backend Configuration

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with NGX fix |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended with GPTK4 |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter |

### DLSS Compatibility

- **Stock CrossOver 26.3 / DXMT 0.80:** Use TAAU or FSR3 (DLSS broken)
- **DXMT with NGX fix:** DLSS upscaling works through MetalFX
- Enable DLSS in game settings with `DXMT_ENABLE_NVEXT=1`

---

## 🔍 Verification Steps

### Post-Installation Checklist

1. **Launch the game** from the patched CrossOver app
2. **Verify graphics backend:**
  - Check console output for `using d3dmetal as the graphics backend` or `using dxmt as the graphics backend`
3. **Check ACE anti-cheat:**
  - Should pass without "driver error 13"
  - `ACE-Service64.exe` should initialize
4. **Check memory usage:**
  - On 16 GB Macs: expect 7–12 GB RAM usage
  - On M4 Pro (24 GB): expect 8–12 GB RAM usage
5. **Frame rate check:**
  - M4 Pro: ~120 FPS on Max settings
  - M3 base: ~45–60 FPS

### Successful Launch Indicators

- Game reaches the login screen
- ACE anti-cheat passes initialization
- Graphics render through D3DMetal or DXMT
- No stack overflow errors from `EndfieldBase.dll`

---

## 🛠️ Troubleshooting Common Issues

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Fix:** Re-seal the bundle:
```bash
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Black screen or game crashes on start

1. **Verify launch options contain `-force-d3d11`** (DirectX 12 not supported)
2. **Check debug log:**
   ```bash
   ~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/finewine-run.log
```bash
3. **Kill leftover Wine processes:**
   ```bash
   pkill -9 wineserver || true
   pkill -9 Endfield.exe || true
```bash
4. **Verify patched modules:**
   ```bash
   ./scripts/notproton-register.sh
```bash

### Game stopped launching after update

**Fix:** Re-select DirectX 11:
- Use launcher's "Launch with DirectX 11" dropdown
- Or launch with `-force-d3d11` flag

### White screen after game update

**Cause:** Game reset renderer to DirectX 12

**Fix:** Force DirectX 11 via launcher or `-force-d3d11` flag

### DLSS turns scene black

**Fix:** Use TAAU or FSR3 with stock DXMT 0.80
- Or use DXMT with NGX fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)

### Memory-pressure freeze on 16 GB Macs

**Signs:** Swap climbing past 6 GB, free memory near zero, picture freezes while sound keeps playing

**Fix:**
- Force-quit Endfield.exe (progress saved server-side)
- Relaunch with closed background apps
- Lower graphics settings (Texture Quality to Medium or Low)

---

## 📚 Related Documentation

- **[installation.md](installation.md)** — Full requirements, building, deployment, and launch steps
- **[graphics-performance.md](graphics-performance.md)** — Backend selection, GPTK4 upgrade, performance measurements
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Mac behavior and settings
- **[notproton.md](notproton.md)** — Running via Steam with NotProton
- **[13-working-solution.md](13-working-solution.md)** — The complete engineering write-up of how the fix was found

---

## 🐛 Known Issues & Limitations

### Performance

- **MacBook Air: OFF-LIMITS** — no active cooling, expects ~90°C thermals
- **Unified memory pressure** — GPU VRAM shares pool with system RAM
- **Rosetta 2 JIT overhead** — CPU single-core strength is primary bottleneck

### Graphics

- **DXMT 0.80 DLSS bug** — requires NGX fix or TAAU/FSR3
- **Game updates may reset renderer** to DX12 (white screen)
- **Vulkan works** through patched MoltenVK, but may have shader cache issues

### Anti-Cheat

- **ACE may report harmless errors** — `KeBugCheckEx
