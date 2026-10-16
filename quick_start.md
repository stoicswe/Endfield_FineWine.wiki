# Quick Start - Endfield_FineWine

## Overview

This guide provides a comprehensive walkthrough for getting **Arknights: Endfield** running on Apple Silicon macOS through a custom-patched CrossOver Wine. This project solves compatibility issues that previously made the game unplayable on macOS, including VMProtect/TenProtect anti-tamper protection, ACE anti-cheat, and graphics translation.

## Prerequisites

### System Requirements

| Requirement | Minimum | Recommended |
|-------------|----------|-------------|
| **Mac** | Apple Silicon (M-series) | M4 Pro/Max (24 GB+) |
| **macOS** | 15 (Sequoia) or newer | 27.0 (tested) |
| **Rosetta 2** | Required | Pre-installed |
| **CrossOver** | 26.3 (licensed) | 26.3 (tested) |
| **Xcode CLT** | Installed | N/A |
| **Homebrew** | Available | N/A |

### Installation Steps

#### Step 1: Install Rosetta 2 (if not already installed)

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

#### Step 2: Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

#### Step 3: Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

#### Step 4: Install Dependencies

```bash

# Core dependencies for building Wine

brew install bison gnutls mingw-w64 meson pkg-config

# Additional dependencies

brew install freetype sdl2 molten-vk
```yaml

## Quick Start Options

### Option 1: Using the Patcher App (Recommended)

The easiest approach is to use the **FineWine Patcher.app** which automates the entire setup process.

#### Installation via Patcher

1. **Download the Patcher**
  - Visit the releases page: https://github.com/stoicswe/Endfield_FineWine/releases
  - Download the latest release (e.g., `FineWine_Patcher.app.zip`)

2. **Mount GPTK4 DMG (Optional but Recommended)**
  - Download Apple's Game Porting Toolkit 4 from: https://developer.apple.com/games/game-porting-toolkit/
  - Mount the DMG containing `redist/lib/external/`

3. **Run the Patcher**
  - Open `FineWine Patcher.app`
  - Follow the on-screen instructions to:
    - Mount GPTK4 DMG (if desired)
    - Build and deploy the patched Wine
    - Create the CrossOver_Endfield_Patch.app bundle

4. **Launch the Game**
  - Open `/Applications/CrossOver_Endfield_Patch.app`
  - Use the double-clickable `Arknights Endfield.app` launcher
  - Or run `scripts/launch-endfield.sh` for direct launch

### Option 2: Manual Build and Installation

#### Clone the Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### Build the Patched Wine

```bash

# Build all dependencies, fetch source, apply patches, configure, and build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Install dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit Wine
./scripts/build-wine.sh build      # Build Wine
```bash

#### Deploy into CrossOver

```bash

# Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# Or with GPTK4:

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

#### Create the Bottle

```bash

# Create the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```bash

#### Install the Game

1. **Download the Gryphline Launcher**
  - Visit: https://endfield.gryphline.com
  - Download the Windows launcher

2. **Install into Bottle**
   ```bash

# Using CrossOver GUI:

# 1. Open CrossOver_Endfield_Patch.app

# 2. Select "Arknights Endfield" bottle

# 3. Choose "Install Application into Bottle"

# 4. Select the downloaded GRYPHLINK launcher
   
# Or via command line:

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

3. **Log in and Install the Game**
  - Follow the launcher's instructions to log in
  - Let the launcher download and install Endfield

#### Run the Game

**Method 1: Using the Launcher (Recommended)**
```bash

# Double-click the generated Arknights Endfield.app

# This opens the Gryphline launcher through the direct wine path

```bash

**Method 2: Direct Launch (bypass launcher)**
```bash

# Easy launcher script

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Advanced Configuration

### Graphics Backend Selection

CrossOver supports multiple graphics backends. For optimal performance on Apple Silicon:

#### Recommended: DXMT + DirectX 11

```bash

# Set bottle backend to DXMT

# In CrossOver GUI: Advanced Settings → Graphics → DXMT

# Or via command line:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --set-cxbottlekey CX_GRAPHICS_BACKEND dxmt
```bash

#### Alternative: D3DMetal

```bash

# In CrossOver GUI: Advanced Settings → Graphics → D3DMetal

# Or via command line:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --set-cxbottlekey CX_GRAPHICS_BACKEND d3dmetal
```bash

### MSync Configuration

Enable MSync for better performance:
```bash

# Enable MSync in the bottle

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --set-cxbottlekey WINEMSYNC 1
```bash

### Launch Arguments

The following launch arguments can be used to optimize the game:

