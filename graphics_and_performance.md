# Graphics & Performance

This page covers how to make **Arknights: Endfield** render well and run fast on Apple Silicon through the patched CrossOver Wine. The anti-cheat fixes get the game past ACE; this page is about the graphics pipeline, backend selection, upscaling, and getting the most frames out of your Mac.

> [!NOTE]
> **New here?** Start with [Installation & Setup](installation) to build and deploy the patched CrossOver, then come back to tune graphics. If something renders wrong, jump to [Troubleshooting](#troubleshooting-graphics).

---

## Quick summary

| Decision | Recommendation |
|---|---|
| **Renderer** | **DirectX 11** (`-force-d3d11`) — the most-tested path |
| **Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) — fastest, lowest memory |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS** only with a patched DXMT build |
| **GPTK4** | **Optional** — upgrades the separate D3DMetal backend, does **not** affect DXMT |
| **Hardware** | Actively cooled Mac required — **MacBook Air is off-limits** |

On the reference **M4 Pro (24 GB)** this configuration reaches **~120 FPS on Max settings** at ~8–12 GB RAM. See [Performance expectations](#performance-expectations) for other chips.

---

## Choosing a renderer

Endfield ships with three renderers: **Vulkan** (default), **DirectX 12**, and **DirectX 11**. Only two of them work under CrossOver.

| Renderer | Status | Notes |
|---|---|---|
| **DirectX 11** | ✅ **Recommended** | Mature D3DMetal/DXMT path; the most-tested configuration |
| **Vulkan** | ✅ Works | Runs through MoltenVK; the patched app bundles a fixed MoltenVK 1.4.2 |
| **DirectX 12** | ❌ Broken | `vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen |

> [!IMPORTANT]
> **Setting the CrossOver backend to D3DMetal is not enough to fix a white screen.** The game itself must run in DirectX 11 or Vulkan. A game update can silently reset the renderer back to DirectX 12 — that is the usual cause when the white screen "comes back."

### Launching in DirectX 11

The supported way is the Gryphline launcher's **Launch with DirectX 11** option (the dropdown next to the **Start** button). This passes `-force-d3d11` to the game.

```text
Gryphline launcher → dropdown next to Start → "Launch with DirectX 11"
```json

The plain **Start** button uses the game's default renderer (Vulkan/DX12). The in-game graphics settings have no API selector, so the launcher is the only reliable switch.

> [!WARNING]
> Starting `Endfield.exe` directly (including via `scripts/launch-endfield.sh`) is **not supported** and can stop at a black window on recent game builds. It remains available for reference only.

---

## Choosing a graphics backend

The backend is a **bottle setting** in CrossOver, not a file swap. Set it under **CrossOver → Arknights Endfield bottle → Advanced Settings → Graphics**, or via `scripts/create-bottle.sh`.

| Backend | Launch flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | **Recommended.** Smooth and fast; ~half the RAM of D3DMetal |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works, but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional; DXMT still outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D without the flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader-compile stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Why DXMT + `-force-d3d11` wins

1. **Thinner translation layer** — DXMT maps D3D11 calls almost 1:1 to Metal.
2. **Dramatically lower memory** — ~8–12 GB RAM vs D3DMetal's ~16 GB (up to **50% less**), making the game viable on 16 GB machines.
3. **Stable frame pacing** — no shader-compilation stutter like DXVK.
4. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT.

### Setting the backend from the command line

`scripts/create-bottle.sh` writes the `cxbottle.conf` keys for you:

```bash

# Create the bottle with DXMT + MSync (defaults)

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Force a specific backend

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh
```text

The underlying `cxbottle.conf` keys (in `[EnvironmentVariables]`):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (absent = Auto) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> [!TIP]
> **Enable MSync.** It replaces Wine's server round-trips for mutexes and events with Mach semaphores — measured **23× faster** for mutex operations. `create-bottle.sh` enables it by default.

---

## Upscaling: DLSS, TAAU, and FSR3

Endfield offers three upscalers. Which ones work depends on your backend and DXMT build.

| Upscaler | DXMT (stock 0.80) | DXMT (with NGX fix) | D3DMetal | Vulkan |
|---|---|---|---|---|
| **TAAU** | ✅ | ✅ | ✅ | ✅ |
| **AMD FSR3** | ✅ | ✅ | ✅ | ✅ |
| **DLSS** | ❌ Black screen | ✅ via MetalFX | ✅ via MetalFX | ❌ |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug** that causes a black screen when DLSS is enabled. Use **TAAU** or **AMD FSR3** with that build. FineWine 1.2.3 preserves the source app's DXMT modules, so installing that release alone does not fix it.

### DLSS under DXMT: stock vs. patched

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. The bug is a parameter-conversion issue: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion makes the lookup fail with `NGX: missing evaluation parameter Color` and a black scene.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**.
- **DXMT with the fix** ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)): DLSS upscaling works through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in-game.

For the full technical breakdown, see [DLSS under DXMT: stock and patched builds](technical#dlss-under-dxmt-stock-and-patched-builds).

---

## Installing GPTK4 (optional)

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate **D3DMetal** path. If you use `CX_GRAPHICS_BACKEND=dxmt`, you do not need GPTK4.

Apple's **Game Porting Toolkit 4** upgrades CrossOver's bundled **D3DMetal 3.0 → 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR). It is **macOS 27-era software** — treat it as an optional, advanced upgrade.

> [!NOTE]
> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

### Scripted install (recommended)

Mount the *"Evaluation environment for Windows games 4.x"* DMG, then point the swap script at its `redist/lib/external`:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The **FineWine Patcher.app** can also do this: mount the DMG and use its optional **GPTK4 / D3DMetal** step. It reads the DMG you supplied and never bundles it.

### Manual install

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
```bash

### Caveats

- **GPTK4 wants macOS 27 (beta) + Metal 4.** On **macOS 26, stay on the bundled D3DMetal 3.0.**
- **D3DMetal 4.0b3 and later must be installed with their own DLLs.** Their DLLs call into the framework through a jump table; CrossOver 26.3's 3.0 DLLs pass it garbage, crashing every DirectX 11 program. The patcher and `swap-into-crossover.sh` install the DMG's DLLs automatically and refuse a 4.0b3+ framework without them.
- Keep the `-old` backups. `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with the stock 3.0.

For the full procedure and CXPatcher/Procyon alternatives, see [Installing GPTK4](graphics-performance#installing-gptk4-optional).

---

## Performance expectations

> **Reference machine:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB** unified memory, macOS 27.0, CrossOver 26.2/26.3. Also tested on M3 / macOS 26.5.

| Mac tier | Configuration | Expected FPS |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max settings, DX
