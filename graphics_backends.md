# Graphics Backends

**Arknights: Endfield** on macOS relies on a translation layer to convert the game's Windows graphics APIs (DirectX 11/12, Vulkan) into commands that Apple Silicon GPUs can execute via **Metal**. The choice of graphics backend has a direct impact on performance, stability, and visual quality. This page explains every backend available in the patched CrossOver build, how to select and configure them, and how to tune them for the best experience.

---

## Why Graphics Backends Matter

Endfield is built on **Unity IL2CPP** and offers three renderers: **DirectX 11**, **DirectX 12**, and **Vulkan** (default). On macOS, these APIs cannot talk to the GPU directly; they must be translated. The patched CrossOver bundles several translation stacks:

| API | Translation Path | Backend |
|-----|-----------------|---------|
| DirectX 11 | → D3DMetal → Metal | **D3DMetal** (recommended) |
| DirectX 11 | → DXMT → Metal | **DXMT** |
| DirectX 11 | → DXVK → Vulkan → MoltenVK → Metal | **DXVK** |
| DirectX 11 | → wined3d (software) | **Wine** (fallback) |
| DirectX 12 | → vkd3d → Vulkan → MoltenVK → Metal | **vkd3d** (broken for Endfield) |
| Vulkan | → MoltenVK → Metal | **MoltenVK** (experimental) |

> **Key rule:** Endfield must run in **DirectX 11** mode for the mature, stable translation paths. DX12 and native Vulkan are either broken or experimental under CrossOver 26.3.

---

## Available Backends in CrossOver 26

CrossOver 26's Advanced Settings expose five per-bottle backends. They apply to **all apps in the bottle**.

| Backend | Description | Best For |
|---------|-------------|----------|
| **D3DMetal** | Apple's closed-source DirectX 11/12 → Metal translator. Bundled as D3DMetal 3.0 (upgradable to GPTK4 / D3DMetal 4). | **Recommended** for Endfield in DX11 mode. Supports DLSS via MetalFX. |
| **DXMT** | Open-source D3D11 → Metal layer (3Shain/dxmt). v0.72 in CrossOver 26. | Alternative DX11 path; also supports MetalFX DLSS. |
| **DXVK** | Open-source D3D10/11 → Vulkan, then MoltenVK → Metal. Extra hop, no DLSS. | Fallback if D3DMetal/DXMT fail. |
| **Wine (wined3d)** | Software renderer. Very slow; not a real solution for 3D games. | Debugging only. |
| **Auto** | CrossOver picks based on the game's API and bottle settings. | Usually defaults to D3DMetal for DX11. |

---

## Selecting a Backend

### Via CrossOver GUI (recommended)

