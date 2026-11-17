# Graphics Backends — Engineering Reference

This page is the engineering reference for the graphics translation layer that lets **Arknights: Endfield** render on Apple Silicon under the FineWine-patched CrossOver. It covers every backend CrossOver 26.x ships, how a backend is selected per process, the trade-offs between them, and the Endfield-specific behaviour that determines what actually appears on screen.

The anti-cheat and Rosetta fixes get the game *past launch*; this page is about the layer that makes it *render*. For the day-to-day "which setting do I pick" answer, see the user guide [graphics-performance.md](graphics-performance.md). For the full architecture, see [technical.md](technical.md) and the original research in [06-graphics-and-gptk.md](06-graphics-and-gptk.md).

> [!IMPORTANT]
> **Two dials, not one.** The game's **renderer** (DirectX 11 vs. Vulkan vs. DirectX 12) and the bottle's **graphics backend** (D3DMetal / DXMT / DXVK / WineD3D) are independent. Setting the backend does **not** reroute the game's DirectX 12 off `vkd3d`. See [Renderer vs. backend](#renderer-vs-backend-two-independent-dials).

---

## The two graphics families

Apple GPUs speak **Metal**. Everything above Metal is a translation layer, and there are two distinct ways to get there:

| Family | Path | Where GPTK lives | Speed |
|---|---|---|---|
| **DirectX → Metal directly** | D3DMetal, DXMT | ✅ GPTK / D3DMetal | Faster (fewer hops) |
| **DirectX/Vulkan → Vulkan → Metal** | DXVK, vkd3d + MoltenVK | ❌ (MoltenVK is the Metal layer) | Extra hop |

