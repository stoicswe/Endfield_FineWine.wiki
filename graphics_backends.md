# Graphics Backends

Comprehensive documentation for the graphics translation layers and backends used in FineWine, covering architecture, configuration, performance characteristics, and troubleshooting.

---

## Overview

FineWine uses a layered graphics translation stack to run Windows games on Apple Silicon. The stack translates Direct3D and Vulkan API calls to Apple's Metal framework through several interchangeable backends.

```mermaid
flowchart TD
    Game["Windows Game (Direct3D 9/10/11/12, Vulkan)"]
    
    subgraph "Direct3D 11 Path"
        DX11["Direct3D 11"] --> DXMT["DXMT (D3D11 → Metal)"]
        DX11 --> D3DMetal["D3DMetal (D3D11 → Metal)"]
        DX11 --> DXVK11["DXVK (D3D11 → Vulkan)"] --> MoltenVK11["MoltenVK (Vulkan → Metal)"]
    end
    
    subgraph "Direct3D 12 Path"
        DX12["Direct3D 12"] --> D3DMetal12["D3DMetal (D3D12 → Metal)"]
        DX12 --> VKD3D["vkd3d (D3D12 → Vulkan)"] --> MoltenVK12["MoltenVK"]
        DX12 --> VKD3DProton["vkd3d-proton (D3D12 → Vulkan)"] --> KosmicKrisp["KosmicKrisp (Vulkan → Metal)"]
    end
    
    subgraph "Direct3D 9 Path"
        DX9["Direct3D 9"] --> WineD3D["WineD3D (D3D9 → OpenGL → Metal)"]
        DX9 --> DXVK9["DXVK (D3D9 → Vulkan)"] --> MoltenVK9["MoltenVK"]
        DX9 --> MTLD3D["mtld3d (D3D9 → Metal)"]
    end
    
    subgraph "Vulkan Path"
        VK["Vulkan"] --> MoltenVK["MoltenVK (Vulkan → Metal)"]
        VK --> KosmicKrisp["KosmicKrisp (Vulkan → Metal)"]
    end
    
    DXMT --> Metal["Apple Metal Framework"]
    D3DMetal --> Metal
    MoltenVK11 --> Metal
    MoltenVK12 --> Metal
    KosmicKrisp --> Metal
    WineD3D --> Metal
    MoltenVK9 --> Metal
    MTLD3D --> Metal
    MoltenVK --> Metal
```json

---

## Backend Comparison Matrix

| Backend | API Coverage | Translation Path | Maturity | DLSS/MetalFX | Best For |
|---------|-------------|------------------|----------|--------------|----------|
| **DXMT** | D3D10/11 | D3D11 → Metal (direct) | ⭐⭐⭐⭐⭐ Production | MetalFX (TAAU/FSR3), DLSS via MetalFX* | **Recommended for D3D11 games** |
| **D3DMetal** | D3D11/12 | D3D11/12 → Metal (direct) | ⭐⭐⭐⭐ Production | DLSS via MetalFX | D3D12 games, GPTK4 upgrades |
| **DXVK** | D3D9/10/11 | D3D → Vulkan → MoltenVK | ⭐⭐⭐ Good | No | Fallback, mod compatibility |
| **vkd3d** | D3D12 | D3D12 → Vulkan → MoltenVK | ⭐⭐ Basic | No | Legacy D3D12 |
| **vkd3d-proton** | D3D12 | D3D12 → Vulkan → KosmicKrisp | ⭐⭐⭐⭐ Advanced | MetalFX via KosmicKrisp | **Modern D3D12 games** |
| **MoltenVK** | Vulkan | Vulkan → Metal | ⭐⭐⭐⭐ Production | No | Vulkan games, D3D12 via vkd3d |
| **KosmicKrisp** | Vulkan | Vulkan → Metal (Mesa) | ⭐⭐⭐⭐ Conformant | MetalFX, DLSS via MetalFX | **Default on macOS 26+** |
| **mtld3d** | D3D9 | D3D9 → Metal (direct) | ⭐⭐ Experimental | No | D3D9 games |
| **WineD3D** | D3D9 | D3D9 → OpenGL → Metal | ⭐⭐⭐ Stable | No | Legacy fallback |

