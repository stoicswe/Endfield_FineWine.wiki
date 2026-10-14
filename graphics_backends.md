# Graphics Backends

> **Engineering Reference** — Detailed technical reference for the graphics translation layers used by Arknights: Endfield on Apple Silicon via patched CrossOver Wine.

---

## Table of Contents

1. [Overview](#overview)
2. [Backend Landscape](#backend-landscape)
3. [D3DMetal (GPTK)](#d3dmetal-gptk)
4. [DXMT](#dxmt)
5. [DXVK + MoltenVK](#dxvk--moltenvk)
6. [WineD3D](#wined3d)
7. [Backend Selection Mechanism](#backend-selection-mechanism)
8. [GPTK4 Upgrade Path](#gptk4-upgrade-path)
9. [Vulkan Renderer (Experimental)](#vulkan-renderer-experimental)
10. [Backend Comparison Matrix](#backend-comparison-matrix)
11. [Configuration Reference](#configuration-reference)
12. [Troubleshooting](#troubleshooting)

---

## Overview

Arknights: Endfield runs on Apple Silicon through a custom-patched CrossOver Wine build. The graphics rendering path involves translating the game's DirectX/Vulkan calls into Apple's Metal API. CrossOver 26.x provides **four distinct D3D11 implementations**, each with different trade-offs in performance, compatibility, and feature support.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP)"]
    Game -->|"DirectX 11 (-force-d3d11)"| Backend["Graphics Backend"]
    
    Backend --> D3DMetal["D3DMetal (GPTK shim) → Metal 3/4"]
    Backend --> DXMT["DXMT (native D3D11) → Metal"]
    Backend --> DXVK["DXVK → Vulkan → MoltenVK → Metal"]
    Backend --> Wined3D["WineD3D → Vulkan → MoltenVK → Metal"]
    
    D3DMetal --> Metal["Apple Silicon GPU (Metal)"]
    DXMT --> Metal
    DXVK --> MoltenVK["MoltenVK"]
    Wined3D --> MoltenVK
    MoltenVK --> Metal
```json

> **Key insight:** The game's own renderer choice (DX11 vs DX12 vs Vulkan) is **independent** of the CrossOver backend choice. The backend determines *how* D3D11 calls are translated; the game's renderer determines *which* API the game uses. See [graphics-performance.md](graphics-performance.md) for the user-facing guide and [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) for the engineering reference.

---

## Backend Landscape

CrossOver 26.x bundles four different `d3d11.dll` implementations. Every file claim below was verified by direct inspection of the patched app bundle.

| # | `d3d11.dll` Location | Size | Implementation | Metal Path |
|---|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425,552 B | Wine **wined3d** | Vulkan → MoltenVK → Metal |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114,240 B | **D3DMetal / GPTK shim** | Direct → Metal |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4,772,768 B | **DXMT** (3Shain) | Direct → Metal |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3,165,760 B | **DXVK** | Vulkan → MoltenVK → Metal |

The same four-way split exists for `dxgi.dll` (218 KB stock, 93 KB GPTK shim, DXMT/DXVK full) and for `d3d12.dll`, `nvapi64.dll`, and `nvngx.dll`.

> **Source:** [03-crossover-backend-landscape.md](project-information/03-crossover-backend-landscape.md) — hash-verified against the live patched app.

### How a Backend Is Selected (and What Is *Not* How It Works)

The backend is chosen **per process** from the bottle's `CX_GRAPHICS_BACKEND` setting, applied by `lib/wine/x86_64-unix/cxcompatdb.so`. This shared object is dlopen'd by `ntdll.so` at process start (CodeWeavers Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).

**The bottle's `system32/d3d11.dll` is NOT rewritten.** Hash comparison confirms:

```text
CrossOver_Endfield_Patch.app/.../lib/wine/x86_64-windows/d3d11.dll
  → 5af798c9a40b65b3be756cc3bb3ec0cfd9fb0f17

Bottles/Arknights Endfield/drive_c/windows/system32/d3d11.dll
  → 5af798c9a40b65b3be756cc3bb3ec0cfd9fb0f17  (identical — stock wined3d)
```text

The backend is applied by **redirecting the load**, not by copying files into the prefix. The stray `*.wined3d.bak` files in some bottles are leftovers from earlier manual swaps.

### Strings from `cxcompatdb.so`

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
HACK: redirecting nvngx.dll to D3DMetal original
D3DMetal nvngx.dll cannot be accessed at %s
set_graphics_backend
using %s as the graphics backend
%s was set as the graphics backend but it is unusable
```text

---

## D3DMetal (GPTK)

### What It Is

D3DMetal is Apple's **Game Porting Toolkit** technology — a closed-source framework that translates **Direct3D 11 and 12 directly to Metal**, skipping the DXVK→MoltenVK hops entirely.

- **CrossOver 26.3 bundles D3DMetal 3.0** (= GPTK 3.0)
- **GPTK4** (released June 2026) upgrades D3DMetal **3.0 → 4**, adding DirectX 12 → Metal 4, MetalFX frame generation, and HDR support
- The D3DMetal implementation in CrossOver is a **114 KB shim** (not a full D3D11 implementation) that forwards to `D3DMetal.framework` (~134 MiB)

### The D3DMetal Shim

```text
d3d11.dll (114 KB shim)
    │
    ├── D3DMetal.framework (Apple, closed source)
    │       │
    │       └── Metal 3 (or Metal 4 with GPTK4)
    │
    └── libd3dshared.dylib
```json

### D3DMetal as a Hook Target

⚠️ **Critical consideration for modding:** D3DMetal is a **shim**, not a full D3D11 implementation. A hooking framework like 3DMigoto/EFMI hooks at the D3D11 API boundary and needs a conventional PE DLL with a normal export table. Whether hooks survive the shim→framework indirection is **unmeasured**.

For modding scenarios, DXMT or DXVK are structurally preferred because they provide full native D3D11 PE DLLs (4.7 MB and 3.2 MB respectively) that resemble the Linux/Proton configuration where EFMI is proven working.

### D3DMetal Backend Behavior

| Property | Value |
|---|---|
| DX11 rendering | ✅ Full 3D |
| DX12 rendering | ✅ Full 3D (with GPTK4 → Metal 4) |
| DLSS via MetalFX | ✅ Available (presents as NVIDIA adapter, `vendorID=10de`) |
| CPU overhead | Higher than DXMT (GPU-sync model) |
| Hookability by 3DMigoto | Unknown (shim architecture) |

---

## DXMT

### What It Is

**DXMT** (`3Shain/dxmt`) is an open-source, CodeWeavers-funded Metal-based D3D11/D3D10 translation layer. It is a **full native D3D11 implementation** (4.7 MB PE DLL), not a shim.

- **Latest version:** v0.80 (2026-04-23)
- **CrossOver 26.3 bundles:** v0.72
- Shader converter `airconv` transpiles DXBC → LLVM IR / Apple AIR
- **No shipping D3D12** (README says D3D11/10 only), though a `d3d12` directory exists in-tree (experimental)

### DXMT Directory Contents

The DXMT directory in CrossOver carries these sibling files (resolved by bare name at load time via CrossOver's `cxcompatdb` redirect):

```json
lib/dxmt/x86_64-windows/
    d3d11.dll          (4.7 MB — the main implementation)
    d3d10core.dll
    dxgi.dll
    nvapi64.dll
    nvngx.dll
    winemetal.dll       (Metal backend)
```json

### DXMT as a Hook Target

DXMT provides a **full native D3D11 PE DLL** with a conventional export table — the same kind of file 3DMigoto/ReShade hook on Windows and Linux. It is the closest structural match to the Linux/Proton configuration where EFMI modding is known to work.

**ReShade precedent on macOS:** r/macgaming reports ReShade working on CrossOver 25 with DXMT in DX11 mode, with a `dxgi = Native (Windows)` override. CodeWeavers' own tip page mirrors these steps.

### DXMT Performance Characteristics

| Metric | Value |
|---|---|
| RAM Usage | ~8–12 GB (fluctuates) |
| Max Settings FPS (M4 Pro) | **~120 FPS** |
| Shader Stutters | Occasional (less frequent than D3DMetal) |
| Upscaling | TAAU / AMD FSR3 only (no DLSS) |
| Mod Support | ✅ Working |
| CPU Cores Used | ~4 cores |
| Memory vs D3DMetal | **~50% reduction** |

### ⚠️ Critical: NVIDIA DLSS Causes Black Screen Under DXMT

> **Do NOT enable NVIDIA DLSS in the in-game graphics settings when using DXMT.**

DLSS requires actual NVIDIA hardware tensor cores. The MetalFX "spoof" that D3DMetal provides is not available through the DXMT code path. Selecting NVIDIA DLSS as the upscaling method completely breaks 3D rendering under DXMT, resulting in a full black screen.

**Safe upscaling options under DXMT:**
- **TAAU** (Temporal Anti-Aliasing Upscaling) — built into the engine, zero external dependencies
- **AMD FSR3** (FidelityFX Super Resolution 3) — shader-based, works on any GPU

---

## DXVK + MoltenVK

### What It Is

DXVK is the classic two-hop translation path:

```text
DirectX 9/10/11  →  Vulkan (DXVK)  →  Metal (MoltenVK)
```text

- **No D3D12 support** (D3D12 goes via `vkd3d` → Vulkan → MoltenVK instead)
- CrossOver bundles **MoltenVK 1.2.10** (has a swapchain recreation bug)
- `swap-into-crossover.sh` downloads **MoltenVK 1.4.1** by default, which predates the fix for the black-screen-after-swapchain-recreation bug
- **Stock MoltenVK 1.4.2** fixes the black screen issue

### DXVK as a Hook Target

DXVK provides a full native D3D11 PE DLL (3.2 MB) and is the closest structural analogue to the Linux/Proton setups where EFMI modding is proven working. CodeWeavers' forum notes that d3d11 wrapper mods work under CrossOver **with DXVK** but "does not load when DXVK is disabled" — i.e., wrapper mods need a real native `d3d11.dll` present.

### DXVK Performance Characteristics

| Property | Value |
|---|---|
| DX11 rendering | ⚠️ Partial (heavy shader compilation stutter) |
| Mod Support (EFMI) | ❌ Fails |
| Performance | 🔴 Slow |
| Shader Compilation | Extremely slow (first launch can take 10+ minutes) |

---

## WineD3D

### What It Is

WineD3D is Wine's **builtin** D3D11 implementation — the "stock" one that ships with Wine itself. It is the **default** when no graphics backend is explicitly selected.

| Property | Value |
|---|---|
| `d3d11.dll` size | 425,552 B |
| Translation path | D3D11 → Vulkan → MoltenVK → Metal |
| Performance | Slowest (extra hops, no DLSS) |
| Mod Support | ❌ Collides with native mod DLLs (builtin-vs-native name collision) |

### When WineD3D Is Used

WineD3D is the fallback when:
- No `CX_GRAPHICS_BACKEND` is set (Auto mode with no backend detected)
- The selected backend is unavailable or fails to initialize
- The game process falls through to wined3d (e.g., when `cxcompatdb.so` fails to load — see the rpath issue below)

---

## Backend Selection Mechanism

### How CrossOver Selects a Backend

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. It is dlopen'd by `ntdll.so` at process start and reads the bottle's `CX_GRAPHICS_BACKEND` setting.

### The `cxbottle.conf` Keys

All graphics settings are stored in the bottle's `[EnvironmentVariables]` section:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal      # or: dxmt, dxvk, wined3d; absent = Auto
D3DM_ENABLE_METALFX = 1             # DLSS (MetalFX) for D3DMetal backend
DXMT_ENABLE_NVEXT = 1               # DLSS (NV extension) for DXMT backend
WINEMSYNC = 1                       # MSync (Mach semaphore synchronization)
```python

| GUI Setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> **Source:** CrossOver 26.3.0 `cxbottle.conf` — verified 2026-09. The GUI's settings code (`lib/python/bottlewrapper.pyc`) and `cxcompatdb.so` apply the backend per process and log `set_graphics_backend using <backend> as the graphics backend` (visible with `--debugmsg +process`).

### The `ROSETTA_ADVERTISE_AVX` Key

No key is needed — CrossOver's `bin/wine` wrapper sets `ROSETTA_ADVERTISE_AVX=1` by default (unless explicitly set to `0`). This enables AVX/AVX2 instruction translation under Rosetta 2 on macOS 15+.

### The `cxcompatdb.so` Rpath Dependency

⚠️ **Known failure mode:** `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in
