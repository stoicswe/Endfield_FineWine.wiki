# Graphics Backends

> **Engineering Reference** — Under-the-hood reference for the graphics translation layers that carry Arknights: Endfield's rendering to Apple Silicon. For setup instructions see [graphics-performance.md](graphics-performance.md); for measured performance on constrained Macs see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## 1. Overview

Endfield is a Unity IL2CPP title that renders through DirectX 11, DirectX 12, or Vulkan. On Apple Silicon, CrossOver's Wine stack provides **four distinct D3D11 implementations** plus a Vulkan path through MoltenVK. The graphics backend is selected **per bottle** and applied **per process** by `cxcompatdb.so`, a CrossOver component our patched `ntdll.so` dlopens at process startup.

```sql
Endfield.exe (Unity IL2CPP)
       │
       ├── DirectX 11 (-force-d3d11) ──► D3DMetal / DXMT / DXVK ──► Metal
       ├── DirectX 12                              │
       │   (white screen — vkd3d cannot compile    │
       │    the game's DXIL/SM6 shaders)            │
       └── Vulkan ──► MoltenVK ──► Metal
```text

**The short version:** Use **DXMT** with `-force-d3d11` for the best results. D3DMetal is the stock, well-tested fallback. Vulkan through MoltenVK also works but has known edge-case issues. DirectX 12 does not work under CrossOver 26.3.

---

## 2. The Four D3D11 Implementations Inside CrossOver

Every CrossOver 26.x installation contains four different `d3d11.dll` files. Only one is active per process; the others are inert on disk.

| # | `d3d11.dll` location | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | ~426 KB | **Wine wined3d** — the stock D3D11 implementation. Also copied into the bottle's `system32/`. |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | ~114 KB | **D3DMetal / GPTK shim** — a thin forwarder into `D3DMetal.framework`. |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | ~4.8 MB | **DXMT** — full native D3D11→Metal translation (3Shain/dxmt). |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | ~3.2 MB | **DXVK** — full native D3D11→Vulkan implementation. |

The same four-way split exists for `dxgi.dll` (218 KB stock, 93 KB GPTK shim, DXMT/DXVK full implementations). DXMT also ships `winemetal.dll` + a unix-side `winemetal.so` (its Metal backend).

**Key architectural fact:** The bottle's `system32/d3d11.dll` is **not rewritten** by the backend selection. Hash-verified: the file in `system32/` is byte-identical to the stock wined3d `d3d11.dll`. The backend is applied by redirecting the *load*, not by copying files into the prefix.

---

## 3. How a Backend Is Selected

