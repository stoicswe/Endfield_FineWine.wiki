# Running Arknights: Endfield

Once you have installed the game through the patched CrossOver or FineWine standalone, this guide covers how to launch, configure, and optimize your gameplay experience.

---

## Quick Launch

### From the Patched CrossOver (FineWine Patcher)

1. Open **`CrossOver_Endfield_Patch.app`** from `/Applications`
2. Select the **Arknights Endfield** bottle
3. Click **Start** → choose **Launch with DirectX 11** from the dropdown

> **Why DirectX 11?** The game defaults to Vulkan/DirectX 12, which does not initialize correctly under CrossOver's translation layer. DirectX 11 uses the mature D3DMetal/DXMT path and is the most tested configuration.

### From FineWine Standalone

1. Click the FineWine menu bar icon
2. Select your **Arknights: Endfield** prefix
3. Choose the game from the program list, or use a **Shortcut App** created in `~/Applications/FineWine`

### From Steam (via NotProton)

If you registered the FineWine runner with NotProton:

1. Open Steam
2. Right-click **Arknights: Endfield** → **Properties** → **Compatibility**
3. Check **Force the use of a specific Steam Play compatibility tool**
4. Select **CrossOver 26.3 - Endfield FineWine - Rosetta**
5. Set Launch Options to **only**: `-force-d3d11`
6. Click **Play**

---

## Graphics Configuration

### Recommended Settings (Best Performance)

| Setting | Value | Notes |
|---------|-------|-------|
| **Renderer** | DirectX 11 (`-force-d3d11`) | Set via launcher dropdown or launch options |
| **CrossOver Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) | DirectX 11 → Metal translation |
| **Upscaling** | TAAU or AMD FSR3 | DLSS requires DXMT with NGX fix (see below) |
| **MSync** | Enabled (`WINEMSYNC=1`) | Lower latency, better frame pacing |
| **Frame Rate Cap** | 60–120 FPS | Cap at 60 for steadier pacing on base M-chips |

### DLSS on DXMT

**CrossOver 26.3's bundled DXMT 0.80 has a known NGX bug** that causes a black screen when DLSS is enabled.

- **Workaround:** Use **TAAU** or **AMD FSR3** instead
- **Fix:** A DXMT build with the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) enables DLSS via MetalFX. FineWine 1.2.3 does not include this fix.

### Vulkan Renderer (Alternative)

The game's Vulkan renderer works through MoltenVK (bundled and patched in FineWine):

- Enable via launch option: `-force-vulkan`
- Use **TAAU** or **AMD FSR3** upscaling (no DLSS on Vulkan)
- On 16 GB Macs, Vulkan uses ~50% less GPU memory than DX11
- **Known issue:** Delete `vulkan_pso_cache.bin` after MoltenVK updates to avoid rendering artifacts

---

## Launch Options Reference

### Supported Launch Flags

| Flag | Purpose |
|------|---------|
| `-force-d3d11` | Force DirectX 11 renderer (recommended) |
| `-force-vulkan` | Force Vulkan renderer |
| `-force-metal` | Force D3DMetal backend (DirectX 11 via Metal) |
| `-screen-fullscreen 1` | Start in fullscreen |
| `-screen-width 1920 -screen-height 1080` | Set resolution |

### Environment Variables (Set in Bottle Configuration)

| Variable | Value | Effect |
|----------|-------|--------|
| `CX_GRAPHICS_BACKEND` | `dxmt` \| `d3dmetal` \| `dxvk` | Select graphics backend |
| `DXMT_ENABLE_NVEXT` | `1` | Enable DLSS on DXMT (needs NGX fix) |
| `D3DM_ENABLE_METALFX` | `1` | Enable DLSS on D3DMetal |
| `WINEMSYNC` | `1` | Enable MSync (default in FineWine) |
| `ROSETTA_ADVERTISE_AVX` | `1` | Advertise AVX2 to Rosetta 2 (default) |
| `FEX_HIDEHYPERVISORBIT` | `1` | Hide hypervisor bit from FEX (ARM bottles) |

---

## In-Game Graphics Settings

### For M4 Pro / M3 Pro / M4 Max (24 GB+)

| Setting | Recommendation |
|---------|----------------|
| Quality Preset | Max Settings |
| Render Scale | 100% |
| Upscaling | TAAU (or DLSS with fixed DXMT) |
| Volumetric Fog/Cloud | High |
| Shadows | High |
| Texture Quality | High |

### For Base M1–M4 / 16 GB Macs