- **D3DMetal** and **DXMT** translate Direct3D calls *straight* to Metal.
- **DXVK** and **vkd3d** produce Vulkan, which **MoltenVK** then translates to Metal.
- **Vulkan** (the game's own renderer) goes through MoltenVK directly.

> [!NOTE]
> **GPTK / D3DMetal does not provide Vulkan.** It translates DirectX straight to Metal. Vulkan on Apple GPUs comes from **MoltenVK** (Vulkan → Metal). This is why "install GPTK4" and "run the Vulkan renderer" are unrelated actions.

CrossOver 26's bundled graphics stack:

```sql
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan) · DXMT v0.72 · D3DMetal 3.0
```sql

Endfield itself is **Unity 2021.3.34f5, IL2CPP**, with a heavily customised renderer (Hypergryph replaced Unity's stock graphics with their own multi-platform shading tech). It offers three renderers — **Vulkan (default)**, **DirectX 12**, **DirectX 11** — of which only DX11 and Vulkan work under CrossOver.

---

## How a backend is selected

CrossOver applies the graphics backend **per process** through `lib/wine/x86_64-unix/cxcompatdb.so`, which the patched `ntdll.so` `dlopen`s at process start. The selector reads the bottle's `CX_GRAPHICS_BACKEND` and logs its decision:

```python
set_graphics_backend using d3dmetal as the graphics backend
```python

You can see this line with `--debugmsg +process`.

> [!IMPORTANT]
> **The bottle's `system32/d3d11.dll` is never rewritten.** It stays hash-identical to CrossOver's stock **wined3d** file. The backend is applied by *redirecting the load*, not by copying files into the prefix. This is why you must never "fix" graphics by dropping the `apple_gptk` DLLs into `lib/wine/x86_64-windows/` — that breaks `unityplayer.dll` init (Windows error **1114**). See [troubleshooting.md](troubleshooting.md).

### The `cxbottle.conf` keys

The GUI stores every graphics setting in the bottle's `[EnvironmentVariables]` section at `~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; **key absent = Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

`scripts/create-bottle.sh` writes these for you. The older `WINED3DMETAL=1` / `WINEDXVK=1` / `WINEESYNC=1` keys are legacy — the bottle templates' `upgrade_graphics_settings()` migrates them to the `CX_GRAPHICS_BACKEND` / `WINEMSYNC` form. `ROSETTA_ADVERTISE_AVX` needs no key: CrossOver's `bin/wine` wrapper exports `ROSETTA_ADVERTISE_AVX=1` unless you set it to `0`.

### The `LC_RPATH` dependency

`cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Because dyld resolves a `dlopen`ed library's `@rpath` through the **calling image** (`ntdll.so`), a minimal custom `ntdll.so` without the right rpath makes `cxcompatdb.so` silently fail to load — no backend is applied, and d3d11 falls through to wined3d, producing error `80004005` (DirectX device creation failure). The swap scripts bake `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` with `install_name_tool` to prevent this. See [technical.md](technical.md) §4.

---

## The four D3D11 implementations in CrossOver

CrossOver 26.x ships **four different `d3d11.dll` files**, and understanding them explains most backend behaviour. Measured in the patched app:

| # | Path (under `Contents/SharedSupport/CrossOver/`) | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425,552 B | Wine **wined3d** D3D11 (also copied into the bottle's `system32`) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114,240 B | **D3DMetal / GPTK shim** — a thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4,772,768 B | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3,165,760 B | **DXVK** — full native D3D11→Vulkan implementation |

The same four-way split exists for `dxgi.dll`, `d3d12.dll`, `nvapi64.dll`, and `nvngx.dll`. DXMT additionally ships `winemetal.dll` + a unix-side `winemetal.so` (its Metal backend).

**The key structural fact:** DXMT and DXVK are *full* D3D11 implementations (like the DXVK `d3d11.dll` that mod frameworks hook on Linux/Proton). The D3DMetal path is a **114 KB shim** that forwards into a macOS framework — the real implementation lives on the other side of the shim. This matters for mod injection (see [mod-injection/03-crossover-backend-landscape.md](mod-injection/03-crossover-backend-landscape.md)).

---

## Backend reference

### D3DMetal (Apple GPTK)

**Flag:** `-force-metal` (or DX11 with `-force-d3d11`) · **Selector:** `CX_GRAPHICS_BACKEND=d3dmetal`

Apple's **Game Porting Toolkit** pairs a Wine environment with `D3DMetal.framework` (~134 MiB), which translates **Direct3D 11 and 12 directly to Metal**, skipping the DXVK→MoltenVK hops. This is what Endfield renders on **out of the box** — CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0).

- **Upscaling:** DLSS served by MetalFX (`D3DM_ENABLE_METALFX=1`). D3DMetal presents the GPU as an NVIDIA adapter (`vendorID=10de`) so the DLSS/Streamline path can bind to MetalFX.
- **Trade-off:** D3DMetal's GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines. In measured testing it used **~16 GB RAM** vs. DXMT's ~8–12 GB.
- **GPTK4** upgrades this backend's D3DMetal payload **3.0 → 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR). It is macOS 27-era software and **optional**. See [Installing GPTK4](#gptk4--d3dmetal-4-integration).

### DXMT

**Flag:** `-force-d3d11` · **Selector:** `CX_GRAPHICS_BACKEND=dxmt`

[DXMT](https://github.com/3Shain/dxmt) (3Shain, CodeWeavers-funded, open source) is a Metal-based **D3D11 / D3D10** translation layer targeting feature level 11.1. Its shader converter **`airconv`** transpiles DXBC → LLVM IR / Apple AIR. It maps D3D11 API calls almost 1:1 to Metal, avoiding D3DMetal's heavier abstraction.

- **Recommended for Endfield.** In testing, **DXMT + `-force-d3d11` reached ~120 FPS on Max settings** on an M4 Pro, with roughly **half the RAM** of the D3DMetal path.
- **Upscaling:** TAAU or AMD FSR3 on stock builds; DLSS via MetalFX when the NGX resource-parameter fix is present (`DXMT_ENABLE_NVEXT=1`). See [Upscaling](#upscaling-dlss-metalfx-taau-fsr3).
- **GPTK4 does not affect DXMT.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.
- **No shipping D3D12** (DX11/10 only; a `d3d12` directory exists in-tree but is experimental).

### DXVK

**Flag:** `-force-d3d11` · **Selector:** `CX_GRAPHICS_BACKEND=dxvk`

Classic two-hop: DirectX 9/10/11 → **Vulkan (DXVK)** → **Metal (MoltenVK)**. Broad D3D9/10/
