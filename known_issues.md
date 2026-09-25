# Known Issues

This page documents common, well-documented issues encountered when running Arknights: Endfield through Endfield_FineWine, along with their verified solutions. For issues not covered here, see the full [troubleshooting guide](troubleshooting.md) or capture logs for bug reporting.

## Graphics Issues

### White/Blank Screen After Game Updates

**Symptoms:** Game shows a white or blank screen after launching, particularly following an Arknights: Endfield update.

**Cause:** The game update resets the renderer to Vulkan or DirectX 12, which don't work properly under CrossOver 26.3 (DX12 → `vkd3d` can't compile DXIL/SM6 shaders → `Cannot load DXIL conversion library`; Vulkan needs newer MoltenVK).

**Solution:**
1. Launch the game through the Gryphline launcher
2. Click the dropdown next to the Start button
3. Select **"Launch with DirectX 11"**
4. Alternatively, launch with `-force-d3d11` using `./scripts/launch-endfield.sh`

> **Do not** attempt to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with Apple GPTK copies — this breaks `unityplayer.dll` initialization (Windows error 1114). Those DLLs are only meant to load through CrossOver's own backend mechanism.

### Vulkan Mode Black Screen After FPS/V-Sync Changes

**Symptoms:** Screen goes black when changing FPS or V-Sync settings in Vulkan mode, though game audio may continue.

**Cause:** CrossOver's bundled MoltenVK doesn't survive swapchain recreation.

**Solutions:**
1. Force-quit the game using:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Implement one of these fixes:
  - Install MoltenVK 1.4.2 or newer
  - Use the patched MoltenVK from this repository (`scripts/package.sh` + `scripts/apply-modules.sh`)
  - Switch to DirectX 11 mode (recommended for
