# Graphics & Performance (D3DMetal, DX11, GPTK4)

> **Section:** User Guide · **Project:** Endfield_FineWine · **Applies to:** Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine

The anti-cheat fixes get Endfield past ACE; this page is about making it **render well**. It covers graphics backend selection, launch configuration, the optional GPTK4 upgrade, real-world performance numbers by hardware tier, thermal behavior, and troubleshooting for graphics-related issues.

> **You may not need GPTK4.** CrossOver 26.3 already bundles **D3DMetal 3.0** (= GPTK 3.0), and that is what Endfield renders on out of the box. Apple's **Game Porting Toolkit 4** upgrades that bundled D3DMetal **3.0 → 4** (DirectX 12 → Metal 4, MetalFX frame-generation, HDR) for the newest/fastest path — but GPTK4 is **macOS 27-era software**, so treat it as an **optional, advanced** upgrade.

---

## 1. Quick Reference

| Topic | Recommendation |
|-------|----------------|
| **Best renderer** | DirectX 11 (`-force-d3d11`) |
| **Best backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling (stock DXMT)** | TAAU or AMD FSR3 |
| **Upscaling (patched DXMT)** | DLSS via MetalFX (requires DXMT NGX fix) |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **GPTK4** | Optional; recommended on macOS 27 for D3DMetal path |
| **DirectX 12** | ❌ Broken — white screen (`vkd3d` cannot compile DXIL shaders) |
| **MacBook Air** | ❌ Off-limits — no active cooling |

---

## 2. Graphics Backends Explained

Endfield is a **Unity IL2CPP** game with a heavily customized renderer. It offers **Vulkan (default)**, **DirectX 12**, and **DirectX 11**. On macOS through CrossOver:

- **DirectX 12** → `vkd3d` → Vulkan → MoltenVK → Metal. **Fails** under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen).
- **Vulkan** → MoltenVK → Metal. Works, but the stock MoltenVK has swapchain recreation bugs; patched MoltenVK 1.4.2 fixes them.
- **DirectX 11** → D3DMetal / DXMT / DXVK → Metal. **Most-tested and recommended.**

There are **two graphics families** on Apple Silicon:

1. **DirectX → Metal directly** (D3DMetal / DXMT) — where GPTK lives. Faster, thinner translation.
2. **DirectX/Vulkan → Vulkan → Metal** (DXVK / vkd3d + MoltenVK) — extra hop, more overhead.

### Backend Comparison

| Backend | Launch Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|-------------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, especially with GPTK4 |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without `-force-d3d11` |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction D3DMetal introduces.
2. **GPTK4 synergy:** GPTK4 improves Metal shader compilation and resource management, which benefits DXMT's direct pipeline.
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT's D3D11 implementation.
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK); frame times are consistent.
5. **Lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines.

---

## 3. Selecting a Backend in CrossOver

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

- **D3DMetal** — DirectX 11/12 → Metal, with DLSS upscaling served by MetalFX. GPTK updates replace this backend's D3DMetal payload.
- **DXMT** — DirectX 11 → Metal; supports DLSS upscaling through MetalFX when its NGX resource-parameter fix is present.
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; extra hop, no DLSS).

Enable **MSync**. For DLSS upscaling, enable **DLSS (MetalFX)** with D3DMetal or a DXMT build containing the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). With CrossOver 26.3's stock DXMT 0.80, use **TAAU** or **AMD FSR3** until that fix is included.

The `cxbottle.conf` keys (written by [`scripts/create-bottle.sh`](../scripts/create-bottle.sh)):

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> `ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` by default.

---

## 4. Launch Configuration

### The DirectX 11 Rule (Required)

Endfield defaults to Vulkan/DX12. **DirectX 11 is the most-tested renderer.** You must force the game onto a DirectX path:

**Supported method:** Start the game from the **Gryphline launcher**, then choose **Launch with DirectX 11** from the dropdown next to Start. This passes `-force-d3d11`.

**Alternative (unsupported):** Launch `Endfield.exe` directly with `-force-d3d11` ([`scripts/launch-endfield.sh`](../scripts/launch-endfield.sh) does this). Direct launch is not supported and can stop at a black window on recent game builds.

> A game update can reset the renderer back to DirectX 12 — that's the usual cause when the white screen "comes back." Re-select DirectX 11 in the launcher.

### Vulkan Renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK:

- **CrossOver's stock MoltenVK 1.2.10:** renders, but once the game recreates its swapchain (changing FPS or V-Sync), the window stays black ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/issues/2722)).
- **MoltenVK 1.4.2:** fixes the black screen. `swap-into-crossover.sh` downloads 1.4.2 by default.
- **This repo's patched MoltenVK** (`patches/x64/moltenvk`): fixes additional issues (GPU hangs on teleport, TAAU/FSR3 artifacts, pipeline stutter).

Launch Vulkan with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (direct launch, unsupported).

> After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache — `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` — manually and let the game rebuild it.

---

## 5. Installing GPTK4 (Optional Upgrade)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

### When to use GPTK4

- **macOS 27 (beta):** GPTK4 upgrades D3DMetal 3.0 → 4. Recommended for the D3DMetal path.
- **macOS 26:** Stay on the bundled D3DMetal 3.0. GPTK4 is macOS 27-era software.

### Method 1: FineWine Patcher.app (Recommended)

Mount Apple's *"Evaluation environment for Windows games …"* DMG, then use the patcher's optional **GPTK4 / D3DMetal** step. It installs into the copy it creates (`lib64/apple_gptk/external/`, plus the D3DMetal DLLs from the DMG's `redist/lib/wine/`). It is never bundled or redistributed — the app reads the DMG you supply.

### Method 2: `swap-into-crossover.sh`

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```

Copy the DMG's whole `redist/lib` to `~/Downloads/GPTK_4/redist/lib` — the script's default `GPTK_DIR` is its `external` — and later rebuilds pick it up without the DMG.

### Method 3: Manual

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
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"; done
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```

> The folder is `apple_gptk`, with a trailing **k**. Only `redist/lib/external/` and the DLLs in `redist/lib/wine/x86_64-windows/` are needed — ignore the DMG's Homebrew/Wine path, which is for standalone GPTK.

### Caveats

- **D3DMetal 4.0b3 and later must be installed with their own DLLs.** Their DLLs call into the framework through a jump table, and CrossOver 26.3's D3DMetal 3.0 DLLs pass it garbage: every DirectX 11 program crashes inside `d3d11.dll` as it loads. 4.0b1 and 4.0b2 still run with CrossOver's 3.0 DLLs. The patcher and `swap-into-crossover.sh` install the DMG's DLLs automatically and refuse a 4.0b3+ framework without them.
- Apple Silicon only; Rosetta 2 required.

---

## 6. Upscaling & DLSS

### DLSS Under DXMT

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11