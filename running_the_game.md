# Running the Game

This guide covers launching and running **Arknights: Endfield** on Apple Silicon macOS using FineWine. It assumes you have already completed the [installation](installation.md) process.

---

## Quick Launch Checklist

Before starting, verify:

- [ ] **Patched CrossOver** (`CrossOver_Endfield_Patch.app`) is in `/Applications`
- [ ] **Bottle** named `Arknights Endfield` exists and is configured
- [ ] **Gryphline Launcher** is installed in the bottle
- [ ] **Game files** are downloaded via the launcher
- [ ] **Rosetta 2** is installed (`softwareupdate --install-rosetta --agree-to-license`)

---

## Launch Methods

### Method 1: Gryphline Launcher (Recommended)

This is the **supported and tested** way to play.

1. Open **CrossOver_Endfield_Patch.app** from Applications or the menu bar
2. Select the **Arknights Endfield** bottle
3. Click **Start** → choose **GRYPHLINK / Launcher.exe**
4. In the launcher, click the **dropdown arrow** next to the Start button
5. Select **Launch with DirectX 11**

> **Why DirectX 11?** The game defaults to Vulkan/DirectX 12, which fails under CrossOver 26.3 (white screen, `Cannot load DXIL conversion library`). DirectX 11 uses the mature D3DMetal/DXMT translation path.

### Method 2: Direct Wine Command (Launcher Issues)

If the launcher window closes immediately (known QtWebEngine renderer crash), start it via Terminal:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This bypasses the CrossOver GUI's Start button path which triggers the Chromium renderer crash.

### Method 3: Steam via NotProton

If you registered FineWine with NotProton ([notproton.md](notproton.md)):

1. Open **Steam**
2. Right-click **Arknights: Endfield** → **Properties** → **Compatibility**
3. Check **Force the use of a specific Steam Play compatibility tool**
4. Select **CrossOver 26.3 - Endfield FineWine - Rosetta**
5. Set **Launch Options** to: `-force-d3d11`
6. Click **Play**

---

## Graphics Configuration

### Backend Selection

Configure in CrossOver: **Bottle → Advanced Settings → Graphics**

| Backend | Use Case | Status |
|---------|----------|--------|
| **DXMT** + `-force-d3d11` | **Recommended** — Best performance, lowest RAM (8–12 GB), mod support | ✅ Working |
| **D3DMetal** + `-force-d3d11` | Fallback — Higher RAM (~16 GB), DLSS via MetalFX | ✅ Working |
| **DXVK** | Not recommended — Shader stutter, no EFMI mod support | ⚠️ Works but slow |
| **Auto** | Let CrossOver decide | ❌ Picks Vulkan/DX12 → white screen |

### Required Launch Flag

**Always use `-force-d3d11`** — either via:
- Launcher dropdown: **Launch with DirectX 11**
- Steam Launch Options: `-force-d3d11`
- Direct command: append `-force-d3d11` to the wine command

### Upscaling Options

| Backend | Stock CrossOver 26.3 | With DXMT NGX Fix |
|---------|---------------------|-------------------|
| **DXMT** | TAAU, AMD FSR3 | DLSS via MetalFX |
| **D3DMetal** | DLSS via MetalFX | DLSS via MetalFX |

