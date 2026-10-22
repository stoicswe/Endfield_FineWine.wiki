# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference  
> **Status:** Current as of FineWine 1.2.3 / CrossOver 26.3 / macOS 27 (Sequoia/Tahoe)  
> **Related:** [Graphics & Performance](graphics-performance.md) · [Technical Architecture](technical.md) · [Installation](installation.md) · [Troubleshooting](troubleshooting.md)

---

## Overview

CrossOver on Apple Silicon provides **four distinct DirectX 11 translation paths** to the Metal GPU API. The backend is selected **per-process** at runtime by `cxcompatdb.so` based on the bottle's `CX_GRAPHICS_BACKEND` setting. This document describes each backend's architecture, trade-offs, and configuration for **Arknights: Endfield**.

> **Key constraint:** Endfield is a **Unity IL2CPP** game that defaults to **Vulkan/DirectX 12**. The DirectX 12 path (`vkd3d`) fails under CrossOver 26.3 with `Cannot load DXIL conversion library` (white screen). **The game must be forced to DirectX 11** (`-force-d3d11`) for any D3D11 backend to be used. Vulkan is a separate path via MoltenVK.

---

## The Four D3D11 Implementations in CrossOver 26.x

| # | Module Path | Size | Type | Backend Key |
|---|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 KB | **WineD3D** (built-in, D3D11→Vulkan→MoltenVK) | `wined3d` / unset (Auto) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 KB | **D3DMetal shim** → `D3DMetal.framework` | `d3dmetal` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4.7 MB | **DXMT** — native D3D11→Metal (3Shain/dxmt) | `dxmt` |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3.1 MB | **DXVK** — native D3D11→Vulkan→MoltenVK | `dxvk` |

> **Verified:** Hash comparison confirms the bottle's `system32/d3d11.dll` is **always** the stock WineD3D copy (SHA-1 `5af798c9a40b65b3be756cc3bb3ec0cfd9fb0f17`). The backend is selected by **redirecting the load**, not by overwriting files in the prefix.

---

## Backend Comparison Matrix

| Backend | Rendering Path | DLSS/MetalFX | Mods (EFMI/3DMigoto) | Performance (M4 Pro) | Memory Usage | Stability |
|---|---|---|---|---|---|---|
| **DXMT** (`dxmt`) | D3D11 → Metal (direct) | ✅ With [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) | ✅ Working | ⭐ **Best** — 120 FPS max | ~8–12 GB | Excellent |
| **D3DMetal** (`d3dmetal`) | D3D11/12 → Metal (via framework) | ✅ Native | ✅ Working | 🔶 Good — ~60 FPS max | ~16 GB | Good |
| **DXVK** (`dxvk`) | D3D11 → Vulkan → MoltenVK | ❌ | ❌ Fails | 🔴 Slow — heavy shader stutter | High | Shader cache issues |
| **WineD3D** (`wined3d`/Auto) | D3D11 → Vulkan → MoltenVK | ❌ | ❌ | 🔴 Slowest | High | Fallback only |

---

## Detailed Backend Analysis

### 1. DXMT (`CX_GRAPHICS_BACKEND=dxmt`) — **Recommended**

**Architecture:** Direct D3D11→Metal translation via `3Shain/dxmt`. Thin, near-1:1 API mapping. Includes `winemetal.dll` + `winemetal.so` for the Metal backend.

**Why it wins for Endfield:**
- **Thinnest translation layer** — avoids D3DMetal's internal abstraction overhead
- **GPTK4 synergy** — Game Porting Toolkit 4 improves Metal shader compilation, benefiting DXMT's direct pipeline
- **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains correctly through DXMT's implementation
- **50% less RAM** — ~8–12 GB vs D3DMetal's ~16 GB (unified memory pressure is the real bottleneck)
- **Stable frame pacing** — no DXVK-style shader compilation stutters

**Required launch flag:** `-force-d3d11` (via launcher dropdown or `scripts/launch-endfield.sh`)

**DLSS status:** CrossOver 26.3 bundles **DXMT 0.80** which has an NGX resource-parameter bug (`NGX: missing evaluation parameter Color` → black screen). Use **TAAU** or **AMD FSR3** on stock DXMT. The fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS via MetalFX.

**GPTK4 note:** GPTK4 upgrades the **separate D3DMetal backend only**. It is **not loaded by DXMT** and does not affect DXMT rendering or performance.

---

### 2. D3DMetal (`CX_GRAPHICS_BACKEND=d3dmetal`) — **Fallback / GPTK4 Path**

