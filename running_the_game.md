# FineWine Wiki: Running Arknights: Endfield

## Getting Started with FineWine

This page provides comprehensive guidance for running **Arknights: Endfield** on Apple Silicon Macs using the FineWine suite. Whether you're using the standalone FineWine app or the FineWine Patcher for CrossOver, this guide covers everything from initial setup to performance optimization.

## Quick Start: FineWine (Standalone)

### Prerequisites

- Apple Silicon Mac (M1/M2/M3/M4)
- macOS 26 or newer
- Arknights: Endfield licensed copy

### Installation Steps

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Unzip and move `FineWine.app` to `/Applications`
3. Open FineWine from the menu bar
4. Click **Add New** (+) → **New Prefix**
5. Name your prefix and select **FineWine Defaults**
6. Right-click the prefix → **Run Installer…** → select the game's Windows installer
7. Start programs from the list or use **Make Shortcut App** to create a Finder/Launchpad/Dock entry

### Importing Existing CrossOver Bottles

If you already have the game in a CrossOver bottle:
- Add New → **Import CrossOver Bottle…** creates a FineWine prefix from a copy
- The original bottle remains unchanged

> [!NOTE]
> 32-bit Windows programs run too, but 32-bit games have much lower compatibility. See the [detailed readme](finewine-app/README.md) for more information.

## Quick Start: FineWine Patcher (CrossOver)

### Prerequisites

- CrossOver 26.3 (licensed) installed
- Rosetta 2 installed: `softwareupdate --install-rosetta --agree-to-license`
- Apple Silicon Mac (M1/M2/M3/M4)
- macOS 15 or newer

### Installation Steps

#### 1. Build and Deploy Patched CrossOver

```bash

# Build the patched Wine modules

./scripts/build-wine.sh all

# Deploy into CrossOver (creates /Applications/CrossOver_Endfield_Patch.app)

./scripts/swap-into-crossover.sh
```python

#### 2. Create Bottle and Install Game

> [!IMPORTANT]
> **Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**.

```bash

# Create the bottle (D3DMetal + DLSS + MSync by default)

./scripts/create-bottle.sh

# Install the Gryphline launcher

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe

# Launch the game from the Gryphline launcher

# Choose "Launch with DirectX 11" from the dropdown next to Start

```bash

#### Alternative: Scripted Full Install

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

### Graphics Backend Selection

In CrossOver, select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Translates | Notes |
|---|---|---|
| **D3DMetal** | DirectX 11/12 → Metal | DLSS upscaling served by MetalFX |
| **DXMT** | DirectX 11 → Metal | Recommended for performance; DLSS through MetalFX with NGX fix |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | Fallback; extra hop, no DLSS |

> [!TIP]
> **Recommended:** DXMT + `-force-d3d11` for best performance and memory efficiency

## Performance Considerations

### Expected FPS by Mac Tier

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core), 14" MBP, 24 GB | Custom; D3DMetal or DXMT, cap at 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | **Not recommended** | — |

### Memory Management (16 GB Macs)

- **Quit other apps** before playing: browsers, chat, Creative Cloud, AI assistants
- **Texture Quality** is the main memory lever: Low or Medium on 16 GB
- **Resolution** matters less than texture quality for memory usage
- **DLSS/FSR3** upscaling helps maintain frame rates at higher resolutions

### Performance Tuning Tips

1. **Cap the frame rate** at 60 FPS for steadier pacing
2. **Lower render scale** to 70–80% if seeing stutters
3. **Set texture quality** to Medium (16 GB) or Low
4. **Lower volumetric fog/cloud** settings
5. **Close background apps** to free memory
6. **Use Metal Performance HUD** for real-time diagnostics

> [!WARNING]
> **MacBook Air is not recommended** for this workload due to thermal throttling without active cooling.

## Graphics Backend Configuration

### DirectX 11 (Recommended)

- **Backend:** DXMT or D3DMetal
- **Launch flag:** `-force-d3d11` (dropdown in Gryphline launcher)
- **Upscaling:** TAAU or AMD FSR3 (DXMT stock 26.3 needs TAAU/FSR3; DLSS requires NGX fix)
- **Performance:** Best FPS, lower memory usage (~8–12 GB vs ~16 GB for D3DMetal)

### DirectX 12 (Not Recommended)

- **Status:** Fails under CrossOver 26.3 → white screen
- **Cause:** `vkd3d` can't compile the game's DXIL/SM6 shaders
- **Workaround:** Use Vulkan renderer instead

### Vulkan Renderer

- **Status:** Works through patched MoltenVK 1.4.2
- **Performance:** Smoother frame pacing, uses ~half the GPU memory of DX11
- **Upscaling:** TAAU and AMD FSR3 (no DLSS under Vulkan)
- **Setup:** Start with launcher's plain **Start** (Vulkan is default renderer)

> [!IMPORTANT]
> After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, **delete the game's pipeline cache**:
> ```bash
> rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
> ```

## ACE Anti-Cheat Considerations

### How ACE Works with FineWine

- FineWine patches CrossOver to satisfy ACE's requirements
- **Two Rosetta 2 signal-handling fixes** prevent crashes from multi-byte NOPs and privileged instructions
- **dw-proton ACE patches** port Linux anti-cheat fixes to CrossOver
- **ACE-CORE driver** (post-October 2026 game update) requires additional patches

### Common ACE Issues & Fixes

| Issue | Fix |
|---|---|
| "driver error 13" | Ensure patched CrossOver, not stock |
| ACE service stops immediately | Re-patch with current Patcher; ensure `lsass.exe` stub present |
| Black screen on launch | Use `Launch with DirectX 11`, not plain Start |
| Game freezes with sound still playing | Memory-pressure freeze (see 16 GB Macs section) |
| Launcher crashes immediately | Start through `wine --cx-app` instead of GUI Start button |

