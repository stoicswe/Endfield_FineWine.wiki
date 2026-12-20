# Graphics Backends

FineWine's graphics stack translates Windows graphics APIs (Direct3D 9/10/11/12, OpenGL, Vulkan) to Apple's **Metal** on Apple Silicon. This page is the engineering reference for every graphics backend FineWine ships, how they are configured, and how to choose between them.

> [!NOTE]
> This page covers the **FineWine standalone app** and its `runtime.json` graphics format. For the patched CrossOver path (FineWine Patcher), see [graphics-performance.md](../graphics-performance.md) and [installation.md](../installation.md).

---

## Contents

- [Overview](#overview)
- [Direct3D Backends](#direct3d-backends)
  - [DXMT (Direct3D 10/11 → Metal)](#dxmt-direct3d-1011--metal)
  - [DXVK (Direct3D 9/10/11 → Vulkan → Metal)](#dxvk-direct3d-91011--vulkan--metal)
  - [WineD3D (Default, OpenGL → Metal)](#wined3d-default-opengl--metal)
- [Vulkan Backends](#vulkan-backends)
  - [MoltenVK (Default)](#moltenvk-default)
  - [KosmicKrisp (macOS 26+)](#kosmickrisp-macos-26)
- [Direct3D 12 Backends](#direct3d-12-backends)
  - [Wine vkd3d (Default)](#wine-vkd3d-default)
  - [vkd3d-proton (Alternative)](#vkd3d-proton-alternative)
- [Direct3D 9 and Older](#direct3d-9-and-older)
  - [mtld3d (Direct3D 9 → Metal)](#mtld3d-direct3d-9--metal)
  - [GLDirect (OpenGL 1.x → Direct3D 9)](#gldirect-opengl-1x--direct3d-9)
- [Configuration Reference](#configuration-reference)
  - [The `graphics` object in `runtime.json`](#the-graphics-object-in-runtimejson)
  - [Field reference](#field-reference)
  - [Examples](#examples)
- [Per-Prefix Settings](#per-prefix-settings)
- [Backend Selection and Application](#backend-selection-and-application)
- [Performance Comparison](#performance-comparison)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

FineWine packages one or more graphics translation layers inside each Wine runtime. The `graphics` object in `runtime.json` declares which layers are present, where their DLLs live, and which Windows DLLs they replace.

| Backend | Windows API | Target | Status | Best for |
|---|---|---|---|---|
| **DXMT** | Direct3D 10, 11 | Metal | Default, recommended | Most Direct3D 11 games; lowest memory |
| **DXVK** | Direct3D 9, 10, 11 | Vulkan → Metal | Available | Compatibility fallback; Linux-proven wrappers |
| **WineD3D** | Direct3D 9, 10, 11 | OpenGL → Metal | Default when nothing else selected | Maximum compatibility, lower performance |
| **MoltenVK** | Vulkan | Metal | Default Vulkan driver | Vulkan games; Direct3D 12 via vkd3d |
| **KosmicKrisp** | Vulkan | Metal | macOS 26+, second driver | vkd3d-proton D3D12; conformant Vulkan |
| **Wine vkd3d** | Direct3D 12 | Vulkan → Metal | Default D3D12 | Basic Direct3D 12 support |
| **vkd3d-proton** | Direct3D 12 | Vulkan → Metal | Requires KosmicKrisp | Shader Model 6.5+, binding tier 3 |
| **mtld3d** | Direct3D 9 | Metal | Optional | Direct3D 9 games on Metal directly |
| **GLDirect** | OpenGL 1.x | Direct3D 9 | Optional, per-program | Legacy OpenGL games |

> [!TIP]
> For Arknights: Endfield and most Unity IL2CPP titles, **DXMT with DirectX 11** (`-force-d3d11`) is the recommended path. It uses roughly half the RAM of D3DMetal and avoids DXVK's shader-compilation stutter.

---

## Direct3D Backends

### DXMT (Direct3D 10/11 → Metal)

[DXMT](https://github.com/3Shain/dxmt) is a thin, direct Direct3D 10/11-to-Metal translation layer. It is FineWine's default Direct3D backend for new prefixes on macOS 26.

**Characteristics:**

- Maps D3D11 calls almost 1:1 to Metal, avoiding heavier abstraction layers
- Lower memory usage: ~8–12 GB for Endfield vs ~16 GB on D3DMetal
- Stable frame pacing; no DXVK-style shader-compilation stutter
- Good mod compatibility: 3DMigoto/EFMI `d3d11.dll` wrappers chain cleanly through DXMT
- DLSS through MetalFX requires the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds); stock DXMT 0.80 in CrossOver 26.3 has a black-screen bug with DLSS

**Configuration in `runtime.json`:**

```json
"graphics": {
  "dxmt": {
    "dllPath": "lib/dxmt",
    "overrides": { "d3d11": "n,b" }
  }
}
```

### DXVK (Direct3D 9/10/11 → Vulkan → Metal)

[DXVK](https://github.com/doitsujin/dxvk) translates Direct3D 9/10/11 to Vulkan, which MoltenVK then maps to Metal.

**Characteristics:**

- Broad Direct3D 9/10/11 compatibility, proven on Linux/Proton
- Extra translation hop (DX → Vulkan → Metal) adds overhead
- Heavy shader-compilation stutter on first use of effects
- EFMI/3DMigoto mod injection fails on this path
- No DLSS

**Configuration:**

```json
"graphics": {
  "dxvk": {
    "dllPath": "lib/dxvk",
    "overrides": { "d3d11": "n,b", "dxgi": "n,b" }
  }
}
```

### WineD3D (Default, OpenGL → Metal)

Wine's built-in Direct3D implementation translates to OpenGL, which macOS maps to Metal through Apple's OpenGL driver.

**Characteristics:**

- Maximum compatibility; works when other backends fail
- Lower performance on Apple Silicon; OpenGL on macOS is not optimized for modern games
- No DLSS, no MetalFX upscaling
- Used as the fallback when a prefix requests a backend the runtime does not list

WineD3D needs no `graphics` entry; it is always available.

---

## Vulkan Backends

### MoltenVK (Default)

[MoltenVK](https://github.com/KhronosGroup/MoltenVK) translates Vulkan to Metal. It is FineWine's default Vulkan driver.

**Characteristics:**

- Mature, ships with CrossOver and FineWine runtimes
- CrossOver's bundled MoltenVK 1.2.10 has a swapchain-recreation bug (black window after FPS/V-Sync changes); FineWine ships patched 1.4.2
- No ray tracing extensions in stock builds
- FineWine's ray-tracing patches add `VK_KHR_acceleration_structure`, `VK_KHR_ray_query`, and `VK_KHR_ray_tracing_pipeline` (see [Metal 4 and ray tracing](21-metal4-and-ray-tracing.md))

### KosmicKrisp (macOS 26+)

[KosmicKrisp](https://www.lunarg.com/products/kosmickrisp/) is LunarG's Mesa-based, Vulkan 1.4-conformant Vulkan driver on Metal. It is available as a second Vulkan driver on macOS 26 and later.

**Characteristics:**

- Vulkan 1.4 conformant; closes conformance gaps that required per-app workarounds in MoltenVK
- Required for vkd3d-proton as a Direct3D 12 backend (vkd3d-proton device creation fails on MoltenVK)
- Supports MetalFX upscaling when the runtime entry has `"metalfx": true`
- Reports NVIDIA GPU IDs to Vulkan programs (except vkd3d's own instance)
- No ray tracing in current builds

**Configuration:**

```json
"graphics": {
  "vulkan-kosmickrisp": {
    "dllPath": "lib/kosmickrisp",
    "overrides": {},
    "metalfx": true
  }
}
```

When KosmicKrisp is selected, every process in the prefix gets `FINEWINE_VULKAN_DRIVER=kosmickrisp`, and Wine loads `libvulkan_kosmickrisp.dylib` in place of MoltenVK.

---

## Direct3D 12 Backends

### Wine vkd3d (Default)

Wine's built-in vkd3d translates Direct3D 12 to Vulkan, then to Metal via MoltenVK (or KosmicKrisp).

**Characteristics:**

- Default Direct3D 12 backend
- Shader Model capped at 6.0; DXIL compilation limitations
- DirectX 12 games that require newer shader models may show white screens

### vkd3d-proton (Alternative)

[vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) is Valve's fork with DirectX Raytracing, Shader Model 6.8, binding tier 3, and other modern features.

**Characteristics:**

- Requires KosmicKrisp as the Vulkan driver (device creation fails on MoltenVK)
- Reports feature level 11_1, shader model 6.5+, resource binding tier 3
- Only available for 64-bit programs; 32-bit programs keep Wine's vkd3d
- `VKD3D_SHADER_CACHE_PATH` is set to the prefix's `.finewine-vkd3d-proton-cache`

**Configuration:**

```json
"graphics": {
  "vkd3d-proton-d3d12": {
    "dllPath": "lib/vkd3d-proton",
    "overrides": {}
  }
}
```

---

## Direct3D 9 and Older

### mtld3d (Direct3D 9 → Metal)

[mtld3d](https://github.com/athei/mtld3d) translates Direct3D 9 directly to Metal, with no OpenGL or Vulkan in between.

**Characteristics:**

- Built for ARM64 Wine running x64 code through FEX (FineWine's architecture)
- High frame rates measured in classic Direct3D 9 titles
- Shader cache (`mtld