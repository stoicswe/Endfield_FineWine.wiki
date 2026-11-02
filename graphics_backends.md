# Graphics Backends — Engineering Reference

**Endfield_FineWine** — Arknights: Endfield on Apple Silicon

> **⚠️ These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 1. Overview

Arknights: Endfield renders through Apple's graphics stacks via CrossOver Wine's backend selection. The game defaults to **Vulkan**, but Vulkan on macOS runs through **MoltenVK** (Vulkan → Metal), which CrossOver bundles. The mature DirectX→Metal paths are **D3DMetal** (Apple's Game Porting Toolkit) and **DXMT** (CodeWeavers' D3D11→Metal translation layer).

Once the anti-cheat is satisfied, the remaining day-to-day gotcha is the **graphics renderer** — and game updates can reset it back to DirectX 12, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → white screen).

### 1.1 Backend Families

| Family | Path | Description |
|---|---|---|
| **D3DMetal** | DirectX 11/12 → Metal (Apple GPTK) | The bundled D3DMetal 3.0 (GPTK 3.0) ships with CrossOver 26. GPTK4 upgrades this to D3DMetal 4.0 (Metal 4, MetalFX frame-gen, HDR). |
| **DXMT** | DirectX 11 → Metal (CodeWeavers) | Independent D3D11→Metal translation layer. Thinner than D3DMetal; supports DLSS through MetalFX when the NGX resource-parameter fix is present. |
| **DXVK** | DirectX 9/10/11 → Vulkan → MoltenVK → Metal | Two-hop translation. Works but has higher shader-compilation stutter and no DLSS. |
| **Wine wined3d** | DirectX → wined3d (software) | Fallback; slow and not recommended. |

> **Critical:** Endfield **must** run in **DirectX 11** or **Vulkan**. DirectX 12 fails under CrossOver 26.3. The renderer is selected via the Gryphline launcher's **Launch with DirectX 11** dropdown, or by passing `-force-d3d11`.

---

## 2. Backend Selection

CrossOver 26 exposes five per-bottle backends in Advanced Settings → Graphics:

```sql
Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)
```text

The GUI stores these in the bottle's `cxbottle.conf` under `[EnvironmentVariables]` as:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High Resolution Mode | — | disables pixel doubling (leave **off**) |

### 2.1 Selecting a Backend via GUI

1. Open CrossOver → **Arknights Endfield** bottle → **Advanced Settings** → **Graphics**.
2. Choose desired backend.
3. Toggle DLSS/MetalFX if applicable.
4. Enable **MSync** (recommended).
5. Ensure **High Resolution Mode** is **off** (white screen if on).

### 2.2 Selecting a Backend via Script

```bash

# Create bottle with DXMT backend and DLSS toggle

UPDATE=1 BACKEND=dxmt METAL_HUD=1 ./scripts/create-bottle.sh

# Re-apply settings to existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```text

### 2.3 Manual `cxbottle.conf` Edit

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=dxmt
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
```json

---

## 3. Backend Details

### 3.1 DXMT (`CX_GRAPHICS_BACKEND=dxmt`)

**Recommended.** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction D3DMetal introduces.

| Aspect | Details |
|---|---|
| **Performance** | ~120 FPS on Max settings (M4 Pro, 24 GB) with TAAU/FSR3 |
| **RAM Usage** | ~8–12 GB (vs ~16 GB for D3DMetal) |
| **DLSS** | Works with NGX fix (see §5); otherwise use **TAAU** or **AMD FSR3** |
| **Mod Support** | ✅ EFMI/3DMigoto works |
| **GPTK4** | Not loaded by DXMT; GPTK4 only upgrades the separate D3DMetal backend |
| **Launch Flag** | `-force-d3d11` (passed by Gryphline launcher) |

**DLSS under DXMT:**

- **Stock CrossOver 26.3 / DXMT 0.80:** DLSS causes black screen. Use **TAAU** or **AMD FSR3**.
- **DXMT with NGX fix** (proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)): DLSS upscaling through MetalFX works. Enable bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`).
- **FineWine 1.2.3:** Retains stock CrossOver app's DXMT modules; does not include the NGX fix.

### 3.2 D3DMetal (`CX_GRAPHICS_BACKEND=d3dmetal`)

**Bundled with CrossOver 26.** Apple's Game Porting Toolkit translates DirectX 11/12 directly to Metal.

