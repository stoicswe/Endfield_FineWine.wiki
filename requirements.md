# Requirements — Getting Started with Endfield_FineWine

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project solves three major compatibility challenges:

1. **VMProtect/TenProtect ("tpshell") protector layer** - Prevents the game from loading on macOS
2. **ACE (Anti-Cheat Expert) Anti-Cheat** - Requires kernel driver and specific NT kernel exports
3. **Graphics translation pipeline** - Translates DirectX 11/Vulkan to Apple's Metal API

The project provides a near-native macOS gaming experience with **120 FPS on Max settings** on tested hardware.

## System Requirements

### Minimum Hardware Specifications

| Component | Minimum | Recommended |
|-----------|----------|-------------|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M4 Max (24 GB+) |
| **RAM** | 16 GB | 24 GB+ |
| **Storage** | 5 GB free space | 10 GB+ free space |
| **macOS** | 15 (Sequoia) or newer | 27.0 (tested) |

> **⚠️ Important:** MacBook Air is **OFF-LIMITS** due to thermal constraints. Expect ~90°C thermals and performance degradation.

### CPU Requirements

- **Apple Silicon (M-series) only** - Intel Macs are not supported
- **Rosetta 2** must be installed and functional
- **Multi-core CPU** recommended for optimal performance

## Software Requirements

### Required Software

| Software | Version | Purpose |
|----------|---------|---------|
| **CrossOver** | 26.3 (licensed) | Wine compatibility layer |
| **Xcode Command Line Tools** | Latest | Build tools |
| **Homebrew** | Latest | Dependency management |
| **Git** | 2.0+ | Source code management |

### Optional but Recommended

| Software | Purpose | Notes |
|----------|---------|-------|
| **Apple GPTK4** | Enhanced graphics performance | Optional, mount from DMG |
| **7-Zip / The Unarchiver** | Archive extraction | For handling zip files |
| **Visual Studio Code / Xcode** | Code editing | For debugging and modifications |

## Installation Prerequisites

### Step 1: Prepare Your Mac

1. **Check macOS Version**
   ```bash
   sw_vers -productVersion
```bash
  - Must be **15.0+** (macOS Sequoia) or newer
  - Tested on **27.0**

2. **Install Rosetta 2**
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

3. **Verify Rosetta Installation**
   ```bash
   arch -x86_64 uname -m

# Should output: x86_64

```bash

### Step 2: Install Dependencies

1. **Install Homebrew** (if not already installed)
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

2. **Install Required Packages**
   ```bash
   brew install git cmake make pkg-config bison
   brew install mingw-w64
```bash

3. **Install Xcode Command Line Tools**
   ```bash
   xcode-select --install
```bash

### Step 3: Obtain Required Components

