# Quick Start - Endfield_FineWine

## Overview

This page provides a comprehensive step-by-step guide to get **Arknights: Endfield** running on Apple Silicon macOS using the custom-patched CrossOver Wine. Whether you're using the automated patcher or prefer a manual build, this guide covers everything you need to know.

---

## Using the Patcher.app (Recommended)

The easiest way to get started is with the FineWine Patcher.app, which automates the entire setup process.

### Prerequisites

- **Apple Silicon Mac** (M-series, not MacBook Air)
- **macOS 15+** (tested on 27.0)
- **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- **CrossOver 26.3** (licensed from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Xcode Command Line Tools** (`xcode-select --install`)
- **Homebrew** ([brew.sh](https://brew.sh))
- **Apple GPTK4 DMG** (optional, for best performance)

### Installation Steps

1. **Download the Patcher**
  - Visit the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Download the latest FineWine Patcher.app

2. **Mount GPTK4 (Optional)**
  - If you want the latest graphics performance, mount Apple's GPTK4 DMG
  - The patcher can read from this DMG but doesn't redistribute it

3. **Run the Patcher**
  - Open FineWine Patcher.app
  - Follow the on-screen instructions to:
    - Build the patched Wine
    - Deploy it into CrossOver
    - Create the "Arknights Endfield" bottle
    - Install the Gryphline launcher

4. **Launch the Game**
  - Open `CrossOver_Endfield_Patch.app` (not the stock CrossOver)
  - Select the "Arknights Endfield" bottle
  - Launch the Gryphline launcher
  - Use **"Launch with DirectX 11"** for best compatibility

---

## Manual Build and Installation

If you prefer a manual approach or need to customize the build, follow these steps.

### Dependencies

| Component | Installation Command |
|-----------|---------------------|
| **Homebrew** | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| **Xcode CLT** | `xcode-select --install` |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **Required Homebrew Packages** | `brew install bison gnutls mingw-w64 meson pkg-config sdl2` |

### Step 1: Clone and Build the Project

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build everything in one go (takes ~20-60 minutes)

./scripts/build-wine.sh all
```bash

### Step 2: Deploy into CrossOver

```bash

# Deploy the patched Wine into CrossOver

./scripts/swap-into-crossover.sh
```bash

This script:
1. Creates a copy of `/Applications/CrossOver.app`
2. Swaps in the three patched modules:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 dispatcher spoof)
  - `x86_64-windows/ntoskrnl.exe` (17 kernel backports)
3. Re-signs the bundle
4. Places it as `/Applications/CrossOver_Endfield_Patch.app`

### Step 3: Create the Bottle

```bash

# Create the "Arknights Endfield" bottle

./scripts/create-bottle.sh
```bash

This creates a Windows 11 64-bit bottle with:
- D3DMetal graphics backend
- DLSS enabled
- MSync enabled

### Step 4: Install the Game

1. **Download the Gryphline Launcher**
  - Visit [endfield.gryphline.com](https://endfield.gryphline.com)
  - Download the Windows launcher

2. **Install into the Bottle**
   ```bash

# Method 1: Using CrossOver GUI

  - Open CrossOver_Endfield_Patch.app
  - Select "Arknights Endfield" bottle
  - Choose "Install Application into Bottle"
  - Select the downloaded launcher
   
# Method 2: Using command line

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

3. **Log In and Download the Game**
  - Launch the installed Gryphline launcher
  - Log in with your Arknights account
  - Download and install Endfield

### Step 5: Launch the Game

#### Using the Launcher (Recommended)

1. Open `CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Double-click **GRYPHLINK**
4. In the launcher, use the dropdown next to **Start** → **"Launch with DirectX 11"**

#### Using Command Line

```bash

# Easy launcher script (handles cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Graphics Performance Optimization

### Recommended Settings

For best performance on Apple Silicon:

| Setting | Recommended Value |
|---------|-------------------|
| **Graphics Quality** | Medium (or Low on 16GB Macs) |
| **Renderer** | DirectX 11 (use "Launch with DirectX 11") |
| **Resolution** | 1080p or use in-game render scale |
| **DLSS** | Enabled (NVIDIA mode) |
| **MSync** | Enabled |
| **High Resolution Mode** | Disabled |

### Graphics Backend Selection

CrossOver 26 offers these backends:
- **D3DMetal** (recommended) - DirectX → Metal translation
- **DXMT** - DirectX 11 → Metal (good alternative)
- **DXVK** - DirectX → Vulkan → MoltenVK
- **Auto** - Let CrossOver choose

**Important:** Endfield must run in **DirectX 11 mode**. The game's default Vulkan/DX12 renderer will cause white screens on CrossOver 26.3.

---

## Troubleshooting Common Issues

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Solution:** Ensure you have CrossOver 26.3 installed. The patched modules must match the Wine ABI.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`
3. If you edited files manually, re-seal with:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Issue 3: White/Blank Screen

**Solution:**
- Ensure you're using **"Launch with DirectX 11"**
- Don't try to fix by overwriting CrossOver's default graphics DLLs
- If a game update resets the renderer, re-select DirectX 11

### Issue 4: ACE "driver error 13"

**Solution:**
- Verify you're launching the **patched** CrossOver app
- Ensure the patched modules are correctly deployed
- Check that `ntdll.so` has the `@loader_path/../../../lib64` rpath

### Issue 5: GRYPHLINK Not Listed in Bottle

**Solution:**
```bash
/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

## Debug Logging

To capture debug information:

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine call with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Performance Tips

### For 16 GB Macs

- Close background applications before launching
- Use **Very Low** graphics settings initially
- Texture quality is the biggest memory consumer
- DLSS works well (spoofs NVIDIA GPU)
- Monitor swap usage with `sysctl vm.swapusage`

### Thermal Management

- Expect CPU to reach ~90°C under sustained play
- Use actively cooled MacBook Pro (not Air)
- Quit other apps to reduce memory pressure

---

## System Requirements Summary

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series), not MacBook Air |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta 2** | Required for x86_64 Wine |
| **CrossOver** | 26.3 (licensed) |
| **Game** | Licensed Arknights: Endfield |
| **Disk Space** | ~5 GB for build tree |
| **Time** | ~10-60 minutes for build |

---

## Next Steps

After getting the game to launch:

1. **Explore graphics settings** in the launcher or game settings
2. **Test performance** at different quality levels
3. **Refer to documentation** for advanced troubleshooting
4. **Consider GPTK4 upgrade** for best performance (optional)

---

## Additional Resources

- **[Installation Guide](installation.md)** - Detailed step-by-step instructions
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained system guidance
- **[Technical Architecture](technical.md)** - How the compatibility layer works

---

## Need Help?

If you're encountering issues:

1. **Check the troubleshooting guide** first
2. **Capture debug logs** using the commands above
3. **Review the performance documentation** for your specific hardware
4. **Consult the technical documentation** for deeper understanding

The Endfield_FineWine project is actively maintained, and the community can help troubleshoot specific issues you encounter.