| Aspect | Details |
|---|---|
| **Performance** | ~60 FPS on Max settings (M4 Pro); noticeably lower FPS than DXMT |
| **RAM Usage** | ~16 GB (vs ~8–12 GB for DXMT) |
| **DLSS** | DLSS via MetalFX works (NVIDIA-spoofed adapter `vendorID=10de`) |
| **Mod Support** | ✅ EFMI/3DMigoto works |
| **GPTK4** | Upgrades D3DMetal 3.0 → 4.0 (Metal 4, MetalFX frame-gen, HDR). Optional; treat as **advanced upgrade**. |
| **Launch Flag** | `-force-metal` or `-force-d3d11` (DX11 path through D3DMetal) |

**GPTK4 (optional upgrade):**

> ⚠️ **GPTK4 is macOS 27-era software.** On macOS 26, stay on bundled D3DMetal 3.0.

- Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
- Mount the *"Evaluation environment for Windows games …"* DMG.
- Install via scripted path:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh
```bash

- Or manual steps (replace `libd3dshared.dylib` and `D3DMetal.framework`, re-sign):

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 3.3 DXVK (`CX_GRAPHICS_BACKEND=dxvk`)

**Fallback.** DirectX 9/10/11 → Vulkan → MoltenVK → Metal.

| Aspect | Details |
|---|---|
| **Performance** | Shader compilation stutter; frame pacing less consistent than DXMT/D3DMetal |
| **RAM Usage** | ~7.9–9.0 GB (similar to DXMT) |
| **DLSS** | ❌ Not available under Vulkan |
| **Upscaling** | TAAU and AMD FSR3 available; FSR Frame Generation made it slower |
| **Mod Support** | ❌ EFMI injection fails under this path |
| **Known Issue** | CrossOver 26.2's bundled MoltenVK 1.2.10 has a swapchain recreation bug → black window after FPS/V-Sync change. Upgrade to 1.4.2 (default in `swap-into-crossover.sh`). |
| **When to use** | Only if DXMT/D3DMetal are unsuitable; Vulkan path may offer better frame pacing on some chips |

### 3.4 Wine wined3d (Auto/unset)

**Never recommended.** The software fallback; used only if no other backend is viable.

---

## 4. Configuration Checklist

After bottle creation, verify the following:

| Setting | Value | Notes |
|---|---|---|
| **Backend** | `dxmt` (recommended) or `d3dmetal` | Set via GUI or `cxbottle.conf` |
| **Launch flag** | `-force-d3d11` | Gryphline launcher dropdown → "Launch with DirectX 11" |
| **MSync** | `1` | Enable in bottle settings |
| **DLSS/upscaler** | TAAU / FSR3 (stock DXMT) or DLSS (DXMT with NGX fix / D3DMetal) | |
| **High Resolution Mode** | **off** | Leaves on → white screen |
| **DLSS (MetalFX) toggle** | On (D3DMetal) or `DXMT_ENABLE_NVEXT=1` (DXMT) | |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver version** | **26.3** | Must match build's Wine 11.0 ABI |

---

## 5. DLSS Compatibility

### 5.1 Stock CrossOver 26.3 / DXMT 0.80

- DLSS → black scene (`NGX: missing evaluation parameter Color`).
- **Workaround:** Use **TAAU** or **AMD FSR3**.
- **Fix required:** NGX resource-parameter conversion in `nvngx.dll` ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)).

### 5.2 DXMT with NGX Fix

- DLSS upscaling through MetalFX works.
- Enable bottle's **DLSS (MetalFX)** toggle.
- See [FineWine #48](https://github.com/stoicswe/Endfield_FineWine/issues/48) for discussion and test details.

### 5.3 D3DMetal (GPTK 3.0 or 4.0)

- DLSS via MetalFX works out of the box.
- GPTK4 adds Metal 4, MetalFX frame-generation, HDR.

### 5.4 Vulkan

- ❌ No DLSS under Vulkan.
- TAAU and AMD FSR3 available.
- FSR Frame Generation made it slower.

---

## 6. Mod Support (EFMI / 3DMigoto)

### 6.1 Layering Mods on Top of the Backend

The layering depends on the backend:

| Backend | Mod→Backend Layering |
|---|---|
| **DXMT** | ✅ Mod `d3d11.dll` loads first (full native implementation); CrossOver's `cxcompatdb` redirect handles bare-name loads. |
| **D3DMetal** | ✅ Mod `d3d11.dll` loads first (114 KB shim); chain to backend via `[System] proxy_d3d11` in `d3dx.ini`. |
| **DXVK** | ⚠️ Mod works but extra hop (Vulkan→MoltenVK); EFMI not recommended. |

### 6.2 `[System] proxy_d3d11` Configuration

EFMI's shipped `d3dx.ini` already contains the `[System]` section with `proxy_d3d11` commented out and `load_library_redirect = 2`. To enable:

1. Uncomment/replace `proxy_d3d11` in `[System]` with the backend
