# Running the Game

This page provides comprehensive instructions for running **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine compatibility setup. It covers the essential steps from initial launch to gameplay optimization.

## Quick Start

If you already have the patched CrossOver environment set up, you can start the game immediately:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh
```bash

## Launch Methods

### 1. Using the Double-Clickable Launcher App

The installer creates a convenient launcher app next to your patched CrossOver:

1. **Locate the launcher:** Open `/Applications/` and find `Arknights Endfield.app`
2. **Double-click** to launch the Gryphline launcher
3. **Install/Update** the game through the launcher interface
4. **Play** directly from the launcher

**Why this method works:** The launcher uses the direct Wine path (`wine --cx-app`), which avoids the CrossOver GUI's bottle Start button that crashes the Chromium renderer.

### 2. Direct Game Launch (After Installation)

Once the game is installed through the launcher, you can launch it directly:

```bash

# Using the provided launcher script

./scripts/launch-endfield.sh

# Or direct Wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 3. Using the Launcher with DirectX 11

For optimal graphics performance, always launch with DirectX 11:

```bash

# Through the launcher (recommended)

# In the launcher dropdown next to "Start", select "Launch with DirectX 11"

# Or via command line

./scripts/launch-endfield.sh -force-d3d11
```bash

## Game Installation Process

### Initial Setup

1. **Install the patched CrossOver:**
   ```bash
   ./scripts/swap-into-crossover.sh
```bash

2. **Create the bottle:**
   ```bash
   ./scripts/create-bottle.sh
```bash

3. **Launch the launcher:**
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

4. **Install the game:**
  - Use the launcher to download and install Arknights: Endfield
  - Follow the on-screen instructions to complete installation

### Updating the Game

To update the game after initial installation:

```bash

# Launch the launcher

open /Applications/CrossOver_Endfield_Patch.app

# Use the launcher's update functionality

# The launcher will handle downloading and installing updates

```javascript

## Graphics Backend Selection

### Recommended Configuration

For the best experience, use **DXMT with DirectX 11**:

1. **Set graphics backend to DXMT:**
  - CrossOver → Arknights Endfield bottle → Advanced Settings → Graphics
  - Select **DXMT** as the graphics backend

2. **Enable DirectX 11:**
  - In the launcher, select **"Launch with DirectX 11"** from the dropdown
  - Or use `-force-d3d11` flag

3. **Enable MSync:**
  - Already configured by `create-bottle.sh`
  - Improves performance on Apple Silicon

### Backend Comparison

| Backend | Performance | Graphics Quality | Mod Support | Recommendation |
|---------|-------------|------------------|-------------|----------------|
| **DXMT** | ⭐⭐⭐⭐⭐ Best | Excellent | ✅ Full | **Recommended** |
| D3DMetal | ⭐⭐⭐ Good | Good | ✅ Full | Alternative |
| DXVK | ⭐⭐ Fair | Fair | ⚠️ Limited | Experimental |
| Wine (wined3d) | ⭐ Poor | Poor | ❌ None | Not recommended |

## Performance Optimization

### System Preparation

Before launching the game:

```bash

# Close unnecessary applications to free memory

# Browsers, Discord, Creative Cloud, etc.

# Verify system resources

top -l 1 -o mem -n 10 -stats command,mem

# Check swap usage

sysctl vm.swapusage

# Check GPU memory usage

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```text

### In-Game Settings for Best Performance

**Recommended settings for M4 Pro/24GB:**
- Graphics Quality: **Max Settings**
- Resolution: **1080p** or use **70-80% render scale**
- Anti-aliasing: **TAAU** (if using DXMT)
- DLSS: **Enabled** (if using D3DMetal)
- Texture Quality: **Medium** (on 16GB Macs)
- Shadow Quality: **Very Low**
- V-Sync: **Off**

**Settings for 16GB Macs:**
- Graphics Quality: **Low to Medium**
- Texture Quality: **Low** (main memory constraint)
- Shadow Quality: **Very Low**
- Scene Details: **Low**
- Vegetation Density: **Low**

### Troubleshooting Common Issues

#### White Screen / Black Screen

**Causes:**
1. Game defaults to Vulkan/DX12 (white screen)
2. Graphics backend mismatch
3. Missing dependencies

**Solutions:**
```bash

# Force DirectX 11

./scripts/launch-endfield.sh -force-d3d11

# Or use launcher option

# In launcher: "Launch with DirectX 11"

```text

#### Launcher Crash

**Symptoms:** Launcher opens and immediately closes