| Argument | Purpose | Recommended |
|----------|---------|-------------|
| `-force-d3d11` | Force DirectX 11 renderer | ✅ Yes |
| `-force-metal` | Force Metal renderer | ❌ No |
| `-force-vulkan` | Force Vulkan renderer | ⚠️ Experimental |

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Problem:** The swap requires a matching Wine ABI.

**Solution:** Ensure you have CrossOver 26.3 installed. The build process specifically targets this version.

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/MacOS/CrossOver --version
```bash

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:** Re-run the swap script or re-seal the bundle:

```bash

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 3: ACE "driver error 13"

**Problem:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Solution:** Verify the swap paths and ensure you're launching the patched app:

```bash

# Check if you're using the patched app

ls -la /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 4: White/Blank Screen

**Problem:** The game defaults to Vulkan/DX12 which don't work well under CrossOver 26.3.

**Solution:** Force DirectX 11 mode:

```bash

# Using the launcher

# In the Gryphline launcher, select "Launch with DirectX 11"

# Or via command line

./scripts/launch-endfield.sh -force-d3d11
```bash

### Issue 5: Performance Issues

**Problem:** The game may be slow or freeze.

**Solution:** Optimize settings and close background applications:

```bash

# Close background apps before launching

# Set in-game graphics to medium/low

# Ensure MSync is enabled

# Use DXMT backend with -force-d3d11

```text

## Performance Optimization

### For Best Performance

1. **Use DXMT with DirectX 11**
  - Best performance and stability
  - Lower memory usage (~8-12 GB vs ~16 GB for D3DMetal)

2. **Enable MSync**
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --set-cxbottlekey WINEMSYNC 1
```bash

3. **Close Background Applications**
  - Browsers, Discord, Creative Cloud
  - Any app consuming significant RAM/CPU

4. **Use GPTK4 (Optional)**
  - Install Apple's Game Porting Toolkit 4 for best performance
  - Provides ~120 FPS on M4 Pro with ~50% less RAM

### System Monitoring

Monitor system resources during gameplay:

```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check GPU usage (AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game process CPU

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

## Frequently Asked Questions

### Q: Do I need to install GPTK4?

**A:** GPTK4 is optional but highly recommended for best performance. It provides:
- ~120 FPS on M4 Pro
- ~50% reduction in RAM usage
- Better shader compilation

To install GPTK4:
1. Download from Apple Developer
2. Mount the DMG
3. Run the patcher with `GPTK_DIR` pointing to the DMG

### Q: Can I use this with Intel Macs?

**A:** No. This project is specifically for Apple Silicon (M-series) Macs only. Intel is not supported.

### Q: What if I already have CrossOver installed?

**A:** The scripts will create a copy of CrossOver (`CrossOver_Endfield_Patch.app`) and leave your original `CrossOver.app` untouched. You can run the game from the patched version while keeping your original CrossOver for other purposes.

### Q: How do I update the game?

**A:** The patcher will create a new `Arknights Endfield.app` launcher each time you run it. You can:
- Double-click the new launcher to update
- Or use `scripts/launch-endfield.sh` to launch the game directly

## Quick Reference Commands

### One-Liner Setup (Advanced Users)

```bash

# Full setup in one go (requires GPTK4 DMG mounted at /Volumes/GPTK4)

GPTK_DIR="/Volumes/GPTK4/redist/lib/external" ./scripts/swap-into-crossover.sh && \
./scripts/create-bottle.sh && \
open /Applications/CrossOver_Endfield_Patch.app
```bash

### Verification Commands

```bash

# Verify the patched app

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/"Arknights Endfield"/cxbottle.conf

# Test game launch

./scripts/launch-endfield.sh
```text

## Getting Help

### Common Resources

- **Documentation:** https://github.com/stoicswe/Endfield_FineWine/wiki
- **Issues:** https://github.com/stoicswe/Endfield_FineWine/issues
- **Releases:** https://github.com/stoicswe/Endfield_FineWine/releases

### Debug Logging

For detailed debugging, run with debug logging enabled:

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug (all messages)

DEBUG=1 ./scripts/launch-endfield.sh

# Or with Wine debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+all,+seh,+module" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Conclusion

Endfield_FineWine successfully brings **Arknights: Endfield** to Apple Silicon macOS by:
1. Patching Wine to handle VMProtect/TenProtect anti-tamper protection
2. Porting ACE anti-cheat compatibility from Linux dw-proton
3. Optimizing graphics translation through DXMT/D3DMetal
4. Providing a comprehensive build and deployment system

The result is a near-native macOS gaming experience with performance reaching **120 FPS** on M4 Pro systems with optimal settings.

---

*Last updated: 2026-09-23*  
*Tested on: Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3*
