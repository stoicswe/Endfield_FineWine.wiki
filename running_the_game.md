# Running the Game

Once you have successfully built the patched Wine, deployed it into CrossOver, created the bottle, and installed the game via the Gryphline launcher, you're ready to run Arknights: Endfield on your Apple Silicon Mac. This guide covers the proper way to launch the game, important settings to ensure stability and performance, and troubleshooting common runtime issues.

## 🚀 Recommended Launch Method: Gryphline Launcher

The **Gryphline launcher** is the recommended way to start the game as it properly sets up the working directory and session environment.

### Step-by-Step Instructions

1. **Launch the patched CrossOver application**
  - Open `/Applications/CrossOver_Endfield_Patch.app` (NOT the stock CrossOver app)
  - Wait for the CrossOver interface to load completely

2. **Select the correct bottle**
  - In the CrossOver sidebar, select the bottle named `Arknights Endfield`
  - Verify that the bottle shows as "Windows 11 64-bit" in its details

3. **Launch the Gryphline launcher**
  - Double-click the `GRYPHLINK` application icon within the bottle
  - Wait for the launcher to fully initialize (this may take 10-20 seconds)

4. **Configure the launch settings**
  - **Critical:** Click the dropdown arrow next to the **Start** button
  - Select **"Launch with DirectX 11"** from the menu
  - This adds the `-force-d3d11` flag which is required for proper rendering
  - *Do not use the plain Start button* as it launches the default Vulkan renderer which requires a newer MoltenVK than CrossOver ships

5. **Start the game**
  - Click the **Start** button (now configured to launch with DirectX 11)
  - The game should proceed to the login screen
  - Enter your credentials and begin playing

![Gryphline launcher with DirectX 11 selected](./docs/launch-with-dx11.png)

## 🔧 Alternative Launch Methods

While the Gryphline launcher is recommended, you can also launch the game directly using these methods:

### Using the Helper Script (Recommended for Advanced Users)

The repository provides a convenience script that handles environment setup, cleanup, and debugging:

```bash

# Basic launch (recommended for most users)

./scripts/launch-endfield.sh

# Launch with light debugging (shows Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Launch with full debugging (verbose output - use for troubleshooting)

DEBUG=1 ./scripts/launch-endfield.sh

# Launch with custom graphics arguments (e.g., to test Vulkan)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```yaml

The script automatically:
- Sets up the proper Wine environment
- Adds `-force-d3d11` unless overridden by `GFXARGS`
- Handles wineserver cleanup before and after launch
- Configures debug logging based on the `DEBUG` variable
- Launches via the Gryphline launcher for proper working directory

### Direct Wine Invocation (For Troubleshooting)

For advanced troubleshooting, you can invoke Wine directly:

```bash

# Set up environment variables

export CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
export WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Launch the game directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

> ⚠️ **Warning:** Direct invocation bypasses the launcher's working directory setup, which may cause issues with file paths and saved settings. Use this method only for debugging specific problems.

## ⚙️ Critical Game Settings

To ensure the game runs properly and maintains good performance, you must configure these settings **within the game**:

### Graphics API Setting (Most Important)

1. From the game's main menu, go to **Settings** → **Graphics**
2. Set **Rendering API** to **DirectX 11**
  - *This is mandatory* - the game defaults to Vulkan/DX12 which will not work properly
  - The setting persists between sessions, so you only need to do this once
  - If you see a white/black screen after launching, this setting was likely reset to Vulkan

### Recommended Graphics Configuration

For optimal performance and stability on Apple Silicon:

| Setting | Recommended Value | Notes |
|---------|-------------------|-------|
| **Rendering API** | DirectX 11 | Mandatory for proper rendering |
| **Resolution** | Native or 1080p | Lower if experiencing VRAM pressure |
| **Render Scale** | 80-100% | Reduce to 70% if needed for performance |
| **FPS Limit** | 120 | Matches typical refresh rates |
| **V-Sync** | Off | Can cause input lag; use FSR3/TAAU for smoothness |
| **Texture Quality** | Medium (16GB Mac) / High (24GB+ Mac) | Primary memory lever |
| **Shadow Quality** | Low | Reduces CPU/main thread load |
| **Vegetation Density** | Low | Reduces draw calls |
| **Global/Teammate Skill Effects** | Low | Reduces particle effects load |
| **Upscaling Method** | TAAU or AMD FSR3 | **Do not use NVIDIA DLSS** (causes black screen) |
| **AMD FSR3** | Native AA or Quality | Best balance of quality/performance |
| **Image Enhancement** | Sharpening 0.3 | Compensates for softness from upscaling |

> [!IMPORTANT]
> **Never enable NVIDIA DLSS** in the game's graphics settings when using DXMT or D3DMetal backends. It requires actual NVIDIA tensor cores and will cause a complete black screen. Use **TAAU** (built-in) or **AMD FSR3** (shader-based) instead.

## 🧪 Troubleshooting Common Runtime Issues

### Game Launches to White/Black Screen

**Cause:** The game has reset its renderer to Vulkan or DirectX 12 (common after updates)

**Solution:**
1. Exit the game completely
2. Launch via Gryphline launcher
3. Click the dropdown next to Start → **"Launch with DirectX 11"**
4. In-game, go to Settings → Graphics → Set **Rendering API** to **DirectX 11**
5. Start the game

### Game Crashes Immediately After Launch

**Cause:** Missing or corrupted `unityplayer.dll` (error 1114)

**Solutions:**
1. Ensure you're launching via `/Applications/CrossOver_Endfield_Patch.app` (not stock CrossOver)
2. Verify you're using the Gryphline launcher's "Launch with DirectX 11" option
3. Check that you haven't manually replaced any DLLs in the bottle
4. If you manually swapped DLLs, restore them from a fresh CrossOver copy:
   ```bash
   ditto --noextattr --noqtn /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
     "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll"
