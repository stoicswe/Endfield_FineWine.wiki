# Graphics Backends

> **Engineering Reference** · Endfield_FineWine · Apple Silicon macOS
>
> This page documents every graphics backend available for running **Arknights: Endfield** (and other Windows games) through the patched CrossOver build and the FineWine standalone runtime. It covers backend selection, configuration, performance characteristics, DLSS/MetalFX behavior, and troubleshooting.

---

## 1. Overview

Endfield is a Unity IL2CPP game that offers three renderers: **Vulkan (default)**, **DirectX 12**, and **DirectX 11**. On Apple Silicon macOS, none of these run natively — they must be translated to Apple's **Metal** graphics API. CrossOver and the FineWine runtime provide several translation layers, each with different trade-offs in compatibility, performance, and feature support.

| Backend | Translation path | Best for | DLSS | Status |
|---|---|---|---|---|
| **DXMT** | DirectX 10/11 → Metal (direct) | Endfield DX11 | Yes (with NGX fix) | ✅ Recommended |
| **D3DMetal** | DirectX 11/12 → Metal (via GPTK) | DX12 titles, GPTK4 | Yes (MetalFX) | ✅ Supported |
| **DXVK** | DirectX 9/10/11 → Vulkan → Metal | Fallback compatibility | No | ⚠️ Extra hop |
| **WineD3D** | DirectX → OpenGL → Metal | Legacy only | No | ❌ Not recommended |
| **Vulkan / MoltenVK** | Vulkan → Metal | Vulkan-native games | No | ⚠️ Game-dependent |