> **Note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS. Use **TAAU** or **AMD FSR3** until fixed. See [technical.md#dlss-under-dxmt](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## In-Game Settings Recommendations

### For M4 Pro / M3 Pro / M4 Max (24 GB+ RAM)

| Setting | Value |
|---------|-------|
| Graphics Quality | **Max** |
| Resolution | Native (e.g., 3024×1898) |
| Upscaling | **TAAU** or **DLSS Quality** (if fixed DXMT) |
| V-Sync | Off |
| Frame Rate | 120 FPS (or cap at 60 for stability) |
| Volumetric Fog/Cloud | High |
| Shadows | High |
| Texture Quality | High |

**Expected:** ~120 FPS on Max settings with DXMT + `-force-d3d11`

### For Base M1–M4 / 16 GB RAM

| Setting | Value |
|---------|-------|
| Graphics Quality | **Custom** (see below) |
| Resolution | 1080p-class or 70–80% render scale |
| Upscaling | **TAAU** or **AMD FSR3** |
| V-Sync | Off |
| Frame Rate | **Cap at 60 FPS** |
| Volumetric Fog | Off |
| Volumetric Cloud | Very Low |
| Shadow Quality | Very Low |
| Texture Quality | **Medium** (main memory lever) |
| Scene/Ambient Details | Low |
| Vegetation Density | Low |
| Screen Space Reflections | Off |
| Anisotropic Filtering | ×4 |

**Expected:** 45–60 FPS on Medium/Low

> **Memory Pressure Warning:** On 16 GB machines, quit all background apps (browsers, Discord, Creative Cloud, etc.) before launching. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for details.

### For MacBook Air (Any Chip)

⚠️ **Not recommended** — no active cooling causes thermal throttling (~90°C), leading to severe stuttering and frame drops after several minutes. If you must play:
- Use a cooling pad / hard flat surface
- Cap at 30–45 FPS
- Lowest settings
- Expect frame rates to start high then drop

---

## Launch Options & Environment Variables

### Steam Launch Options (NotProton)

```bash
-force-d3d11
```bash

> **Do NOT add** `%command%`, `CX_GRAPHICS_BACKEND=...`, `WINEMSYNC=1`, or other env vars. FineWine sets optimal defaults automatically via NotProton.

### Direct Wine Command Variables

```bash

# Enable debug logging (errors only — safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug logging (heavy — for troubleshooting only)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom graphics args (default: -force-d3d11)

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

# Vulkan renderer (experimental)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```text

### Bottle Environment Variables (Advanced)

Set in CrossOver: **Bottle → Advanced Settings → Environment Variables**

| Variable | Value | Purpose |
|----------|-------|---------|
| `CX_GRAPHICS_BACKEND` | `dxmt` | Force DXMT backend |
| `DXMT_ENABLE_NVEXT` | `1` | Enable DLSS via MetalFX (needs fixed DXMT) |
| `WINEMSYNC` | `1` | Enable MSync (default, faster sync) |
| `ROSETTA_ADVERTISE_AVX` | `1` | Advertise AVX2 to Rosetta (default) |
| `FINEWINE_METALFX_AUTO` | `1` | Auto MetalFX upscaling (FineWine standalone) |

---

## Troubleshooting Common Launch Issues

### Game Shows White/Blank Screen

**Cause:** Game reset renderer to DirectX 12 after update.

**Fix:**
1. Open Gryphline Launcher
2. Click dropdown next to Start → **Launch with DirectX 11**
3. Or run with `-force-d3d11` flag

### Launcher Opens Then Immediately Closes

**Cause:** QtWebEngine/Chromium renderer crash (known issue, not ACE-related).

**Workaround:** Use direct wine command (Method 2 above).

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Bundle signature seal broken after module swap.

**Fix:**
```bash

# Click "Cancel" (not "Move to Trash"), then re-run:

./scripts/swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text

### Clicking Launcher Opens Stock CrossOver

**Cause:** CrossOver bakes creating app's bundle ID into launchers.

**Fix:**
1. Quit both CrossOver apps
2. Delete stubs: `rm -rf ~/Applications/CrossOver/`
3. Re-create bottle/launcher from **patched** app only

### Black Window on Direct `Endfield.exe` Launch

**Cause:** Direct launch unsupported; misses launcher's working directory setup.

**Fix:** Always launch via Gryphline Launcher.

### DXMT: DLSS Causes Black Screen

**Cause:** CrossOver 26.3's DXMT 0.80 has NGX parameter-conversion bug.

**Fix:** Use **TAAU** or **AMD FSR3** instead. See [technical.md#dlss-under-dxmt](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Vulkan: Bushes/Grass Render as Stretched Polygons

**Cause:** Stale pipeline cache after MoltenVK update.

**Fix:**
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### Error 1114: "unityplayer.dll missing or corrupt"

**Cause:** Swapped graphics DLLs or wrong working directory.

**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch via Gryphline Launcher.

### Two Game Instances Running

**Cause:** Direct launch + launcher launch simultaneously.

**Fix:** Quit both, start only one via launcher.

### Freeze with Sound Playing (16 GB Mac)

**Cause:** Memory pressure freeze.

**Fix:** Force-quit, free memory (quit apps), relaunch. See [14-performance-on-16gb-macs.md#the-memory-pressure-freeze](14-performance-on-16gb-macs.md#the-memory-pressure-freeze).

---

## Performance Monitoring

### Real-Time Metrics (Terminal)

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

### Metal Performance HUD

Enable via FineWine Patcher: **Tools → Metal HUD…**  
Or at bottle creation: `METAL_HUD=1 ./scripts/create-bottle.sh`

Shows real-time FPS, frame timing, GPU memory on screen.

---

## Mods (EFMI / XXMI)

FineWine supports **EFMI character mods** via 3DMigoto:

1. Install XXMI Launcher + EFMI in the bottle
2. Configure chain: `proxy_d3d11` pointing to CrossOver's backend `d3d11.dll`
3. Enable **Launch with DirectX 11** in launcher
4. Mods load automatically

> **First-load shader flash:** On initial character/scene view with mods, expect brief broken textures while shaders compile. Subsequent views render correctly.

See [mod-injection/07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md) for chain configuration details.

---

## Debug Logging for Bug Reports

### Launcher Debug Log

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" 2>&1 | tee launcher.log
```bash

### Game Debug Log (Direct Launch — Unsupported)

```bash
DEBUG=1 ./scripts/launch-endfield.sh 2>&1 | tee game.log
```bash

### Automated Failure Capture

```bash
./scripts/01-capture-failure.sh
```bash

Creates timestamped log bundle in `~/endfield-debug/` with Wine logs, macOS logs, and system info.

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Installation & Setup | [installation.md](installation.md) |
| Graphics Backends & GPTK4 | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting | [troubleshooting.md](troubleshooting.md) |
| 16 GB Mac Optimization | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Steam/NotProton Integration | [notproton.md](notproton.md) |
| Technical Architecture | [technical.md](technical.md) |
| Mod Injection (EFMI) | [mod-injection/README.md](../mod-injection/README.md) |

---

## Summary: Optimal Launch Command

```bash

# Best practice for manual launch

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Then in launcher: **Launch with DirectX 11** → Play.

For Steam: Set compatibility tool to **CrossOver 26.3 - Endfield FineWine - Rosetta**, launch options: `-force-d3d11`.