```bash

### Game Freezes with Sound Still Playing

**Cause:** Memory pressure freeze on systems with limited RAM (especially 16GB Macs)

**Solutions:**
1. Force-quit the game (`Cmd+Option+Esc` → select Endfield.exe → Force Quit)
2. Quit all background applications (browsers, Discord, Slack, etc.)
3. Reduce in-game settings:
  - Texture Quality → Low/Medium
  - Render Scale → 70-80%
  - Shadow Quality → Very Low
  - Vegetation Density → Low
4. Launch the game immediately after booting with minimal background processes

### Mods Not Loading (EFMI/XXMI)

**Cause:** Incorrect mod chain configuration or missing backend files

**Solutions:**
1. Verify you've enabled mod chain support:
   ```bash
   ./scripts/swap-into-crossover.sh --mod-chain
```bash
   Or use the FineWine Patcher.app → Mod chain (EFMI) section → Apply
2. Check that `EFMI/d3d11_log.txt` contains:
```bash
   Proxy loading active, Forcing load_library_redirect=0
```text
3. Ensure you launched via XXMI with the chain applied (not direct `Endfield.exe`)
4. If EFMI updated and overwrote your settings, re-apply the mod chain

### High CPU Usage/Thermal Throttling

**Normal Behavior:** Expect sustained high CPU usage (one core at ~100%) due to Rosetta 2 translation overhead

**Mitigation Strategies:**
1. Ensure your Mac is on a hard, flat surface for proper ventilation
2. Use a laptop stand or cooling pad if available
3. Keep the game window in focus (backgrounding reduces priority)
4. Close all non-essential applications before launching
5. Consider setting a lower FPS cap (60 FPS) in-game for steadier pacing
6. Monitor temperatures with `sudo powermetrics --samplers smc` - sustained 90-95°C is normal but avoid >100°C

## 📊 Performance Monitoring

To monitor performance while playing, you can use these built-in macOS tools:

### Activity Monitor

- Check CPU usage of `wineserver` and `Endfield.exe` processes
- Monitor memory pressure and swap usage
- Watch for sustained high CPU on specific processes

### Terminal Commands

```bash

# Check memory pressure

memory_pressure | tail -1

# Check swap usage

sysctl vm.swapusage

# Check GPU utilization (requires admin)

sudo powermetrics --samplers gpu_power

# Check Endfield-specific processes

ps -M -p $(pgrep -f Endfield.exe)
```bash

### In-Game Diagnostics

Enable the FPS counter in-game:
1. Settings → Graphics → Advanced
2. Toggle **Show FPS** to On
3. Position the counter where it doesn't obstruct gameplay

## 🔄 Restarting/Cleaning Up

If you encounter issues or need to reset the game state:

### Normal Exit

- Always exit through the game's menu → **Quit Game**
- This ensures proper saving and cleanup

### Force Quit (If Frozen)

1. Press `Cmd+Option+Esc`
2. Select `Endfield.exe` from the list
3. Click **Force Quit**
4. Wait 10-15 seconds before relaunching to allow resources to clear

### Manual Cleanup (Advanced)

If wineserver processes persist after force-quit:
```bash

# Find the CrossOver root for your bottle

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"

# Kill the wineserver process

"$CXR/bin/wineserver" -k

# Optional: Clear temporary shader cache (will cause recompilation on next launch)

# rm -rf "$WINEPREFIX/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"

```bash

## 💡 Pro Tips for Optimal Experience

1. **Launch Sequence:** Always launch the patched CrossOver app first, then the Gryphline launcher from within it
2. **Working Directory:** The Gryphline launcher sets up the correct working directory - avoid launching `Endfield.exe` directly unless troubleshooting
3. **Settings Persistence:** Your DirectX 11 setting will persist between sessions, but major game updates may reset it
4. **Background Apps:** Quit browsers, chat apps, and creative software before playing to minimize memory pressure
5. **Thermal Management:** Play in a cool environment and ensure vents are unobstructed
6. **Regular Updates:** Check the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) for updated patchers that may include performance improvements
7. **Bottle Maintenance:** Periodically check bottle health via CrossOver → Bottles → Arknights Endfield → Info → Check for issues

## 🔗 Related Documentation

- [Installation Guide](./installation.md) - Complete setup instructions
- [Graphics Performance](./graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](./troubleshooting.md) - Solutions to common problems
- [Performance on 16GB Macs](./14-performance-on-16gb-macs.md) - Specific guidance for memory-constrained systems
- [Launch Script Reference](../scripts/README.md) - Details on `launch-endfield.sh` and other helper scripts

> [!NOTE]
> Remember that Arknights: Endfield is constantly updated. After major game patches, you may need to:
> 1. Re-verify your DirectX 11 setting in-game
> 2. Check if the mod chain still works (if using EFMI/XXMI)
> 3. Monitor for any new launcher or game-specific issues reported in the [Issues section](https://github.com/stoicswe/Endfield_FineWine/issues)
>
> The anti-cheat compatibility is maintained through the patched Wine modules, so game updates typically don't break the core functionality as long as you're using the DirectX 11 renderer.
