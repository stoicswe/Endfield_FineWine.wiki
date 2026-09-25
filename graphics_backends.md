# Graphics Backends

**Arknights: Endfield** on macOS renders through a chain of translation layers. The choice of graphics backend determines how the game’s DirectX calls reach the Apple Silicon GPU. This page covers every backend available in CrossOver 26, how they work under the hood, and exactly how to configure them for Endfield.

> **TL;DR:** Use **D3DMetal** with the game forced into **DirectX 11**. Enable **DLSS (MetalFX)** and **MSync**. That is the proven‑good configuration.

---

## 1. Why the backend matters

Endfield is built on **Unity 2021.3.34f5 (IL2CPP)** and offers three renderers:

| Renderer | macOS path | Status for Endfield |
|----------|------------|---------------------|
| **DirectX 11** | DX11 → D3DMetal / DXMT → Metal | ✅ **Recommended** |
| DirectX 12 | DX12 → vkd3d → Vulkan → MoltenVK → Metal | ❌ White screen (DXIL shaders fail) |
| Vulkan (default) | Vulkan → MoltenVK → Metal | ⚠️ Experimental (needs MoltenVK ≥ 1.4.2) |

The game defaults to **Vulkan**, which does **not** work out of the box. You must force DirectX 11 *and* select a backend that handles DX11 well. The backend setting is **per‑bottle** in CrossOver.

---

## 2. Available backends (CrossOver 26)

CrossOver 26’s Advanced Settings expose five graphics backends:

| Backend | Source | Converts | Best for |
|---------|--------|----------|----------|
| **D3DMetal** | Apple GPTK (closed source) | DX11/DX12 → Metal directly | ✅ Endfield (DX11) |
| **DXMT** | `3Shain/dxmt` (open source) | DX11 → Metal | DX11 titles |
| **DXVK** | Open source | DX10/11 → Vulkan → MoltenVK | DX9/10/11 (extra hop) |
| **Wine (wined3d)** | Wine built‑in | DX11 → OpenGL/Vulkan (software) | Fallback (slow) |
| **MoltenVK** | Khronos (open source) | Vulkan → Metal | Used by DXVK or native Vulkan |

> **Auto** mode lets CrossOver pick per‑process; for Endfield you should pin an explicit backend.

---

## 3. Backend deep‑dive

### 3.1 D3DMetal (recommended)

- **What it is:** Apple’s Game Porting Toolkit ships `D3DMetal.framework`, a ~134 MiB library that translates **DirectX 11 and 12 directly to Metal**. No intermediate Vulkan hop.
- **In CrossOver 26:** bundles **D3DMetal 3.0** (= GPTK 3.0). GPTK 4 (D3DMetal 4) is an optional upgrade for macOS 27+.
- **Why it wins for Endfield:** DX11 → D3DMetal is the most mature path. The game renders correctly, and D3DMetal presents the GPU as an **NVIDIA** adapter so DLSS/MetalFX upscaling works.
- **Trade‑off:** GPU‑sync model adds CPU overhead on D3D12 pipelines, but Endfield in DX11 mode is fine.

### 3.2 DXMT

- **What it is:** An open‑source Metal‑based D3D11 translation layer (`3Shain/dxmt`). Shader converter `airconv` transpiles DXBC → Apple AIR.
- **Current version:** v0.80 (2026‑04‑23). First release v0.50 (2025‑04‑26).
- **In CrossOver 26:** v0.72 is bundled.
- **Use case:** Good for D3D11 titles; also supports DLSS/MetalFX toggle. No shipping D3D12 (experimental `d3d12` dir exists).

### 3.3 DXVK

- **What it is:** The classic two‑hop: DirectX 9/10/11 → **Vulkan** → **Metal** (via MoltenVK).
- **In CrossOver 26:** bundled with vkd3d 1.18 for D3D12.
- **Use case:** Broad D3D9/10/11 support, but the extra Vulkan hop and lack of DLSS make it less ideal for Endfield.

### 3.4 Wine (wined3d)

- **What it is:** Wine’s built‑in software renderer. Falls back to OpenGL/Vulkan via wined3d.
- **Use case:** Last resort. Very slow; not recommended for gameplay.

### 3.5 MoltenVK (Vulkan backend)

