# Graphics & Performance

This page covers everything about how **Arknights: Endfield** renders on Apple Silicon through FineWine — which renderer to use, which graphics backend to pick, how upscaling (DLSS / TAAU / FSR3) behaves, the optional GPTK4 upgrade, and what frame rate and thermals to expect on each Mac.

The anti-cheat fixes get the game *launched*; this page is about making it *render well*. If you have not got the game running yet, start with the [Installation](installation.md) guide first.

> [!TIP]
> **The short version:** run the game in **DirectX 11** (launcher → **Launch with DirectX 11**), keep the bottle backend on **DXMT** or **D3DMetal**, enable **MSync**, and use **TAAU** or **AMD FSR3** for upscaling. On an actively cooled Mac with 24 GB or more, expect roughly 120 FPS on an M4 Pro at Max settings.

---

## The two graphics families

Apple Silicon has two ways to get DirectX and Vulkan games onto the Metal GPU, and it helps to know which one you are using:

| Family | Path | Where GPTK lives | Notes |
|---|---|---|---|
| **DirectX → Metal directly** | D3DMetal or DXMT | D3DMetal (GPTK) | The faster, more mature path. **Recommended.** |
| **DirectX/Vulkan → Vulkan → Metal** | DXVK or vkd3d + MoltenVK | — | Extra hop. Used for the game's Vulkan renderer and as a fallback. |

> [!IMPORTANT]
> **"Vulkan" is not a GPTK feature.** GPTK / D3DMetal translates DirectX *straight to Metal*. Vulkan on Apple GPUs comes from **MoltenVK** (Vulkan → Metal), which CrossOver bundles and this project patches. So the game's *Vulkan* renderer runs through MoltenVK, **not** through the bottle's D3DMetal setting.

---

## The renderer rule: use DirectX 11

Endfield ships three renderers — **Vulkan (default)**, **DirectX 12**, and **DirectX 11** — and they do not all work under CrossOver:

| Renderer | Works? | How |
|---|---|---|
| **DirectX 11** | ✅ **Most tested** | Launcher → **Launch with DirectX 11** (passes `-force-d3d11`) |
| **Vulkan** | ✅ Works | Through the patched MoltenVK the Patcher bundles |
| **DirectX 12** | ❌ Broken | `vkd3d` can't compile the game's DXIL/SM6 shaders → white screen |

**How to select DirectX 11:**

1. Open the game from the Gryphline launcher in the **patched** CrossOver app.
2. In the dropdown next to **Start**, choose **Launch with DirectX 11**.

That is the supported way. Launching `Endfield.exe` directly with `-force-d3d11` also works but is **not supported** and can stop at a black window on recent game builds.

> [!WARNING]
> **Setting the CrossOver backend to D3DMetal does *not* reroute the game's DirectX 12 off `vkd3d`.** The game itself must run in DirectX 11 or Vulkan. A game update can reset the renderer back to DirectX 12 — that is the usual cause when the [white screen "comes back"](troubleshooting.md#in-game-graphics).

The in-game graphics settings have no API option, and the plain **Start** button uses the default renderer (Vulkan/DX12). The backend guidance below applies once the game is on a DirectX path.

### The Vulkan renderer

The game's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The FineWine Patcher bundles a patched **MoltenVK 1.4.2**, so Vulkan works out of the box:

- **CrossOver's stock MoltenVK (1.2.10)** renders, but once the game recreates its swapchain (changing FPS or V-Sync), the window stays black and the game must be force-closed ([MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).
- **Stock MoltenVK 1.4.2** fixes the black screen but has three remaining issues (Snowy Forest GPU hang, TAAU/FSR3 artifacts near Recycling Stations, and stutter until the pipeline cache builds) — see [issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22).
- **This repo's patched MoltenVK** (ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) is meant to fix those three. The Patcher ships it from 1.1.0 on.

> [!NOTE]
> **After swapping MoltenVK, delete the game's pipeline cache** — `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` was compiled by the previous module build and can draw some meshes with wrong shader data (e.g. stretched bushes/grass). It is not cleared automatically; delete it and let the game rebuild it. See [Troubleshooting → In-game graphics](troubleshooting.md#in-game-graphics).