> **\* DLSS on DXMT**: Requires DXMT with the [NGX resource-parameter fix](https://github.com/3Shain/dxmt/pull/235). CrossOver 26.3's bundled DXMT 0.80 lacks this fix — use TAAU or AMD FSR3 instead.

---

## Detailed Backend Documentation

### 1. DXMT (DirectX 11 → Metal)

**Status**: Primary recommended backend for Direct3D 11 games  
**Source**: [3Shain/dxmt](https://github.com/3Shain/dxmt) (CodeWeavers-funded)  
**Version in FineWine**: Tracks upstream releases (0.80+)

#### Architecture

- Translates D3D11/D3D10 calls directly to Metal
- Uses `airconv` shader compiler (DXBC → LLVM IR → Apple AIR)
- Thin translation layer with minimal overhead
- Command recording/replay architecture

#### Configuration

```ini

# In cxbottle.conf [EnvironmentVariables]

CX_GRAPHICS_BACKEND = "dxmt"
DXMT_ENABLE_NVEXT = "1"          # Enable DLSS/MetalFX
DXMT_CONFIG = "d3d11.preferredMaxFrameRate=60"  # Optional FPS cap
```yaml

#### Advantages

- **Lowest overhead**: Near 1:1 D3D11 → Metal mapping
- **Best frame pacing**: No shader-compilation stutter (unlike DXVK)
- **Mod compatibility**: EFMI/3DMigoto chains cleanly via `proxy_d3d11`
- **Memory efficient**: ~50% less RAM than D3DMetal (8–12 GB vs 16 GB)
- **MetalFX upscaling**: Spatial/temporal upscaling built-in

#### Limitations

- **D3D11 only**: No Direct3D 12 support (experimental `d3d12` directory exists but unused)
- **DLSS broken on stock builds**: Needs NGX fix from [dxmt#235](https://github.com/3Shain/dxmt/pull/235)

#### FineWine Patches

| Patch | Purpose |
|-------|---------|
| `patches/dxmt/0001` | DXGI swap chain pass-through for D3D12 |
| `patches/dxmt/0004` | MetalFX spatial upscaling for undersized swapchains |
| `patches/dxmt/0015` | NGX/NVAPI for D3D12 on vkd3d-proton |
| `patches/dxmt/0016` | Shader compilation overlay counters |
| `patches/dxmt/0018` | HDR brightness preservation and tone mapping |
| `patches/dxmt/0019` | Progress bar support in overlay |

---

### 2. D3DMetal / GPTK (DirectX 11/12 → Metal)

**Status**: Apple's proprietary backend, bundled with CrossOver  
**GPTK4**: Upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame generation, HDR)

#### Architecture

- Direct D3D11/12 → Metal translation (no Vulkan hop)
- Closed-source framework (`D3DMetal.framework`)
- Windows-side DLL shims in `lib64/apple_gptk/wine/x86_64-windows/`
- GPU synchronization model adds CPU overhead vs DXMT

#### Configuration

```ini

# In cxbottle.conf [EnvironmentVariables]

CX_GRAPHICS_BACKEND = "d3dmetal"
D3DM_ENABLE_METALFX = "1"        # Enable DLSS via MetalFX
D3DM_MAX_FPS = "60"              # Optional frame cap (D3DMetal only)
```bash

#### GPTK4 Installation

> **Optional, advanced** — CrossOver 26.3 bundles D3DMetal 3.0. GPTK4 upgrades only the D3DMetal backend.

```bash

# Via FineWine Patcher (recommended)

# 1. Download "Evaluation environment for Windows games 4.x" from Apple Developer

# 2. Mount DMG

# 3. Patcher → Automated Setup → GPTK4/D3DMetal step

# Via script

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

#### Caveats

- **GPTK4 ≠ DXMT improvement**: DXMT doesn't load D3DMetal
- **D3DMetal 4.0b3+ requires matching DLLs**: Framework uses jump table; 3.0 DLLs pass garbage → crashes
- **macOS 27+ required**: GPTK4 targets Metal 4

---

### 3. DXVK (DirectX 9/10/11 → Vulkan)

**Status**: Mature fallback, required for mod compatibility on D3D9  
**Version**: 1.10.3 (from CrossOver source) + FineWine patches

#### Architecture

- D3D9/10/11 → Vulkan translation
- Requires MoltenVK or KosmicKrisp for Vulkan → Metal
- Heavy shader compilation on first run

#### Configuration

```ini

# In cxbottle.conf [EnvironmentVariables]

CX_GRAPHICS_BACKEND = "dxvk"

# For D3D9 specifically:

# Prefix setting: direct3D9Backend = "dxvk"

```html

#### FineWine Patches

| Patch | Purpose |
|-------|---------|
| `patches/dxvk/0002` | One variable per sampler (Metal binding limit) |
| `patches/dxvk/0003` | Fix push constant size for pixel shaders < 3.0 |

#### Known Issues

- **Depth-comparing sampling broken**: Sampler + depth compare share binding → shadows wrong
- **Shader compilation stutter**: First run compiles thousands of pipelines
- **No DLSS**: MetalFX upscaling not available

---

### 4. vkd3d-proton (DirectX 12 → Vulkan)

**Status**: Advanced D3D12 backend, requires KosmicKrisp  
**Source**: Valve's Proton fork, pinned at `91320c7`  
**Built as**: ARM64X (runs on both ARM64 and x86_64)

#### Architecture

- D3D12 → Vulkan translation (Shader Model 6.8, Resource Binding Tier 3)
- Requires KosmicKrisp (device creation fails on MoltenVK)
- Selected via `WINEDLLPATH` (no DLL overrides needed)

#### Configuration

```ini

# Prefix settings (FineWine app)

direct3D12Backend = "vkd3d-proton"
vulkanDriver = "kosmickrisp"  # Required
```text

#### FineWine Patches

| Patch | Purpose |
|-------|---------|
| `patches/vkd3d-proton/0001-0008` | Mach9's device creation fixes |
| `patches/vkd3d-proton/0009` | winevulkan crash workaround |
| `patches/vkd3d-proton/0010` | 32 MB preprocess pool blocks |
| `patches/vkd3d-proton/0012` | Enable `VK_EXT_swapchain_colorspace` |
| `patches/vkd3d-proton/0013` | RE Engine transient buffer aliasing fix |
| `patches/vkd3d-proton/0014` | Reserved resources as committed (no sparse) |
| `patches/vkd3d-proton/0015` | 64K-aligned heap offsets for UE5 |

#### Requirements

- **KosmicKrisp mandatory**: MoltenVK lacks transform feedback, denorm controls
- **macOS 26+**: KosmicKrisp requires Metal 4
- **ARM64X build**: Uses llvm-mingw with `build-arm64x.txt` cross file

---

### 5. MoltenVK (Vulkan → Metal)

**Status**: Production Vulkan driver, default for Vulkan games  
**Version**: 1.4.2 (patched) — CrossOver bundles 1.2.10 (has swapchain bug)

#### Architecture

- Vulkan 1.1/1.2 → Metal translation
- Open source (Khronos), MIT licensed
- FineWine bundles patched 1.4.2 with ray tracing support

#### FineWine Patches

| Patch | Purpose |
|-------|---------|
| `patches/moltenvk/0001-0003` | Ray queries, acceleration structures, ray tracing pipelines |
| `patches/moltenvk/0004` | MetalFX/DLSS command interception |
| `patches/moltenvk/0006` | MetalFX spatial upscaling |
| `patches/moltenvk/0007` | Report features for DXVK (`FINEWINE_DXVK_FEATURES=1`) |
| `patches/moltenvk/0008` | Shader compilation overlay counters |
| `patches/moltenvk/0009` | HDR swapchain metadata |
| `patches/moltenvk/0010` | Progress bar support in overlay |

#### Known Issues (Fixed in 1.4.2+)

- **Swapchain recreation bug**: Changing FPS/V-Sync left window black ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722))
- **Pipeline cache stale**: Must delete `vulkan_pso_cache.bin` after MoltenVK update

---

### 6. KosmicKrisp (Vulkan → Metal via Mesa)

**Status**: Default for new prefixes on macOS 26+, Vulkan 1.4 conformant  
**Source**: LunarG/Mesa (`src/kosmickrisp`), MIT licensed  
**Pinned at**: `8212596` (Mesa main 2026-12-07)

#### Architecture

- Mesa's Vulkan driver on Metal (not a translation layer)
- Full Vulkan 1.4 conformance (passed CTS Sept 2026)
- Direct Metal 4 backend, no MoltenVK overhead

#### Configuration

```ini

# Prefix settings (FineWine app)

vulkanDriver = "kosmickrisp"
direct3D12Backend = "vkd3d-proton"  # Recommended pairing
```text

#### FineWine Patches (48 patches)

| Patch Range | Purpose |
|-------------|---------|
| `0001-0004` | vkd3d-proton gates: transform feedback,
