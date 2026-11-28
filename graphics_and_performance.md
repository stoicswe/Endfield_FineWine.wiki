# Graphics and Performance

*Endfield_FineWine* – How to get the best frame‑rates and visual quality when running **Arknights: Endfield** on Apple Silicon macOS with CrossOver Wine.  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Supported Renderers](#supported-renderers)  
3. [Backend Selection](#backend-selection)  
4. [DXMT – DX11 → Metal](#dxmt-dx11--metal)  
5. [DXVK – DX10/11 → Vulkan](#dxvk-dx1011--vulkan)  
6. [MoltenVK – Vulkan → Metal](#moltenvk-vulkan--metal)  
7. [Game Porting Toolkit 4 (GPTK4)](#game-porting-toolkit-4-gptk4)  
8. [Performance Benchmarks](#performance-benchmarks)  
9. [Configuration & Tuning Tips](#configuration--tuning-tips)  
10. [Troubleshooting Common Issues](#troubleshooting-common-issues)  
11. [Recommended Hardware & System Settings](#recommended-hardware--system-settings)  
12. [Further Reading & Links](#further-reading--links)  

---  

## Overview

Arknights: Endfield runs on Apple Silicon through **CrossOver Wine** (a patched 64‑bit Wine build).  
The game’s default renderer is **Vulkan**, but the most reliable path on macOS is **DirectX 11 → DXMT → Metal**.  

The performance picture is shaped by three main factors:  

1. **Graphics backend** (DXMT, DXVK, MoltenVK, D3DMetal, GPTK4)  
2. **Memory & CPU pressure** (especially on 16 GB machines)  
3. **Runtime configuration** (MSync, DLSS, DLSS‑style upscaling, frame‑rate caps)  

The sections below break down each factor, give concrete configuration examples, and provide troubleshooting tips.  

---  

## Supported Renderers

| Renderer | API version | How it works on macOS | Typical use case |
|----------|-------------|----------------------|-----------------|
| **DXMT** | DirectX 11 (via DXMT) | DXMT translates D3D11 calls directly to Metal. No extra hop. | Default for most DX11 games; best performance when paired with DLSS‑style upscaling. |
| **DXVK** | DirectX 10/11 → Vulkan | DXVK converts D3D calls to Vulkan, which MoltenVK maps to Metal. | Works when DXMT is unavailable or when you need Vulkan‑specific features. |
| **MoltenVK** | Vulkan → Metal | Vulkan → MoltenVK → Metal. | Used when the game defaults to Vulkan (e.g., Endfield) or when DXMT is disabled. |
| **D3DMetal** | DirectX 11/12 → Metal (Apple’s native API) | Direct Metal translation; requires GPTK4 for best performance. | Best for DX12 or when you want MetalFX upscaling. |
| **GPTK4** (Game Porting Toolkit 4) | DirectX 11/12 → Metal 4 (Apple’s newest graphics API) | Provides MetalFX frame‑generation, higher‑resolution scaling, and better MetalFX integration. | Optional upgrade; requires Apple’s **Game Porting Toolkit 4** DMG. |
| **Vulkan** | Vulkan → MoltenVK → Metal | Full Vulkan stack; best for games that ship a Vulkan renderer. | Works out‑of‑the‑box with patched MoltenVK 1.4.2+. |

> **Tip:** The game’s launcher lets you pick **Launch with DirectX 11** (DXMT) or **Launch with Vulkan** (MoltenVK). Choose the one that matches your hardware and desired visual fidelity.  

---  

## Backend Selection

CrossOver’s **Advanced Settings → Graphics** tab lets you pick the backend. The bottle’s `cxbottle.conf` stores the choice as `CX_GRAPHICS_BACKEND`.  

| Backend | `CX_GRAPHICS_BACKEND` value | What it does | Pros | Cons |
|---------|----------------------------|--------------|------|------|
| **Auto** | (default) | Lets the game decide (Vulkan if available, otherwise DXMT). | Simple, works for most cases. | May pick a sub‑optimal backend; no explicit control. |
| **DXMT** | `dxmt` | DirectX 11 → Metal (thin translation). | Very low memory overhead, fast, supports MetalFX DLSS. | No DirectX 12 path; requires DirectX 11. |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (via GPTK4). | Full MetalFX support, best MetalFX upscaling. | Slightly higher CPU overhead; needs GPTK4. |
| **DXVK** | `dxvk` | D3D10/11 → Vulkan → MoltenVK. | Works with Vulkan‑only games, can use Vulkan‑specific features. | Extra translation hop → higher CPU usage, shader compile stalls. |
| **Vulkan** (MoltenVK) | `vulkan` (or leave default) | Direct Vulkan → MoltenVK → Metal. | Full Vulkan feature set, no DXMT overhead. | Higher GPU memory usage; shader compile stalls on first launch. |

### How to set the backend

```bash

# In the bottle configuration (cxbottle.conf) or via environment variable:

export CX_GRAPHICS_BACKEND=dxmt   # DXMT backend (DX11 → Metal)

# or

export CX_GRAPHICS_BACKEND=d3dmetal   # D3DMetal backend (requires GPTK4)
```text

You can also change it from the CrossOver GUI → **Advanced Settings → Graphics**.  

---  

## DXMT – DX11 → Metal

### What DXMT Is

DXMT (DirectX 11 → Metal) is a **thin translation layer** that maps D3D11 API calls directly to Metal commands. It avoids the extra hop that DXVK adds (D3D → Vulkan → Metal).  

### How It Works

1. **Command Buffer Recording** – The game records D3D11 commands into a command buffer.  
2. **DXMT Interception** – DXMT intercepts the recorded buffer, rewrites D3D11 calls into equivalent Metal commands.  
3. **Metal Execution** – Metal executes the commands on the Apple Silicon GPU.  

Because the translation is 1:1, DXMT has **much lower CPU overhead** than DXVK and **lower memory pressure** than MoltenVK.  

### Configuration

| Setting | Value | Effect |
|---------|-------|--------|
| `CX_GRAPHICS_BACKEND` | `dxmt` | Forces DXMT backend (DX11 → Metal). |
| `DXMT_ENABLE_NVEXT` | `1` | Enables the experimental NVEXT (DLSS‑style) path; required for MetalFX DLSS. |
| `WINEMSYNC` | `0` (off) | Disables Wine’s MSync; reduces contention on macOS and improves frame pacing. |
| `MSYNC` (per‑bottle) | `0` | Same as above – turn off MSync for DXMT. |
| `FINEWINE_METALFX_AUTO` | `0` | Disables automatic MetalFX upscaling; you can enable DLSS manually. |

### Performance Highlights

| Metric | DXMT (DX11) | D3DMetal (DX12) | DXVK (Vulkan) |
|--------|------------|----------------|---------------|
| **Avg. FPS (Max Settings, 3024×1898)** | **≈120 FPS** (M4 Pro, 24 GB) | 80–90 FPS (M4 Pro) | 70–80 FPS (M4 Pro) |
| **GPU Memory** | 5–6 GB | 8–10 GB | 6–8 GB |
| **CPU Utilisation** | 30–40 % of 8‑core (M4) | 45–55 % | 35–45 % |
| **Memory Footprint** | ~8 GB (incl. Wine) | 12–14 GB | 10–12 GB |
| **Shader Compile Stalls** | Rare (warm‑up only) | Moderate (first‑time shaders) | Frequent (first‑time shaders) |

> **Key takeaway:** DXMT gives the best **FPS‑per‑GB** ratio on macOS, especially when paired with DLSS‑style upscaling (MetalFX).  

### Enabling DLSS‑style Upscaling

DXMT can use **MetalFX** for DLSS‑style temporal upscaling. Enable it with:  

```bash
export DXMT_ENABLE_NVEXT=1   # required for MetalFX DLSS
export FINEWINE_METALFX_AUTO=0 # optional – you can manually enable DLSS in‑game
```bash

When `DXMT_ENABLE_NVEXT=1` is set, DXMT will look for the `nvngx.dll` shim (bundled with the patched Wine) and route the upscaling through MetalFX.  

---  

## DXVK – DX10/11 → Vulkan

DXVK translates D3D10/11 calls to Vulkan. It works on macOS via MoltenVK.  

| Aspect | Details |
|--------|---------|
| **Performance** | Comparable to DXMT on high‑end hardware, but shader compile stalls are more frequent. |
| **Memory** | 10–12 GB typical (higher than DXMT). |
| **Compatibility** | Works with most DX10/11 games; fails on DX12 (vkd3d cannot handle SM6). |
| **Configuration** | Set `CX_GRAPHICS_BACKEND=dxvk` in `cxbottle.conf`. |
| **Known Issues** | Shader compile stalls on first launch; occasional “Lost VkDevice” errors on macOS (fixed in MoltenVK 1.4.2+). |

### When to Use DXVK

- You need **Vulkan‑only features** (e.g., compute shaders, ray tracing).  
- Your hardware struggles with DXMT’s memory‑saving mode.  
- You already have a Vulkan‑ready MoltenVK build and want to avoid DXMT’s DLSS limitations.  

---  

## MoltenVK – Vulkan → Metal

MoltenVK is the bridge that lets Vulkan run on Apple Silicon. The patched version bundled with FineWine (v1.4.2+) includes:  

- Fixed swapchain recreation bug (black screen after FPS changes).  
- Support for **VK_KHR_ray_query** and **VK_KHR_ray_tracing_pipeline** (first‑generation ray tracing).  
- Better **shader cache** handling, reducing stutter on first‑launch.  

### When to Prefer MoltenVK

- The game defaults to Vulkan (Endfield does).  
- You need **ray tracing** or **compute shaders** that DXMT cannot provide.  
- You want to keep the Vulkan pipeline (e.g., for mods that rely on Vulkan‑specific extensions).  

### Tuning Tips

```bash

# Enable the patched MoltenVK build (included in FineWine)

export MVK_CONFIG_DEBUG=1          # shows detailed Vulkan logs
export MVK_CONFIG_LOG_LEVEL=3      # verbose shader compilation logs
```yaml

### Common Pitfalls

- **Black screen after resolution change** – solved by using the patched MoltenVK 1.4.2+ and ensuring the bottle’s `CX_GRAPHICS_BACKEND` is set to `vulkan`.  
- **Shader compilation stalls** – clear the Vulkan cache (`rm -rf ~/.finewine/.../vulkan_pso_cache.bin`) and restart.  

---  

## Game Porting Toolkit 4 (GPTK4)

GPTK4 is Apple’s **Game Porting Toolkit** that adds **Metal 4** support, **MetalFX** frame‑generation, and better MetalFX upscaling.  

### How to Enable GPTK4

1. Download the **“Evaluation environment for Windows games 4.x”** DMG from Apple’s developer site.  
2. Mount the DMG and copy its `redist/lib/external` folder into your CrossOver bottle’s `apple_gptk` directory (or let the Patcher app do it automatically).  
3. In CrossOver’s **Advanced Settings → Graphics**, enable **D3DMetal** (or let the game auto‑select).  
4. Optionally set `DXMT_ENABLE_NVEXT=1` if you want MetalFX DLSS on DXMT.  

### Performance Impact

| Metric | DXMT (stock) | DXMT + GPTK4 (Metal 4) |
|--------|--------------|-----------------------|
| **Avg. FPS (Max Settings, 3024×1898)** | 120 FPS | **≈135 FPS** (≈12 % gain) |
| **GPU Memory** | 5–6 GB | 5–6 GB (no change) |
| **Memory‑bandwidth** | 30 GB/s | 35 GB/s (Metal 4) |
| **DLSS via MetalFX** | TAAU / FSR3 | **DLSS via MetalFX** (native‑resolution upscaling) |

> **Note:** GPTK4 is **optional** – the game works perfectly with DXMT + DLSS‑style MetalFX. Enable it only if you want the absolute highest frame‑rates and are comfortable managing the extra DMG.  

---  

## Performance Benchmarks

The table below shows measured frame‑rates for a **MacBook Pro M4 (10‑core CPU, 24 GB unified memory, mac
