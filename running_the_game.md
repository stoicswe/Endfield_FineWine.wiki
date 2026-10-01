# Running the Game - Endfield_FineWine

## Overview

This guide covers how to run **Arknights: Endfield** on Apple Silicon macOS using the custom-patched CrossOver Wine build. Whether you're using the Gryphline launcher or launching directly, this page provides step-by-step instructions for getting the game to run past the anti-cheat and into gameplay.

## Prerequisites

Before running the game, ensure you have:

1. **A working Endfield_FineWine installation** with the patched CrossOver
2. **The Arknights: Endfield bottle** created with `scripts/create-bottle.sh`
3. **A licensed copy of Arknights: Endfield** (via the Gryphline launcher)

If you haven't completed the installation process, refer to **[installation.md](installation.md)** first.

## Method 1: Using the Gryphline Launcher (Recommended)

The Gryphline launcher is the most reliable method for running Endfield, as it properly sets up the game's working directory and passes necessary launch arguments.

### Step-by-Step Instructions

1. **Open CrossOver_Endfield_Patch.app**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Select the Arknights Endfield bottle**
  - In the CrossOver window, click on the "Arknights Endfield" bottle
  - Click the "Install Application into Bottle" button if you haven't installed the launcher yet

3. **Install the Gryphline launcher**
  - Download the Windows launcher from `https://endfield.gryphline.com`
  - Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or run: `CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver" "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`

4. **Launch with DirectX 11**
  - In the launcher, click on **GRYPHLINK**
  - Click the dropdown next to the **Start** button
  - Select **"Launch with DirectX 11"** (this is crucial for proper rendering)

5. **Wait for the game to load**
  - The game will go through its login screen
  - Once logged in, you should see the main game interface

### Important Notes

- **Never launch the stock CrossOver app** - only use `CrossOver_Endfield_Patch.app`
- The plain **Start** button uses the default Vulkan renderer (experimental)
- If you see a white/blank screen, ensure you're using the DirectX 11 option

## Method 2: Direct Launch with Scripts

For more control or debugging purposes, you can launch Endfield directly using the provided scripts.

### Using the Easy Launcher Script

The repository includes a convenient launcher script that handles wineserver cleanup and graphics arguments:

```bash

# Basic launch

./scripts/launch-endfield.sh

# With debug logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# With full debug logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Override graphics arguments (e.g., force Vulkan for testing)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```bash

### Manual Wine Command

For advanced users who want full control:

```bash

# Set environment variables

export CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Launch with DirectX 11

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Launch with Vulkan (experimental)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-vulkan
```bash

## Graphics Performance and Settings

### Recommended Graphics Configuration

For optimal performance on Apple Silicon:

1. **Use DirectX 11** (see above)
2. **Set appropriate graphics quality** based on your Mac's capabilities:
  - **M4 Pro/Max (24GB+):** Medium quality, 100% render scale
  - **M3/M4 (16GB):** Low/Very Low quality
  - **MacBook Air:** Not recommended (thermal limitations)

3. **Enable MSync** in the bottle settings for better performance

### Performance Tips

- **Close background applications** before launching (browsers, Discord, etc.)
- **Use `-force-d3d11`** to ensure DirectX 11 mode
- **Adjust resolution** if experiencing performance issues
- **Enable DLSS** if you have an NVIDIA GPU (spoofed by D3DMetal)

## Troubleshooting Common Issues

### Issue 1: White/Blank Screen

**Cause:** The game defaults to Vulkan/DX12, which have issues under CrossOver 26.3

**Solution:**
1. Ensure you're using **"Launch with DirectX 11"** from the launcher
2. If the game updates and reverts to Vulkan, re-select DirectX 11
3. Do NOT try to fix by overwriting CrossOver's graphics DLLs

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** The bundle signature is broken

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If manually edited, re-seal with: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### Issue 3: ACE "Driver Error 13"

**Cause:** The patched ntdll.so/kernel32.dll/ntoskrnl.exe modules aren't loading

**Solution:**
1. Verify you're launching through `CrossOver_Endfield_Patch.app`
2. Check that the swap paths are correct
3. Ensure the patched modules are in the right location

### Issue 4: Two Copies of the Game Running

**Cause:** Multiple instances fighting over the same files

**Solution:**
1. Quit both instances
2. Start only one instance
3. Use the launcher method to ensure clean startup

## Debug Logging

To capture debug information for troubleshooting:

### Using the Script

```bash

# Lightweight logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver log - heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Direct Wine Command

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

**Important:** Don't use `WINEDEBUG` environment variable - CrossOver's wrapper overwrites it. Use `--debugmsg` instead.

## Advanced Launch Options

### Force Different Renderers

```bash

# Force DirectX 11 (recommended)

-force-d3d11

# Force Vulkan (experimental - requires newer MoltenVK)

-force-vulkan

# Force DirectX 12 (usually fails)

-force-d3d12
```bash

### Custom Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=d3dmetal

# Enable DLSS

export D3DM_ENABLE_METALFX=1

# Enable MSync

export WINEMSYNC=1

# Launch with custom settings

CX_GRAPHICS_BACKEND=d3dmetal D3DM_ENABLE_METALFX=1 WINEMSYNC=1 ./scripts/launch-endfield.sh
```bash

## Monitoring Performance

### System Monitoring Commands

```bash

# Check swap usage

sysctl vm.swapusage

# Check memory pressure

memory_pressure | tail -1

# Check top memory users

top -l 1 -o mem -n 10 -stats command,mem

# Check GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Check game processes

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

## Frequently Asked Questions

### Q: Why not use the stock CrossOver app?

A: The stock CrossOver app contains the unpatched Wine build that fails the ACE anti-cheat. Only `CrossOver_Endfield_Patch.app` contains the necessary patches.

### Q: What if the game updates and reverts to Vulkan?

A: Simply re-select "Launch with DirectX 11" in the launcher or add `-force-d3d11` to your launch command.

### Q: Can I use GPTK4 for better performance?

A: Yes, GPTK4 provides better performance but requires manual installation. See **[graphics-performance.md](graphics-performance.md)** for instructions.

### Q: What if I get a black screen after changing FPS/V-Sync?

A: This is a known MoltenVK issue. The patched MoltenVK in this repo fixes this, or you can stick with DirectX 11.

## Related Documentation

- **[installation.md](installation.md)** - Complete setup guide
- **[graphics-performance.md](graphics-performance.md)** - Graphics backend details
- **[troubleshooting.md](troubleshooting.md)** - Common issues and fixes
- **[13-working-solution.md](13-working-solution.md)** - Technical solution details
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** - Performance on memory-constrained Macs

## Quick Reference

```bash

# Recommended launch (one-liner)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver" "$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# With debug logging

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver" CX_LOG="$HOME/endfield-debug.log" "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Using the script

./scripts/launch-endfield.sh
```bash

This page provides everything you need to get Endfield running on your Apple Silicon Mac. Start with the Gryphline launcher method for the best experience, and refer to the troubleshooting section if you encounter any issues.