1. **Download CrossOver**
  - Purchase licensed CrossOver from [codeweavers.com](https://www.codeweavers.com/crossover)
  - Install to `/Applications/CrossOver.app`

2. **Download Endfield_FineWine Repository**
   ```bash
   git clone <your-fork-url> Endfield_FineWine
   cd Endfield_FineWine
```bash

3. **Download Apple GPTK4 (Optional but Recommended)**
  - Visit [Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Download **"Evaluation environment for Windows games 4.x"** DMG
  - Mount the DMG and note the volume name

## Quick Start: Build and Install

### Prerequisites Checklist

Before proceeding, ensure you have:

- ✅ Licensed CrossOver 26.3 installed
- ✅ Rosetta 2 installed and verified
- ✅ Homebrew with required packages
- ✅ Xcode CLT installed
- ✅ ~5 GB free disk space
- ✅ ~10-60 minutes build time

### Build the Patched Wine

1. **Navigate to the project directory**
   ```bash
   cd Endfield_FineWine
```bash

2. **Build the patched Wine** (this takes ~20-60 minutes)
   ```bash
   ./scripts/build-wine.sh all
```bash

   **Alternative step-by-step build:**
   ```bash

# Step 1: Install dependencies

   ./scripts/build-wine.sh deps
   
# Step 2: Download Wine source

   ./scripts/build-wine.sh fetch
   
# Step 3: Apply patches

   ./scripts/build-wine.sh apply
   
# Step 4: Configure build

   ./scripts/build-wine.sh configure
   
# Step 5: Build

   ./scripts/build-wine.sh build
```bash

### Deploy to CrossOver

1. **Swap modules into CrossOver**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

2. **Create the game bottle**
   ```bash
   ./scripts/create-bottle.sh
```bash

3. **Install the game**
  - Use CrossOver GUI or command line:
   ```bash

# Install Gryphline launcher

# Download from: https://endfield.gryphline.com

```bash

### Launch the Game

1. **Double-click the launcher app**
  - The installer creates `Arknights Endfield.app` next to the patched CrossOver

2. **Or launch directly**
   ```bash
   ./scripts/launch-endfield.sh
```bash

3. **Or use wine directly**
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Advanced Setup Options

### Using GPTK4 for Enhanced Performance

1. **Mount GPTK4 DMG**
   ```bash
   hdiutil mount /path/to/Evaluation\ environment\ for\ Windows\ games\ 4.x.dmg
```bash

2. **Apply GPTK4 to patched CrossOver**
   ```bash
   GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Custom Build Configuration

1. **Set build options**
   ```bash

# For minimal build (faster, less features)

   ./scripts/build-wine.sh configure --minimal
   
# For full build (more features, longer)

   ./scripts/build-wine.sh configure --full
```bash

2. **Specify bottle settings**
   ```bash

# Set graphics backend

   export CX_GRAPHICS_BACKEND=dxmt
   
# Enable MSync

   export WINEMSYNC=1
   
# Create bottle with custom settings

   ./scripts/create-bottle.sh
```bash

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

**Issue:** The swap script requires CrossOver 26.3 specifically.

**Solution:**
```bash

# Uninstall current CrossOver

sudo rm -r /Applications/CrossOver.app

# Download and install CrossOver 26.3

# Visit codeweavers.com for licensed download

```bash

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Issue:** The patched bundle's signature seal is missing or broken.

**Solution:**
```bash

# Cancel the "Move to Trash" dialog

# Re-run the swap script

./scripts/swap-into-crossover.sh
```bash

### "ACE 'driver error 13' comes back"

**Issue:** The patched ntdll.so/ntoskrnl.exe aren't loading correctly.

**Solution:**
```bash

# Verify swap paths

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Check for x86_64-unix/ntdll.so, x86_64-windows/kernel32.dll, x86_64-windows/ntoskrnl.exe

```bash

### "The launcher opens and then immediately closes"

**Issue:** The launcher\'s Chromium renderer crashes.

**Solution:**
```bash

# Use the direct wine path instead

./scripts/make-launcher-app.sh

# Or launch directly

./scripts/launch-endfield.sh
```text

## Performance Optimization Tips

### For Better FPS

1. **Close background applications** before launching
2. **Use `-force-d3d11` flag** for DXMT backend
3. **Enable MSync** in bottle settings
4. **Set appropriate graphics quality** based on your Mac model

### For 16 GB Macs

1. **Lower texture quality** first (biggest memory impact)
2. **Reduce shadow quality**
3. **Disable volumetric effects**
4. **Use lower resolution settings**

## System Monitoring Commands

```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check top memory users

top -l 1 -o mem -n 10 -stats command,mem

# Check GPU usage (AGX)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game process monitoring

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

## Related Documentation

- **[Installation Guide](installation.md)** - Detailed step-by-step installation
- **[Technical Architecture](technical.md)** - Deep dive into how it works
- **[Graphics Performance](graphics-performance.md)** - Graphics backend options and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** - Optimization for memory-constrained systems

## License and Legal Notes

- **Scripts and documentation:** MIT License
- **Patches:** LGPL-2.1-or-later (modifications to Wine)
- **CrossOver, GPTK, and the game:** Bring your own licensed copies
- **Not affiliated with:** Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

## Getting Help

1. **Check the documentation** - All common issues are covered
2. **Capture debug logs** - Use `DEBUG=1 ./scripts/launch-endfield.sh`
3. **Join community forums** - For real-time help
4. **File issues** - With detailed logs for troubleshooting

---

**Remember:** This project is for **compatibility research** and **non-commercial use**. Always respect software licenses and terms of service.
