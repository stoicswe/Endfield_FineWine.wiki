# Graphics Backends — Engineering Reference

> **Engineering Reference** — Under-the-hood detail on the graphics translation layers used by the patched CrossOver build to render **Arknights: Endfield** on Apple Silicon. For practical setup and performance numbers, see [graphics-performance.md](graphics-performance.md). For the full architecture deep dive, see [technical.md](technical.md).

---

## Overview

CrossOver 26.x provides **four graphics backends** for translating Direct3D calls to Apple's Metal API. Each backend takes a different approach to the translation pipeline, with distinct trade-offs in performance, feature support, and compatibility with modding tools.

```python
Arknights: Endfield (Unity IL2CPP)
                    │
    ┌───────────────┼───────────────┐
    ▼               ▼               ▼
  DX11            Vulkan          DX12
  (-force-     (default)      (broken under
   d3d11)                      CrossOver 26.3)
    │               │               │
    ▼               ▼               ▼
┌───────┐     ┌──────────┐     ┌────────┐
│DXMT   │     │ MoltenVK │     │ vkd3d  │
│D3DMetal│    │ (Vulkan→ │     │(DX12→  │
│DXVK   │     │  Metal)  │     │ Vulkan)│
└───┬───┘     └────┬─────┘     └────────┘
    │              │
    └──────┬───────┘
           ▼
    Apple Silicon GPU (Metal 3 / Metal 4)
```sql

The backend selection happens **per-process** via `cxcompatdb.so`, which is loaded by `ntdll.so` at process startup. The bottle's `CX_GRAPHICS_BACKEND` setting determines which translation layer is engaged.

---

## Backend Architecture Comparison

### 1. D3DMetal (DirectX → Metal directly)

**What it is:** Apple's Game Porting Toolkit ships `D3DMetal.framework`, a closed-source translation layer that converts Direct3D 11 and 12 API calls directly to Metal. CrossOver bundles **D3DMetal 3.0** (= GPTK 3.0); **GPTK4** upgrades this to D3DMetal 4 (macOS 27-era).

**How it works:**
- D3DMetal is a **shim layer** — it intercepts D3D API calls and translates them to Metal commands
- The game's `d3d11.dll` loads are redirected to a thin forwarder (`lib64/apple_gptk/wine/x86_64-windows/d3d11.dll`, ~114 KB) that hands off to `D3DMetal.framework`
- The framework itself handles shader compilation (DXBC/DXIL → Metal Shading Language), resource binding, and state management

**Key characteristics:**

| Property | Value |
|---|---|
| Implementation size | 114 KB shim + ~134 MiB framework |
| D3D11 support | ✅ Full |
| D3D12 support | ✅ Full (via Metal 4 in GPTK4) |
| DLSS upscaling | ✅ Via MetalFX (`D3DM_ENABLE_METALFX=1`) |
| Modding compatibility | ⚠️ Shim architecture — 3DMigoto hooks may not survive the forwarder→framework boundary |
| CPU overhead | Higher (GPU-sync model) |
| Memory usage | ~16 GB on M4 Pro |

**When to use D3DMetal:**
- The default, most-tested configuration
- Best for unmodded gameplay
- Required for D3D12 titles (though Endfield should run in DX11)
- GPTK4 provides the fastest path for D3D11

**Configuration:**
```yaml
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1    # Enable DLSS via MetalFX
```yaml

---

### 2. DXMT (DirectX 11 → Metal)

