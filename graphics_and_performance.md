# Graphics & Performance — User Guide

Optimize **Arknights: Endfield** rendering and performance on Apple Silicon macOS using the FineWine-patched CrossOver Wine. This page covers graphics backends, recommended configurations, performance expectations by hardware, GPTK4 integration, and troubleshooting common graphics issues.

> **Scope:** Graphics configuration is a **downstream** concern. The anti-cheat fixes get Endfield past ACE; this page helps you make it *render well* once the game launches. Nothing here unblocks the game if it fails to start — see [Installation](installation.md) and [Troubleshooting](troubleshooting.md) for launch issues.

---

## 1. Graphics Backends Overview

CrossOver 26.x provides several graphics backends for translating Windows DirectX calls to Apple Metal. For Endfield, the choice of backend significantly affects performance, memory usage, and compatibility.

### Available Backends

| Backend | CrossOver Key | Translation Path | Best For | Notes |
|---------|--------------|------------------|----------|-------|
| **DXMT** | `dxmt` | DirectX 11 → Metal (direct) | **Recommended** | Thinnest layer, best FPS, lowest RAM usage (~8–12 GB). Requires `-force-d3d11`. |
| **D3DMetal** | `d3dmetal` | DirectX 11/12 → Metal (via GPTK) | Fallback | Works but slower than DXMT. Higher RAM usage (~16 GB). |
| **DXVK** | `dxvk` | DirectX 10/11 → Vulkan → Metal | Not recommended | Extra translation hop, heavy shader stutter, EFMI mods fail. |
| **Wine (wined3d)** | `wined3d` | DirectX → OpenGL (software) | Not usable | No hardware acceleration; unplayable. |

### Renderer vs. Backend (Important Distinction)

The **game renderer** (chosen in-game or via launch flags) and the **bottle backend** (chosen in CrossOver settings) are independent:

- **Endfield defaults to Vulkan/DirectX 12.** DirectX 12 fails under CrossOver 26.3 (`vkd3d` cannot compile DXIL shaders → white screen).
- **DirectX 11** is the most-tested renderer. Launch with `-force-d3d11` or select **"Launch with DirectX 11"** in the Gryphline launcher.
- **Vulkan** works through MoltenVK (patched MoltenVK is bundled by the FineWine Patcher), but DX11 remains the recommended path.

> **Setting the CrossOver backend to D3DMetal does NOT reroute DirectX 12.** The game itself must run in DirectX 11 or Vulkan.

---

## 2. Recommended Configuration (October 2026)

For the best experience on Apple Silicon, use the following configuration:

| Setting | Recommended Value |
|---------|-------------------|
| **Game Renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver Backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT); DLSS via MetalFX with DXMT NGX fix |
| **MSync** | Enabled (`WINEMSYNC=1`) |
| **GPTK4** | Optional (upgrades D3DMetal backend only; does not affect DXMT) |
| **High Resolution Mode** | Off (causes white screen) |

### Launching with DirectX 11

**Via the Gryphline launcher:**
1. Open the bottle in `CrossOver_Endfield_Patch.app`.
2. Next to the **Start** button, open the dropdown and select **Launch with DirectX 11**.
3. This passes `-force-d3d11` automatically.

**Via command line:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

Or use the provided helper script:
```bash
./scripts/launch-endfield.sh
```bash

---

## 3. DXMT vs. D3DMetal: Detailed Comparison

### DXMT (DirectX-to-Metal Translation)

DXMT is a direct D3D11→Metal translation layer developed by 3Shain and funded by CodeWeavers. It maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction of D3DMetal.

**Advantages:**
- **Best performance:** ~120 FPS on Max settings (M4 Pro, 24 GB RAM)
- **Lowest memory usage:** ~8–12 GB RAM vs. ~16 GB on D3DMetal (up to 50% reduction)
- **Stable frame pacing:** No shader compilation stutter (unlike DXVK)
- **Mod compatibility:** EFMI/3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT

**Considerations:**
- Requires `-force-d3d11` (DXMT is D3D11-only)
- Stock CrossOver 26.3 bundles DXMT 0.80, which has an NGX resource-parameter bug that breaks DLSS (black screen). Use TAAU or AMD FSR3 until the fix is applied.

### D3DMetal (Game Porting Toolkit)

D3DMetal translates DirectX 11/12 directly to Metal via Apple's Game Porting Toolkit. CrossOver 26.3 bundles D3DMetal 3.0 (GPTK 3.0).

