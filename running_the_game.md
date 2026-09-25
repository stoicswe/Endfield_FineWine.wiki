# Running the Game

This guide covers how to launch and run **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine build. For setup instructions, see [installation.md](installation.md). For troubleshooting, see [troubleshooting.md](troubleshooting.md).

## Prerequisites

Before launching, verify:

- ✅ **CrossOver 26.3** is installed (the patched modules must match this version)
- ✅ **`CrossOver_Endfield_Patch.app`** exists in `/Applications/` (built via `swap-into-crossover.sh`)
- ✅ **"Arknights Endfield" bottle** is created with D3DMetal + DLSS + MSync enabled
- ✅ **Game installed** via Gryphlink launcher into the bottle

> ⚠️ **Never launch from the stock `CrossOver.app`** — its unpatched Wine fails the ACE anti-cheat. Always use `CrossOver_Endfield_Patch.app`.

## Launch Methods

### Method 1: Gryphlink Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. In the launcher, click the **dropdown next to the Start button → "Launch with DirectX 11"**
  - The plain **Start** button uses the game's default Vulkan renderer, which white-screens under CrossOver 26.3

### Method 2: Direct Launch via Script

```bash
./scripts/launch-endfield.sh
```bash

This script handles wineserver cleanup, passes `-force-d3d11`, and enables debug logging if requested.

### Method 3: Manual Wine Invocation

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> ⚠️ **Direct `Endfield.exe` launch note:** The game lacks the launcher's working directory setup and `-force-d3d11` argument. Without these, `unityplayer.dll` may fail with Windows error **1114** ("missing or corrupt"). Prefer the Gryphlink launcher or the provided script.

## Critical: DirectX 11 Mode

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, and under CrossOver 26.3 both fail:

| Renderer | Result | Cause |
|---|---|---|
| **DirectX 11** | ✅ Works | Uses mature D3DMetal/DXMT path |
| **DirectX 12** | ❌ White screen | `vkd3d` cannot compile DXIL/SM6 shaders |
| **Vulkan** | ❌ White/black screen | MoltenVK fails or swapchain bug |

**A game update can reset the renderer back to Vulkan/DX12**, causing the white screen to return. Re-select DirectX 11 in the launcher settings.

## Debug Logging

Capture logs when something goes wrong:

```bash

# Lightweight: Wine errors only (safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Heavy: Full CrossOver log (use for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

If calling `bin/wine` directly, pass channels with `--debugmsg` (e.g., `--debugmsg err+all`), not `WINEDEBUG` — CrossOver's wrapper overwrites that variable.

To capture a failure for an issue report:
```bash
./scripts/01-capture-failure.sh
```bash

## Expected Behavior

| Metric | Expected |
|---|---|
| **Time to login** | 30–60 seconds after launch |
| **FPS (M4 Pro, Medium)** | ~60 FPS at 100% render scale |
| **CPU usage** | Maxed (Rosetta 2 JIT + Unity single-threaded render) |
| **Thermals** | ~90°C on actively cooled Macs |
| **Memory** | 8–11 GB unified memory usage |

## Common Launch Failures

| Symptom | Cause | Fix |
|---|---|---|
| **White/blank screen** | Game defaulted to Vulkan/DX12 | Use "Launch with DirectX 11" or `-force-d3d11` |
| **"damaged and can't be opened"** | Broken bundle signature | Re-run `./scripts/swap-into-crossover.sh` |
| **Exit 137 / killed** | Signature seal missing | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Error 1114 (unityplayer.dll)** | Swapped D3DMetal DLLs in wrong location | Restore stock `d3d11/d3d12/dxgi.dll` from CrossOver.app |
| **Two copies running** | Direct launch + launcher both active | Quit both, start one only |
| **Freeze with sound** | Memory pressure (16 GB Macs) | Force-quit, free memory, relaunch; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

## Graphics Backend Selection

Once the game launches in DX11, you can tune the backend in CrossOver:

- **D3DMetal** (recommended): DirectX → Metal, supports DLSS via MetalFX
- **DXMT**: Good alternative for DX11 titles
- **DXVK**: Fallback (extra hop, no DLSS)

Enable **DLSS (MetalFX)** and **MSync** in the bottle's Advanced Settings, or let `create-bottle.sh` configure them automatically.

## Next Steps

- **Performance tuning:** See [graphics-performance.md](graphics-performance.md) for backend details and GPTK4 upgrade
- **16 GB Macs:** See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for memory management
- **When things break:** See [troubleshooting.md](troubleshooting.md) for comprehensive failure modes
- **Technical details:** See [13-working-solution.md](13-working-solution.md) for the patch set and architecture

## Related Documentation

- [Installation & Setup](installation.md) — building, swapping, bottle creation
- [Graphics & Performance](graphics-performance.md) — backend selection, GPTK4
- [Troubleshooting](troubleshooting.md) — common failures and fixes
- [Technical Architecture](technical.md) — how the fixes work under the hood
