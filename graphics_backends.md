# Graphics Backends

> **Engineering Reference** — the graphics translation layers, CrossOver backend selection, and renderer configuration that make *Arknights: Endfield* render on Apple Silicon.

---

## 1. The Graphics Stack at a Glance

Endfield renders through a multi-hop translation chain. The anti-cheat fixes get the game past ACE; this page covers what happens to the graphics commands after that.

```bash
Endfield Engine (Unity IL2CPP)
         │
         ├── DirectX 11 ──► D3DMetal / DXMT ──► Metal ──► Apple Silicon GPU  ✅ recommended
         ├── DirectX 12 ──► vkd3d ──► Vulkan ──► MoltenVK ──► Metal       ❌ white screen
         └── Vulkan ──────► MoltenVK ──► Metal                            ⚠️ experimental
```text

**The short version:** run Endfield in **DirectX 11** mode through **D3DMetal** (or DXMT). The other paths are either broken or experimental.

| Backend | Source | Path | Endfield status |
|---|---|---|---|
| **D3DMetal** | Apple GPTK (closed) | DX11/DX12 → Metal directly | ✅ DX11 renders correctly |
| **DXMT** | `3Shain/dxmt` (open) | DX11 → Metal | ✅ viable DX11 alternative |
| **DXVK** | open source | DX11 → Vulkan → MoltenVK | ✅ works, extra hop |
| **vkd3d** | open source | DX12 → Vulkan → MoltenVK | ❌ fails to compile DXIL shaders |
| **MoltenVK** | Khronos (open) | Vulkan → Metal | ⚠️ needs 1.4.2+ for swapchain stability |

---

## 2. CrossOver 26's Per-Bottle Backend Selection

CrossOver 26's Advanced Settings expose **five per-bottle backends**:

| GUI setting | Value |
|---|---|
| Auto | lets Wine decide |
| DXMT | `dxmt` |
| D3DMetal | `d3dmetal` |
| DXVK | `dxvk` |
| Wine (wined3d) | `wined3d` |

These are stored in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1        # DLSS via MetalFX (D3DMetal only)
DXMT_ENABLE_NVEXT=1          # DLSS via MetalFX (DXMT only)
WINEMSYNC=1                  # MSync (Mach-semaphore sync)
```sql

### Backend selection keys (verified against CrossOver 26.3.0)

| GUI control | `cxbottle.conf` key | Accepted values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> **Note:** The older keys `WINED3DMETAL=1`, `WINEDXVK=1`, and `WINEESYNC=1` are legacy. CrossOver's bottle templates migrate them automatically.

`scripts/create-bottle.sh` writes these for you when creating the "Arknights Endfield" bottle.

---

## 3. Endfield's Renderers vs. What Works

### The engine

Endfield is **Unity 2021.3.34f5, IL2CPP** — not Unreal Engine 5. The runtime modules (`unityplayer.dll`, `GameAssembly.dll`) and `Player.log` confirm this. Hypergryph heavily customized Unity's graphics system for their multi-platform shading tech (carrying 80k–100k-poly characters), so hair/foliage use bespoke shaders — no generic "Unity fix" from the Wine ecosystem matches them.

### The three renderers Endfield offers

| Renderer | Default? | macOS result | Details |
|---|---|---|---|
| **DirectX 11** | no | ✅ **Works** | Routes through D3DMetal/DXMT → Metal. The mature path. |
| **DirectX 12** | no | ❌ White screen | `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` |
| **Vulkan** | **yes** | ⚠️ Experimental | Renders with MoltenVK 1.4.2+, but CrossOver's bundled 1.2.10 has a swapchain recreation bug |

### The critical rule: force DirectX 11

**Setting the CrossOver *backend* to D3DMetal is not enough to reroute the game's DX12 off `vkd3d`.** The game itself must run in DirectX 11 mode. The backend selection only affects how DX11 commands are translated — it can't change which renderer the game chooses.

**How to set DirectX 11:**

- **Via the Gryphline launcher (recommended):** click the dropdown next to the Start button → **"Launch with DirectX 11"**. This passes `-force-d3d11` to Unity.
- **Via launch script:** `scripts/launch-endfield.sh` already appends `-force-d3d11` (override with `GFXARGS`).
- **Direct invocation:**
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    -force-d3d11
```bash

> ⚠️ **Game updates can reset the renderer** back to Vulkan/DX12 → white screen returns. Re-select DirectX 11 after every update. This is the most common post-update failure.

---

## 4. Backend Deep-Dive

### 4.1 D3DMetal (recommended)

Apple's **Game Porting Toolkit** pairs a Wine environment with **`D3DMetal.framework`** (~134 MiB), which translates **Direct3D 11 and 12 directly to Metal** — skipping the DXVK→MoltenVK hops.