**Architecture:** 114 KB shim (`d3d11.dll`, `dxgi.dll`, `d3d12.dll`) that forwards to `D3DMetal.framework` (Apple's closed-source DirectX→Metal translator). GPTK updates replace the framework payload under `lib64/apple_gptk/external/`.

**Characteristics:**
- Supports **both D3D11 and D3D12** (DX12 → Metal 4 on GPTK4)
- **DLSS via MetalFX** works natively (no NGX bug)
- **Higher CPU overhead** — thicker abstraction layer
- **Higher memory usage** — ~16 GB on M4 Pro
- **GPTK4 highly recommended** — provides Metal 4, MetalFX frame generation, HDR

**GPTK4 installation:** Mount Apple's *"Evaluation environment for Windows games 4.x"* DMG and run:
```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
Or use the FineWine Patcher.app's optional GPTK4 step.

> **macOS version coupling:** GPTK4 targets **macOS 27 (beta)** + Metal 4. On macOS 26, stay on bundled D3DMetal 3.0.

---

### 3. DXVK (`CX_GRAPHICS_BACKEND=dxvk`) — **Not Recommended**

**Architecture:** Full D3D11→Vulkan implementation → MoltenVK (Vulkan→Metal). Two translation hops.

**Problems for Endfield:**
- **Extreme shader compilation stutter** — first-run pipeline compilation takes 10+ minutes
- **EFMI injection fails** — mod loader cannot hook correctly
- **No DLSS support** — only TAAU/FSR3
- **MoltenVK version critical** — CrossOver 26.2's bundled 1.2.10 has swapchain recreation bug (black window after FPS/V-Sync change). Fixed in 1.4.2 (bundled by `swap-into-crossover.sh` and FineWine Patcher).

**Use case:** Only if DXMT/D3DMetal both fail for a specific title.

---

### 4. WineD3D (Auto/unset) — **Fallback Only**

**Architecture:** Wine's built-in D3D11 → Vulkan → MoltenVK. The bottle's `system32/d3d11.dll` is this implementation.

**Behavior:** Used when `cxcompatdb.so` fails to load (e.g., missing `ntdll.so` rpath → `libgnutls.30.dylib` not found → silent fallback). Produces `80004005` device creation error.

---

## Backend Selection & Configuration

### Via CrossOver GUI

1. Open **CrossOver_Endfield_Patch.app**
2. Select **Arknights Endfield** bottle → **Advanced Settings → Graphics**
3. Choose backend: **DXMT** (recommended), **D3DMetal**, **DXVK**, or **Auto**
4. Enable **MSync** (`WINEMSYNC=1`)
5. For DLSS on D3DMetal: enable **DLSS (MetalFX)** → `D3DM_ENABLE_METALFX=1`
6. For DLSS on DXMT (with NGX fix): enable **DLSS (MetalFX)** → `DXMT_ENABLE_NVEXT=1`

### Via `cxbottle.conf` (scripted)

```ini

# ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"CX_ACTIVE_GRAPHICS_BACKEND" = "dxmt"
"WINEMSYNC" = "1"
"DXMT_ENABLE_NVEXT" = "1"   # DLSS on DXMT (needs NGX fix)

# "D3DM_ENABLE_METALFX" = "1"  # DLSS on D3DMetal

```bash

### Via `create-bottle.sh`

```bash

# Default: DXMT + MSync + DLSS toggle

./scripts/create-bottle.sh

# Override backend

BACKEND=d3dmetal ./scripts/create-bottle.sh
BACKEND=dxvk ./scripts/create-bottle.sh

# Re-apply to existing bottle

UPDATE=1 BACKEND=dxmt ./scripts/create-bottle.sh
```python

---

## Graphics Pipeline Architecture

```python
┌─────────────────────────────────────────────────────────────────┐
│ Endfield.exe (Unity IL2CPP)                                     │
│   └─ Launch flag: -force-d3d11  (REQUIRED for D3D11 backends)  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│ CrossOver cxcompatdb.so (per-process backend selector)         │
│   Reads: CX_GRAPHICS_BACKEND from bottle config                │
│   Loads: corresponding d3d11.dll / dxgi.dll / d3d12.dll        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
   ┌─────────┐        ┌───────────┐      ┌─────────┐
   │  DXMT   │        │ D3DMetal  │      │  DXVK   │
   │ 4.7 MB  │        │ 114 KB    │      │ 3.1 MB  │
   │ native  │        │  shim →   │      │ native  │
   │ D3D11→  │        │ D3DMetal  │      │ D3D11→  │
   │ Metal   │        │.framework │      │ Vulkan  │
   └────┬────┘        └─────┬─────┘      └────┬────┘
        │                   │                   │
        ▼                   ▼                   ▼
   ┌─────────────────────────────────────────────────────┐
   │ Apple Silicon GPU (Metal 3 / Metal 4 via GPTK4)    │
   └─────────────────────────────────────────────────────┘
```yaml

---

## Critical Configuration Requirements

### 1. Force DirectX 11 (Mandatory)

Endfield **defaults to Vulkan/DX12**. The D3D11 backends (DXMT, D3DMetal, DXVK) are only used when the game runs in D3D11 mode.

| Method | Command |
|---|---|
| Launcher dropdown | **Launch with DirectX 11** (dropdown next to Start button) |
| Launch script | `scripts/launch-endfield.sh` (adds `-force-d3d11`) |
| Manual wine | `"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11` |

> **Game updates reset this.** A patch can revert the renderer to DX12 → white screen returns. Re-select DirectX 11 in the launcher.

### 2. The `ntdll.so` rpath Fix (Required for D3DMetal/DXMT)

CrossOver's `cxcompatdb.so` (which applies the backend) depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the **calling binary** (`ntdll.so`). The minimal FineWine build lacks this rpath.

**Fix (automated in `swap-into-crossover.sh`):**
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
```bash
Without this: `cxcompatdb.so` fails to load → silent fallback to WineD3D → `80004005` device creation error.

### 3. MSync (Required for Stability)

Enable `WINEMSYNC=1` (Mach semaphore synchronization). Reduces CPU overhead vs wineserver-based sync.

---

## Performance Characteristics (Measured)

### Reference Machine: M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3

| Metric | DXMT + `-force-d3d11` | D3DMetal (GPTK4) + `-force-d3d11` | D3DMetal (stock 3.0) |
|---|---|---|---|
| **Max Settings FPS** | **~120 FPS** | ~90 FPS | ~60 FPS |
| **RAM Usage** | **8–12 GB** | ~14–16 GB | ~16 GB |
| **GPU Utilization** | 55–65% | 60–70% | 55–65% |
| **CPU Main Thread** | ~100% (1 core) | ~100% (1 core) | ~100% (1 core) |
| **Shader Stutters** | Occasional (diminishes) | Occasional | Occasional |
| **DLSS/MetalFX** | TAAU/FSR3 (stock); DLSS with NGX fix | ✅ Native | ✅ Native |