**Advantages:**
- Supports DirectX 12 (though Endfield's DX12 path is broken under CrossOver)
- DLSS via MetalFX supported natively
- GPTK4 can upgrade this backend to D3DMetal 4

**Considerations:**
- Higher CPU overhead due to GPU-sync model
- Higher RAM usage (~16 GB)
- Noticeably lower FPS than DXMT on Endfield

---

## 4. Performance Expectations by Hardware

Performance is **CPU and RAM bound**, not GPU bound. Rosetta 2 x86_64 translation overhead and Unity IL2CPP single-threaded render dispatch are the primary bottlenecks.

### Frame Rate Targets

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro** (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; DXMT or D3DMetal — cap 60 FPS, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| **Base M1 / M2 / M3 / M4** (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air** (any chip) | ❌ **Not recommended** | — |

> **⚠️ MacBook Air — OFF LIMITS:** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### Thermal & CPU Behavior

- **CPU Utilization:** Expect at least one core pegged at ~100% sustained. Rosetta 2 JIT translation combined with Unity IL2CPP main render thread maximizes CPU usage.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal; Apple Silicon throttles at 100–105 °C.
- **Swap Pressure:** Unified memory means GPU VRAM allocations (5–6 GB) compete directly with system RAM. Quit background applications (browsers, Discord, heavy apps) before launching.

---

## 5. Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; VMProtect obfuscation increases unique instruction blocks requiring JIT compilation.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

---

## 6. Tips to Improve Performance

| Tip | Impact |
|-----|--------|
| Close browsers, Discord, and other heavy background apps before launching | High — frees unified memory |
| Use `-force-d3d11` launch flag (or "Launch with DirectX 11" in launcher) | High — enables DXMT path |
| Set in-game resolution to **1080p** or use **70–80% render scale** | Medium — reduces GPU memory pressure |
| Enable **MSync** in CrossOver bottle settings | Medium — improves frame pacing |
| Cap frame rate at 60 FPS on 8-core Macs | Medium — steadier pacing, lower heat |
| Lower Texture Quality first on 16 GB Macs | High — textures are the main memory lever |
| Set Volumetric Fog/Cloud to Low or Off | Medium — expensive GPU effects |

---

## 7. GPTK4 Installation (Optional)

Apple's **Game Porting Toolkit 4 (GPTK4)** upgrades CrossOver's bundled D3DMetal 3.0 to D3DMetal 4, adding DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support.

> **Important:** GPTK4 is **not required** for DXMT. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path. Keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### Requirements

- **macOS 27 (beta)** or newer — GPTK4 is macOS 27-era software
- **Apple Silicon Mac** with Rosetta 2 installed
- **CrossOver 26.3** (patched with FineWine modules)
- **Apple Developer account** (free tier historically sufficient)

### Step 1: Download GPTK4 from Apple

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Go to Downloads and search for "Game Porting Toolkit"
3. Download **"Evaluation environment for Windows games 4.x"** (the DMG containing the D3DMetal redistributable)
4. Mount the `.dmg` (it appears under `/Volumes/`)

### Step 2: Apply to Your Patched CrossOver Copy

**Scripted (recommended):**
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual:**
```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Caveats

- GPTK4 wants macOS 27 (beta) + Metal 4. On macOS 26, stay on bundled D3DMetal 3.0.
- GPTK4 upgrades the D3DMetal backend only; it does not change DXMT FPS or shader translation behavior.
- Keep the `-old` / `external.cxorig` backups and be ready to revert.

---

## 8. Graphics Settings Optimization

### In-Game Settings (Starting Point for 16 GB Macs)

A configuration that was very playable on a 16 GB M4 Mac:

- **Graphics Quality:** Very Low → Customized
- **Resolution:** 1800×1169 fullscreen (or 1080p-class)
- **FPS:** 60 or 120, V-Sync off
- **Global and Teammate Skill Effects:** Low
- **Shadow Quality:** Very Low
- **Texture Quality:** Medium (main memory lever — drop to Low if areas hitch)
- **Volumetric Fog:** Off
- **Volumetric Cloud:** Very Low
- **Anisotropic:** ×4
- **Ambient Occlusion:** Very Low
- **Scene / Ambient Details and Vegetation Density:** Low
- **Screen Space Reflections:** Off
- **Image Enhancement:** NVIDIA DLSS → DLAA (or AMD FSR3 → Native AA under Vulkan)
- **Sharpening:** 0 (or 0.3–0.5 with DLSS)
- **NVIDIA Reflex:** On
- **Contact Shadows:** On
- **Chromatic Aberration:** Off (sharpens image for free)
- **High Resolution Mode:** Off (causes white screen)

### What Each Lever Costs on Mac

| Setting | Primary Cost | Recommendation |
|---------|-------------|----------------|
| Texture Quality | **Memory** (unified RAM) | Low/Medium on 16 GB; drop first if hitching |
| Shadows, Scene Details, Vegetation | Draw calls (CPU main thread) | Low/Very Low — main thread is already bottleneck |
| Resolution / Anti-aliasing | GPU work | GPU has headroom; 1080p-class is safe |
| Volumetric Fog/Cloud | GPU work | Low or Off — most expensive effects |
| Chromatic Aberration | Negligible | Off — sharpens image for free |

---

## 9. Vulkan Renderer

Endfield's Vulkan renderer runs through **MoltenVK** (Vulkan → Metal), not the bottle's D3DMetal setting. The patched FineWine app bundles a patched MoltenVK.

### Launching Vulkan

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

### MoltenVK Version Notes

| Version | Status | Notes |
|---------|--------|-------|
| CrossOver stock 1.2.10 | ⚠️ Problematic | Black window after swapchain recreation (FPS/V-Sync changes) |
| Stock 1.4.2 | ✅ Fixed black screen | Teleport to Snowy Forest can hang GPU; TAAU/FSR3 artifacts |
| FineWine patched | ✅ Recommended | Fixes Snowy Forest hang and other issues; bundled by Patcher |

### After Swapping MoltenVK

Delete the game's pipeline cache —