> **The short answer for Endfield:** run the game in **DirectX 11** (`-force-d3d11`) and use the **DXMT** backend. This is the most-tested, best-performing path on Apple Silicon. See [5. Recommended configuration](#5-recommended-configuration).

---

## 2. Backend Details

### 2.1 DXMT (DirectX-to-Metal Translation)

**DXMT** (`3Shain/dxmt`) is an open-source, CodeWeavers-funded translation layer that maps **Direct3D 10 and 11** calls almost 1:1 to Metal. It is the preferred backend for Endfield.

- **Feature level:** D3D11.1
- **Shader conversion:** `airconv` transpiles DXBC → LLVM IR / Apple AIR
- **Latest version:** v0.80 (2026-04-23)
- **DLSS:** Supported through MetalFX when the NGX resource-parameter fix is present (see [DLSS under DXMT](#dlss-under-dxmt))

**Advantages:**
- Thinnest translation layer — lower CPU overhead than D3DMetal
- Best frame pacing and lowest shader-compile stutter
- Dramatically lower memory usage (~8–12 GB vs ~16 GB for D3DMetal on the reference M4 Pro)
- EFMI/3DMigoto mod compatibility (the proxy → real-d3d11 handoff works cleanly)

**Limitations:**
- No shipping D3D12 support (experimental `d3d12` directory exists but is not production-ready)
- DirectX 11 only — requires `-force-d3d11` in Endfield

### 2.2 D3DMetal (Game Porting Toolkit)

**D3DMetal** is Apple's proprietary Direct3D-to-Metal translator, distributed through the **Game Porting Toolkit (GPTK)**. CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0).

- **GPTK4** upgrades D3DMetal 3.0 → 4.0, adding DirectX 12 → Metal 4, MetalFX frame generation, and HDR
- GPTK4 is **macOS 27-era software** and is an optional, advanced upgrade
- GPTK4 is Apple evaluation-only software — you must download it yourself; it cannot be redistributed

**Advantages:**
- DirectX 12 support (when the game requires it)
- Metal 4 backend features on macOS 27+

**Limitations:**
- Higher CPU overhead from GPU-sync model
- CrossOver 26.3 bundles D3DMetal 3.0, not GPTK4 — manual integration required for GPTK4
- D3DMetal 4.0b3+ requires matching DLLs from the same GPTK release (mixing 4.0b3 framework with 3.0 DLLs crashes DirectX 11 programs)

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. Installing GPTK4 will not change DXMT performance or shader translation behavior.

### 2.3 DXVK + MoltenVK

**DXVK** translates DirectX 9/10/11 to Vulkan, and **MoltenVK** translates Vulkan to Metal. This is a two-hop path.

- CrossOver bundles a patched MoltenVK
- The patched MoltenVK (1.4.2+) fixes a swapchain recreation bug in stock 1.2.10 that caused black windows after FPS/V-Sync changes
- No DLSS under Vulkan; the game offers TAAU and AMD FSR3 instead

**Use DXVK only as a fallback** when DXMT or D3DMetal fail. The extra translation hop adds overhead, and EFMI injection fails under this path.

### 2.4 WineD3D (wined3d)

Wine's built-in Direct3D implementation translates DirectX calls to OpenGL, which macOS then maps to Metal. This is the legacy path.

- Device creation fails for Direct3D 11 on macOS
- Not recommended for Endfield or modern games

### 2.5 Native Vulkan (MoltenVK)

Endfield's default renderer is Vulkan. When running Vulkan, the game talks to **MoltenVK** directly, bypassing the bottle's D3DMetal/DXMT setting.

- Works out of the box with the patched MoltenVK bundled by FineWine
- On a 16 GB M4, Vulkan used about half the GPU memory of DX11/DXMT and felt smoother, with better frame pacing
- No DLSS; TAAU and AMD FSR3 are the upscaling options
- Vulkan mode has known issues: GPU hangs on teleport to Snowy Forest (fixed by patched MoltenVK), stale pipeline cache after MoltenVK updates, and descriptor-limit shader compile failures

---

## 3. Selecting a Backend in CrossOver

CrossOver 26 exposes **five per-bottle backends** in Advanced Settings → Graphics:

```sql
Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)
```sql

The GUI stores the selection in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

| GUI setting | `cxbottle.conf` key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

### 3.1 Using `scripts/create-bottle.sh`

The repository's bottle-creation script writes these keys for you:

```bash

# Create bottle with DXMT backend, DLSS, and MSync

CX_GRAPHICS_BACKEND=dxmt DXMT_ENABLE_NVEXT=1 WINEMSYNC=1 ./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for a bottle (e.g. launcher crashes)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```text

### 3.2 CrossOver ARM (experimental)

For `arm64` bottles made from CrossOver Preview ARM (Wine 11.21), settings differ from x64:

| Setting | ARM recommendation | Why |
|---|---|---|
| Graphics backend | **Auto** (no `CX_GRAPHICS_BACKEND`) | Vulkan via MoltenVK; DXMT stalls every few seconds; D3DMetal unavailable on ARM |
| MSync | **Off** (`WINEMSYNC = "0"`) | Cuts DXMT stalls about threefold |
| Renderer | Launcher plain **Start** (Vulkan) | DirectX 11 paths stall on ARM |
| Upscaling | **TAAU** or **AMD FSR3** | No DLSS under Vulkan |

In `cxbottle.conf`:

```ini
[EnvironmentVariables]
"WINEMSYNC" = "0"
```text

---

## 4. The DirectX 11 Requirement

Endfield defaults to Vulkan/DX12. **DirectX 12 fails under CrossOver 26.3** — `vkd3d` cannot compile the game's DXIL/SM6 shaders, producing a white screen with `Cannot load DXIL conversion library`.

Setting the CrossOver backend to D3DMetal is **not** enough to reroute DX12 off vkd3d. The game itself must run in DirectX 11 or Vulkan.

### 4.1 Forcing DirectX 11

**Supported method — Gryphline launcher:**
1. Open the launcher from the patched CrossOver bottle page (**Start**)
2. Choose **Launch with DirectX 11** from the dropdown next to Start
3. This passes `-force-d3d11` to the game

**Alternative — direct wine launch (unsupported):**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> Direct launches are not supported and can stop at a black window on recent game builds. Use the Gryphline launcher.

### 4.2 Game updates reset the renderer

A game update can reset Endfield's renderer back to DirectX 12, causing the white screen to return. Re-select DirectX 11 (or Vulkan) in the launcher after each update.

---

## 5. Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **Game renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **GPTK patch** | v4 (optional, highly recommended for performance) |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **Mods (EFMI)** | Compatible |

### Why DXMT + `-force-d3d11` wins

1. **Thinner translation layer** — DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding D3DMetal's heavier abstraction
2. **GPTK4 synergy** — GPTK4 improves Metal shader compilation and resource management, benefiting DXMT's direct pipeline
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT
4. **Stable frame pacing** — no shader compilation stutter (unlike DXVK)
5. **Lower memory usage** — DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB (up to 50% reduction), critical on 16 GB Macs

---

## 6. DLSS Under DXMT: Stock and Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug:

- The game stores input textures through NGX's `SetVoidPointer`
- `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`
- The missing conversion in `castable()` makes that lookup fail
- Result: `NGX: missing evaluation parameter Color` and a black scene

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, preserving the original pointer.

| Build | DLSS status | Recommended upscaler |
|---|---|---|
| Stock CrossOver 26.3 / DXMT 0.80 | ❌ Broken (black screen) | **TAAU** or **AMD FSR3** |
| DXMT with NGX fix (#235) | ✅ Working | DLSS via MetalFX |

> FineWine 1.2.3 updates Wine and MoltenVK while retaining the source CrossOver app's DXMT modules, so installing that release alone leaves this bug in place. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings only when using a DXMT build containing the fix.

---

## 7. Performance Comparison

Measured on Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB), macOS 27.0, CrossOver 26.2/26.3, Max settings:

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max settings FPS** | Playable but lower | **~120 FPS** (occasional minor stutters) |
| **Shader stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS with NGX fix |
| **Mod support** | ✅ | ✅ |
| **CPU cores used** | ~4 cores | ~4 cores |

### 16 GB Macs

On base M1–M4 with 16 GB unified memory, expect ~45–60 FPS on Medium/L
