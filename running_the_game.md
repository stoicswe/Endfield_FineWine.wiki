# Running the Game

Once you have successfully installed the patched CrossOver build and created the Arknights Endfield bottle with the Gryphline launcher installed, follow these instructions to run the game.

## Prerequisites

Before attempting to run the game, ensure you have completed the following steps:

1. [Built the patched Wine](./installation.md#1-build-the-patched-wine)
2. [Deployed it into CrossOver](./installation.md#2-deploy-into-crossover---scripted-recommended)
3. [Created the bottle and installed the game](./installation.md#4-create-the-bottle-and-install-the-game)

**Important:** You must run the game through `CrossOver_Endfield_Patch.app`, **not** the stock `CrossOver.app`. The stock version lacks the necessary patches to bypass the VMProtect protector and ACE anti-cheat.

## Launch Methods

### Recommended: Using the Gryphline Launcher

This is the preferred method as it properly sets up the game's working directory and session:

1. Launch `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver app)
2. Select the **Arknights Endfield** bottle from the bottle list
3. Double-click **GRYPHLINK** to launch the Gryphline launcher
4. **Critical:** Use the dropdown next to the Start button and select **"Launch with DirectX 11"**
  - This launches the game with the `-force-d3d11` argument
  - The plain Start button uses the game's default Vulkan renderer, which will show a white screen under CrossOver 26.2

![Gryphline launcher with DirectX 11 option highlighted](../assets/gryphline-directx11.png)

### Alternative: Direct Execution

If you prefer to launch the game executable directly (though the launcher method is recommended):

```bash

# Using the provided helper script (recommended)

./scripts/launch-endfield.sh

# Or invoking wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Finder Integration

You can also launch the patched CrossOver app from Finder and start Endfield from its bottle as usual, **but remember to**:
1. Select the Arknights Endfield bottle
2. Launch GRYPHLINK
3. Use the dropdown next to Start → "Launch with DirectX 11"

## Critical: DirectX 11 Requirement

**This is the most important setting for getting the game to render properly:**

Endfield defaults to Vulkan/DirectX 12 rendering, but **neither works correctly under CrossOver 26.2**:
- DirectX 12 → `vkd3d` fails to compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Native Vulkan → MoltenVK also fails to render properly

**You MUST run the game in DirectX 11 mode** to get proper rendering through the D3DMetal/Metal path.

### How to Ensure DirectX 11 is Used

1. **Launcher Method (Recommended):** Always use the "Launch with DirectX 11" option in the Gryphline launcher dropdown
2. **Direct Launch:** Always include `-force-d3d11` when launching `Endfield.exe` directly
3. **In-Game Settings:** You can also set this in the game's graphics settings menu (it will persist between sessions)

> ⚠️ **Warning:** Game updates may reset the renderer back to Vulkan/DirectX 12. If you encounter a white/blank screen after an update, return to the launcher and reselect "Launch with DirectX 11".

### What NOT to Do

Do **not** attempt to fix rendering issues by:
- Overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with Apple GPTK copies
  - This breaks `unityplayer.dll` initialization (Windows error 1114)
  - These DLLs are only meant to be loaded through CrossOver's own backend mechanism
- Changing the CrossOver bottle's graphics backend setting alone
  - This does not reroute the game's DX12 off `vkd3d`; the game itself must be in DirectX 11 mode

## Troubleshooting Common Launch Issues

### White/Blank Screen

**Cause:** Game is running in Vulkan or DirectX 12 mode (most common after game updates)

**Solution:**
1. Launch via Gryphline launcher
2. Select "Launch with DirectX 11" from the dropdown next to Start
3. If the issue persists, verify you're using `CrossOver_Endfield_Patch.app`, not stock CrossOver

### `unityplayer.dll` Missing or Corrupt (Error 1114)

**Cause:** Usually from launching `Endfield.exe` directly without proper working directory, or from manually swapping graphics DLLs

**Solution:**
1. Always launch via the Gryphline launcher when possible
2. If launching directly, use the full path with `--cx-app` as shown above
3. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app` backup
4. Launch via the Gryphline launcher

### Black Screen on Later Launches

**Cause:** Corrupted game settings/login cache

**Solution:**
1. Open CrossOver → Run Command → `regedit`
2. Delete these registry keys:
  - `HKEY_CURRENT_USER\Software\Gryphline\Endfield`
  - `HKEY_CURRENT_USER\Software\Gryphline\sdk_data\...` (settings and login cache)
3. Launch the game again and log in fresh

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Broken code signature after manual modifications

**Solution:**
1. Do **not** move the app to Trash when this error appears
2. Click Cancel instead
3. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
4. If you manually edited files inside the app, re-seal with:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

## Debug Logging

To help diagnose issues, you can enable various levels of logging:

### Light Debug Logging (Recommended for gameplay)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash
- Shows Wine errors only
- Lightweight enough to leave enabled while playing

### Full Debug Logging

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash
- Shows complete CrossOver log
- Heavy overhead; use only for troubleshooting

### Direct Wine Invocation with Custom Channels

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash
> **Note:** Do not use `WINEDEBUG` environment variable with CrossOver's wine wrapper, as it overwrites this variable. Use `--debugmsg` instead.

## Performance Tips

Once the game is launching and rendering properly:

### Memory Management (Especially on 16GB Macs)

- Quit memory-intensive applications before playing (browsers, chat apps, Creative Cloud, etc.)
- Monitor memory pressure using `memory_pressure` command
- If experiencing freezes with sound still playing, force-quit and free memory before relaunching

### Graphics Settings for Better Performance

- **Texture Quality:** Main memory consumer; set to Medium or Low on 16GB Macs
- **Shadow Quality, Scene Details, Vegetation Density:** Add draw calls; lower these first if main thread is bottleneck
- **Resolution:** GPU has headroom; feel free to increase if memory allows
- **DLSS:** Works via MetalFX; try DLAA for best image quality or Quality mode for better FPS
- **High Resolution Mode:** **Leave disabled** (causes white screen - see [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

## Related Documentation

- [Installation Guide](./installation.md) - Complete setup instructions
- [Graphics & Performance](./graphics-performance.md) - Backend selection and optimization
- [Troubleshooting Guide](./troubleshooting.md) - Solutions to common problems
- [Performance on 16GB Macs](./14-performance-on-16gb-macs.md) - Memory-constrained system tips
- [Launch Script Reference](../scripts/README.md) - Details on helper scripts

## Verifying Your Setup

To confirm you're running with the correct configuration:

1. Check that you're launching from `/Applications/CrossOver_Endfield_Patch.app`
2. Verify the game is using DirectX 11 (via launcher dropdown or `-force-d3d11`)
3. Look for this line in your debug log:
```yaml
   set_graphics_backend using d3dmetal as the graphics backend
```text
4. The game should reach the login screen without white/black screens or immediate crashes

If you encounter issues not covered here, please consult the [Troubleshooting Guide](./troubleshooting.md) or capture a debug log and [open an issue](https://github.com/stoicswe/Endfield_FineWine/issues).