**What it is:** An open-source D3D11→Metal translation layer developed by [3Shain/dxmt](https://github.com/3Shain/dxmt), funded by CodeWeavers. CrossOver 26.3 bundles **DXMT 0.80**.

**How it works:**
- DXMT provides a **full native D3D11 implementation** as a PE DLL (`lib/dxmt/x86_64-windows/d3d11.dll`, ~4.7 MB)
- It maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction of D3DMetal
- Shader conversion uses `airconv` to transpile DXBC → LLVM IR → Apple AIR (Metal Shading Language)
- The DXMT directory also carries `d3d10core.dll`, `dxgi.dll`, `nvapi64.dll`, `nvngx.dll`, and `winemetal.dll` as siblings

**Key characteristics:**

| Property | Value |
|---|---|
| Implementation size | ~4.7 MB native PE |
| D3D11 support | ✅ Full (D3D11.1 feature level) |
| D3D12 support | ❌ Not shipping (experimental `d3d12` directory only) |
| DLSS upscaling | ⚠️ Broken on stock DXMT 0.80 — use TAAU or FSR3 |
| Modding compatibility | ✅ Best — full native implementation, ReShade independently reported working |
| CPU overhead | Lower than D3DMetal |
| Memory usage | ~8–12 GB on M4 Pro (up to 50% reduction vs D3DMetal) |

**The DLSS situation under DXMT:**

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. However, CrossOver 26.3's bundled DXMT 0.80 has a known bug:

> **Bug:** The game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

**Workaround:** Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine does not ship that DXMT fix.

**When to use DXMT:**
- **Recommended for best performance** (120 FPS on M4 Pro at max settings)
- Best for modding (EFMI/3DMigoto chain works cleanly)
- When memory headroom matters (16 GB Macs)
- When using TAAU/FSR3 instead of DLSS

**Configuration:**
```yaml
CX_GRAPHICS_BACKEND=dxmt
DXMT_ENABLE_NVEXT=1        # Enable DLSS toggle (broken on stock build)
```json

---

### 3. DXVK (DirectX 10/11 → Vulkan → MoltenVK)

**What it is:** The classic two-hop translation path: DirectX → Vulkan (via DXVK) → Metal (via MoltenVK). This is the same stack used by Proton on Linux.

**How it works:**
- DXVK translates D3D10/11 calls to Vulkan API calls
- MoltenVK then translates Vulkan → Metal
- CrossOver bundles MoltenVK; the patched app bundles a **patched MoltenVK 1.4.2**

**Key characteristics:**

| Property | Value |
|---|---|
| Implementation size | ~3.2 MB native PE |
| D3D11 support | ✅ Full |
| D3D12 support | ❌ (D3D12 goes via vkd3d separately) |
| DLSS upscaling | ❌ Not available under Vulkan |
| Modding compatibility | ✅ Plausible (matches Linux/Proton configuration) |
| CPU overhead | Higher (extra Vulkan hop) |
| Memory usage | Moderate |
| Shader compilation | Heavy stutter on first run |

**When to use DXVK:**
- Fallback when DXMT is unavailable or problematic
- When the Vulkan renderer is already in use
- As a known-stable alternative for modding

**Configuration:**
```yaml
CX_GRAPHICS_BACKEND=dxvk
```yaml

---

### 4. Wine wined3d (fallback)

**What it is:** Wine's built-in 3D translation layer, which renders through its own Vulkan or OpenGL backends. This is the **default** when no graphics backend is explicitly set.

**Key characteristics:**

| Property | Value |
|---|---|
| D3D11 support | ✅ Basic |
| Performance | Poor for modern titles |
| Modding compatibility | Worst — collides with native DLLs |
| Use case | Fallback only, not recommended for Endfield |

**When to use wined3d:**
- Only as a last resort when all other backends fail
- Not recommended for Endfield due to feature-level limitations

---

## Backend Selection in CrossOver 26

### GUI Method

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| GUI Setting | `cxbottle.conf` Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

### Script Method

[`scripts/create-bottle.sh`](../scripts/create-bottle.sh) can set the backend and backend-specific toggles:

```bash

# Create bottle with DXMT backend (recommended)

BACKEND=dxmt ./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# With MSync disabled (troubleshooting)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```text

### Manual `cxbottle.conf` Editing

The bottle's `cxbottle.conf` is located at:
```text
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```text

Add or modify the `[EnvironmentVariables]` section:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
DXMT_ENABLE_NVEXT = 1
WINEMSYNC = 1
```python

---

## The Translation Pipeline in Detail

### DXMT Pipeline (Recommended)

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT d3d11.dll (full native PE, 4.7 MB)
  ├─ D3D11 API → Metal API mapping (almost 1:1)
  ├─ airconv: DXBC → LLVM IR → Apple AIR (MSL)
  ├─ nvngx.dll: DLSS → MetalFX Temporal (with NGX fix)
  └─ winemetal.dll: Metal backend
       │
       ▼
Apple Silicon GPU (Metal 3 / Metal 4)
```python

**Why DXMT wins:**
1. **Thinner translation layer** — DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy** — Metal shader compilation improvements benefit DXMT's direct pipeline
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains correctly through DXMT
4. **Stable frame pacing** — no shader compilation stutter (unlike DXVK)
5. **Dramatically lower memory** — ~8–12 GB vs D3DMetal's ~16 GB

### D3DMetal Pipeline

```python
Endfield Engine (DirectX 11)
       │
       ▼
D3DMetal shim (114 KB forwarder)
       │
       ▼
D3DMetal.framework (~134 MiB, Apple closed-source)
  ├─ DXBC/DXIL → MSL compilation
  ├─ Resource binding translation
  └─ MetalFX for DLSS upscaling
       │
       ▼
Apple Silicon GPU (Metal 3 / Metal 4)
```python

### DXVK + MoltenVK Pipeline

```python
Endfield Engine (DirectX 11)
       │
       ▼
DXVK d3d11.dll (3.2 MB)
  ├─ D3D11 → Vulkan translation
  └─ Shader compilation (SPIR-V)
       │
       ▼
MoltenVK (Vulkan → Metal)
  ├─ Vulkan → Metal API mapping
  └─ MSL compilation
       │
       ▼
Apple Silicon GPU (Metal 3 / Metal 4)
```json

---

## Backend-Specific Configuration Reference

### Common Bottle Settings

These apply regardless of backend choice:

```ini
[EnvironmentVariables]

# Backend selection

CX_GRAPHICS_BACKEND = dxmt        # or d3dmetal, dxvk

# MSync (Mach semaphore synchronization)

WINEMSYNC = 1                     # Recommended ON

# Rosetta AVX advertisement (automatic, no setting needed)

# CrossOver's bin/wine wrapper sets ROSETTA_ADVERTISE_AVX=1 by default

# Metal Performance HUD (debugging)

# METAL_HUD = 1                  # Enable on-screen HUD

```text

### D3DMetal-Specific Settings

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal
D3DM_ENABLE_METALFX = 1           # DLSS via MetalFX

# D3DM_MAX_FPS = 60               # Optional frame rate cap

```text

### DXMT-Specific Settings

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = dxmt
DXMT_ENABLE_NVEXT = 1             # DLSS toggle (broken on 0.80 stock)

# Use TAAU or FSR3 instead of DLSS on stock DXMT

```bash

### Vulkan Renderer Settings

When using the Vulkan renderer (via MoltenVK), additional settings apply:

```bash

# Launch with Vulkan

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh

# MoltenVK configuration (set as env vars)

MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS=0   # Disable if experiencing issues
MVK_CONFIG_LOG_LEVEL=3                    # Verbose logging for debugging
```python

**⚠️ Pipeline Cache:** After swapping MoltenVK or changing `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS`, delete the game's pipeline cache:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

---

## Modding (EFMI/3DMigoto) Backend Compatibility

When using XXMI Launcher / EFMI for character mods, the backend choice matters for the mod chain:

| Backend | `d3d11.dll` the game gets | Full implementation? | Hookable by 3DMigoto? |
|---|---|---|---|
| `d3dmetal` | GPTK shim → `D3DMetal.framework` | ❌ (shim) | ⚠️ Unknown — hooks may not survive the shim→framework boundary |
| `dxmt` | DXMT native `d3d11.dll` | ✅ Yes | ✅ **Best** — ReShade independently reported working on macOS |
| `dxvk` | DXVK native `d3d11.dll` → Vulkan → MoltenVK | ✅ Yes | ✅ Plausible — matches Linux/Proton configuration |
| wined3d | Wine builtin `d3d11.dll` | ✅ Yes, but Wine's own | ❌ Worst — collides with native DLLs |

### Mod Chain Configuration

To chain EFMI's `d3d11.dll` to CrossOver's backend `d3d11.dll`, set `[System] proxy_d3d11` in EFMI's `d3dx.ini`:

```ini
[System]
proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll
load_library_redirect=0
```text

Or use the copy-next-to-EFMI form (robust to app-bundle paths):
```ini
[System]
proxy_d3d11=d3d11_cxdxmt.dll
load_library_redirect=0
```text

See [mod-injection/07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md) for the full load-ordering analysis.

---

## GPTK4