| Setting | Recommendation |
|---------|----------------|
| Quality Preset | Medium / Low |
| Render Scale | 70–80% |
| Upscaling | TAAU / AMD FSR3 |
| Volumetric Fog/Cloud | Low / Off |
| Shadows | Low / Very Low |
| Texture Quality | Medium (main memory lever) |
| Anisotropic Filtering | ×4 |
| Ambient Occlusion | Very Low |
| Screen Space Reflections | Off |

> **Memory is the bottleneck on 16 GB Macs.** Texture Quality is the primary memory lever. Close background apps (browsers, Discord, etc.) before launching.

### For MacBook Air (Any Chip)

❌ **Not recommended** — no active cooling causes severe thermal throttling. Use MacBook Pro, Mac Studio, or Mac mini.

---

## Troubleshooting Common Launch Issues

### Game Shows White/Blank Screen

**Cause:** Game reset renderer to DirectX 12 after an update.

**Fix:**
1. Open Gryphline launcher
2. Click dropdown next to **Start** → **Launch with DirectX 11**
3. Or add `-force-d3d11` to launch options

### Launcher Opens Then Immediately Closes

**Cause:** QtWebEngine renderer crash on GUI Start path (not an ACE issue).

**Workaround:** Launch via command line:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Bundle signature seal broken.

**Fix:** Re-run the deployment script:
```bash
./scripts/swap-into-crossover.sh
```bash
Or re-seal manually:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "Driver Error 13" Returns

**Cause:** Patched modules not loading; launched stock CrossOver instead of patched copy.

**Fix:**
1. Delete old launchers: `rm -rf ~/Applications/CrossOver/Arknights*`
2. Launch from `CrossOver_Endfield_Patch.app` only
3. Re-create bottle/launcher from patched app if needed

### Black Window on Direct `Endfield.exe` Launch

**Cause:** Direct launch without Gryphline launcher is unsupported on recent builds.

**Fix:** Always start via the Gryphline launcher.

### Two Game Instances Running

**Cause:** Direct launch + launcher launch simultaneously.

**Fix:** Quit both, restart one via launcher.

### Freeze with Sound Playing (16 GB Macs)

**Cause:** Memory pressure freeze — swap near capacity, free memory ~0.

**Fix:** Force-quit `Endfield.exe`, close background apps, relaunch. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

---

## Performance Monitoring

### Metal Performance HUD

Enable real-time FPS, frame timing, and GPU memory overlay:

**Via Patcher App:** Tools → Metal HUD…

**Via Script:**
```bash
METAL_HUD=1 ./scripts/create-bottle.sh

# Or for existing bottle:

UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### Command-Line Diagnostics

```bash

# Swap usage

sysctl vm.swapusage

# Memory pressure

memory_pressure | tail -1

# GPU utilization & VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5-second call stack sample (look for MTLCompiler/AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

---

## Advanced: Direct Game Launch (Unsupported)

> ⚠️ **Not supported** — use only for debugging. Recent game builds may stop at a black window.

```bash

# Using launch script (handles cleanup, args, logging)

./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

```bash

# Light (errors only, playable)

DEBUG=light ./scripts/launch-endfield.sh

# Full (heavy, for bug reports)

DEBUG=1 ./scripts/launch-endfield.sh

# Manual wine debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note:** Use `--debugmsg`, not `WINEDEBUG` — CrossOver's wrapper overwrites `WINEDEBUG`.

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Installation & Setup | [installation.md](installation.md) |
| Graphics Backends & GPTK4 | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting | [troubleshooting.md](troubleshooting.md) |
| 16 GB Mac Performance | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Technical Architecture | [technical.md](technical.md) |
| Steam/NotProton Integration | [notproton.md](notproton.md) |
| FineWine Standalone App | [finewine-app/README.md](../finewine-app/README.md) |
| FineWine Patcher App | [patcher-app/README.md](../patcher-app/README.md) |

---

## Summary Checklist

- [ ] Patched CrossOver (`CrossOver_Endfield_Patch.app`) is in `/Applications`
- [ ] Bottle created **from patched app** (not stock CrossOver)
- [ ] Gryphline launcher installed **into the bottle**
- [ ] Game launched via **Launch with DirectX 11**
- [ ] Bottle backend set to **DXMT** or **D3DMetal**
- [ ] **MSync enabled** (`WINEMSYNC=1`)
- [ ] Upscaling set to **TAAU** or **AMD FSR3** (DLSS only with fixed DXMT)
- [ ] Background apps closed (especially on 16 GB Macs)
- [ ] Frame rate capped at **60–120 FPS** for stable pacing

---

*Last updated: 2026-11-23 | Tested on macOS 27.0, CrossOver 26.3, Apple M4 Pro / M3 / M1–M4 base*
