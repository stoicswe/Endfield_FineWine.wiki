# graphics_and_performance — Endfield_FineWine Wiki

## User Guide: Graphics & Performance Configuration

> **Last Updated:** September 2026
> **Tested On:** Apple M4 Pro (24 GB), M3 (24 GB), M4 (16 GB)
> **CrossOver Version:** 26.3.0
> **macOS:** 27.0 (recommended), 26.5+

This page provides comprehensive guidance on graphics backends, performance optimization, and configuration for running **Arknights: Endfield** on Apple Silicon Macs using the Endfield_FineWine compatibility layer.

---

## 📊 Quick Reference: Performance Tiers

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 base (8-core, 24 GB)** | Custom; D3DMetal or DXMT — cap 60 FPS, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| **Base M1–M4 (16 GB)** | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — thermal throttling | — |

> **⚠️ Critical:** CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS. Use **TAAU** or **AMD FSR3** on that build. With the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), Endfield can use DLSS upscaling via MetalFX.

---

## 🎮 Renderer Selection

### DirectX 11 (Recommended)

**For Endfield specifically, DirectX 11 is the most-tested renderer.** The game defaults to Vulkan/DX12, but **DirectX 11 is required** for stable operation:

- **Start it with the Gryphline launcher's "Launch with DirectX 11"** (dropdown next to Start button)
- **Or launch `Endfield.exe` with `-force-d3d11`** yourself (`scripts/launch-endfield.sh` does this)
- **Do NOT use DirectX 12** — it fails under CrossOver (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen)

### Vulkan Renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK:

- **CrossOver's stock MoltenVK (1.2.10)** — black screen after FPS/V-Sync changes
- **Stock MoltenVK 1.4.2** — fixes black screen; three remaining issues: Snowy Forest GPU hang, TAAU/FSR3 artifacts, stutter until pipeline cache builds
- **This repo's patched MoltenVK** — fixes all three issues; ships from FineWine Patcher 1.2.0+

**Launch with Vulkan:** `GFXARGS=-force-vulkan scripts/launch-endfield.sh`

**16 GB M4 (CrossOver 26.2, stock MoltenVK 1.4.2):** First Vulkan launch compiled shaders for ~10 minutes; later launches faster. Frame pacing felt smoother than DX11; used about half the GPU memory. No DLSS under Vulkan; game offers TAAU and AMD FSR3 instead.

---

## 🖥️ Graphics Backend Selection

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

**Enable MSync.** For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### CrossOver ARM (Experimental)

For `arm64` bottles made by the FineWine Patcher from **CrossOver Preview ARM** (preview 20261111):

| Setting | ARM | Why |
|---------|-----|-----|
| **Graphics backend** | **Auto** (no `CX_GRAPHICS_BACKEND`) | Game's Vulkan renderer runs through MoltenVK. DXMT renders but stalls every few seconds. D3DMetal isn't available on ARM. |
| **MSync** | **Off** (`WINEMSYNC = "0"`) | With DXMT, turning it off cut stalls about 3×. |
| **Renderer** | The launcher's plain **Start** (Vulkan) | Don't use **Launch with DirectX 11** here; on ARM the DX11 paths are the ones that stall. |
| **Upscaling** | **TAAU** or **AMD FSR3** | No DLSS under Vulkan, so `DXMT_ENABLE_NVEXT` and `D3DM_ENABLE_METALFX` aren't needed. |

In the bottle's `cxbottle.conf`, the `[EnvironmentVariables]` section then holds just:

```ini
"WINEMSYNC" = "0"
```html

---

## ⚙️ GPTK4 (Optional Upgrade)

> **Apple's GPTK is evaluation-only software** — download it yourself; you may not redistribute it, so this repo cannot bundle it.

### When to use GPTK4

- **macOS 27 (beta)** — GPTK4 requires macOS 27
- **macOS 26** — Stay on the bundled D3DMetal 3.0; no action needed
- **Performance:** GPTK4 upgrades D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR) for the newest/fastest path

### How to Install GPTK4

1. **Download from Apple:** [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → "Evaluation environment for Windows games 4.x"
2. **Apply to your patched CrossOver copy:**

**Scripted (recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **⚠️ Caveats:**
> - GPTK4 wants macOS 27 (beta) + Metal 4. On macOS 26, stay on bundled D3DMetal 3.0.
> - D3DMetal 4.0b3+ must be installed with their own DLLs. CrossOver 26.3's 3.0 DLLs pass garbage to 4.0b3+ framework.
> - Apple Silicon only; Rosetta 2 required.

---

## 📈 Performance Measurements (October 2026)

### Reference Machine: Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.2.0 / 26.3.0

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|--------|---------------------------|-----------------------|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **120 FPS** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with NGX fix |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

### Base M3 / 8-core Macs (Measured)

- **GPU utilisation:** 67–99%
- **GPU memory in use:** ~6.2 GB
- **Endfield.exe physical footprint:** ~11.8 GB
- **Free memory / compressor:** ~32–151 MB free, ~9.3 GB compressed
- **Page-ins:** ~1,300/s sustained
- **Load average:** 13–16 on 8 cores
- **Game CPU:** 265–352%

**Momentary freezes** on 8-core M3 are caused by:
1. **Pipeline-compilation stutter** — first-seen shader/pipeline compiled synchronously
2. **Memory-reclaim stalls** — macOS continuously compressing/decompressing with <150 MB free

**What helps (in order of impact):**
- Cap the frame rate (in-game 60 FPS or `D3DM_MAX_FPS=60`)
- Lower render load (1080p-class resolution, ~70–80% render scale)
- Prefer DXMT backend for memory headroom (uses ~half the RAM of D3DMetal)
- Close background apps
- Watch for permanent freeze (swap >6 GB with free memory near zero)

---

## 💡 Tips to Improve Performance

1. **Close browsers, Discord, and other heavy background apps** before launching
2. **Use `-force-d3d11` launch flag** (or select "Launch with DirectX 11" in the Gryphline launcher)
3. **Set in-game resolution to 1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure
4. **Enable MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`)
5. **Lower Texture Quality** to Low or Medium on 16 GB Macs (textures live in unified memory)
6. **Set FPS cap** — 120 FPS is fine if it holds; 60 cap gives steadier pacing when it doesn't
7. **Turn off Volumetric Fog and Cloud** — these are the most expensive GPU effects
8. **Use DLAA** (native-resolution AA) instead of DLSS for sharpest image quality
9. **Enable Sharpening** (0.3–0.5) to help with DLSS
10. **Keep High Resolution Mode off** — it would quadruple the pixel count and cause a white screen

---

## ⚠️ Known Issues & Troubleshooting

### Common Failures

| Issue | Cause | Fix |
|-------|-------|-----|
| **"CrossOver.app is version X, expected 26.3"** | Swap needs matching Wine ABI | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged"** | Patched bundle's signature seal is missing/broken | Click **Cancel**, then re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| **ACE "driver error 13"** | Patched `ntdll.so`/`ntoskrnl.exe` aren't loading | Verify swap paths and that you launched the *patched* app |
| **Clicking a bottle's program opens stock CrossOver** | CrossOver bakes creating app's bundle ID into launchers | Quit both apps, delete stubs under `~/Applications/CrossOver/…`, then create bottle and install launcher **from patched app** |
| **Game runs but log shows `err:ntoskrnl:KeBugCheckEx 65636154`** | Harmless for gameplay — ACE-CORE arms its process/thread/image callbacks | User-mode ACE process stays connected; kernel component isn't actually
