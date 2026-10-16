# Graphics Backends — Engineering Reference

This page is the **engineering reference** for graphics backends in the Endfield_FineWine project. It covers the architecture of CrossOver's D3D translation layers, how backends are selected and configured, the DirectX 11 requirement for Arknights: Endfield, DLSS/upscaling behavior, the experimental Vulkan path, GPTK4 integration, performance characteristics, and troubleshooting.

> **Audience:** Developers, packagers, and advanced users who need to understand *how* Endfield renders under patched CrossOver on Apple Silicon, not just *how to set it up*. For the user-facing quick start, see [installation.md](../installation.md) and [graphics-performance.md](../graphics-performance.md).

---

## 1. Overview

Arknights: Endfield is a **Unity IL2CPP** title that defaults to **Vulkan** (with DirectX 12 also available). Under CrossOver on Apple Silicon, neither Vulkan nor DirectX 12 renders reliably out of the box:

- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` → white/blank screen.
- **Native Vulkan** → CrossOver's bundled MoltenVK (1.2.10) goes black after swapchain recreation; MoltenVK 1.4.2+ fixes this but remains experimental.

The practical, supported path is therefore **DirectX 11** (`-force-d3d11`) translated to Apple Metal through one of CrossOver's graphics backends.

| Backend | Translation path | DLSS | Recommended for Endfield |
|---|---|---|---|
| **DXMT** | D3D11 → Metal (direct) | Via MetalFX (with NGX fix) | ✅ **Yes — primary recommendation** |
| **D3DMetal** (GPTK) | D3D11/12 → Metal (direct) | Via MetalFX | ⚠️ Functional, but slower than DXMT |
| **DXVK** | D3D10/11 → Vulkan → MoltenVK → Metal | No | ❌ Not recommended (extra hop, EFMI fails) |
| **wined3d** | D3D11 → OpenGL (legacy) | No | ❌ Not usable for this title |

> **Key rule:** Setting the CrossOver *backend* to D3DMetal is **not** enough to reroute Endfield's DirectX 12 path. The game itself must run in **DirectX 11** via `-force-d3d11` or the launcher's "Launch with DirectX 11" option.

---

## 2. Backend Architecture

### 2.1 The Four `d3d11.dll` Implementations

CrossOver 26.x ships four distinct `d3d11.dll` binaries inside the app bundle. Only one is active per process, selected by `cxcompatdb.so`.

| # | Path | Size | Implementation | Role |
|---|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | ~425 KB | **Wine wined3d** | Stock Wine D3D11 (also copied into the bottle's `system32`) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | ~114 KB | **D3DMetal / GPTK shim** | Thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | ~4.77 MB | **DXMT** (3Shain/dxmt) | Full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | ~3.16 MB | **DXVK** | Full native D3D11→Vulkan implementation |

The same four-way split exists for `dxgi.dll`, `d3d12.dll`, `nvapi64.dll`, and `nvngx.dll`. DXMT also ships `winemetal.dll` plus a unix-side `winemetal.so`.

> **Consequence for modding / hooking frameworks:** DXMT and DXVK are full native PE implementations that behave like Windows `d3d11.dll`. D3DMetal is a **shim**, not a full implementation — this matters for 3DMigoto/EFMI-style DLL chaining (see [mod-injection/07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md)).

### 2.2 How a Backend Is Selected

Backend selection is **per-process**, not per-bottle globally. It is performed by:

```sql
lib/wine/x86_64-unix/cxcompatdb.so
```sql

This module is `dlopen`ed by `ntdll.so` at process startup. Strings observed in the patched bundle include:

```text
CX_ACTIVE_GRAPHICS_BACKEND
CX_GRAPHICS_BACKEND
d3dmetal
dxmt
dxvk
lib/dxmt
lib/dxvk
lib/vkd3d-proton
redirect_nvngx_to_d3dmetal
set_graphics_backend
using %s as the graphics backend
```text

The bottle's `CX_GRAPHICS_BACKEND` value (stored in `cxbottle.conf`) is read by `cxcompatdb.so`, which redirects bare-name DLL loads (`LoadLibrary("d3d11.dll")`) to the appropriate backend DLL. The bottle's `system32/d3d11.dll` is **not** rewritten — it remains the stock wined3d file (hash-verified identical to the bundle copy).

### 2.3 The `LC_RPATH` / `lib64` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves `@rpath` through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`.

