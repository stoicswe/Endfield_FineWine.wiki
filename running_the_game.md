# Running the Game

Once you've successfully built the patched Wine, deployed it into CrossOver, and created the Arknights Endfield bottle with the Gryphline launcher installed, you're ready to run the game. This guide covers the proper way to launch Arknights: Endfield on your Apple Silicon Mac using the Endfield_FineWine setup.

## ✅ The Critical Requirement: DirectX 11 Mode

**Arknights: Endfield must be run in DirectX 11 mode** to work correctly with the patched CrossOver Wine. The game defaults to Vulkan or DirectX 12 renderers, which fail under CrossOver 26.2:

- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` error
- **Native Vulkan** → MoltenVK also fails to render properly

Only the **DirectX 11** renderer works reliably, utilizing the mature D3DMetal/DXMT translation path.

> ⚠️ **Important**: Setting the CrossOver graphics backend to D3DMetal alone is **not sufficient**—the game itself must be configured to use DirectX 11.

## 🚀 Recommended Launch Method: Gryphline Launcher

The recommended way to launch the game is through the Gryphline launcher within your patched CrossOver bottle:

1. **Launch the patched CrossOver application**:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
   *Do not use the stock CrossOver.app—it lacks the necessary patches for ACE anti-cheat compatibility.*

2. **Select your bottle**:
   In the CrossOver interface, select the **"Arknights Endfield"** bottle from your bottle list.

3. **Launch the Gryphline launcher**:
   Double-click **GRYPHLINK** in the bottle's applications list.

4. **Configure DirectX 11 launch**:
  - Click the **dropdown arrow** next to the **Start** button
  - Select **"Launch with DirectX 11"**
  - *This automatically adds the `-force-d3d11` launch argument*

   ![Launch with DirectX 11 dropdown](https://via.placeholder.com/400x200/text=Launch+with+DirectX+11+dropdown)

5. **Start the game**:
   Click the **Start** button (now configured to launch with DirectX 11)

The game should now proceed to the login screen and be fully playable.

## 🔧 Alternative Launch Methods

### Using the Launch Script

For convenience, use the provided launch script which handles wineserver cleanup, graphics arguments, and optional debug logging:

```bash

# Basic launch (recommended for regular play)

./scripts/launch-endfield.sh

# Launch with light debug logging (Wine errors only - safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Launch with full debug logging (heavy output - use for troubleshooting only)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom graphics arguments (override default -force-d3d11)

GFXARGS="-force-d3d11 -some-other-arg" ./scripts/launch-endfield.sh
```bash

### Direct Wine Invocation

For advanced users or debugging scenarios, you can invoke Wine directly:

```bash

# Set the path to your patched CrossOver's wine binary

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch Endfield.exe with DirectX 11 forced

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> 💡 **Note**: When launching `Endfield.exe` directly, you **must** include `-force-d3d11` and ensure you're launching from the correct working directory. The Gryphline launcher handles this automatically, which is why it's the recommended method.

## 🖥️ Graphics Configuration

While the game must be launched in DirectX 11 mode, you can optimize your graphics experience through CrossOver's bottle settings:

1. **Access bottle settings**:
  - In CrossOver, select your "Arknights Endfield" bottle
  - Click the gear icon (⚙️) → **"Edit Bottle"**
  - Go to the **"Graphics"** tab under "Advanced Settings"

2. **Recommended settings**:
  - **Graphics Backend**: `D3DMetal` (recommended) or `DXMT`
  - **DLSS (MetalFX)**: Enable if your Mac supports it (provides performance boost via Apple's MetalFX)
  - **MSync**: Enable for improved frame pacing
  - **High Resolution Mode**: **Disable** (causes white screens - see [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

These settings are automatically configured by `./scripts/create-bottle.sh`, but can be adjusted manually if needed.

## 📝 Important Notes

### Working Directory Matters

Launching `Endfield.exe` directly without the proper working directory can cause `unityplayer.dll` initialization failures (Windows error 1114). Always prefer:
- The Gryphline launcher (method 1 above)
- The `launch-endfield.sh` script (method 2 above)
- Direct Wine invocation with proper `--cx-app` path (method 3 above)

### Game Updates May Reset Renderer

After game updates, Endfield may reset its renderer back to Vulkan or DirectX 12, causing a white/blank screen. If this happens:
1. Launch via the Gryphline launcher
2. Use the dropdown next to Start → **"Launch with DirectX 11"**
3. The setting should persist in-game, but you may need to re-select it after major updates

### Avoid Manual DLL Replacement

**Do not** manually replace `d3d11.dll`, `d3d12.dll`, or `dxgi.dll` in your CrossOver bottle with Apple GPTK copies. This breaks `unityplayer.dll` initialization (error 1114). The patched Wine setup relies on CrossOver's own backend mechanism for D3DMetal translation.

## 🐛 Troubleshooting While Running

If you encounter issues during gameplay, consult the [troubleshooting guide](troubleshooting.md) for solutions to common problems including:

- White/blank screens after game updates
- `unityplayer.dll` "missing or corrupt" errors (error 1114)
- High Resolution Mode causing white screens
- Black screens on later launches (fixed by clearing game registry data)
- Two copies of the game running simultaneously causing file access conflicts
- Freezes on 16GB Macs due to memory pressure

### Capturing Logs for Debugging

To capture logs when encountering issues:

```bash

# Light debugging (recommended for ongoing monitoring)

DEBUG=light ./scripts/launch-endfield.sh 2> ~/endfield_light.log

# Full debugging (for detailed troubleshooting)

DEBUG=1 ./scripts/launch-endfield.sh 2> ~/endfield_full.log

# Using the capture failure script (for crash analysis)

./scripts/01-capture-failure.sh
```bash

Logs will be saved to the specified files or to a timestamped directory when using the capture script.

## 🔄 Restarting the Game

If you need to restart the game:

1. **Quit completely**: Ensure no Endfield processes are running
   ```bash

# Check for running processes

   pgrep -f Endfield
   
# If any exist, terminate them

   pkill -f Endfield
```html

2. **Restart using your preferred method** from the sections above

> 💡 **Tip**: The `launch-endfield.sh` script automatically handles wineserver cleanup, making restarts cleaner.

## 🎮 In-Game Settings

Once running, you can adjust graphics settings within Endfield itself:

- **Access settings**: Press `Esc` → Gear icon (Settings)
- **Graphics tab**: Adjust quality settings as needed for your Mac's capabilities
- **Critical setting**: Verify **Renderer** is set to **DirectX 11** (should persist from launch)

For performance tips on memory-constrained Macs (16GB models), see [Performance on 16GB Macs](14-performance-on-16gb-macs.md).

## 🔗 Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics & Performance](graphics-performance.md) - Backend selection and optimization
- [Troubleshooting](troubleshooting.md) - Solutions to common issues
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained optimization
- [Launch Script Reference](../scripts/README.md) - Details on `launch-endfield.sh` and other scripts

By following these guidelines, you should be able to consistently launch and enjoy Arknights: Endfield on your Apple Silicon Mac with the Endfield_FineWine setup. Remember: **always launch with DirectX 11 mode enabled** for the best experience.
