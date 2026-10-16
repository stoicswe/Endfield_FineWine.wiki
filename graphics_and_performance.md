# Graphics & Performance

**Arknights: Endfield** on Apple Silicon macOS under CrossOver relies on a chain of graphics‑translation layers. This guide covers everything you need to get the best visual quality and frame rate, from the recommended out‑of‑the‑box settings to advanced tweaks (GPTK4, Vulkan, DLSS) and how to fix the most common visual glitches.

> **Bottom line up front:** set the game to **DirectX 11** and the CrossOver bottle to **DXMT**. That combination delivers the highest frame rates, the lowest memory usage, and the widest mod compatibility. Keep GPTK4 optional and treat Vulkan as experimental.

---

## 1. Recommended setup (5‑minute guide)

### 1.1 The one‑sentence rule

> **Always run Endfield in DirectX 11 mode.** The game defaults to Vulkan/DX12, and neither works well under CrossOver 26.3. DX11 routes through the mature D3DMetal/DXMT translation layers and renders correctly.

### 1.2 Set the game renderer

- **Via the Gryphline launcher:** click the dropdown next to **Start** and choose **“Launch with DirectX 11”**. The plain Start button uses the default renderer (Vulkan/DX12) and will give you a white screen.
- **Via a direct launch:** pass `-force-d3d11` to `Endfield.exe`. The helper script `scripts/launch-endfield.sh` does this automatically.

```bash

# Easy path (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

### 1.3 Set the CrossOver bottle backend

Open **CrossOver → Arknights Endfield → Advanced Settings → Graphics** and choose:

| Backend | When to use |
|---------|-------------|
| **DXMT** ✅ | **Recommended.** Best performance, lowest RAM, supports EFMI mods. |
| D3DMetal | Fallback if DXMT is unavailable; works but slower. |
| DXVK | Extra Vulkan hop; only if you need it for a specific mod. |

The bottle‑creation script already sets a good default:

```bash
./scripts/create-bottle.sh      # creates "Arknights Endfield" with D3DMetal + DLSS + MSync
```bash

After creating the bottle, switch the backend to DXMT in the GUI (or set `CX_GRAPHICS_BACKEND=dxmt` in `cxbottle.conf`).

### 1.4 In‑game settings that matter

On the reference **M4 Pro (24 GB)** the following give ~120 FPS at max settings:

- Resolution: 1080p or 70–80 % render scale (reduces VRAM pressure)
- FPS cap: 120 (or 60 for steadier pacing)
- V‑Sync: off
- Image Enhancement: **TAAU** or **AMD FSR3** (see §3.2)
- Texture Quality: Medium (on 16 GB Macs, the main memory lever)
- Shadows / Scene Details / Vegetation: Low (these add draw‑call load on the CPU)

> **Why:** gameplay is **CPU‑ and RAM‑bound**, not GPU‑bound. Rosetta 2 JIT overhead pegs one core at ~100 %; spend spare GPU capacity on image quality, not on settings that add draw calls.

---

## 2. Real‑world performance

### 2.1 Frame‑rate targets (measured on macOS 27.0, CrossOver 26.3)

| Mac tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling | – |

### 2.2 Thermal & CPU behaviour

- **CPU** is completely maxed out – Rosetta 2 JIT translation + Unity IL2CPP main render thread peg at least one core at ~100 % sustained.
- **Temperatures** reach **~90 °C** on actively cooled machines. Apple Silicon is designed to operate up to 100–105 °C before hard throttling; this is normal for this workload.
- **Swap pressure** is the real enemy. The game’s 5–6 GB of GPU allocations share the same unified memory pool. **Quit browsers, Discord, and other heavy apps before launching.**

### 2.3 MacBook Air – OFF LIMITS

MacBook Airs have **no fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling into heavy stuttering very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

### 2.4 Tips to improve performance

- Close all background apps before launching.
- Use `-force-d3d11` (or the launcher’s “Launch with DirectX 11”).
- Set in‑game resolution to **1080p** or use the **70–80 % render scale** slider.
- Enable **MSync** in the bottle settings (already configured by `create-bottle.sh`).
- On 16 GB Macs: lower **Texture Quality** first (it’s the main memory lever). See the dedicated guide [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

---

## 3. Advanced graphics configuration

### 3.1 Choosing a backend (detailed)

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen – no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won’t load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` – white screen |

**To switch backends:** edit the bottle’s `cxbottle.conf` (or use the GUI) and set:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=dxmt   # or d3dmetal, dxvk
DXMT_ENABLE_NVEXT=1        # enable DLSS (MetalFX) for DXMT
D3DM_ENABLE_METALFX=1      # enable DLSS for D3DMetal
WINEMSYNC=1                # MSync
```text

### 3.2 Upscaling: DLSS vs TAAU vs FSR3

**CrossOver 26.3’s bundled DXMT 0.80 has an NGX resource‑parameter bug that causes a black screen when DLSS is enabled.** Until DXMT includes the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235), use one of these instead:

- **TAAU** – the recommended first upscaler on stock DXMT.
- **AMD FSR3** – also works; “Native AA” looked best in testing.

**DLSS via MetalFX** works only when DXMT contains the NGX fix. FineWine 1.2.3 alone does **not** replace DXMT with a fixed build; you must install a patched DXMT separately.

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

### 3.3 Installing GPTK4 (optional, advanced)

> Apple’s GPTK is evaluation‑only software – **download it yourself**; you may not redistribute it. These steps target **macOS 27 (beta)** for GPTK4. On **macOS 26**, CrossOver’s bundled **D3DMetal 3.0**
