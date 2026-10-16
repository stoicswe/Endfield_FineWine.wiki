# Running the Game

Once you have successfully installed Arknights: Endfield using the Endfield_FineWine patcher or manual installation process, this guide covers how to launch and run the game on your Apple Silicon Mac.

## Launching the Game

### Using the Double-Clickable Launcher (Recommended)

The Endfield_FineWine installer creates a double-clickable **`Arknights Endfield.app`** next to your patched CrossOver application (typically in `/Applications/`). This is the recommended way to launch the game because:

1. It launches the Gryphline launcher through the direct Wine path (`wine --cx-app`)
2. It avoids the Chromium/QtWebEngine renderer crash that occurs when launching from the CrossOver GUI's *Start* button
3. It properly sets up the game's working directory

To launch:
1. Navigate to `/Applications/` (or wherever you installed the patched CrossOver)
2. Double-click **`Arknights Endfield.app`**
3. The Gryphline launcher will open
4. Click *Start* to launch the game

> **Note**: The launcher itself may take 10-20 seconds to fully initialize before the *Start* button becomes active.

### Using the Launch Script

For more control over launch parameters or debugging, you can use the provided launch script:

```bash
./scripts/launch-endfield.sh
```bash

This script:
- Handles Wine server cleanup before launch
- Automatically adds the `-force-d3d11` flag for DirectX 11 rendering
- Sets up proper environment variables
- Can enable debug logging when needed

To launch with debug logging:
```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (recommended for gameplay)
DEBUG=1 ./scripts/launch-endfield.sh       # Full CrossOver log (verbose)
```bash

### Direct Wine Launch (Advanced)

If you need to launch the game directly with custom parameters:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Graphics Configuration

### Required Settings

Arknights: Endfield **must** be run in DirectX 11 mode for proper rendering under CrossOver. The game defaults to Vulkan/DirectX 12, which will result in a white/blank screen.

To ensure DirectX 11 mode:
1. In the Gryphline launcher, click the dropdown next to the *Start* button
2. Select **"Launch with DirectX 11"** (this adds `-force-d3d11`)
3. Alternatively, the `launch-endfield.sh` script and double-clickable launcher app automatically add this flag

### Recommended Graphics Backend

For optimal performance and visual quality:

| Backend | Setting | Performance | Notes |
|---------|---------|-------------|-------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | ⭐ Best (120 FPS on M4 Pro) | Recommended path. Uses mature D3D11→Metal translation |
| D3DMetal | `CX_GRAPHICS_BACKEND=d3dmetal` + `-force-d3d11` | 🔶 Good | Functional but lower FPS than DXMT |
| DXVK | `CX_GRAPHICS_BACKEND=dxvk` + `-force-d3d11` | 🔴 Poor | Heavy shader compilation stutter, EFMI mods fail |

> **[!IMPORTANT]**  
> **Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a complete black screen. Use **TAAU** (built-in) or **AMD FSR3** instead.

### Graphics Backend Configuration

To configure your bottle's graphics backend:
1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. Go to **Configure** → **Advanced Settings** → **Graphics**
4. Set **Graphics** to `DXMT` (recommended) or `D3DMetal`
5. Ensure **MSync** is enabled (already configured by `create-bottle.sh`)
6. For DXMT only: Leave **DLSS (MetalFX)** disabled (use TAAU/FSR3 instead)

## Common Issues When Running

### Game Launches to White/Blank Screen

**Cause**: Game is running in Vulkan or DirectX 12 mode instead of DirectX 11.

**Solution**:
1. Ensure you're launching via the double-clickable `Arknights Endfield.app` or `launch-endfield.sh`
2. In the Gryphline launcher, select "Launch with DirectX 11" from the dropdown
3. Verify `-force-d3d11` appears in the launch parameters

### Game Crashes Immediately After Launch

**Cause**: Missing or corrupted `unityplayer.dll` (error 1114) from manually overwriting DLLs.

