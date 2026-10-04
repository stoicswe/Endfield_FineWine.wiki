# Running the Game

This guide covers how to launch **Arknights: Endfield** after you have built the patched Wine, deployed it into CrossOver, and created the bottle. If you haven't completed setup yet, see [Installation & Setup](installation.md) first.

## Prerequisites

Before launching, verify you have completed:

- [ ] Built the patched Wine (`./scripts/build-wine.sh all`)
- [ ] Deployed into CrossOver (`./scripts/swap-into-crossover.sh`)
- [ ] Created the "Arknights Endfield" bottle (`./scripts/create-bottle.sh`)
- [ ] Installed the Gryphline launcher into the bottle
- [ ] **Important:** The game must run in **DirectX 11** mode (see below)

## Launch Methods

### Method 1: FineWine Patcher.app (Recommended)

If you used the patcher app to deploy:

1. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver app)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. In the launcher, use the **dropdown next to the Start button → "Launch with DirectX 11"**

> ⚠️ The plain **Start** button uses the game's default Vulkan renderer, which is experimental and may not work. Always use "Launch with DirectX 11" for the stable experience.

### Method 2: Launch Script

Use the provided script for a streamlined launch with debug logging support:

```bash

# Standard launch (DirectX 11)

./scripts/launch-endfield.sh

# With debug logging (lightweight)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug log (heavy, for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

The script handles wineserver cleanup, passes `-force-d3d11`, and manages debug output.

### Method 3: Manual Wine Invocation

For advanced users who need direct control:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### Method 4: CrossOver GUI

1. Open **`CrossOver_Endfield_Patch.app`**
2. Go to the **Arknights Endfield** bottle
3. Find **GRYPHLINK** in the app list
4. Right-click → **Run** (then select "Launch with DirectX 11" from the launcher)

> ⚠️ Never launch from `~/Applications/CrossOver/` stubs or Spotlight/Launchpad. Those stubs have broken signatures and macOS may report the app as "damaged."

## The DirectX 11 Requirement

**Endfield must run in DirectX 11 mode on macOS.** This is not optional for a stable experience.

| Renderer | Status | Notes |
|---|---|---|
| **DirectX 11** | ✅ **Recommended** | Uses mature D3DMetal/DXMT path, stable rendering |
| **DirectX 12** | ❌ Broken | `vkd3d` cannot compile DXIL/SM6 shaders → white screen |
| **Vulkan** | ⚠️ Experimental | Needs MoltenVK 1.4.2+; may black screen after FPS/V-Sync changes |

If the game updates and resets to Vulkan/DX12, return to the launcher settings and re-select **DirectX 11**.

## What to Expect

On first launch:

1. The Gryphlink launcher loads (Qt/CEF web UI)
2. Log in with your account
3. The game downloads/updates if needed
4. You reach the main menu

If you see a **white/blank screen**, the renderer likely reset to Vulkan or DX12. Close the game and relaunch with "Launch with DirectX 11."

## Debug Logging

If the game fails to launch, capture logs before opening an issue:

```bash

# Lightweight log (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy, for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh
```python

Logs are saved to `~/endfield-debug/<timestamp>/`. For mod-specific debugging, add `WINEDEBUG=+loaddll,+seh`.

**Important:** Do not use `WINEDEBUG=... wine ...` directly—CrossOver's wrapper overwrites that variable. Use `--debugmsg` or the `DEBUG` env var with the launch script.

## Common Runtime Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| White screen after update | Renderer reset to Vulkan/DX12 | Select "Launch with DirectX 11" |
| Black screen after FPS/V-Sync change | MoltenVK swapchain bug | Quit, delete `vulkan_pso_cache.bin`, relaunch |
| "Driver error 13" | Patched modules not loading | Re-run `swap-into-crossover.sh` |
| "Damaged and can't be opened" | Broken bundle signature | Re-run `swap-into-crossover.sh` |
| Game freezes, sound continues | Memory pressure (16 GB Macs) | Free memory, relaunch; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Two copies running | Launcher + direct launch conflict | Quit both, start one |

For detailed troubleshooting, see [Troubleshooting](troubleshooting.md).

## Next Steps

- **Performance tuning:** See [Graphics & Performance](graphics-performance.md) for backend selection and GPTK4 setup
- **16 GB Macs:** See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for memory management
- **Technical details:** See [Technical Architecture](technical.md) for how the patches work
- **Modding research:** See [mod-injection/](../mod-injection/README.md) for EFMI/XXMI mod loader analysis

## Related Documentation

- [Installation & Setup](installation.md) — Build, deploy, and bottle creation
- [Troubleshooting](troubleshooting.md) — Detailed failure diagnosis
- [Graphics & Performance](graphics-performance.md) — Backend selection and GPTK4
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained optimization
