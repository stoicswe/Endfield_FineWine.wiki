# Graphics & performance (D3DMetal, DX11, GPTK4)

> **TL;DR** – For Endfield on Apple Silicon macOS, **DirectX 11 with DXMT** (or D3DMetal 4) gives the best performance. Vulkan works but is more memory‑intensive. GPTK 4 is optional and only improves the D3DMetal backend. The page explains how to pick the right renderer, backend, and settings, how to measure performance, and how to troubleshoot common problems.

---

## 1. Renderers: DirectX 11 (recommended) or Vulkan

### 1.1 Why DirectX 11 is recommended

| Reason | Details |
|--------|---------|
| **Mature D3DMetal/DXMT path** | DXMT is a native D3D11 → Metal implementation (4.7 MiB) that has been independently verified on macOS (ReShade, r/macgaming). It avoids the extra hop of Vulkan→MoltenVK. |
| **Better memory efficiency** | On a 16 GB Mac the game uses ~8–12 GB RAM with DXMT vs. ~16 GB with D3DMetal. The lower RAM pressure reduces the memory‑pressure freeze. |
| **DLSS support** | DXMT can run DLSS via MetalFX when the upstream NGX resource‑parameter fix is present; D3DMetal 4 also supports DLSS. Vulkan has no DLSS. |
| **Stability** | DXMT is the only backend where the community reports “no white‑screen” crashes on recent game updates. |
| **Launcher support** | The Gryphline launcher’s **Launch with DirectX 11** option forces DX11 and automatically selects the appropriate backend. |

> **Bottom line:** DX11 + DXMT (or D3DMetal 4) is the most‑tested, most‑stable configuration for Endfield on macOS.

### 1.2 Why Vulkan is also supported

- **MoltenVK** translates Vulkan → Metal, giving a **different GPU‑side path** (Vulkan → MoltenVK → Metal).  
- **Performance** can be better on some GPUs because the GPU works directly on Metal rather than through DXMT’s translation layer.  
- **No DLSS** – Vulkan only offers TAAU and AMD FSR3 (FSR3 Native AA looks best).  
- **Memory usage** – Vulkan typically uses ~8–9 GB RAM on a 16 GB Mac, which is higher than DXMT but still lower than D3DMetal 3.0 (≈16 GB).  

> **Note:** Vulkan works out‑of‑the‑box with the patched MoltenVK that ships with the Patcher, but you must launch with `GFXARGS=-force-vulkan` (or use the launcher’s **Launch with Vulkan** option).

### 1.3 How to select the renderer

- **In‑game graphics settings** – Endfield’s UI lets you choose **Vulkan**, **DirectX 12**, or **DirectX 11**.  
- **CrossOver bottle setting** – In the bottle’s **Advanced Settings → Graphics** you can force the backend:  

```bash

# Force DXMT (DX11 → Metal) backend

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh

# Force D3DMetal backend (DX12 → Metal)

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh
```bash

- **Command‑line flag** – the unsupported direct launch (`scripts/launch-endfield.sh`) accepts `-force-d3d11` or `-force-vulkan`. Use the launcher’s dropdown for a supported path.

> **Tip:** Keep the game on DirectX 11 unless you have a specific reason to use Vulkan (e.g., you want FSR3 Native AA).

---

## 2. The Vulkan renderer

### 2.1 MoltenVK basics

- **MoltenVK** = Vulkan → Metal translation layer.  
- The Patcher ships a **patched MoltenVK 1.4.2** that fixes a swap‑chain recreation bug (black screen after FPS/V‑Sync changes).  
- It is built for **arm64** on Apple Silicon and for **x86_64** under Rosetta 2.

### 2.2 Patched MoltenVK

| Component | What it does |
|-----------|--------------|
| **MoltenVK 1.4.2** | Fixes the “black screen after swap‑chain recreation” bug. |
| **`patches/x64/moltenvk`** | Adds a `VK_EXT_transform_feedback` shim and a `VK_NV_glsl_shader` extension shim that the game expects. |
| **`patches/x64/moltenvk/arm64`** | ARM64‑specific fixes (e.g., `RtlIsEcCode` bounds check) for the ARM64EC build. |

> **Important:** Do **not** replace the patched MoltenVK with the stock version that ships with CrossOver 26.2 – you will lose the swap‑chain fix and re‑introduce black‑screen crashes.

### 2.3 Performance considerations

| Metric | DXMT (DX11) | D3DMetal 3.0 | D3DMetal 4 (GPTK4) | Vulkan (MoltenVK) |
|--------|------------|--------------|-------------------|-------------------|
| **Avg. FPS (Max settings, 1080p)** | **≈120 fps** | 60–70 fps | 80–90 fps (with GPTK4) | 55–70 fps |
| **GPU utilisation** | 55–65 % | 70–85 % | 65–80 % | 60–75 % |
| **VRAM usage** | 5–6 GB | 12–16 GB | 10–13 GB | 7–9 GB |
| **RAM usage** | 8–12 GB | 16–18 GB | 12–14 GB | 9–11 GB |
| **Shader compile stalls** | Rare (warm‑up) | Frequent (first‑time shaders) | Moderate | Moderate (Vulkan warm‑up) |

