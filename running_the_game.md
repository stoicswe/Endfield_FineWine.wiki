# Running Arknights: Endfield on macOS

This page covers how to actually **run the game** after you've built and deployed the patched CrossOver Wine. It assumes you've completed the [installation](installation.md) steps and have the patched CrossOver app and bottle ready.

## 🚀 Quick Launch

Once you have the patched CrossOver app (`CrossOver_Endfield_Patch.app`) and the `Arknights Endfield` bottle set up, you can start the game in several ways:

### Using the Launch Script (Recommended)

```bash
./scripts/launch-endfield.sh
```

This script handles:
- Wine server cleanup
- Graphics argument injection (`-force-d3d11`)
- Debug logging setup
- Proper bottle targeting

### Direct Wine Invocation

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```

### Through the Gryphline Launcher

1. Open CrossOver_Endfield_Patch.app
2. Navigate to the `Arknights Endfield` bottle page
3. Click **Start** (or select **Launch with DirectX 11** from the dropdown)

> **Note:** The launcher's Chromium/QtWebEngine renderer may crash on the GUI path. If it does, use the direct `wine` path instead (see [Launcher Crash Workaround](15-launcher-qtwebengine-crash.md)).

## 📋 Launch Options & Graphics Backends

### Required: `-force-d3d11`

Endfield defaults to **Vulkan** or **DirectX 12**, neither of which work properly under CrossOver 26.3:

- **DX12** → White/blank screen (`vkd3d` can't compile DXIL/SM6 shaders)
- **Vulkan** → Works through patched MoltenVK, but DX11 is more tested and stable

Always launch with `-force-d3d11` or select **"Launch with DirectX 11"** in the launcher dropdown.

### Graphics Backend Selection

After launching with DX11, set the CrossOver bottle backend:

| Backend | Flag | When to Use |
|---------|------|-------------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` | **Recommended.** Best performance, lowest RAM usage (~8-12 GB). Use TAAU or FSR3 for upscaling. |
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` | Good fallback. Use with GPTK4 for improved performance. |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | Works but extra Vulkan→MoltenVK hop. No DLSS support. |

Set the backend via:
- **GUI:** CrossOver → Bottle → Advanced Settings → Graphics
- **CLI:** `CX_GRAPHICS_BACKEND=dxmt scripts/launch-endfield.sh`
- **Config:** Add to bottle's `cxbottle.conf`

### Upscaling Options

| Backend | Recommended Upscaler | Notes |
|---------|---------------------|-------|
| **DXMT (stock 26.3)** | **TAAU** or **AMD FSR3** | DLSS broken until NGX fix included |
| **DXMT (with NGX fix)** | **DLSS via MetalFX** | Requires patched DXMT build |
| **D3DMetal** | **DLSS via MetalFX** | Works with GPTK4 |

## 🛠️ Debug Logging

Capture logs to troubleshoot issues:

### Light Log (Wine errors only - safe to leave on)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```

### Full CrossOver Log

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```

### Custom Debug Channels

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "Endfield.exe"
```

### Common Log Paths

- `~/endfield-debug/<timestamp>/cxlog.txt` - Full CrossOver log
- `~/endfield-debug/<timestamp>/endfield.log` - Game output log
- `scripts/01-capture-failure.sh` - Structured failure capture

## 🔧 Common Launch Issues & Fixes

### "CrossOver_Endfield_Patch is damaged and can't be opened"

1. Click **Cancel** (not "Move to Trash")
2. Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle
3. If you edited files manually: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### "Opens the stock CrossOver" / "Launcher opens then closes"

1. Quit both CrossOver apps
2. Delete old launchers: `rm -rf ~/Applications/CrossOver/...`
3. Re-create bottle and install launcher **from `CrossOver_Endfield_Patch.app`**
4. Use `scripts/launch-endfield.sh` or direct wine path

### White/Blank Screen After Game Update

Game updates may reset renderer to DirectX 12. Fix:

1. Re-select **DirectX 11** in launcher dropdown
2. Or launch with: `./scripts/launch-endfield.sh -force-d3d11`
3. **Never** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies - causes error 1114

### Black Screen on Later Launches

1. Delete game registry data via CrossOver → Run Command → `regedit`
2. Remove `HKCU\Software\Gryphline\Endfield` and `...\sdk_data\...`
3. Log in again to reset in-game settings

### Game Runs but ACE Reports "STOPPED" / Exit Code 1067

This is often **harmless for gameplay** - see [ACE-CORE regression docs](14-ace-core-regression.md §13.9) for details.

### High Resolution Mode White Screen

Leave **High Resolution Mode off** - it causes white screen issues ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

## ⚙️ Performance Tuning

### Memory Management (16 GB Macs)

- **Quit background apps** before launching (browsers, Discord, etc.)
- **Cap frame rate** at 60 FPS if experiencing stutters
- **Lower texture quality** if large areas hitch or freeze
- **Set `MSYNC=0`** if experiencing memory-pressure freezes

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```

### Thermal Behavior

- Expect chip temperatures up to **~90°C** under sustained play (normal for Apple Silicon)
- **Actively cooled machines only** - MacBook Air is OFF-LIMITS
- **Close unnecessary apps** to reduce swap pressure

### GPU & CPU Considerations

- Performance is **CPU and RAM bound**, not GPU bound
- Rosetta 2 JIT translation pegs at least one core at ~100% sustained
- Unified memory means GPU VRAM (5-6 GB) competes with system RAM

### Recommended Starting Settings

| Setting | Value |
|---------|-------|
| Graphics Quality | Very Low / Low |
| Resolution | 1080p or 70-80% render scale |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Texture Quality | Medium (16 GB) / Low (8 GB) |
| DLSS/FSR | TAAU or FSR3 (DXMT) / DLSS MetalFX (D3DMetal + GPTK4) |
| MSync | On (default) |

## 📚 Related Documentation

- [installation.md](installation.md) - Full build, deploy, and setup guide
- [graphics-performance.md](graphics-performance.md) - Backend selection and GPTK4 upgrade
- [troubleshooting.md](troubleshooting.md) - Common failures and fixes
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) - Memory-constrained Mac behavior
- [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) - Launcher crash workaround
- [scripts/README.md](../scripts/README.md) - All available scripts

## 🆘 Need More Help?

1. **Capture a failure log** with `scripts/01-capture-failure.sh`
2. **Open an issue** on the repository with:
   - macOS version and CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`)
   - Graphics backend being used
   - The last 50 lines of your debug log
   - Whether you're using the launcher or direct launch

3. **Check the troubleshooting guide** for known issues and their resolutions

Remember: This is compatibility work in the same category as Valve's Proton on Linux. Own the game, take on the risks, and enjoy Arknights: Endfield on your Apple Silicon Mac!