- **CrossOver 26 bundles D3DMetal 3.0** (= GPTK 3.0). This is what Endfield renders on out of the box.
- **GPTK4** (June 2026) upgrades to **D3DMetal 4**: DirectX 12 → **Metal 4** (Apple's newest graphics API); DX11 titles fall back to Metal 3.
- **Trade-off:** D3DMetal's GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines.

**D3DMetal reports an NVIDIA-spoofed adapter** (`vendorID=10de`), so the DLSS/streamline path can bind to MetalFX. This is expected and necessary for DLSS to work.

### 4.2 DXMT (`3Shain/dxmt`, open source)

- Metal-based **D3D11/D3D10** translation layer targeting D3D11.1 feature level.
- Shader converter `airconv` transpiles DXBC → LLVM IR / Apple AIR.
- Latest **v0.80** (2026-04-23). Timeline: v0.50 (2025-04) → v0.72 (in CrossOver 26) → v0.80.
- **No shipping D3D12** (README says D3D11/10 only), though a `d3d12` directory exists in-tree (experimental).
- Users report large gains vs. DXVK+MoltenVK for D3D11 titles.

### 4.3 DXVK + MoltenVK (open source)

The classic two-hop: DirectX 9/10/11 → **Vulkan (DXVK)** → **Metal (MoltenVK)**.

- Broad D3D9/10/11 support.
- **No D3D12** — D3D12 goes via **vkd3d** → Vulkan → MoltenVK instead.
- Extra hop adds latency; no DLSS.

### 4.4 vkd3d (D3D12 → Vulkan)

`vkd3d 1.18` (bundled in CrossOver 26) translates **D3D12 → Vulkan → MoltenVK → Metal**.

> ⚠️ **Correction:** D3DMetal is **not** the only way to run D3D12. `vkd3d 1.18` also handles D3D12. D3DMetal is only the backend that does D3D12 **directly** to Metal.

For Endfield specifically, `vkd3d` fails because the game's DXIL/SM6 shaders never compile → `Cannot load DXIL conversion library` → white screen.

---

## 5. The Vulkan Renderer (Experimental)

Endfield defaults to Vulkan. On macOS, Vulkan runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting — so the MoltenVK version in the patched app's `lib64/` decides how well it works.

### The swapchain bug

| MoltenVK version | Result |
|---|---|
| **CrossOver's bundled 1.2.10** | Renders, but once the game recreates its swapchain (changing FPS or V-Sync does) the window stays black. Game must be force-closed. ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)) |
| **Stock MoltenVK 1.4.2** | Fixes the black screen. Three known residual issues remain (see below). |
| **This repo's patched MoltenVK** (`patches/moltenvk`) | Ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield). Addresses the three remaining issues. |

`scripts/swap-into-crossover.sh` downloads 1.4.1 by default (predates the fix). Upgrade to 1.4.2 or build the patched version.

### Known issues with stock MoltenVK 1.4.2

1. Teleporting to **Snowy Forest** can hang the GPU → macOS kills WindowServer → logged out ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).
2. **TAAU/FSR3 artifacts** near Recycling Stations.
3. **Stutter** until Metal's pipeline cache is built (first launch compiles shaders for ~10 minutes).

### Launching in Vulkan mode

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

### Vulkan vs. DX11 performance (16 GB M4, measured)

| | Vulkan (MoltenVK 1.2.10) | Vulkan (MoltenVK 1.4.2) | DX11 (GPTK 4.0b2) |
|---|---|---|---|
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3–6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB | 5.6 GB | 2.4→4.9 GB |
| Outcome | smooth until FPS change → black | smooth | "seriously very playable" |

Vulkan felt smoother with better frame pacing and uses about half the GPU memory. The main thread is still at ~100% under Rosetta. There's no DLSS under Vulkan — the game offers TAAU and AMD FSR3 instead (FSR3 *Native AA* looked best; FSR Frame Generation made it slower).

---

## 6. GPTK4 / D3DMetal 4 Upgrade (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

**You may not need GPTK4.** CrossOver 26.3 already bundles D3DMetal 3.0, and Endfield renders well on it out of the box. GPTK4 is an optional, advanced upgrade for the newest/fastest path.

### What GPTK4 provides

- **D3DMetal 4** translator: DirectX 12 → **Metal 4** (Apple's newest graphics API)
- DX11 titles fall back to Metal 3
- MetalFX frame-generation, HDR
- **macOS 27-era software** — on macOS 26, stay on the bundled D3DMetal 3.0

### Downloading GPTK4

[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → Downloads list (search "Game Porting Toolkit"). Sign in with an Apple ID (a free Apple Developer account has historically been enough). The file you want is **"Evaluation environment for Windows games 4.x"** — its DMG holds the D3DMetal redistributable in `redist/lib/external/`.

### Applying GPTK4 to your patched CrossOver copy

**Scripted (recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy that folder to `~/Downloads/GPTK_4/redist/lib/external` — the script's default `GPTK_DIR` — and later rebuilds pick it up without the DMG.

**Manual:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal
