# Graphics Backends — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Applies to:** Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine
>
> **Status:** Stable · **Tested on:** CrossOver 26.2 / 26.3, macOS 26.5 / 27.0, Apple M-series (M1–M4)

This page is the definitive engineering reference for the graphics backends available when running **Arknights: Endfield** on Apple Silicon through CrossOver. It covers how each backend works, how to select and configure them, launch flags, upscaling behavior, performance characteristics, and troubleshooting.

> **Graphics is a downstream concern.** The anti-cheat (ACE) fixes are what allow the game to launch; backend selection only matters *after* the game gets past ACE. Nothing here unblocks the launch itself. See [installation.md](installation.md) for setup and [technical.md](technical.md) for the anti-cheat architecture.

---

## 1. Overview

Arknights: Endfield is a **Unity 2021.3.34f5 (IL2CPP)** title with a heavily customized renderer. It offers three renderers:

| Renderer | Default? | Works under CrossOver? | Notes |
|---|---|---|---|
| **DirectX 11** | No | ✅ Yes | Recommended. Use `-force-d3d11`. |
| **Vulkan** | Yes | ✅ Yes | Via MoltenVK. Works but separate from bottle backend. |
| **DirectX 12** | Yes (fallback) | ❌ No | `vkd3d` cannot compile DXIL/SM6 shaders → white screen. |

The **CrossOver bottle backend** (D3DMetal, DXMT, DXVK, or wined3d) determines how DirectX calls are translated to Apple's **Metal** API. This is distinct from the game's internal renderer choice.

```json
┌─────────────────────┐
│  Endfield Engine    │  ← Game selects DX11 / Vulkan / DX12
└──────────┬──────────┘
           │
    ┌──────▼──────┐
    │  DX11 path  │  ← Bottle backend applies here (D3DMetal / DXMT / DXVK)
    └──────┬──────┘
           │
    ┌──────▼──────┐
    │   Metal     │  ← Apple Silicon GPU
    └─────────────┘
```html

> **Key rule for Endfield:** Always run in **DirectX 11** (`-force-d3d11`) unless you are deliberately testing Vulkan. DirectX 12 is broken under CrossOver 26.3 and produces a white/blank screen.

---

## 2. Available Backends

CrossOver 26 exposes four per-bottle graphics backends. Only three are practical for Endfield.

### 2.1 DXMT (DirectX-to-Metal Translation) — Recommended

**DXMT** (`3Shain/dxmt`) is a native D3D11→Metal translation layer developed with CodeWeavers funding. It maps D3D11 API calls almost 1:1 to Metal, making it the thinnest and fastest path for Endfield.

| Property | Value |
|---|---|
| Bottle key | `CX_GRAPHICS_BACKEND=dxmt` |
| Launch flag | `-force-d3d11` |
| Module | `lib/dxmt/x86_64-windows/d3d11.dll` (~4.7 MB) |
| DLSS | Via MetalFX, requires the NGX resource-parameter fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) |
| Upscaling alternatives | TAAU, AMD FSR3 |
| Memory usage | ~8–12 GB (reference M4 Pro) |
| Typical FPS | ~120 FPS Max settings (M4 Pro, 24 GB) |

**Why DXMT wins for Endfield:**
- Thinner translation layer than D3DMetal → higher FPS, lower CPU overhead.
- EFMI/3DMigoto mods chain cleanly through DXMT's D3D11 implementation.
- Dramatically lower unified-memory pressure than D3DMetal (~50% less RAM), critical on 16 GB Macs.
- Stable frame pacing; no DXVK-style shader compilation stutter.

> **Important:** CrossOver 26.3 bundles **DXMT 0.80**, which has an NGX resource-parameter bug causing a black screen with DLSS. Use **TAAU** or **AMD FSR3** on that build. DLSS works only with a DXMT build containing the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 does not ship that DXMT fix.

### 2.2 D3DMetal / GPTK4 (Apple Game Porting Toolkit)

**D3DMetal** is Apple's closed-source DirectX→Metal translator, distributed via the Game Porting Toolkit (GPTK). CrossOver 26 bundles **D3DMetal 3.0** (GPTK 3.0). GPTK4 upgrades this to D3DMetal 4 (DirectX 12 → Metal 4, MetalFX frame generation, HDR).

