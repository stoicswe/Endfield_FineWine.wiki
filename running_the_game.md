# Running the Game

Once you have successfully installed Arknights: Endfield using the Endfield_FineWine patcher, this guide covers how to launch and optimize the game for the best experience on your Apple Silicon Mac.

## Launching the Game

### Recommended Method: Gryphline Launcher

The preferred way to launch Endfield is through the official Gryphline launcher within your patched CrossOver bottle:

1. Launch `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver app)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK** to launch the launcher
4. Use the dropdown next to the Start button → **"Launch with DirectX 11"**

> This method automatically applies the `-force-d3d11` flag and sets up the correct working directory for the game.

### Alternative: Using the Launch Script

For quicker access or automation, use the provided launch script:

```bash
./scripts/launch-endfield.sh
```bash

This script handles:
- Setting the correct bottle and application paths
- Applying the `-force-d3d11` flag
- Managing wineserver processes
- Optional debug logging (see [Debug Logging](#debug-logging) below)

### Direct Execution (Advanced)

If you need to launch the game directly (not recommended for regular use):

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> ⚠️ **Important**: Always use the `-force-d3d11` flag. Launching without it will use the default Vulkan renderer, which causes rendering issues under CrossOver.

## Graphics Configuration

### Recommended Backend and Settings

For optimal performance and stability, use this configuration:

| Setting | Value | Notes |
|---------|-------|-------|
| **CrossOver Graphics Backend** | `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) | Provides best performance with DirectX 11 |
| **Game Renderer** | DirectX 11 (`-force-d3d11`) | Mandatory for proper rendering |
| **Upscaling** | TAAU or AMD FSR3 | Do **not** use NVIDIA DLSS (causes black screen) |
| **GPTK4** | Installed (highly recommended) | Reduces RAM usage by ~50% and increases FPS |
| **MSync** | Enabled | Reduces input lag and screen tearing |

### Backend Selection in CrossOver

To configure your bottle's graphics backend:

1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Click the **gear icon** (Configure) → **Advanced Settings**
4. Under **Graphics**, select:
  - **Backend**: `DXMT`
  - **DLSS (DXMT)**: **Off** (we use TAAU/FSR3 instead)
  - **MSync**: **On**
  - **High Resolution Mode**: **Off** (causes white screen issues)

> 💡 **Tip**: The `create-bottle.sh` script automatically configures these settings when creating your bottle.

### Why DXMT + `-force-d3d11`?

This combination provides:
- **Thinner translation layer**: DXMT maps D3D11 API calls nearly 1:1 to Metal
- **Better performance**: ~120 FPS on max settings with GPTK4 (vs ~60 FPS with D3DMetal)
- **Lower memory usage**: ~8-12 GB RAM vs ~16 GB with D3DMetal (50% reduction)
- **Mod compatibility**: EFMI/3DMigoto mods work correctly through the DXMT path
- **Stable frame pacing**: Minimal shader compilation stutter after initial cache warm-up

> ⚠️ **Critical**: Never enable NVIDIA DLSS in-game when using DXMT - it causes a complete black screen. Use TAAU or AMD FSR3 for upscaling instead.

## Performance Optimization

### In-Game Settings

Adjust these settings based on your Mac's specifications:

| Mac Tier | Resolution | Quality Settings | Expected FPS |
|----------|------------|------------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24GB+)** | Native or 1080p | Max | ~120 FPS |
| **M4 / M3 / M2 / M1 (16GB)** | 1080p or 70-80% render scale | Medium/Low | 45-60 FPS |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Native | Medium | ~60 FPS |

### System-Level Optimizations

1. **Close background applications** before launching (browsers, Discord, Creative Cloud, etc.)
2. **Set game resolution to 1080p** or use **70-80% render scale** if experiencing VRAM-induced stutters
3. **Enable MSync** in CrossOver bottle settings (already configured by default)
4. **Monitor thermal performance** - expect ~90°C under sustained play on actively cooled machines
5. **Avoid MacBook Air** - lack of active cooling causes severe thermal throttling

### Troubleshooting Performance Issues

| Symptom | Solution |
|---------|----------|
| **Stuttering/freezing** | Quit background apps, lower texture quality first |
| **GPU memory pressure** | Reduce render scale or resolution |
| **CPU bottleneck** | Lower shadow quality, scene details, vegetation density |
| **Sudden FPS drops** | Check for thermal throttling (Activity Monitor → Energy tab) |
| **Shader compilation stutters** | Normal on first encounter with new effects; diminishes over time |

