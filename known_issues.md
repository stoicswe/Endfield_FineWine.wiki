# Troubleshooting

Common failures when running Arknights: Endfield through the patched CrossOver build, and what to do about them. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in [installation.md](installation.md).

## Setup & deployment

### "CrossOver.app is version X, expected 26.2" — the swap needs a matching Wine ABI. Install CrossOver 26.2.

The patched Wine modules are built against CrossOver 26.2's specific Wine ABI. Using a different version will result in compatibility issues or crashes.

### "CrossOver_Endfield_Patch is damaged and can't be opened" (over and over) / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it (it moves an old copy macOS won't let it delete to the Trash). If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

Details: [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app. Ensure you're using `CrossOver_Endfield_Patch.app` and not the stock CrossOver application.

### Start programs from the CrossOver window, not from the per-program app stubs

CrossOver creates per-program app stubs in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find). Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged. Always launch applications through the CrossOver interface rather than using these stubs.

### GRYPHLINK isn't listed in the bottle

The launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line). Re-register them, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

## In-game graphics

### White / blank screen (very common after a game update)

The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.2 (DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`; native Vulkan → MoltenVK also fails).

**Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`. DX11 uses the mature D3DMetal/DXMT path and renders correctly. Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**); those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism. Background: [graphics-performance.md](graphics-performance.md).

### `unityplayer.dll` "missing or corrupt" (error 1114)

A DLL-init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.

### High Resolution Mode renders a white screen

Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). High Resolution Mode quadruples the pixel count and causes rendering issues with the current configuration.

### Black screen on later launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was to delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `...\Gryphline\sdk_data\...` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

## General

### Two copies of the game running

e.g. a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`); quit both and start one.

### Freeze with sound still playing on a 16 GB Mac

The memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md); force-quit, free memory, relaunch.

### Something else?

Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue. How the capture loop was used to find the original failure: [10-milestone-1-results.md](10-milestone-1-results.md).

## Graphics backend selection

If you're experiencing rendering issues, ensure you've selected the correct graphics backend:

1. Open CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**
2. Choose **D3DMetal** (recommended) or **DXMT** for DirectX 11
3. Enable **DLSS (MetalFX)** and **MSync** for better performance

Remember: Endfield must run in DirectX 11 mode. The plain Start button uses Vulkan/DX12 which causes white screens. Always use the **Launch with DirectX 11** option in the Gryphline launcher.

## Memory management on 16GB Macs

On memory-constrained systems, you may experience freezes or performance issues. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for:

- Recommended graphics settings that reduce memory usage
- How to identify memory pressure before it causes freezes
- Performance optimization tips for unified memory architecture

## Code signing issues

If you encounter persistent "damaged" errors after modifications:

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# Remove Finder info

xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app

# Re-sign the bundle

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify the signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

## Registry fixes

For persistent black screen issues, you can reset game settings via registry:

1. Open CrossOver
2. Select the Arknights Endfield bottle
3. Choose *Run Command*
4. Execute: `regedit`
5. Navigate to and delete:
  - `HKEY_CURRENT_USER\Software\Gryphline\Endfield`
  - `HKEY_CURRENT_USER\Software\Gryphline\sdk_data`
6. Restart the game and log in again

## Additional resources

- [Installation & setup](installation.md) - Full requirements and build instructions
- [Graphics & performance](graphics-performance.md) - Backend selection and GPTK4 integration
- [Working solution](13-working-solution.md) - The complete patch set and deployment process
- [References](references.md) - Primary sources and documentation
