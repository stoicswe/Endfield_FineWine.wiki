# Running the Game

Complete guide to launching and playing **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver build.

---

## Prerequisites

Before running the game, ensure you have completed the full installation process:

| Step | Description | Documentation |
|------|-------------|---------------|
| 1 | **Build the patched Wine** | [installation.md#1-build-the-patched-wine](installation.md#1-build-the-patched-wine) |
| 2 | **Deploy into CrossOver** | [installation.md#2-deploy-into-crossover--scripted-recommended](installation.md#2-deploy-into-crossover--scripted-recommended) |
| 3 | **Create the bottle** | [installation.md#4-create-the-bottle-and-install-the-game](installation.md#4-create-the-bottle-and-install-the-game) |
| 4 | **Install the game** via Gryphline launcher | [installation.md#4-create-the-bottle-and-install-the-game](installation.md#4-create-the-bottle-and-install-the-game) |

**Critical:** You must use the **patched CrossOver app** (`CrossOver_Endfield_Patch.app`), not the stock CrossOver. The stock version lacks the anti-cheat fixes and will fail with "driver error 13".

---

## Launch Methods

### Method 1: Gryphline Launcher (Recommended)

This is the most reliable method as it handles the game's working directory and session management correctly.

1. Open **`CrossOver_Endfield_Patch.app`** from `/Applications` (or your Applications folder)
2. Select the **`Arknights Endfield`** bottle
3. Double-click **`GRYPHLINK`** (the launcher)
4. In the launcher, click the **dropdown arrow next to the Start button**
5. Select **`Launch with DirectX 11`**

> ⚠️ **Important:** The plain **Start** button uses the game's default Vulkan renderer, which is experimental and requires a newer MoltenVK than CrossOver ships. Always use "Launch with DirectX 11" for stable gameplay.

### Method 2: Direct Launch Script

For quick launches or automation, use the provided launch script:

```bash

# Standard launch (DirectX 11, with wineserver cleanup)

./scripts/launch-endfield.sh

# With debug logging (light - Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# With full CrossOver debug logging (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom graphics args (e.g., force Vulkan for testing)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```bash

The script handles:
- `wineserver` cleanup before launch
- Correct working directory
- `-force-d3d11` flag injection
- Optional debug logging

### Method 3: Direct Wine Command

If you need full control or are debugging:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

---

## Graphics Renderer: Why DirectX 11 is Required

Endfield defaults to **Vulkan** or **DirectX 12**, but neither works reliably under CrossOver 26.3:

| Renderer | Status | Notes |
|----------|--------|-------|
| **DirectX 11** | ✅ **Recommended** | Uses mature D3DMetal/DXMT path; stable, full feature support |
| **DirectX 12** | ❌ Broken | `vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen |
| **Vulkan** | ⚠️ Experimental | Requires MoltenVK 1.4.2+; black screen on swapchain recreation; GPU hangs in Snowy Forest |

**The game must run in DirectX 11 mode.** This is achieved by passing `-force-d3d11` to the game executable. The Gryphline launcher's "Launch with DirectX 11" option does this automatically.

> 📖 **Details:** See [graphics-performance.md](graphics-performance.md) for backend comparison and [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics) for Vulkan-specific issues.

---

## In-Game Settings Recommendations

### For M4 Pro / M3 Pro / M4 Max (24 GB+ RAM)

| Setting | Value |
|---------|-------|
| Graphics Quality | Medium |
| Render Scale | 100% |
| Resolution | Native (or 1080p) |
| FPS Cap | 60 or 120 |
| V-Sync | Off |
| DLSS / DLAA | DLAA (native AA) or Quality |
| Texture Quality | Medium |
| Shadow Quality | Low / Very Low |
| Volumetric Fog/Cloud | Off / Very Low |
| Anisotropic Filtering | ×4 |
| Ambient Occlusion | Very Low |
| Screen Space Reflections | Off |
| NVIDIA Reflex | On |

### For Base M-series (16 GB RAM)

| Setting | Value |
|---------|-------|
| Graphics Quality | Low / Very Low (custom) |
| Render Scale | 70–80% |
| Texture Quality | **Low** (primary memory lever) |
| Shadow Quality | Very Low |
| DLSS / DLAA | DLAA or Quality |
| Resolution | 1080p or "Default" display scaling |

> 📖 **Full benchmarks & memory analysis:** [performance.md](performance.md) and [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

## Debug Logging

Capture logs for troubleshooting or bug reports:

```bash

# Light logging (errors only - safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Output: ~/endfield-debug/<timestamp>/wine.log

# Full CrossOver logging (heavy - impacts performance)

DEBUG=1 ./scripts/launch-endfield.sh

# Output: ~/endfield-debug/<timestamp>/cxlog.txt

# Custom Wine debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "err+all,warn+all,+loaddll,+seh" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> ⚠️ **Do not use `WINEDEBUG` environment variable** — CrossOver's wrapper overwrites it. Use `--debugmsg` instead.

---

## Common Runtime Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| **White/blank screen** | Game reset to Vulkan/DX12 after update | Use "Launch with DirectX 11" in launcher |
| **Black screen after FPS/V-Sync change** | MoltenVK swapchain bug (Vulkan mode) | Switch to DirectX 11; or upgrade MoltenVK |
| **Logged out on teleport to Snowy Forest** | GPU hang → WindowServer kill (Vulkan) | Play that area in DirectX 11 |
| **Bushes/grass as stretched polygons** | Stale Vulkan pipeline cache | Delete `vulkan_pso_cache.bin` (see below) |
| **`unityplayer.dll` error 1114** | Swapped graphics DLLs or wrong working dir | Restore stock D3D DLLs; launch via launcher |
| **Two game instances running** | Launcher + direct launch conflict | Quit both, start one |
| **Freeze with sound (16 GB Mac)** | Memory pressure / swap exhaustion | Close background apps; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

### Clearing Vulkan Pipeline Cache

If you switched MoltenVK versions or graphics backends:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next Vulkan launch will recompile pipelines (slower first launch).

---

## Performance Tips During Gameplay

1. **Close background apps** — Browsers, Discord, Creative Cloud, AI tools consume unified memory
2. **Monitor swap** — `sysctl vm.swapusage` — if swap > 6 GB with near-zero free memory, expect freezes
3. **Use DLAA over DLSS Quality** — Sharper image at native resolution; GPU has headroom
4. **Disable Chromatic Aberration** — Free sharpness gain
5. **Set display to "Default" scaling** — "More Space" stretches 1.68×, looks soft; Default is 2:1 Retina mapping
6. **Keep High Resolution Mode OFF** — Causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

---

## Stopping the Game

### Normal Exit

- Use the in-game menu → **Exit Game**
- Or quit the Gryphline launcher

### Force Stop (if frozen)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```javascript

---

## Updating the Game

1. Open **`CrossOver_Endfield_Patch.app`**
2. Launch **GRYPHLINK** launcher
3. Let it download/update the game
4. **After update:** Verify the renderer is still set to **DirectX 11** (game updates may reset it to Vulkan/DX12)

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Full installation guide | [installation.md](installation.md) |
| Graphics backends & GPTK4 | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting common issues | [troubleshooting.md](troubleshooting.md) |
| Performance benchmarks | [performance.md](performance.md) |
| 16 GB Mac optimization | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Technical architecture | [technical.md](technical.md) |
| Script reference | [scripts/README.md](../scripts/README.md) |

---

## Quick Reference Card

```bash

# 1. Launch via script (recommended)

./scripts/launch-endfield.sh

# 2. Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# 3. Force stop if frozen

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k

# 4. Clear Vulkan cache (if needed)

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"

# 5. Check memory pressure

memory_pressure | tail -1
sysctl vm.swapusage
```text

---

## Support

If you encounter an issue not covered here:

1. Capture a debug log: `DEBUG=1 ./scripts/launch-endfield.sh`
2. Check [troubleshooting.md](troubleshooting.md)
3. Search [existing issues](https://github.com/stoicswe/Endfield_FineWine/issues)
4. Open a new issue with your log attached

---

*Last updated: 2026-09-23 | Tested on CrossOver 26.3.0, macOS 27.0, Apple M4 Pro*