### Launcher Workaround

The Gryphline launcher's Chromium/QtWebEngine renderer crashes on the GUI path. Use instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> [!CAUTION]
> Starting `Endfield.exe` directly, without the Gryphline launcher, is **not supported**. On recent game builds it can stop at a black window.

## Troubleshooting Common Issues

### White/Blank Screen After Game Update

**Cause:** Game update resets renderer to DirectX 12, which doesn't work under CrossOver 26.3.

**Fix:** Run game in DirectX 11:
- Start with launcher's **Launch with DirectX 11** dropdown
- Or launch Unity with `-force-d3d11`

> [!WARNING]
> Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — this breaks `unityplayer.dll` init (error 1114).

### DXMT Turns White After Changing Resolution/D-VSync

**Cause:** CrossOver 26.3 Wine 11.0 leaves older macOS client surface behind when Endfield recreates swapchain.

**Fix:**
- Use **Fullscreen Window** and avoid changing V-Sync
- If V-Sync was saved broken: restore via Patcher → **Tools → Bottle Settings → Reset V-Sync to On**
- Or via Terminal:
  ```bash
  wine reg add "HKCU\Software\Hypergryph\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```bash

### DLSS Turns Scene Black

**Cause:** CrossOver 26.3's DXMT 0.80 can't read textures stored through NGX's `SetVoidPointer`.

**Fix:** Use **TAAU** or **AMD FSR3** with stock DXMT 26.3. DLSS requires NGX fix (not included in FineWine Patcher).

### Vulkan: Logged Out After Teleporting to Snowy Forest

**Cause:** GPU hang making macOS kill WindowServer.

**Fix:** Use DirectX 11 renderer instead of Vulkan, or ensure patched MoltenVK 1.4.2 is installed.

### Vulkan: Stretched Polygons After Updating MoltenVK

**Cause:** Stale Vulkan pipeline cache from previous module build.

**Fix:** Delete cache and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### Black Screen on Later Launches

**Cause:** Game's registry data may be corrupted.

**Fix:** Delete game's registry data and log in again:
```bash

# Through CrossOver: Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield and ...\Gryphline\sdk_data\

```bash

### Game Freezes for Good (FineWine)

While frozen, take hang snapshot:
- **With FineWine app:** Prefix settings → Diagnostics → **Take Hang Snapshot**
- **Without app:** Run `scripts/capture-hang.sh` (saves report on Desktop)

### Something Else?

Capture failure log and open issue:
```bash
scripts/01-capture-failure.sh
```bash

## Advanced Configuration

### Per-Prefix Settings

FineWine prefixes support extensive configuration:

| Setting | Category | Description |
|---|---|---|
| `FINEWINE_METALFX_AUTO` | Upscaling | Automatic MetalFX upscaling |
| `FINEWINE_RENDER_SCALE` | Render size | Custom render scale |
| `FINEWINE_DLSS` | DLSS | DLSS through MetalFX |
| `FINEWINE_SYNC` | MSync | Multi-threaded synchronization |
| `FINEWINE_HUD` | Metal HUD | Metal Performance HUD toggle |
| `FINEWINE_NVIDIA` | GPU identity | Report NVIDIA GPU |
| `FINEWINE_FULLSCREEN` | Full screen | Full screen mode |
| `FINEWINE_GAME_MODE` | Game Mode | macOS Game Mode enablement |

### Steam Integration (NotProton)

For running through Steam with NotProton:
1. Register FineWine in NotProton: `./scripts/notproton-register.sh`
2. Restart Steam and select compatibility tool **CrossOver 26.3 - Endfield FineWine - Rosetta**
3. Set launch options: `-force-d3d11` only
4. Launch from Steam

> [!IMPORTANT]
> **Do not add `%command%` or environment variables** to Steam's launch options — only `-force-d3d11`.

## Building from Source

### Full Build Pipeline

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy to CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install

./scripts/create-bottle.sh

# 4. Launch game

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Custom Runtime Build

```bash

# Build FineWine runtime

scripts/build-finewine.sh app

# Or full build with signing

CODESIGN_ID="Developer ID Application" NOTARIZE=1 NOTARY_PROFILE=finewine-notary scripts/build-finewine.sh app
```text

## Documentation Links

| Topic | Documentation |
|---|---|
| Installation & setup | [installation.md](installation.md) |
| Graphics backends & performance | [graphics-performance.md](graphics-performance.md) |
| Performance tuning | [performance.md](performance.md) |
| 16 GB Mac specifics | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| ACE anti-cheat details | [technical.md](technical.md) |
| Troubleshooting | [troubleshooting.md](troubleshooting.md) |
| NotProton Steam integration | [notproton.md](notproton.md) |
| FineWine standalone app | [finewine-app/README.md](finewine-app/README.md) |
| Runtime format | [finewine-runtime-format.md](finewine-runtime-format.md) |
| Engineering notes | [project-information/README.md](project-information/README.md) |

## Getting Help

### Community Resources

- **GitHub Issues:** [Endfield_FineWine/issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **CodeWeavers Support:** [crossover support](https://support.codeweavers.com)
- **Discord:** FineWine community channel

### Before Reporting Issues

1. Ensure you're using the latest FineWine release
2. Capture failure logs: `scripts/01-capture-failure.sh`
3. Note your macOS version, CrossOver build, and graphics backend
4. Check if the issue persists with different settings (MSync on/off, backend changes)

### What to Include in Issue Reports

- macOS version and CrossOver build number
- Graphics backend and renderer setting
- Whether the issue occurs with direct launch or launcher path
- Failure logs (`~/endfield-debug/...` or `~/Library/Application Support/FineWine/Logs/...`)
- Whether the problem is