**Solutions:**
1. **Use the double-clickable launcher app** (`Arknights Endfield.app`)
2. **Launch directly** with `scripts/launch-endfield.sh`
3. **Check logs** for specific error messages

#### Performance Issues

**Symptoms:** Stuttering, freezes, high swap usage

**Solutions:**
```bash

# Close background applications

# Use lighter graphics settings

# Ensure bottle backend is DXMT

# Monitor system resources with top/ioreg

```bash

## Debug Logging

### Basic Debug Logging

```bash

# Light logging (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (all channels)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Advanced Debugging

```bash

# Capture detailed failure logs

./scripts/01-capture-failure.sh

# With specific channels

WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh ./scripts/launch-endfield.sh
```html

### Log Locations

- **CrossOver logs:** `~/Library/Logs/CrossOver/`
- **Game logs:** `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/`
- **Debug logs:** `~/endfield-debug/<timestamp>/`

## Common Issues and Solutions

### Issue 1: "CrossOver.app is version X, expected 26.3"

**Problem:** The swap requires a matching Wine ABI version.

**Solution:** Ensure you have CrossOver 26.3 installed before running the swap script.

### Issue 2: "CrossOver_Endfield_Patch is damaged and can't be opened"

**Problem:** The patched bundle's signature seal is missing or broken.

**Solution:**
```bash

# Re-run the swap script

./scripts/swap-into-crossover.sh

# Or manually re-seal

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text

### Issue 3: ACE "driver error 13"

**Problem:** The patched ntdll.so/ntoskrnl.exe aren't loading properly.

**Solution:**
1. Verify you're launching the patched app
2. Check that the swap paths are correct
3. Ensure the bottle is using the correct graphics backend

### Issue 4: Launcher Opens and Immediately Closes

**Problem:** The Chromium renderer crashes.

**Solution:** Use the double-clickable launcher app or direct launch script.

### Issue 5: White Screen After Game Update

**Problem:** Game update resets renderer to Vulkan/DX12.

**Solution:** Re-select DirectX 11 in the launcher or use `-force-d3d11`.

## Advanced Launch Options

### Custom Graphics Arguments

```bash

# Set custom graphics arguments

./scripts/launch-endfield.sh --gfxargs "-force-d3d11 -width 1920 -height 1080"

# Or modify the launcher app target

./scripts/make-launcher-app.sh --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" --gfxargs "-force-d3d11"
```bash

### Environment Variables

```bash

# Set graphics backend

export CX_GRAPHICS_BACKEND=dxmt

# Enable debug logging

export DEBUG=1

# Set bottle path

export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
```bash

## Post-Installation Checklist

After successfully launching the game:

1. ✅ **Game launches** and reaches the login screen
2. ✅ **Graphics render correctly** (no white/black screens)
3. ✅ **Audio works**
4. ✅ **Mouse/keyboard input responsive**
5. ✅ **Can log in** to the game
6. ✅ **Can navigate** the launcher and game UI

## Frequently Asked Questions

### Q: Do I need GPTK4 for optimal performance?

**A:** GPTK4 is optional but recommended for best performance. It provides:
- ~120 FPS on Max settings
- ~50% less RAM usage
- Better Metal 4 support

If you don't have GPTK4, the game still runs well with D3DMetal 3.0.

### Q: Can I run this on a MacBook Air?

**A:** **No.** MacBook Airs have no active cooling and will thermal throttle severely. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

### Q: What if the launcher crashes?

**A:** Use the double-clickable `Arknights Endfield.app` or the `scripts/launch-endfield.sh` script. These use the direct Wine path that avoids the Chromium renderer crash.

### Q: How do I update the game?

**A:** Launch the launcher (`Arknights Endfield.app`), and it will handle updates automatically through the Gryphline launcher.

## Related Documentation

- **[Installation Guide](installation.md)** - Complete setup instructions
- **[Graphics Performance](graphics-performance.md)** - Backend selection and optimization
- **[Troubleshooting](troubleshooting.md)** - Common issues and solutions
- **[Performance on 16GB Macs](14-performance-on-16gb-macs.md)** - Memory-constrained system optimization
- **[Technical Architecture](technical.md)** - Under-the-hood details

## Support

If you encounter issues:

1. **Check logs** using debug logging
2. **Reproduce the issue** with a clean bottle
3. **Document the error** with full debug output
4. **Consult troubleshooting guide** for common solutions

The Endfield_FineWine project is community-supported. For additional help, refer to the troubleshooting documentation or seek assistance in the project community.