A minimal Wine build (such as the one produced by `scripts/build-wine.sh`) may carry only `@loader_path/` in `ntdll.so`'s `LC_RPATH`, causing `cxcompatdb.so` to silently fail to load. The result: no backend is applied, D3D11 falls through to wined3d, and device creation fails with `0x80004005`.

**Fix (automated in `scripts/swap-into-crossover.sh`):**

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

---

## 3. Backend Reference

### 3.1 D3DMetal (GPTK / Game Porting Toolkit)

**What it is:** Apple's `D3DMetal.framework` translates Direct3D 11 and 12 directly to Metal, skipping the DXVK→MoltenVK hops.

**Versions:**
- **CrossOver 26.x bundles D3DMetal 3.0** (= GPTK 3.0). This is the out-of-the-box backend.
- **GPTK4** upgrades to D3DMetal 4 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR). GPTK4 is macOS 27-era software and is **optional / advanced**.

**Pros:** Direct DX→Metal translation; DLSS via MetalFX; GPTK4 brings newer Metal features.
**Cons:** The D3DMetal `d3d11.dll` is a thin shim (~114 KB), not a full implementation; GPU-sync model adds CPU overhead; generally lower FPS than DXMT for Endfield.

**When to use:** As a fallback if DXMT is unavailable, or when testing GPTK4-specific features.

### 3.2 DXMT (DirectX-to-Metal Translation)

**What it is:** 3Shain/dxmt — a Metal-based D3D11/D3D10 translation layer targeting D3D11.1 feature level. Shader conversion uses `airconv` (DXBC → LLVM IR / Apple AIR).

**Version:** CrossOver 26.3 bundles **DXMT 0.80** (released 2026-04-23).

**Pros:** Thinner translation layer than D3DMetal; ~8–12 GB RAM vs D3DMetal's ~16 GB (up to 50% reduction); stable frame pacing; EFMI mod compatibility via `d3d11.dll` proxy chaining.

**Cons:** DLSS on stock DXMT 0.80 hits an NGX resource-parameter bug (`NGX: missing evaluation parameter Color` → black screen). Requires the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) for DLSS via MetalFX.

**Recommended configuration:**
- Backend: `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`)
- Launch flag: `-force-d3d11`
- Upscaling: TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX only with the NGX fix

### 3.3 DXVK + MoltenVK

**What it is:** DirectX 9/10/11 → Vulkan (DXVK) → Metal (MoltenVK). A two-hop translation path.

**Pros:** Full native `d3d11.dll`; closest structural match to Linux/Proton setups where EFMI mods are proven.

**Cons:** Extra hop; no DLSS; heavy shader compilation stutter; EFMI injection fails under this path. Not recommended for Endfield.

### 3.4 wined3d (Stock Wine)

**What it is:** Wine's builtin OpenGL-based D3D11 implementation.

**Verdict:** Not usable for Endfield. Does not provide the feature levels Unity requires and is not hardware-accelerated on Apple Silicon in a performant way.

---

## 4. Configuration

### 4.1 Bottle Configuration Keys (`cxbottle.conf`)

All backend settings live in the bottle's `[EnvironmentVariables]` section:

```yaml
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```text

| GUI setting | Key | Values | Notes |
|---|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` | Key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` | D3DMetal + DXMT only |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` | Requires DXMT with NGX fix |
| MSync | `WINEMSYNC` | `1` | Mach-semaphore sync |
| High Resolution Mode | (GUI only) | On/Off | **