| Property | Value |
|---|---|
| Bottle key | `CX_GRAPHICS_BACKEND=d3dmetal` |
| Launch flag | `-force-d3d11` (DX11) or `-force-metal` |
| Module | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` (~114 KB shim → `D3DMetal.framework`) |
| DLSS | Via MetalFX (`D3DM_ENABLE_METALFX=1`) |
| Memory usage | ~16 GB (reference M4 Pro) |
| Typical FPS | Playable but lower than DXMT (~60 FPS Medium on M4 Pro) |

**GPTK4 is optional.** It upgrades the separate D3DMetal backend only; it does **not** affect DXMT rendering. GPTK4 is macOS 27-era software and should be treated as an advanced, optional upgrade.

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### 2.3 DXVK (DirectX → Vulkan → MoltenVK)

**DXVK** translates DirectX 10/11 to Vulkan, which MoltenVK then translates to Metal. It is an extra translation hop and is not recommended for Endfield.

| Property | Value |
|---|---|
| Bottle key | `CX_GRAPHICS_BACKEND=dxvk` |
| Launch flag | `-force-d3d11` |
| Module | `lib/dxvk/x86_64-windows/d3d11.dll` (~3.1 MB) |
| DLSS | No |
| Mods (EFMI) | ❌ Fails |
| Typical FPS | Slow; heavy shader compilation stutter |

DXVK is a fallback only. EFMI injection fails under this path, and shader compilation causes significant stutter.

### 2.4 WineD3D (wined3d)

**wined3d** is Wine's built-in DirectX implementation. It is the fallback when no backend is selected or when backend initialization fails. It is **not suitable** for Endfield (poor performance, no Metal acceleration).

| Property | Value |
|---|---|
| Bottle key | `CX_GRAPHICS_BACKEND=wined3d` (or key absent = Auto) |
| Recommendation | ❌ Do not use for Endfield |

---

## 3. Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | DLSS | Best for |
|---|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Via MetalFX (with NGX fix) | Daily play, 16 GB Macs, mods |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Via MetalFX | GPTK4 users, testing |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Via MetalFX | Not recommended for Endfield |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | No | Fallback only |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | No | Do not use |
| **Vulkan** | `-force-vulkan` | ✅ Full 3D | ⚠️ Partial | 🔶 OK | No (TAAU/FSR3) | Testing, MoltenVK path |

---

## 4. Selecting a Backend

### 4.1 Via CrossOver GUI (Recommended for beginners)

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Click **Advanced Settings → Graphics**.
4. Choose the backend:
  - **DXMT** — recommended for most users.
  - **D3DMetal** — if you have GPTK4 installed or want to test Apple's backend.
5. Toggle **DLSS (MetalFX)** if desired (requires compatible backend/build).
6. Enable **MSync** (`WINEMSYNC=1`).
7. Save and launch the game via the Gryphline launcher → **Launch with DirectX 11**.

### 4.2 Via `cxbottle.conf` (Engineering / scripting)

Each bottle stores backend settings in:

```text
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf
```text

The relevant keys (verified against CrossOver 26.3.0):

| GUI setting | `cxbottle.conf` key | Values |
|---|---|---|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (absent = Auto) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Example snippet:

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```bash

> **Note:** CrossOver's `bin/wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`; AVX2 needs no manual setting.

### 4.3 Via `scripts/create-bottle.sh`

The repository's bottle creation script can set the backend and toggles automatically:

```bash

# Create bottle with DXMT backend, DLSS via MetalFX, and MSync

./scripts/create-bottle.sh

# Re-apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync for a bottle (e.g. launcher crash workaround)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Enable Metal Performance HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh
```sql

See [installation.md §4](installation.md#4-create-the-bottle-and-install-the-game) for full usage.

---

## 5. Launch Flags & Renderer Selection

The bottle backend only affects DirectX translation. The game itself must be told which renderer to use.

### 5.1 DirectX 11 (Supported)

**This is the supported way to run Endfield.**

**Option A — Gryphline launcher (recommended):**
1. Open the bottle in CrossOver_Endfield_Patch.app.
2. Start the Gryphline launcher.
3. Click the dropdown next to **Start** → **Launch with DirectX 11**.
  - This passes `-force-d3d11`.

**Option B — Direct launch (reference only, unsupported):**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

Or use the helper script:
```bash
./scripts/launch-endfield.sh
```bash

### 5.2 Vulkan (Supported, separate path)

Vulkan runs through **MoltenVK**, not the bottle's D3DMetal setting. The patched app bundles a patched MoltenVK 1.4.2.

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

> **Caveat:** Vulkan has no DLSS; use TAAU or AMD FSR3. There is a known GPU-hang issue when teleporting to Snowy Forest on older MoltenVK builds — use the patched MoltenVK or play that area in DirectX 11.

### 5.3 DirectX 12 (Not supported)

DirectX 12 fails under CrossOver 26.3 because `vkd3d` cannot compile the game's DXIL/SM6 shaders, producing a **white/blank screen** with `Cannot load DXIL conversion library`.

> A game update can reset the renderer back to DirectX 12. If the white screen returns, re-select DirectX 11 in the launcher or in-game settings.

---

## 6. DLSS & Upscaling per Backend

### 6.1 DXMT + DLSS (MetalFX)

DXMT implements DLSS upscaling through **MetalFX Temporal** via `nvngx.dll`.

- **CrossOver 26.3 stock DXMT 0.80:** NGX resource-parameter bug → black screen with `NGX: missing evaluation parameter Color`. Use **TAAU** or **AMD FSR3**.
- **DXMT with NGX fix** ([3Shain/dx