## Common In-Game Issues and Solutions

### Graphics Problems

| Issue | Cause | Solution |
|-------|-------|----------|
| **White/blank screen** | Game reset to Vulkan/DX12 renderer | Use launcher → "Launch with DirectX 11" or add `-force-d3d11` |
| **Black screen after FPS/V-Sync change** | Vulkan swapchain recreation bug | Use DirectX 11 or upgrade MoltenVK to 1.4.2+ |
| **Stretched polygons in grass/bushes** | Stale Vulkan pipeline cache | Delete `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` |
| **Missing/corrupt unityplayer.dll (error 1114)** | Incorrect graphics DLL overrides | Restore default d3d11/dxgi.dll and launch via launcher |

### Anti-Cheat Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| **ACE "driver error 13"** | Patched modules not loading | Verify you're using `CrossOver_Endfield_Patch.app`, not stock CrossOver |
| **Game crashes on launch** | Missing Rosetta 2 fixes | Ensure you've built and swapped the patched Wine modules correctly |
| **Anti-cheat timeout** | Timing sensitivity issues | Verify `NtDelayExecution` QPC patch is applied |

### Mod-Related Issues (EFMI/3DMigoto)

| Issue | Cause | Solution |
|-------|-------|----------|
| **Mods not loading** | Incorrect chain configuration | Verify `proxy_d3d11` points to correct backend DLL |
| **Black/pink textures** | Shader compilation in progress | Wait for initial cache warm-up (normal on first launch) |
| **Mods cause crashes** | Incompatible mod version | Update EFMI and mods to latest versions |
| **Missing mod effects** | Incorrect load order | Ensure mod loads before backend mapping (use `[System] proxy_d3d11`) |

## Advanced Options

### Debug Logging

Capture logs for troubleshooting:

```bash

# Light logging (Wine errors only - safe for continuous use)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy impact - use only for debugging)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine invocation with debug channels

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all
```bash

Logs are saved to:
- `~/endfield-debug/<timestamp>/cxlog.txt` (full CrossOver log)
- `~/endfield-debug/<timestamp>/wine.log` (Wine-specific log)

### Custom Launch Parameters

Add additional flags via the launch script:

```bash

# Force specific resolution

GFXARGS="-force-d3d11 -screen-width 1920 -screen-height 1080" ./scripts/launch-endfield.sh

# Disable V-Sync

GFXARGS="-force-d3d11 -vSync 0" ./scripts/launch-endfield.sh

# Enable FSR3 upscaling

GFXARGS="-force-d3d11 -upscaling fsr3" ./scripts/launch-endfield.sh
```bash

### Bottle Management

#### Creating Multiple Bottles

To test different configurations:

```bash

# Create a new bottle named "Endfield_Test"

./scripts/create-bottle.sh Endfield_Test

# Switch between bottles in CrossOver_Endfield_Patch.app

```bash

#### Backing Up and Restoring

```bash

# Backup bottle

cp -r "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" ~/Endfield_Backup/

# Restore bottle

rm -rf "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
cp -r ~/Endfield_Backup "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
```bash

## Related Documentation

- [Installation Guide](installation.md) - Detailed setup instructions
- [Graphics Performance](graphics-performance.md) - Backend comparison and optimization
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Technical Architecture](technical.md) - How the patches work under the hood
- [Launch Script Reference](../scripts/README.md) - Details on `launch-endfield.sh` and other scripts

## Quick Reference Commands

| Action | Command |
|--------|---------|
| Launch game (recommended) | `./scripts/launch-endfield.sh` |
| Launch with debug logging | `DEBUG=light ./scripts/launch-endfield.sh` |
| Create new bottle | `./scripts/create-bottle.sh <bottle_name>` |
| Verify patched app signature | `codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"` |
| Check bottle configuration | `cat "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"` |
| Kill wineserver processes | `./scripts/launch-endfield.sh --kill-wineserver` |

> 💡 **Pro Tip**: Create an alias for quick launching:
> ```bash
> alias endfield='DEBUG=light ./scripts/launch-endfield.sh'
> ```
> Add this to your `~/.zshrc` or `~/.bashrc` for permanent access.
