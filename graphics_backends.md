# Graphics Backends

> **Engineering Reference** — Under-the-hood reference for the graphics translation layers used by
> Arknights: Endfield on Apple Silicon under patched CrossOver Wine.
>
> For setup instructions see [graphics-performance.md](graphics-performance.md); for measured
> performance on memory-constrained Macs see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## 1. Overview

CrossOver 26.x exposes **four distinct graphics backends** for translating Direct3D calls to Apple
Metal. Each backend is a different implementation of the D3D11/DXGI stack, selected per-bottle
through `CX_GRAPHICS_BACKEND`:

| Backend | Flag | Translation path | DLSS | Recommended for |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | D3D11 → Metal directly | ✅ (with NGX fix) | ⭐ Best performance |
| **D3DMetal** | `-force-d3d11` | D3D11 → Metal directly (GPTK shim) | ✅ (MetalFX) | Stable fallback |
| **DXVK** | `-force-d3d11` | D3D11 → Vulkan → MoltenVK | ❌ | Mod compatibility |
| **Wine (wined3d)** | *(auto)* | D3D11 → Vulkan → MoltenVK | ❌ | Last resort only |

> **Key distinction:** the game's *renderer* (DX11 vs Vulkan vs DX12) is independent of the
> CrossOver *backend*. Endfield defaults to Vulkan/DX12 — you must force **DirectX 11** for any
> D3DMetal/DXMT backend to apply. See [§4](#the-renderer-vs-the-backend).

---

## 2. The Four `d3d11.dll` Files Inside CrossOver

Every CrossOver 26.x installation contains **four different `d3d11.dll` implementations**.
Only one is active at a time, selected by the backend:

| # | Path (in patched app) | Size | Implementation |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 KB | Wine **wined3d** — stock D3D11, also copied into the bottle's `system32` |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 KB | **D3DMetal shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4.7 MB | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3.2 MB | **DXVK** — full native D3D11→Vulkan implementation |

The same four-way split exists for `dxgi.dll`, `d3d12.dll`, `nvapi64.dll`, and `nvngx.dll`.
DXMT additionally ships `winemetal.dll` (its Metal backend) alongside `d3d10core.dll`.

> **Verified:** the bottle's `system32/d3d11.dll` is hash-identical to the stock wined3d file
> (`5af798c9a40b65b3be756cc3bb3ec0cfd9fb0f17`). The backend is applied by **redirecting the
> load**, not by copying files into the prefix.

---

## 3. How a Backend Is Selected

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. It is `dlopen`'d by
`ntdll.so` at process startup and reads the bottle's configuration:

```yaml
CX_ACTIVE_GRAPHICS_BACKEND
CX_GRAPHICS_BACKEND
```yaml

Strings extracted from `cxcompatdb.so`:

```text
d3dmetal
dxmt
dxvk
lib/dxmt
lib/dxvk
redirect_nvngx_to_d3dmetal
using %s as the graphics backend
%s was set as the graphics backend but it is unusable
```yaml

### 3.1 Configuration Keys

All backend settings live in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

The `create-bottle.sh` script writes these for you. To re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

> **`ROSETTA_ADVERTISE_AVX`** needs no key — CrossOver's `bin/wine` wrapper sets it to `1`
> automatically unless you explicitly set it to `0`.

### 3.2 Per-Process Application

The backend is applied **per process** by `cxcompatdb.so`. This means the game, the launcher,
and background services can each get a different backend. With `--debugmsg +process` you will see:

```text
set_graphics_backend using d3dmetal as the graphics backend
```text

---

## 4. The Renderer vs. The Backend

This is the most commonly confused distinction:

- **Renderer** — what the *game* chooses: DirectX 11, DirectX 12, or Vulkan. Set in the
  Gryphline launcher's dropdown next to Start (**Launch with DirectX 11**), or via the
  `-force-d3d11` launch flag.
- **Backend** — what *CrossOver* applies: D3DMetal, DXMT, or DXVK. Set in the bottle's
  Advanced Settings → Graphics.

**A game update can reset the renderer back to DirectX 12**, which breaks under CrossOver
(`vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen). When this happens,
re-select DirectX 11 in the launcher.

> Setting the CrossOver backend to D3DMetal is **not** enough to reroute the game's DX12 off
> `vkd3d` — the game itself must run in DirectX 11 or Vulkan.

---

## 5. Backend Deep Dive

### 5.1 D3DMetal (Current Default)

**What it is:** Apple's Game Porting Toolkit ships `D3DMetal.framework`, a closed-source
translator that converts Direct3D 11 and 12 **directly to Metal**, skipping the
DXVK→MoltenVK hops. CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0).

**How it works in CrossOver:** the 114 KB `d3d11.dll` at
`lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` is a thin **shim/forwarder**. When the game
loads it, the shim hands off to `D3DMetal.framework` (a macOS framework, not a PE DLL).

**Pros:**
- Direct DX11/DX12 → Metal path (no Vulkan hop)
- DLSS upscaling served through MetalFX (`D3DM_ENABLE_METALFX=1`)
- Mature, well-tested on Endfield

**Cons:**
- Higher CPU overhead than DXMT (GPU-sync model)
- The shim is not a full D3D11 implementation — harder to hook for mod frameworks
- GPTK4 upgrade is optional and requires manual integration

**GPTK4 upgrade:** Apple's Game Porting Toolkit 4 (D3DMetal 4) is **not** bundled with
CrossOver 26.3. To install it, mount the *"Evaluation environment for Windows games 4.x"* DMG
and run:

```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Only `lib64/apple_gptk/external/` is replaced. GPTK4 wants macOS 27 (beta); on macOS 26,
stay on the bundled D3DMetal 3.0.

### 5.2 DXMT (Recommended)

**What it is:** `3Shain/dxmt` — an open-source, CodeWeavers-funded D3D11→Metal translation
layer. CrossOver 26.3 bundles **DXMT 0.80**. It is a **full native D3D11 implementation**
(4.7 MB PE DLL), not a shim.

**How it works:** DXMT maps D3D11 API calls almost 1:1 to Metal. Its `airconv` tool transpiles
DXBC shaders to LLVM IR / Apple AIR. The Metal backend lives in `winemetal.dll` +
`lib/wine/x86_64-unix/winemetal.so`.

**Pros:**
- ⭐ **Best performance** — 120 FPS on Max settings (M4 Pro, 24 GB)
- **~50% lower RAM usage** than D3DMetal (8–12 GB vs ~16 GB)
- Full native D3D11 implementation — structurally similar to what works on Linux/Proton
- Mod-compatible (EFMI/3DMigoto chains correctly through DXMT's D3D11)
- ReShade independently reported working on macOS under DXMT

**Cons:**
- Stock DXMT 0.80 has an NGX resource-parameter bug → DLSS black screen (use TAAU/FSR3)
- No D3D12 support (D3D11/10 only)

**DLSS under DXMT:** DXMT's `nvngx.dll` implements DLSS upscaling through MetalFX Temporal.
In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game
stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature`
retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` produces
`NGX: missing evaluation parameter Color` and a black scene.

The fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) addresses this.
FineWine 1.2.3 does not ship that DXMT fix — it preserves the source CrossOver app's DXMT
modules. Until the fix lands in a CrossOver release:

| Upscaler | Works on stock DXMT 0.80? |
|---|---|
| **TAAU** | ✅ Recommended |
| **AMD FSR3** | ✅ |
| **DLSS** | ❌ Black screen (`NGX: missing evaluation parameter Color`) |

Enable DLSS (MetalFX) in the bottle with `DXMT_ENABLE_NVEXT=1` **only** if you have a
DXMT build containing the NGX fix.

### 5.3 DXVK

**What it is:** The classic two-hop path — DirectX 9/10/11 → **Vulkan (DXVK)** → **Metal
(MoltenVK)**. CrossOver bundles DXVK + MoltenVK.

**Pros:**
- Full native D3D11 implementation (3.2 MB PE DLL)
- Structurally the closest analogue to Linux/Proton setups where EFMI modding works

**Cons:**
- Extra Vulkan→Metal hop (performance cost)
- No DLSS
- Heavy shader compilation stutter on first run
- EFMI injection fails under this path (not recommended for modding)

### 5.4 Wine (wined3d)

**What it is:** Wine's built-in D3D11 implementation, translating through its own Vulkan
renderer. This is the **fallback** — used when no backend is selected or when the selected
backend is unavailable.

**When it appears:** if `cxcompatdb.so` fails to load (e.g. missing `lib64` rpath on
`ntdll.so`), every process silently falls back to wined3d. The symptom is
`d3d11: failed to create device and context (80004005)`.

---

## 6. The Vulkan Renderer (Separate Path)

Endfield's own **Vulkan renderer** runs through **MoltenVK** (Vulkan → Metal), *not* through
the bottle's D3DMetal/DXMT setting. It is a separate code path:

```text
Endfield (Vulkan) → MoltenVK → Metal
```text

vs. the DirectX path:

```text
Endfield (DX11) → DXMT/D3DMetal/DXVK → Metal
```python

The patched app bundles a **patched MoltenVK** (`patches/moltenvk`, ported from
[mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) which fixes three
known issues in stock MoltenVK 1.4.2:

1. GPU hang on teleporting to Snowy Forest (macOS kills WindowServer)
2. TAAU/FSR3 artifacts near Recycling Stations
3. Stutter until Metal's pipeline cache is built

Launch Vulkan mode with:

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```python

**Important:** After swapping MoltenVK (or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`),
**delete the game's pipeline cache** —
`…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` — or bushes/grass may render as
odd, stretched polygons.

---

## 7. Backend Comparison: Measured Performance

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with NGX fix |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

Tested on Apple **M4 Pro** (12-core, 24 GB), macOS 27.0, CrossOver 26.3.

On a **16 GB M4**, DXMT's lower RAM usage is the decisive advantage — it keeps the machine
out of the memory-pressure freeze documented in
[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## 8. DLSS / MetalFX / Upscaling

DLSS upscaling is served differently depending on the backend:

| Backend | DLSS mechanism | Works? |
|---|---|---|
| **D3DMetal** | `redirect_nvngx_to_d3dmetal` → MetalFX | ✅ Yes |
| **DXMT (stock 0.80)** | `nvngx.dll` → MetalFX Temporal | ❌ NGX bug → use TAAU/FSR3 |
| **DXMT (with #235 fix)** | `nvngx.dll` → MetalFX Temporal | ✅ Yes |
| **DXVK / Vulkan** | Not available | ❌ |

D3DMetal presents the GPU as an NVIDIA adapter (`vendorID=10de`), so the DLSS/streamline
path binds to MetalFX. This is expected behavior.

---

## 9. Setting Up a Bottle

The `create-bottle.sh` script configures a bottle with D3DMetal + DLSS + MSync by default.
To customize:

```bash

# Presets

BACKEND=dxmt ./scripts/create-bottle.sh          # DXMT backend
BACKEND=dxvk ./scripts/create-bottle.sh          # DXVK backend
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh  # disable MSync
```sql

Or through the CrossOver GUI:
1. Open `CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. **Advanced Settings → Graphics**
4. Choose backend, toggle DLSS, toggle
