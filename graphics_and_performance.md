# Graphics & Performance — User Guide

> **Section:** User Guide · **Project:** Endfield_FineWine · **Applies to:** Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine
>
> This page covers everything graphics-related: choosing a rendering backend, installing the optional GPTK4 upgrade, tuning upscaling, understanding performance by hardware tier, and troubleshooting rendering issues. If you are here because the game shows a white/blank screen, start with [the DirectX 11 rule](#run-endfield-in-directx-11).

---

## Table of Contents

1. [Quick Reference](#quick-reference)
2. [Graphics Backends Explained](#graphics-backends-explained)
3. [Recommended Configuration (October 2026)](#recommended-configuration)
4. [Step-by-Step: Configure Graphics](#step-by-step-configure-graphics)
  - [Select a Backend in CrossOver](#select-a-backend-in-crossover)
  - [Force DirectX 11 in the Game](#force-directx-11-in-the-game)
  - [Install GPTK4 (Optional)](#install-gptk4-optional)
5. [Performance by Hardware Tier](#performance-by-hardware-tier)
6. [Thermal & CPU Behaviour](#thermal--cpu-behaviour)
7. [Bottleneck Summary](#bottleneck-summary)
8. [Upscaling & Image Quality](#upscaling--image-quality)
9. [Vulkan Renderer (Experimental)](#vulkan-renderer-experimental)
10. [Mod Compatibility (EFMI / 3DMigoto)](#mod-compatibility-efmi--3dmigoto)
11. [Memory Management on 16 GB Macs](#memory-management-on-16-gb-macs)
12. [Graphics Troubleshooting](#graphics-troubleshooting)
13. [Live Diagnostics Commands](#live-diagnostics-commands)
14. [Related Documentation](#related-documentation)

---

## Quick Reference

| Goal | Setting / Command |
|------|-------------------|
| **Best FPS & lowest RAM** | Bottle backend: **DXMT** · Launch flag: **`-force-d3d11`** · Upscaler: **TAAU** or **AMD FSR3** |
| **Best image quality (DLSS)** | DXMT with the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) · Enable **DLSS (MetalFX)** in-bottle |
| **Maximum compatibility** | Bottle backend: **D3DMetal** · Launch flag: **`-force-d3d11`** |
| **Experimental Vulkan** | Bottle backend: any · Launch flag: **`-force-vulkan`** · Requires MoltenVK 1.4.2+ |
| **Memory-constrained (16 GB)** | Prefer **DXMT** (~half the RAM of D3DMetal) · Texture Quality: Medium · Close background apps |
| **Do not use** | MacBook Air (no active cooling) · DirectX 12 · Vulkan without MoltenVK 1.4.2+ |

> **One rule overrides everything:** Endfield must run in **DirectX 11**. The game defaults to Vulkan/DX12, which white-screen under CrossOver 26.3. Always launch with `-force-d3d11` or use the launcher's **Launch with DirectX 11** option.

---

## Graphics Backends Explained

CrossOver translates the game's DirectX calls to Apple's Metal graphics API. There are several translation layers available, and they behave very differently for Endfield.

### Backend Comparison

| Backend | Launch Flag | Rendering | EFMI Mods | Performance | Notes |
|---------|-------------|-----------|-----------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Thin D3D11→Metal layer, ~50% less RAM than D3DMetal. |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Works, but noticeably lower FPS than DXMT. |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | DirectX 12 path; higher CPU sync overhead. |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without `-force-d3d11`. |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Extra Vulkan→MoltenVK hop; heavy shader stutter; EFMI won't load. |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` → white screen. |
| **Vulkan** | `-force-vulkan` | ⚠️ Partial | ⚠️ Risky | 🔶 Variable | Experimental. Requires MoltenVK 1.4.2+. See [Vulkan section](#vulkan-renderer-experimental). |

### Key Architectural Facts

- **DXMT (`3Shain/dxmt`)** is a direct D3D11→Metal translation layer. It is **independent** of D3DMetal and GPTK4. Enabling GPTK4 does **not** change DXMT rendering or FPS.
- **D3DMetal / GPTK** translates DirectX 11 and 12 directly to Metal. CrossOver 26.3 bundles **D3DMetal 3.0**. GPTK4 upgrades this to D3DMetal 4 (DirectX 12 → Metal 4), but is macOS 27-era software and optional.
- **DXVK** translates DirectX → Vulkan → MoltenVK → Metal. This extra hop adds overhead and is not recommended for Endfield.
- **Vulkan** in Endfield runs through MoltenVK (Vulkan → Metal), not through the bottle's D3DMetal setting.

---

## Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK4** | Optional / recommended on macOS 27 |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** only with the NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **High Resolution Mode** | Off (causes white screen) |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug** that causes a black screen when DLSS is enabled (`NGX: missing evaluation parameter Color`). Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

---

## Step-by-Step: Configure Graphics

### Select a Backend in CrossOver

1. Open **CrossOver_Endfield_Patch.app** (the patched copy, not stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Go to **Advanced Settings → Graphics**.
4. Set **Graphics backend** to **DXMT** (recommended) or **D3DMetal**.
5. Enable **MSync**.
6. If using DLSS with a fixed DXMT build, enable **DLSS (MetalFX)** (`DXMT_ENABLE_NVEXT=1`).
7. Leave **High Resolution Mode** off.

These settings are stored in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

The [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) script writes these keys for you when creating the bottle.

### Force DirectX 11 in the Game

Endfield defaults to Vulkan/DX12. You must override this every time you launch:

**Option A — Gryphline Launcher (recommended)**
1. Open the launcher via the double-clickable **`Arknights Endfield.app`** created by the installer.
2. Click the dropdown next to **Start** and choose **Launch with DirectX 11** (passes `-force-d3d11`).
3. Start the game.

**Option B — Direct launch script**
```bash
./scripts/launch-endfield.sh
```bash
This script handles `wineserver` cleanup, graphics args, and debug logging. It appends `-force-d3d11` automatically (override with `GFXARGS`).

**Option C — Manual wine invocation**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** A game update can reset the renderer back to Vulkan/DX12. If the white screen "comes back," re-select DirectX 11 in the launcher or in-game settings.

### Install GPTK4 (Optional)

GPTK4 is **Apple's evaluation-only software** — you must download it yourself; it is never bundled or redistributed.

1. Download **"Evaluation environment for Windows games 4.x"** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Mount the DMG (check `ls /Volumes/` for the exact volume name).
3. Apply it to your **patched** CrossOver copy:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

This replaces `D3DMetal.framework` and `libd3dshared.dylib` in `lib64/apple_gptk/external/`, re-seals the bundle, and verifies it.

> [!CAUTION]
> GPTK4 wants **macOS 27 (beta)** + Metal 4. On **macOS 26, stay on the bundled D3DMetal 3.0.** Only the `redist/lib/external/` libraries are needed — do not copy the DMG's `redist/lib/wine/` DLLs; they are not interchangeable with CrossOver's D3DMetal glue.

---

## Performance by Hardware Tier

> **Reference machine:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2/26.3.

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; DXMT or D3DMetal — **cap 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** | — |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta 2 generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### Base M3 / 8-Core Macs (Measured)

Measured on a MacBook Pro 14" (M3, 8-core CPU: 4P + 4E, 10-core GPU, 24 GB, macOS 27.2, patched CrossOver 26.3 with GPTK 4 / D3DMetal backend), rendering at 2560×1600 Custom quality.

| Metric | Value |
|--------|-------|
| GPU utilisation | 67–99 % |
| GPU memory in use | ~6.2 GB |
| `Endfield.exe` footprint |