On a 16 GB M4, the first Vulkan launch compiled shaders for ~10 minutes (~3–4 the next time), frame pacing felt smoother than DX11, and it used about half the GPU memory. There is **no DLSS under Vulkan** — the game offers TAAU and AMD FSR3 instead (FSR3 *Native AA* looked best; FSR Frame Generation made it slower).

---

## Choosing a graphics backend

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Rendering | DLSS | When to use |
|---|---|---|---|
| **D3DMetal** | DirectX 11/12 → Metal | ✅ via MetalFX | Default; GPTK updates replace this backend's payload |
| **DXMT** | DirectX 11 → Metal | ✅ via MetalFX *with the NGX fix* | Lowest RAM; best FPS on the tested M4 Pro |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | ❌ | Fallback only (extra hop, no DLSS) |

**Enable MSync** for every backend. It is a large synchronisation win (mutex/semaphore operations are ~23× faster, events ~4× faster) and is on by default for new FineWine prefixes.

`scripts/create-bottle.sh` sets the backend and its backend-specific toggle for you. The relevant `cxbottle.conf` keys (in the bottle's `[EnvironmentVariables]` section) are:

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

AVX2 (advertised by Rosetta 2 on macOS 15+, not by GPTK) needs no setting — CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

> [!TIP]
> **Which backend wins?** On the reference M4 Pro, **DXMT + `-force-d3d11`** gave ~120 FPS at Max settings while using roughly **half the RAM** of D3DMetal (~8–12 GB vs ~16 GB). DXMT maps D3D11 almost 1:1 to Metal, has stable frame pacing, and — importantly — is the path where **EFMI/3DMigoto mods** load correctly. Prefer D3DMetal when you want DLSS *without* the DXMT NGX fix.

---

## Upscaling: DLSS, TAAU, and FSR3

Endfield offers **NVIDIA DLSS**, **AMD FSR3**, and **TAAU**. What actually runs depends on your backend:

| Backend | Recommended upscaler | Notes |
|---|---|---|
| **D3DMetal** | **DLSS (MetalFX)** | CrossOver presents the GPU as an NVIDIA adapter and serves DLSS with MetalFX |
| **DXMT (stock 0.80)** | **TAAU** or **AMD FSR3** | DLSS is broken on this build — see below |
| **DXMT (with NGX fix)** | **DLSS (MetalFX)** | Requires the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **Vulkan** | **TAAU** or **AMD FSR3** | No DLSS; FSR3 *Native AA* looked best |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield.** The game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`; the missing conversion produces `NGX: missing evaluation parameter Color` and a black scene. **Use TAAU or AMD FSR3 with that build.** The fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS via MetalFX. FineWine 1.2.3 alone does **not** install this DXMT fix.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path. Installing GPTK4 will not change DXMT frame rate or fix its DLSS bug.

On D3DMetal, **DLAA** (native-resolution anti-aliasing) looked sharpest; switch to DLSS *Quality* if you need more frames. A little **Sharpening** (0.3–0.5) helps with DLSS, and turning **Chromatic Aberration** off sharpens the image for free.

---

## GPTK4 (optional, advanced)

> [!NOTE]
> **You may not need GPTK4.** CrossOver 26.3 already bundles **D3DMetal 3.0** (= GPTK 3.0), and that is what Endfield renders on out of the box — it runs well on the tested M4 Pro / macOS 27.0 setup with no extra graphics work.

Apple's **Game Porting Toolkit 4** upgrades the bundled D3DMetal **3.0 → 4** (DirectX 12 → **Metal 4**, MetalFX frame generation, HDR) for the newest/fastest D3DMetal path. It is **macOS 27-era software**, so treat it as an optional upgrade.

> [!IMPORTANT]
> **Apple's GPTK is evaluation-only software.** You may not redistribute it, so this project cannot bundle it — you must download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). The file you want is **"Evaluation environment for Windows games 4.x"**.

**The easy way — let the Patcher do it:** mount the *"Evaluation environment for Windows games …"* DMG, and the FineWine Patcher's optional **GPTK4 / D3DMetal** step installs it into the copy it creates (framework + matching DLLs), Apple's signatures intact.

**