1. Open **CrossOver Endfield Patch** (the patched app, not stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Click **Advanced Settings** (or double‑click the bottle).
4. Go to the **Graphics** tab.
5. Choose a backend from the **Graphics Backend** dropdown:
   - `D3DMetal`
   - `DXMT`
   - `DXVK`
   - `Wine`
   - `Auto`
6. (Optional) Enable **DLSS-powered-by-MetalFX** (for D3DMetal/DXMT) and **MSync**.
7. Click **OK** to apply.

### Via `cxbottle.conf` (scripted / auditable)

The GUI writes its settings into the bottle's configuration file at  
`~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf`.

| GUI Setting | `cxbottle.conf` Key | Values |
|-------------|---------------------|--------|
| Graphics backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

**Example** – force D3DMetal with DLSS and MSync:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
```

> The `create-bottle.sh` script already writes these for you. To re‑apply to an existing bottle, run `UPDATE=1 ./scripts/create-bottle.sh`.

### Via Environment Variables

Some settings can also be exported in the shell before launching:

```bash
export CX_GRAPHICS_BACKEND=d3dmetal
export D3DM_ENABLE_METALFX=1
export WINEMSYNC=1
```

> **Note:** CrossOver's `bin/wine` wrapper may overwrite `WINEDEBUG` and other variables. Use `cxbottle.conf` for reliable, persistent settings.

---

## Backend‑Specific Setup

### D3DMetal (Recommended)

D3DMetal is the most mature and performant path for Endfield in DirectX 11 mode.

**What you get out of the box:** CrossOver 26.3 bundles **D3DMetal 3.0**, which is sufficient for a solid 60 FPS on Medium settings (tested on M4 Pro / 24 GB / macOS 27.0).

**Optional: GPTK4 (D3DMetal 4)**  
Apple's Game Porting Toolkit 4 (June 2026) upgrades D3DMetal to version 4, adding:
- DirectX 12 → Metal 4 (Apple's newest graphics API)
- MetalFX frame generation
- HDR support

> ⚠️ GPTK4 is **macOS 27‑era software** and must be downloaded from Apple's developer portal. It is **evaluation‑only**; you may not redistribute it. This repo cannot bundle it.

**To install GPTK4:**
1. Download "Evaluation environment for Windows games 4.x" from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Mount the DMG and note the volume path (e.g. `/Volumes/Game Porting Toolkit 4.x`).
3. Run the swap script with `GPTK_DIR` pointing at the DMG's `redist/lib/external`:

```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```

Or copy that folder to `~/Downloads/GPTK_4/redist/lib/external` and run `./scripts/swap-into-crossover.sh` without `GPTK_DIR` – the script will pick it up automatically.

**DLSS / MetalFX:** D3DMetal presents the GPU as an NVIDIA adapter (`vendorID=10de`), so CrossOver can serve DLSS using MetalFX. Enable **DLSS-powered-by-MetalFX** in the GUI or set `D3DM_ENABLE_METALFX=1`. In the game, choose **Image Enhancement → NVIDIA DLSS** (or DLAA for native‑resolution AA).

---

### DXMT (Alternative DX11 Path)

DXMT (`3Shain/dxmt`) is an open‑source D3D11 → Metal translator. CrossOver 26 ships **v0.72**. It also supports MetalFX DLSS.

**When to use DXMT:** if D3DMetal shows instability or you want to experiment with a different translation layer.

**Configuration:**
- Backend: `DXMT`
- DLSS: `DXMT_ENABLE_NVEXT=1`

DXMT does **not** ship a D3D12 backend (the `d3d12` directory in‑tree is experimental). For Endfield, force the game into DirectX 11.

---

### DXVK + MoltenVK (Fallback)

DXVK translates DirectX 10/11 → Vulkan, then MoltenVK translates Vulkan → Metal. This adds an extra hop and typically performs worse than the direct D3DMetal/DXMT paths.

**Use DXVK if:**
- D3DMetal and DXMT both fail.
- You need to run a game that only supports DXVK features.

**Configuration:**
- Backend: `DXVK`
- No DLSS (DXVK does not support MetalFX).

**MoltenVK version:** CrossOver 26.2 bundles MoltenVK **1.2.10**, which has a swapchain recreation bug (see below). The swap script now downloads **MoltenVK 1.4.2** by default, which fixes that bug. To use the newer MoltenVK, run `./scripts/swap-into-crossover.sh` (it automatically fetches and installs 1.4.2).

---

### Vulkan Renderer (Experimental)

Endfield's **native Vulkan renderer** can run through MoltenVK, but it is **experimental** and requires a newer MoltenVK than CrossOver ships.

**Requirements:**
- MoltenVK **1.4.2 or newer** (stock 1.4.2 works; this repo's patched MoltenVK from `patches/moltenvk` addresses additional issues).
- Launch with `GFXARGS=-force-vulkan ./scripts/launch-endfield.sh`.

**Known issues with stock MoltenVK 1.4.2:**
- Teleporting to **Snowy Forest** can hang the GPU, causing macOS to kill WindowServer (logs you out).
- TAAU/FSR3 artifacts near Recycling Stations.
- Stutter until Metal's pipeline cache is built (first launch compiles shaders for ~10 minutes).

**Performance:** On a 16 GB M4, Vulkan felt smoother than DX11 with better frame pacing, but used more memory. There is **no DLSS** under Vulkan; the game offers TAAU and AMD FSR3 instead.

> **Recommendation:** Use DirectX 11 with D3DMetal for daily play. Try Vulkan only for experimentation.

---

## The DirectX 11 Rule

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan or DX12, both of which are broken under CrossOver 26.3:

- **DirectX 12:** `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` → white screen.
- **Vulkan (default):** Needs a newer MoltenVK; even then, it is experimental.

**How to force DirectX 11:**

1. **Via the Gryphline launcher:** click the dropdown next to **Start** → **"Launch with DirectX 11"**. (The plain Start button uses the default renderer.)
2. **Via command line:** add `-force-d3d11` to the launch command. `scripts/launch-endfield.sh` already does this.

> ⚠️ **Game updates can reset the renderer** back to Vulkan/DX12, causing a white screen. After every update, re‑select DirectX 11.

---

## Performance Tuning

### Settings That Matter

| Setting | Impact | Recommendation |
|---------|--------|----------------|
| **Graphics backend** | D3DMetal > DXMT > DXVK | Use D3DMetal |
| **DLSS / MetalFX** | Improves performance at slight quality cost | Enable (D3DMetal/DXMT) |
| **MSync** | Reduces GPU/CPU sync overhead | Enable (`WINEMSYNC=1`) |
| **Render scale** | 100% default; lower helps memory‑constrained Macs | 70–80% if needed |
| **Texture quality** | Main *memory* lever | Medium on 16 GB; High on 24 GB+ |
| **Resolution** | GPU work; GPU usually has headroom | 1080p or "Default" display size |
| **High Resolution Mode** | Quadruples pixel count → white screen | **Leave OFF** |

### Memory‑Constrained Macs (16 GB)

See [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for full measurements. Key points:
- The game's 5–6 GB GPU allocations share unified memory with the system.
- Quit browsers, chat, and other heavy apps before playing.
- If swap climbs past ~6 GB with free memory near zero, force‑quit and relaunch.

### GPTK4 vs. Bundled D3DMetal

GPTK4 (D3DMetal 4) is faster for DX12 titles and adds MetalFX frame generation. For Endfield in DX11 mode, the bundled D3DMetal 3.0 is already very good. GPTK4 is an **optional, advanced** upgrade – see [graphics-performance.md](graphics-performance.md) for installation instructions.

---

## Troubleshooting

### White / Blank Screen (most common)
- **Cause:** Game update reset renderer to Vulkan or DX12.
- **Fix:** Re‑select **DirectX 11** in the launcher or pass `-force-d3d11`.
- **Do NOT** overwrite `d3d11.dll`/`d3d12.dll`/`dxgi.dll` with GPTK copies – that breaks `unityplayer.dll` init (error 1114).

### Black Screen After FPS/V‑Sync Change (Vulkan mode)
- CrossOver's bundled MoltenVK (1.2.10) doesn't survive swapchain recreation.
- **Fix:** Upgrade to MoltenVK 1.4.2 (automatically done by `swap-into-crossover.sh`), or play in DirectX 11.

### `unityplayer.dll` "Missing or Corrupt" (Error 1114)
- **Cause:** Overwriting graphics DLLs, or launching `Endfield.exe` directly without the launcher's working directory.
- **Fix:** Restore CrossOver's default `d3d11.dll`/`d3d12.dll`