> **Memory‑pressure freeze** – on 16 GB Macs the game can freeze when free RAM drops below ~150 MB. DXMT’s lower RAM usage makes it the safest choice for low‑memory machines.

### 2.4 Common pitfalls

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Black screen after changing FPS/V‑Sync | Stock MoltenVK 1.2.10 (swap‑chain bug) | Use the **patched MoltenVK 1.4.2** from `patches/x64/moltenvk`. |
| “Sampler attribute out of bounds” | More than 16 combined image samplers in a shader | Reduce texture permutations or use a lower‑resolution texture set. |
| “Failed to create device and context (80004005)” | Missing `@loader_path/../../../lib64` rpath on `ntdll.so` → `cxcompatdb.so` fails → fallback to wined3d | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` and re‑sign the bundle. |
| “Failed to load DXVK” | DXVK version mismatch with CrossOver’s Wine build | Use the version bundled with the patched CrossOver (or rebuild DXVK against the same Wine source). |

---

## 3. Pick the graphics backend

CrossOver exposes four back‑ends in the bottle’s **Advanced Settings → Graphics**:

| Backend | What it does | When to use |
|---------|--------------|-------------|
| **Auto** | Let CrossOver pick the default (currently D3DMetal). | General use; good for most games. |
| **D3DMetal** | DirectX 11/12 → Metal (Apple’s native Metal API). | When you want the **GPTK4** upgrade (D3DMetal 4) or need MetalFX DLSS. |
| **DXMT** | DirectX 11 → Metal (full native implementation). | **Recommended** for Endfield – best FPS, lowest RAM, DLSS support (if NGX fix is present). |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK. | Use only if you need Vulkan‑specific features or want to test Vulkan. |
| **Wine (wined3d)** | Pure Wine D3D11 implementation (no Metal). | Not recommended for Endfield – slower and higher RAM usage. |

### 3.1 D3DMetal vs. DXMT

| Feature | D3DMetal (GPTK) | DXMT |
|---------|----------------|--------|
| **Implementation** | Thin shim → `D3DMetal.framework` (Apple‑provided). | Full native D3D11 → Metal implementation (3Shain/dxmt). |
| **DLSS** | Works via MetalFX (requires GPTK4). | Works via MetalFX **only** if the upstream NGX resource‑parameter fix is present (see § 3.4). |
| **Memory** | Higher (≈12–16 GB) | Lower (≈8–12 GB). |
| **Stability** | Very stable on macOS 27+; older macOS 26 may need GPTK 4. | Very stable; works on macOS 26‑27 with stock DXMT. |
| **Performance** | Slightly lower FPS than DXMT on the same hardware (extra translation layer). | Highest FPS on the reference M4 Pro. |

> **Recommendation:** Use **DXMT** for Endfield unless you specifically need GPTK4’s DLSS or MetalFX features.

### 3.2 Backend‑specific considerations

| Backend | Key config keys | Typical launch flags |
|---------|----------------|----------------------|
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` | `-force-d3d11` (DX11) or `-force-d3d12` (DX12) |
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` | `-force-d3d11` (recommended) |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | `-force-d3d11` (DX11) or `-force-d3d12` (DX12) |
| **D3DMetal 4** | `CX_GRAPHICS_BACKEND=d3dmetal` + `D3DM_ENABLE_METALFX=1` | `-force-d3d11` (DX11) – DLSS works via MetalFX |

> **Note:** The `CX_GRAPHICS_BACKEND` key is written to `cxbottle.conf` and takes effect for the whole bottle.

---

## 4. CrossOver ARM (experimental): recommended settings

CrossOver ARM is still experimental; the following settings have been found to give the most stable experience:

| Setting | Value | Why |
|---------|-------|-----|
| **Graphics backend** | `Auto` (no explicit `CX_GRAPHICS_BACKEND`) | The ARM bottle uses wined3d → Vulkan → MoltenVK; forcing a backend can break the chain. |
| **MSync** | `WINEMSYNC=0` | Reduces stalls caused by MSync contention on ARM. |
| **Render scale** | 70 % – 80 % | Lowers GPU memory pressure while keeping image quality acceptable. |
| **Texture quality** | Medium | Medium textures keep VRAM usage low without sacrificing detail. |
| **Volumetric Fog / Cloud** | Very Low / Off | These are the biggest memory hogs on ARM. |
| **Resolution** | 1080p (or “More Space” 1800×1169) | Full‑HD is a good balance; higher resolutions increase VRAM pressure. |
| **MSync** | `WINEMSYNC=0` (or set via `UPDATE=1 METAL_HUD=1` when creating the bottle) | Prevents the “memory‑pressure freeze” that can occur when MSync is on. |
| **Metal HUD** | `METAL_HUD=1` (optional) | Shows GPU utilisation; useful for debugging stalls. |

> **Note:** The ARM bottle’s `cxbottle.conf` already contains `WINEMSYNC = "0"`; you can override it with `UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh` if you want to experiment.

---

## 5. Installing GPTK4 (optional)

> **GPTK4 is Apple’s Game Porting Toolkit 4 – a closed‑source, evaluation‑only package.** You must download it yourself; the Patcher will not bundle it.

### 4.1 Download & mount the DMG

1. Go to <https://developer.apple.com/games/game-porting-toolkit/> and sign in with an Apple ID.  
2. Download **“Evaluation environment for Windows