- **What it is:** Khronos’s Vulkan‑on‑Metal layer. CrossOver bundles MoltenVK 1.2.10; you can upgrade to 1.4.2+.
- **Use case:** Only relevant if you choose the **Vulkan** renderer (experimental). See [graphics‑performance.md → Experimental Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer).

---

## 4. Selecting a backend

### 4.1 Via the CrossOver GUI (easiest)

1. Open **CrossOver** (or the patched `CrossOver_Endfield_Patch.app`).
2. Select the **Arknights Endfield** bottle.
3. Click **Advanced Settings** → **Graphics**.
4. Choose a backend from the **Graphics** pop‑up:
  - `D3DMetal` (recommended)
  - `DXMT`
  - `DXVK`
  - `Wine (wined3d)`
  - `Auto`
5. Enable extra toggles:
  - **DLSS‑powered‑by‑MetalFX** (D3DMetal / DXMT only)
  - **MSync** (Mach‑semaphore sync)
  - **High Resolution Mode** (leave **off** — causes a white screen)

### 4.2 Via `cxbottle.conf` (scriptable)

The GUI writes its settings into the bottle’s `cxbottle.conf` under `[EnvironmentVariables]`. You can edit them directly:

```ini
[EnvironmentVariables]

# Backend selection (absent = Auto)

CX_GRAPHICS_BACKEND=d3dmetal

# DLSS / MetalFX (D3DMetal)

D3DM_ENABLE_METALFX=1

# DLSS / MetalFX (DXMT)

DXMT_ENABLE_NVEXT=1

# MSync (Mach semaphores)

WINEMSYNC=1
```python

> **Verified keys** (CrossOver 26.3.0). The GUI’s settings code (`lib/python/bottlewrapper.pyc`) and `cxcompatdb.so` apply the backend per process. Legacy keys `WINED3DMETAL=1`, `WINEDXVK=1`, `WINEESYNC=1` are migrated automatically by the bottle templates.

**Apply without rebuilding the bottle:**
```bash

# Re‑apply settings to an existing bottle

UPDATE=1 ./scripts/create-bottle.sh
```bash

### 4.3 Launch‑time override

You can also force a backend at launch (rarely needed):
```bash
CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh
```bash

---

## 5. Recommended configuration for Endfield

### 5.1 Force DirectX 11

Endfield defaults to Vulkan/DX12, both of which fail on macOS. You **must** force DX11:

**Option A – Gryphline launcher (recommended)**
- In the launcher, click the dropdown next to **Start** → **Launch with DirectX 11**.
- The plain Start button uses the game’s default renderer (Vulkan).

**Option B – Direct launch**
```bash

# launch-endfield.sh already appends -force-d3d11 (override with GFXARGS)

./scripts/launch-endfield.sh

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> ⚠️ A game update can reset the renderer back to Vulkan/DX12 → white screen returns. Re‑select DirectX 11.

### 5.2 Enable DLSS / MetalFX

D3DMetal spoofs the GPU as NVIDIA, so CrossOver serves DLSS via MetalFX. Enable it in the bottle settings (GUI or `D3DM_ENABLE_METALFX=1`). In‑game, choose **NVIDIA DLSS → DLAA** (or Quality for more frames).

### 5.3 Enable MSync

MSync (Mach‑semaphore sync) reduces input latency. Set `WINEMSYNC=1` in `cxbottle.conf` or enable it in the GUI. `create-bottle.sh` already sets it.

---

## 6. Performance tuning

- **Backend:** D3DMetal (DX11) is fastest for Endfield. DXMT is a close alternative.
- **In‑game settings:** On M4 Pro / 24 GB, **Medium** at 100% render scale yields ~60 FPS. On 16 GB Macs, use **Low / Very Low** and lower **Texture Quality** first (unified memory pressure).
- **Resolution:** 1080p or 70–80% render scale reduces VRAM pressure.
- **AVX2:** CrossOver’s `wine` wrapper already sets `ROSETTA_ADVERTISE_AVX=1` (no action needed).
- **GPTK4 upgrade:** Optional. Replaces D3DMetal 3.0 with 4.0b2 (DX12 → Metal 4). See [graphics‑performance.md → Installing GPTK4](graphics-performance.md#installing-gptk4).

---

## 7. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **White / blank screen** | Game reset to Vulkan or DX12 after an update | Force DX11 (launcher dropdown or `-force-d3d11`) |
| **Black screen after changing FPS/V‑Sync** | CrossOver’s MoltenVK 1.2.10 swap