**Solution**:
1. **Do not** manually replace `d3d11.dll`, `d3d12.dll`, or `dxgi.dll` in the bottle
2. Restore defaults from a clean CrossOver installation:
   ```bash
   ditto --noextattr --noqtn /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
     "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll"
```bash
   (Repeat for `d3d12.dll` and `dxgi.dll`)
3. Relaunch via the proper launcher path

### Launcher Opens Then Immediately Closes

**Cause**: Chromium/QtWebEngine renderer crash when launching from CrossOver GUI's *Start* button.

**Solution**: **Always** use the double-clickable `Arknights Endfield.app` or `launch-endfield.sh` to start the launcher/game. This bypasses the problematic GUI path.

### Game Freezes with Sound Still Playing

**Cause**: Memory pressure on systems with limited RAM (especially 16GB Macs).

**Solution**:
1. Quit all background applications before launching (browsers, Discord, etc.)
2. Lower in-game settings:
  - Texture Quality: Medium or Low
  - Render Scale: 70-80%
  - Shadow Quality: Very Low
  - Disable Volumetric Effects
3. See [14-performance-on-16gb-macs.md](../project-information/14-performance-on-16gb-macs.md) for detailed guidance

### "ACE driver error 13" Appears

**Cause**: Patched `ntoskrnl.exe`/`ntdll.so` modules not loading correctly.

**Solution**:
1. Verify you launched the **patched** CrossOver app (`CrossOver_Endfield_Patch.app`), not the stock version
2. Re-run the swap script to ensure proper module replacement:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. Check that the patched app verifies:
   ```bash
   codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```bash

## Advanced Launch Options

### Custom Launch Parameters

To add custom launch flags (e.g., for debugging or performance testing):

```bash

# Using the launch script with custom args

GFXARGS="-force-d3d11 -single-process" ./scripts/launch-endfield.sh

# Direct wine launch with parameters

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 -popupwindow
```bash

### Creating a Game-Only Launcher

If you prefer to bypass the Gryphline launcher entirely (once the game is installed):

```bash
./scripts/make-launcher-app.sh --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" --gfxargs "-force-d3d11"
```bash

This creates a new `Arknights Endfield.app` that launches the game directly.

### Performance Monitoring

To monitor performance while playing:
1. Enable the in-game FPS counter (Settings → Graphics → Show FPS)
2. Use macOS Activity Monitor to check CPU/GPU usage
3. Run in terminal:
   ```bash

# Check swap usage

   sysctl vm.swapusage
   
# Check memory pressure

   memory_pressure | tail -1
   
# Check GPU utilization

   ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```text

## Tips for Optimal Performance

1. **Always use DXMT backend** with `-force-d3d11` for best FPS and lowest RAM usage
2. **Avoid NVIDIA DLSS** - use TAAU or AMD FSR3 for upscaling
3. **Close background applications** before launching (especially browsers and Discord)
4. **Set render scale to 80%** if experiencing stutters on lower-end Macs
5. **Enable MSync** in bottle settings (already default)
6. **Keep the game patched** - check for updates on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
7. **Monitor temperatures** - sustained play will reach ~90°C on actively cooled Macs (normal)

## Related Documentation

- [Installation Guide](../project-information/installation.md) - Complete setup instructions
- [Graphics Performance](../project-information/graphics-performance.md) - Detailed backend comparison and optimization
- [Troubleshooting](../project-information/troubleshooting.md) - Solutions to common problems
- [Performance on 16GB Macs](../project-information/14-performance-on-16gb-macs.md) - Specific guidance for memory-constrained systems
- [Launch Script Reference](../scripts/README.md) - Details on all available scripts

> **[!TIP]**  
> For the best experience, launch the game using the double-clickable `Arknights Endfield.app`, ensure DXMT backend is selected, use TAAU for upscaling, and close all unnecessary background applications before playing.