### 3.1 The selection mechanism

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. It is dlopened by stock `ntdll.so` at process start (CrossOver Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`). Strings from a patched app's copy of `cxcompatdb.so`:

```sql
CX_ACTIVE_GRAPHICS_BACKEND
CX_GRAPHICS_BACKEND
d3dmetal
dxmt
dxvk
lib/dxmt
lib/dxvk
redirect_nvngx_to_d3dmetal
set_graphics_backend
using %s as the graphics backend
%s was set as the graphics backend but it is unusable
```html

The backend is chosen per process from the bottle's `CX_GRAPHICS_BACKEND` (or `CX_ACTIVE_GRAPHICS_BACKEND`) setting, applied by `cxcompatdb.so`. The process logs `set_graphics_backend using <backend> as the graphics backend` (visible with `--debugmsg +process`).

### 3.2 The cxbottle.conf keys

All backend settings live in the bottle's `[EnvironmentVariables]` section
(`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`):

| GUI setting | Key | Values | Notes |
|---|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` | Key absent = **Auto** (defaults to D3DMetal) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` / `0` | Serves DLSS upscaling through MetalFX |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` / `0` | Same, for the DXMT path |
| MSync | `WINEMSYNC` | `1` / `0` | Mach-semaphore synchronization |

The older `WINED3DMETAL=1`, `WINEDXVK=1`, `WINEESYNC=1` keys are legacy — the bottle template's `upgrade_graphics_settings()` migrates them automatically.

> **`ROSETTA_ADVERTISE_AVX`** needs no key: CrossOver's `bin/wine` wrapper sets it to `1` unless you explicitly set it to `0`.

### 3.3 Setting the backend

**GUI:** CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics** → choose backend.

**Scripted** (`scripts/create-bottle.sh`):

```bash

# Default: D3DMetal + DLSS + MSync

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync (helps with launcher crashes under Rosetta)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Use DXMT instead

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh
```text

**Direct `cxbottle.conf` edit:**

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```text

---

## 4. Backend Deep Dive

### 4.1 D3DMetal (the stock backend)

**What it is:** Apple's Game Porting Toolkit ships `D3DMetal.framework` (~134 MiB), which translates DirectX 11 and 12 **directly to Metal** — skipping the DXVK→MoltenVK hops. CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0). Apple's **Game Porting Toolkit 4** (GPTK4, released June 2026) upgrades that to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame-generation, HDR).

**How it works in this project:** The game's `d3d11.dll` is the 114 KB GPTK shim (`lib64/apple_gptk/wine/x86_64-windows/d3d11.dll`), which hands off to `D3DMetal.framework`. The shim is a forwarder, not a full implementation — the real translation lives in the macOS framework.

**Performance:** Playable but lower FPS than DXMT. On the reference M4 Pro, ~60 FPS at medium settings with D3DMetal vs ~120 FPS with DXMT. Uses ~16 GB RAM vs DXMT's ~8–12 GB.

**DLSS:** Works through MetalFX. D3DMetal presents the GPU as an NVIDIA adapter (`vendorID=10de`), and CrossOver serves DLSS with MetalFX (the log shows `redirect_nvngx_to_d3dmetal`).

**When to use it:** The default, most-tested configuration. The fallback if DXMT has issues. GPTK4 is an optional upgrade for this path.

### 4.2 DXMT (recommended)

**What it is:** `3Shain/dxmt` — an open-source, CodeWeavers-funded D3D11→Metal translation layer. Its shader converter (`airconv`) transpiles DXBC → LLVM IR / Apple AIR. CrossOver 26.3 bundles **DXMT 0.80** (or 0.72 in earlier builds).

**Why DXMT wins for Endfield:**

1. **Thinner translation layer.** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction D3DMetal introduces.
2. **GPTK4 synergy.** The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, benefiting DXMT's direct pipeline.
3. **Mod compatibility.** EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation.
4. **Stable frame pacing.** No shader compilation stutter (unlike DXVK), and frame times are consistent.
5. **Dramatically lower memory usage.** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines.

**DLSS under DXMT — the NGX bug:**

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug. The game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

- **Stock DXMT 0.80:** use **TAAU** or **AMD FSR3**.
- **DXMT with the NGX fix** (proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)): DLSS upscaling works through MetalFX. FineWine 1.2.3 does not ship that DXMT fix — it preserves the source app's DXMT modules.

GPTK updates affect the separate D3DMetal backend; this DXMT fix belongs in `nvngx.dll`.

**When to use it:** The recommended configuration for best performance and memory efficiency.

### 4.3 DXVK (fallback)

**What it is:** The classic two-hop path: DirectX 9/10/11 → **Vulkan (DXVK)** → **Metal (MoltenVK)**.

**Performance:** Heavy shader compilation stutter. EFMI mod injection fails under this path. Not recommended for Endfield specifically, but available as a fallback if DXMT and D3DMetal both fail.

**When to use it:** Only as a last resort. The extra Vulkan→MoltenVK hop adds latency and the DX11→Vulkan translation is less mature for Endfield's bespoke Unity shaders.

### 4.4 Wine wined3d (no backend)

**What it is:** Wine's own software D3D11 implementation. This is the default when no backend is selected.

**When it applies:** Only if `CX_GRAPHICS_BACKEND` is absent or explicitly set to `wined3d`. In practice, this is the fallback of last resort — wined3d's Vulkan renderer can't provide the feature levels Unity asks for, producing `80004005` (device creation failure).

---

## 5. The Vulkan Renderer

Endfield defaults to Vulkan. On Apple Silicon, Vulkan comes from **MoltenVK** (Vulkan → Metal), which CrossOver bundles.

### 5.1 MoltenVK versions

| Version | Status |
|---|---|
| CrossOver's bundled **1.2.10** | Renders, but once the game recreates its swapchain (changing FPS or V-Sync does), the window stays black. ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)) |
| **1.4.2** (patched) | Fixes the black screen. The patched app bundles this. Still has three remaining issues (see below). |
| This repo's **patched MoltenVK** (`patches/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) | Fixes the three remaining issues. Shipped by the FineWine Patcher from 1.1.0 on. |

### 5.2 Known Vulkan issues

1. **GPU hang in Snowy Forest** — teleporting there can hang the GPU, causing macOS to kill WindowServer and log you out ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)). The patched MoltenVK fixes this; with an older/stock MoltenVK, play that area in DirectX 11.

2. **Stale pipeline cache** — after swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`), delete the game's pipeline cache:
   ```bash
   rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
   The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected.

3. **Push-descriptor pipeline failures** — MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit. These are usually unused material permutations.

### 5.3 Launching Vulkan

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

On a 16 GB M4, Vulkan felt smoother than DX11 with better frame pacing, using about half the GPU memory. There's no DLSS under Vulkan; the game offers TAAU and AMD FSR3 instead.

---

## 6. GPTK4 Integration (Optional Upgrade)

### 6.1 What GPTK4 provides

Apple's **Game Porting Toolkit 4** (released June 2026) upgrades the bundled D3DMetal **3.0 → 4** (DirectX 12 → **Metal 4**, MetalFX frame-generation, HDR). It is **macOS 27-era software** and is **not bundled or redistributed** — you must download it yourself from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/).

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path.

### 6.2 Installing GPTK4

**Scripted (recommended):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy that folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG.

**Manual:**

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver
