# Graphics Backends (Engineering Reference)

This page documents the graphics translation backends available in **Endfield_FineWine**, how they work, how to select and configure them, and their performance characteristics. It is intended for engineers, packagers, and advanced users who need to understand the DirectX-to-Metal translation stack that lets Windows games render on Apple Silicon.

> **Scope note:** Graphics is a **downstream** concern. The anti-cheat (ACE) and protector compatibility fixes are what let *Arknights: Endfield* launch; graphics backends only matter once the game gets past those layers. Nothing here unblocks the launch itself.

---

## 1. Overview

Endfield_FineWine runs Windows games on Apple Silicon macOS by translating Windows graphics APIs (Direct3D 9/10/11/12, Vulkan) into Apple's **Metal** API. Because macOS has no native Direct3D or Vulkan driver, every graphics call must pass through a translation layer.

The translation stack looks like this:

```text
Windows Game (DirectX / Vulkan)
        │
        ▼
┌─────────────────────────────────────┐
│  Translation Backend                │
│  ├─ DXMT        Direct3D 10/11 → Metal │
│  ├─ D3DMetal    Direct3D 11/12 → Metal │
│  ├─ DXVK        Direct3D 9/10/11 → Vulkan → Metal │
│  ├─ MoltenVK    Vulkan → Metal           │
│  ├─ KosmicKrisp Vulkan → Metal (macOS 26+)│
│  └─ vkd3d       Direct3D 12 → Vulkan → Metal │
└─────────────────────────────────────┘
        │
        ▼
Apple Silicon GPU (Metal 3 / Metal 4)
```

### Quick reference

| Backend | APIs covered | Translation path | Recommended for | Default? |
|---------|-------------|------------------|-----------------|----------|
| **DXMT** | Direct3D 10, 11 | DirectX → Metal (thin, ~1:1) | **Arknights: Endfield**, most DirectX 11 games | Yes (with `-force-d3d11`) |
| **D3DMetal** | Direct3D 11, 12 | DirectX → Metal (via GPTK/D3DMetal.framework) | DirectX 12 titles, GPTK4 users | No |
| **DXVK** | Direct3D 9, 10, 11 | DirectX → Vulkan → MoltenVK → Metal | Fallback when DXMT/D3DMetal fail | No |
| **Vulkan (MoltenVK)** | Vulkan | Vulkan → Metal | Vulkan-native games, 16 GB Macs | No |
| **Vulkan (KosmicKrisp)** | Vulkan | Vulkan → Metal (Mesa driver) | macOS 26+, conformant Vulkan 1.4 | No (opt-in) |
| **Direct3D 12 (vkd3d)** | Direct3D 12 | DirectX 12 → Vulkan → MoltenVK → Metal | Not recommended for Endfield | No |
| **WineD3D** | Direct3D 9 and older | Direct3D → OpenGL → Metal | Legacy Direct3D 9 games | Yes (for D3D9) |

---

## 2. Supported Backends in Detail

### 2.1 DXMT — Direct3D 10/11 → Metal (Recommended)

**DXMT** (`3Shain/dxmt`) is CodeWeavers-funded, open-source, Metal-based Direct3D 11 translation. It maps D3D11 API calls almost 1:1 to Metal, making it the thinnest and fastest path for DirectX 11 games.

**Why it is recommended for Endfield:**

- **Lower memory usage:** ~8–12 GB RAM versus ~16 GB for D3DMetal (up to 50% reduction), critical on 16 GB Macs.
- **Better frame pacing:** No shader-compilation stutter comparable to DXVK; consistent frame times.
- **Mod compatibility:** EFMI/3DMigoto's `d3d11.dll` wrapper chains cleanly through DXMT's D3D11 implementation.
- **GPTK4 synergy:** GPTK4's Metal shader compilation improvements benefit DXMT's direct pipeline more than D3DMetal's internal pipeline.

**Required launch flag:** The game must run in DirectX 11 mode. Use the Gryphline launcher's **Launch with DirectX 11** option, which passes `-force-d3d11` to `Endfield.exe`.

**Configuration key:** `CX_GRAPHICS_BACKEND=dxmt`

> [!NOTE]
> CrossOver 26.3 bundles DXMT 0.80, which has an NGX resource-parameter bug that breaks DLSS (`NGX: missing evaluation parameter Color` → black scene). Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS through MetalFX.

