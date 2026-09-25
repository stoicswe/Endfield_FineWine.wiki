# Known Issues

Common failures when running Arknights: Endfield through the patched CrossOver build, and what to do about them. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in [installation.md](installation.md).

## Setup & Deployment

### CrossOver Version Mismatch

**Issue:** "CrossOver.app is version X, expected 26.3"

**Symptoms:** The swap needs a matching Wine ABI. The patched Wine build is specifically for CrossOver 26.3.

**Solution:**
1. Uninstall any existing CrossOver
2. Install **exactly CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover)
3. Re-run `./scripts/swap-into-crossover.sh` to rebuild the patched app

### Damaged Bundle Issues

**Issue:** "CrossOver_Endfield_Patch is damaged and can't be opened" (over and over) / binaries killed with exit 137

**Symptoms:** The patched bundle's signature seal is missing or broken. macOS reports the app as damaged and prevents launch.

**Solution:**
1. **Click Cancel** (not *Move to Trash*) when the damage dialog appears
2. Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle
3. If you edited files inside the patched app manually:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash
4. For manual re-sealing:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE Anti-Cheat Issues

**Issue:** ACE "driver error 13" comes back

**Symptoms:** The game fails to launch with ACE driver errors, even after applying patches.

**Solution:**
1. Verify the swap paths are correct
2. Ensure you're launching the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock `CrossOver`
3. Check that the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are properly swapped in
4. Confirm the patched app verifies with `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

### GRYPHLINK Not Listed in Bottle

**Issue:** CrossOver shows only "Uninstall GRYPHLINK" but GRYPHLINK isn't listed in the bottle

**Symptoms:** The launcher isn't registered with CrossOver's menus after installation.

**Solution:**
```bash
/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" \
  --install
```bash

Then reopen the bottle's page and verify GRYPHLINK appears in the list.

## In-Game Graphics

### White / Blank Screen (Very Common After Game Updates)

**Issue:** The game shipped an update that reset its renderer to Vulkan or DirectX 12, and neither works well under CrossOver 26.3.

**Symptoms:** White/blank screen after game update, regardless of graphics settings.

**Solution:**
1. **Run the game in DirectX 11 mode** - this is the only supported renderer
2. Use the Gryphline launcher's **"Launch with DirectX 11"** option (dropdown next to Start button)
3. Or launch with `-force-d3d11` flag:
   ```bash
   ./scripts/launch-endfield.sh
```bash
4. Set the renderer to DirectX 11 in the game's graphics settings (persists in `Software\Gryphline\Endfield`)

**Why this happens:**
- DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Native Vulkan → MoltenVK also fails
- DX11 uses the mature D3DMetal/DXMT path and renders correctly

**Do NOT attempt to fix by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with apple_gptk copies** - this breaks `unityplayer.dll` init (Windows error 1114).

### UnityPlayer.dll "Missing or Corrupt" (Error 1114)

**Issue:** DLL-init failure, usually from swapping graphics DLLs or launching without proper working directory.

**Symptoms:** Error 1114 "The procedure entry point could not be located" or similar.

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock `CrossOver.app`
2. Launch via the Gryphline launcher (not directly from `Endfield.exe`)
3. Ensure the game's working directory is set correctly

### High Resolution Mode

**Issue:** The bottle's Advanced Settings renders a white screen

**Solution:** Leave High Resolution Mode **off** (see issue #2 in the repository)

### Black Screen on Later Launches

**Issue:** Black screen on subsequent launches after initial successful launch

**Symptoms:** Game launches fine initially, but subsequent launches show black screen.

**Solution:**
1. Delete the game's registry data:
  - `HKCU\Software\Gryphline\Endfield`
  - `HKCU\Software\Gryphline\sdk_data\...` (settings and login cache)
2. Use CrossOver → *Run Command* → `regedit` to clear these
3. Log in again to reset in-game settings

## General Issues

### Two Copies of the Game Running

**Issue:** Multiple instances fighting over the same files

**Symptoms:** "The process cannot access the file..." errors in `Player.log`

**Solution:**
1. Quit both instances
2. Start only one instance
3. Use the Gryphline launcher for the primary game session

### Freeze with Sound Playing on 16 GB Macs

**Issue:** Memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

**Symptoms:** Game freezes while sound continues playing, CPU maxed out

**Solution:**
1. Force-quit the game
2. Free memory (close other applications)
3. Relaunch the game
4. Consider reducing in-game texture quality settings

### Graphics Backend Issues

**Issue:** Setting CrossOver backend to D3DMetal doesn't reroute game's DX12 off vkd3d

**Symptoms:** White screen persists even with D3DMetal backend selected

**Solution:**
1. Force DirectX 11 mode via launcher or `-force-d3d11` flag
2. The game-side DX11 setting is the fix, not the CrossOver backend selection
3. Verify the game is actually using DX11 (check launcher dropdown)

## Debug Logging

### Capturing Debug Logs

**Lightweight Debug (Wine errors only):**
```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

**Full Debug (Complete CrossOver log):**
```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

**Direct Wine Calls:**
```bash

# For direct wine calls, use --debugmsg instead of WINEDEBUG

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

**Important:** CrossOver's wrapper overwrites the `WINEDEBUG` environment variable. Use `--debugmsg` for direct calls, not `WINEDEBUG`.

## Common Error Messages & Solutions

| Error Message | Likely Cause | Solution |
|---------------|--------------|----------|
| "CrossOver.app is version X, expected 26.3" | Version mismatch | Install CrossOver 26.3 exactly |
| "CrossOver_Endfield_Patch is damaged" | Broken signature seal | Re-run swap script or re-sign |
| "driver error 13" | ACE anti-cheat failure | Verify patched modules are loaded |
| "missing or corrupt unityplayer.dll" | Graphics DLL swap | Restore default DLLs, use launcher |
| "Cannot load DXIL conversion library" | DX12/Vulkan rendering | Force DirectX 11 mode |
| "white screen" | Wrong renderer | Use DirectX 11, check game settings |
| "stack overflow" | Protector fault | This is the stage-1 issue (see docs/12) |

## Additional Resources

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Graphics backend details
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained Mac guidance
- [Technical Architecture](technical.md) - Under-the-hood details
- [Troubleshooting](troubleshooting.md) - Additional troubleshooting information

## Getting Help

If you're encountering an issue not covered here:

1. **Capture debug logs** using the methods above
2. **Check the game version** - recent updates can reset graphics settings
3. **Verify CrossOver version** - ensure you're using 26.3
4. **Restart both the game and CrossOver** - sometimes clears temporary issues
5. **Check for macOS updates** - newer versions may fix compatibility issues

For the most up-to-date information and community support, refer to the repository's issue tracker and documentation.
