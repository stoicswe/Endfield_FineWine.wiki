# Graphics & Performance

Comprehensive guide to graphics backends, renderer selection, GPTK4 integration, and performance tuning for **Arknights: Endfield** on Apple Silicon via the patched CrossOver Wine.

---

## Table of Contents

- [Critical Rule: Run in DirectX 11](#critical-rule-run-in-directx-11)
- [Graphics Backend Selection](#graphics-backend-selection)
- [Installing GPTK4 (Optional Upgrade)](#installing-gptk4-optional-upgrade)
- [Performance Tuning](#performance-tuning)
- [16 GB Mac Considerations](#16-gb-mac-considerations)
- [Troubleshooting Graphics Issues](#troubleshooting-graphics-issues)
- [Related Documentation](#related-documentation)

---

## Critical Rule: Run in DirectX 11

> **This is the single most important setting for Endfield on CrossOver 26.2.**

Endfield defaults to **Vulkan** (or DirectX 12), but under CrossOver 26.2:
- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Native Vulkan** → MoltenVK translation fails → white/blank screen
- **DirectX 11** → Uses the mature **D3DMetal/DXMT** path → **renders correctly**

### How to Force DirectX 11

#### Option A: Gryphline Launcher (Recommended)

1. Open **CrossOver_Endfield_Patch.app** (not stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Click the **dropdown next to the Start button** → **"Launch with DirectX 11"**

> ⚠️ The plain **Start** button uses the game's default renderer (Vulkan/DX12) and will white-screen.

#### Option B: Direct Launch with `-force-d3d11`

```bash

# Using the provided launch script (handles wineserver cleanup, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

#### Option C: In-Game Settings (Persists)

Once in-game, navigate to **Settings → Graphics → Rendering API** and select **DirectX 11**. This persists in the game's registry (`HKCU\Software\Gryphline\Endfield`).

> ⚠️ **Game updates can reset the renderer** back to Vulkan/DX12. If the white screen returns, re-select DirectX 11.

---

## Graphics Backend Selection

CrossOver 26 exposes **five per-bottle graphics backends** via Advanced Settings. The backend determines how DirectX calls are translated to Metal.

### Backend Comparison

| Backend | Translates | Best For | DLSS/MetalFX | Notes |
|---------|------------|----------|--------------|-------|
| **D3DMetal** | DX11 & DX12 → Metal directly | **Recommended** for Endfield | ✅ (DX12 + GPTK4) | Apple's closed-source translator; lowest CPU overhead for DX12 |
| **DXMT** | DX11/DX10 → Metal | DX11 titles | ✅ | Open source (`3Shain/dxmt`); excellent DX11 performance |
| **DXVK** | DX9/10/11 → Vulkan → MoltenVK → Metal | Fallback/compatibility | ❌ | Two-hop translation; higher CPU overhead |
| **WineD3D** | DX → OpenGL → Metal | Legacy/last resort | ❌ | Slowest; software fallback path |
| **Auto** | CrossOver decides | General use | Varies | May pick suboptimal backend for Endfield |

### Recommended Configuration for Endfield

```bash

# Via create-bottle.sh (sets all of these automatically)

./scripts/create-bottle.sh
```bash

**Manual configuration** (CrossOver GUI → Bottle → Advanced Settings → Graphics):

| Setting | Value |
|---------|-------|
| **Graphics Backend** | `D3DMetal` |
| **DLSS (MetalFX)** | `Enabled` |
| **MSync** | `Enabled` |
| **High Resolution Mode** | `Disabled` (causes white screen — [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

### Backend Selection via `cxbottle.conf`

The GUI stores settings in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf` under `[EnvironmentVariables]`:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal
D3DM_ENABLE_METALFX = 1
DXMT_ENABLE_NVEXT = 1
WINEMSYNC = 1
```html

> **Note:** Setting `CX_GRAPHICS_BACKEND=d3dmetal` does **not** reroute the game's DX12 off `vkd3d`. The game itself must run in DirectX 11 (see [Critical Rule](#critical-rule-run-in-directx-11)).

---

## Installing GPTK4 (Optional Upgrade)

Apple's **Game Porting Toolkit 4** upgrades CrossOver's bundled **D3DMetal 3.0 → 4.0**, enabling:
- DirectX 12 → **Metal 4** translation
- **MetalFX frame generation** (DLSS equivalent)
- HDR support
- Improved DX12 performance

> ⚠️ **GPTK4 requires macOS 27 (beta)**. On macOS 26, stay on the bundled **D3DMetal 3.0** — no action needed.

### Prerequisites

- Apple Developer account (free tier works)
- macOS 27 (Tahoe) beta
- Patched CrossOver at `/Applications/CrossOver_Endfield_Patch.app`

### Step 1: Download GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with Apple ID
3. Search "Game Porting Toolkit" in Downloads
4. Download **"Evaluation environment for Windows games 4.x"** (DMG)
5. Mount the DMG (appears under `/Volumes/`)

### Step 2: Apply to Patched CrossOver (Scripted — Recommended)

```bash

# Copy the redist folder for persistence

mkdir -p ~/Downloads/GPTK_4/redist/lib/external
ditto --noextattr --noqtn "/Volumes/<GPTK volume>/redist/lib/external/" ~/Downloads/GPTK_4/redist/lib/external/

# Rebuild the patched app with GPTK4

GPTK_DIR=~/Downloads/GPTK_4/redist/lib/external ./scripts/swap-into-crossover.sh
```bash

### Step 3: Apply Manually (If Script Fails)

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null

# Re-seal the bundle (editing breaks the signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Step 4: Verify GPTK4 is Active

Launch the game with debug logging:
```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

Look for:
```bash
set_graphics_backend using d3dmetal as the graphics backend
D3DMetal version: 4.0b2 (or similar)
```bash

### Reverting to D3DMetal 3.0

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

---

## Performance Tuning

### In-Game Settings (Tested on M4 Pro / macOS 27)

| Setting | Recommended Value | Reason |
|---------|-------------------|--------|
| **Graphics Quality** | Custom (start at *Very Low*) | Baseline for tuning |
| **Resolution** | Native (e.g., 1800×1169) or macOS "Default" (1512×982) | "Default" = 2× Retina, ~30% fewer pixels |
| **FPS Cap** | 120 (or 60 for steadier pacing) | Unity main thread is CPU-bound |
| **V-Sync** | Off | Let MetalFX/DLSS handle frame pacing |
| **Texture Quality** | **Medium** (Low on 16 GB) | **Main memory lever** — textures live in unified memory |
| **Shadow Quality** | Very Low | Adds draw calls (main thread bottleneck) |
| **Volumetric Fog** | Off | Heavy GPU + memory cost |
| **Volumetric Cloud** | Very Low | |
| **Anisotropic Filtering** | ×4 | Low cost, visible quality gain |
| **Ambient Occlusion** | Very Low | |
| **Scene/Ambient Details** | Low | Reduces draw calls |
| **Vegetation Density** | Low | Reduces draw calls |
| **Screen Space Reflections** | Off | Heavy GPU cost |
| **Image Enhancement** | **NVIDIA DLSS → DLAA** | DLAA = native-res AA; sharpest. Use *Quality* if needing FPS |
| **NVIDIA Reflex** | On | Reduces latency |
| **Contact Shadows** | On | Low cost, visual improvement |
| **Chromatic Aberration** | Off | Deliberate blur; off = sharper image |
| **Sharpening** | 0.3–0.5 | Helps with DLSS softness |

> 💡 **DLSS works on Mac**: D3DMetal presents an NVIDIA-spoofed adapter (`vendorID=10de`), and CrossOver serves DLSS via **MetalFX**. The log shows `redirect_nvngx_to_d3dmetal`.

### CrossOver-Level Optimizations

1. **Enable MSync** — Mach-semaphore synchronization reduces CPU overhead vs. wineserver-based sync
2. **Disable High Resolution Mode** — Causes white screen and quadruples pixel count
3. **Set `ROSETTA_ADVERTISE_AVX=1`** — Already set by CrossOver's wine wrapper on macOS 15+

### System-Level Tips

```bash

# Quit memory-heavy apps before playing (browsers, chat, Creative Cloud, AI assistants)

# Monitor memory pressure while playing:

memory_pressure | tail -1

# Check swap usage (warning: >6 GB swap + near-zero free = freeze risk)

sysctl vm.swapusage

# Per-thread CPU of game process (identify main thread bottleneck)

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## 16 GB Mac Considerations

> **Memory is the limit, not the GPU.** Unified memory means the game's 5–6 GB GPU allocations share the same 16 GB pool as the OS, browser, and other apps.

### Measured Behavior (M4 16 GB / macOS 27 / CrossOver 26.2 / GPTK 4.0b2)

| Metric | Value |
|--------|-------|
| Endfield.exe memory | 7.7 → 11 GB (as areas load) |
| GPU memory (AGX "In use") | 5.3 → 6.2 GB |
| GPU utilization | 54–66% |
| Swap used | 2.4 → 4.9 GB |
| Free memory | 70% → 20–30% |
| Main thread CPU | ~100% (bottleneck) |

### The Memory-Pressure Freeze

**Symptoms:** Picture freezes, **sound continues playing**, swap >6 GB, free memory ~0.

**Cause:** Unity main thread (Rosetta-translated) spins at 100% waiting for memory/pages; GPU memory collapses from 5+ GB to ~0.4 GB.

**Recovery:** Force-quit `Endfield.exe` (progress saved server-side), free memory, relaunch.

### 16 GB Survival Settings

| Priority | Setting | Value |
|----------|---------|-------|
| **1** | Texture Quality | **Low** (Medium only if stable) |
| **2** | Shadow Quality | Very Low |
| **3** | Scene/Vegetation Details | Low |
| **4** | Resolution | macOS "Default" (1512×982) not "More Space" |
| **5** | DLSS Mode | DLAA (or Quality if needed) |
| **6** | Background apps | **Quit all non-essential apps** |

> See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for full measured data and analysis.

---

## Troubleshooting Graphics Issues

### White / Blank Screen

| Cause | Fix |
|-------|-----|
| Game defaulted to Vulkan/DX12 after update | Use **Launch with DirectX 11** in launcher dropdown, or add `-force-d3d11` |
| High Resolution Mode enabled | Disable in CrossOver → Bottle → Advanced Settings → Graphics |
| Overwrote `d3d11/d3d12/dxgi.dll` with GPTK copies | **Restore CrossOver's defaults** from stock `CrossOver.app` — those DLLs only load via CrossOver's backend mechanism; dropping them in breaks `unityplayer.dll` init (Windows error **1114**) |

### `unityplayer.dll` Error 1114 ("Missing or Corrupt")

**Cause:** DLL init failure from:
- Swapping graphics DLLs (see above)
- Launching `Endfield.exe` directly without launcher's working directory

**Fix:**
1. Restore CrossOver's default `d3d11.dll`, `d3d12.dll`, `dxgi.dll` from stock `CrossOver.app`
2. Launch via Gryphline launcher (sets working directory + session)
3. Ensure `-force-d3d11` is passed

### Black Screen on Later Launches

**Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)**

**Workaround:** Delete game registry data and log in again:
```bash

# Via CrossOver → Bottle → Run Command → regedit

# Delete:

# HKCU\Software\Gryphline\Endfield

# HKCU\Software\Gryphline\sdk_data\...

```text

### Two Game Instances Running

**Symptom:** "The process cannot access the file…" in `Player.log`

**Fix:** Quit both (launcher + direct launch), start only one.

### Poor Performance / Stutter

1. Verify **DirectX 11** is active (not Vulkan/DX12)
2. Check **MSync** is enabled
3. Lower **Texture Quality** first (memory), then **Shadows/Details** (draw calls)
4. Ensure no memory pressure (quit browsers, etc.)
5. Try **DXMT** backend instead of D3DMetal for DX11-only path

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [installation.md](installation.md) | Full build, deploy, bottle creation, and launch instructions |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Detailed memory/CPU/GPU measurements on 16 GB Macs |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | Engineering deep-dive: GPTK/D3DMetal/DXMT/DXVK, Endfield's engine, backend keys |
| [