---

### 2.2 D3DMetal — Direct3D 11/12 → Metal

**D3DMetal** is Apple's Game Porting Toolkit (GPTK) component. It translates Direct3D 11 and 12 directly to Metal via `D3DMetal.framework`.

**Characteristics:**

- Supports both DirectX 11 and DirectX 12.
- DLSS upscaling served by MetalFX (when the NGX fix is present in the DXMT build or via D3DMetal's own path).
- Higher CPU sync overhead than DXMT, especially for modern DirectX 12 pipelines.
- Uses roughly **16 GB RAM** on the reference M4 Pro, versus ~8–12 GB for DXMT.

**GPTK versions:**

| Version | D3DMetal | Notes |
|---------|----------|-------|
| Bundled with CrossOver 26.3 | 3.0 | Matched version for macOS 26; no action needed |
| GPTK 4.0b1 / 4.0b2 | 4.0 | Optional upgrade for macOS 27; improves Metal shader compilation |
| GPTK 4.0b3+ | 4.0 | **Requires matching DLLs** from the same GPTK release; mixing 4.0b3+ framework with 3.0 DLLs crashes every DirectX 11 program |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path. Do not install GPTK4 expecting it to change DXMT FPS or shader translation behavior.

**Configuration key:** `CX_GRAPHICS_BACKEND=d3dmetal`

---

### 2.3 DXVK — Direct3D 9/10/11 → Vulkan → Metal

**DXVK** translates Direct3D 9, 10, and 11 to Vulkan, which MoltenVK then translates to Metal.

**Characteristics:**

- Extra translation hop (DirectX → Vulkan → Metal), so it is slower than DXMT or D3DMetal.
- Heavy shader-compilation stutter on first encounter of new effects.
- **EFMI (3DMigoto) mods do not load** under DXVK.
- No DLSS support.
- Useful as a fallback when DXMT or D3DMetal fail, or for specific Direct3D 9 titles.

**Configuration key:** `CX_GRAPHICS_BACKEND=dxvk`

---

### 2.4 Vulkan — via MoltenVK or KosmicKrisp

Endfield defaults to Vulkan. Vulkan runs through **MoltenVK** (Vulkan → Metal), not through the bottle's D3DMetal setting.

**MoltenVK versions:**

| Version | Status |
|---------|--------|
| CrossOver stock 1.2.10 | Renders, but window goes black after swapchain recreation (FPS/V-Sync changes). Fixed in 1.4.2. |
| Stock 1.4.2 | Fixes the black screen. Remaining issues: GPU hangs in Snowy Forest, TAAU/FSR3 artifacts near Recycling Stations, pipeline-cache stutter. |
| Patched 1.4.2 (this repo) | Fixes the three remaining issues above. Bundled by the FineWine Patcher from 1.1.0 onward. |

**KosmicKrisp** is Mesa's Vulkan 1.4-conformant driver on Metal. It is available as a second Vulkan driver on **macOS 26 and later** (see [37-kosmickrisp-and-vkd3d-proton.md](../project-information/37-kosmickrisp-and-vkd3d-proton.md)). It is not the default; MoltenVK remains the default for macOS 15 compatibility.

**Launching Vulkan:** `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (direct launch, unsupported on recent builds).

> [!WARNING]
> After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the game's pipeline cache:
> `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin`
> Otherwise the game may reuse stale pipeline entries and draw meshes with wrong shader data (e.g. stretched bushes/grass).

---

### 2.5 Direct3D 12 — via vkd3d / vkd3d-proton

**DirectX 12 does not work under CrossOver 26.3** for Endfield. `vkd3d` cannot compile the game's DXIL/SM6 shaders, resulting in a white screen with `Cannot load DXIL conversion library`.

- **Wine's vkd3d** (bundled): Direct3D 12 → Vulkan → MoltenVK. Shader model capped at 6.0; resource binding tier 1.
- **vkd3d-proton** (optional, with KosmicKrisp): Shader model 6.5+, binding tier 3, but requires KosmicKrisp and is still experimental on macOS.

Setting the CrossOver backend to D3DMetal is **not** enough to reroute the game's DX12 off vkd3d — the game itself must run in DirectX 11 or Vulkan.

---

### 2.6 Direct3D 9 and Older