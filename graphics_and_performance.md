# Graphics & Performance

Complete guide to graphics backends, performance tuning, and hardware-specific optimization for running **Arknights: Endfield** on Apple Silicon via the patched CrossOver build.

---

## Quick Reference: Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---------|-------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance, lowest memory |
| **Launch Flag** | `-force-d3d11` | Required — game defaults to Vulkan/DX12 |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) | Highly recommended for D3DMetal path |
| **Upscaling (DXMT)** | **TAAU** or **AMD FSR3** | DLSS broken on stock DXMT 0.80 |
| **Upscaling (D3DMetal)** | **DLSS via MetalFX** | Works with GPTK4 |
| **MSync** | Enabled | Bottle setting — reduces stutter |
| **Mods (EFMI)** | ✅ Working | Requires chain config (see [Mod Injection](../mod-injection/README.md)) |

> **Tested on:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3 — **120 FPS on Max settings** using DXMT + `-force-d3d11`, ~8–12 GB RAM.

---

## Graphics Backend Comparison

CrossOver 26.x provides four distinct D3D11 implementations. Only **one** is loaded per process via `cxcompatdb.so` (controlled by `CX_GRAPHICS_BACKEND`).

| Backend | Path | Size | Full Impl? | DLSS | Mods (EFMI) | Perf | Notes |
|---------|------|------|------------|------|-------------|------|-------|
| **DXMT** | `lib/dxmt/x86_64-windows/d3d11.dll` | 4.7 MB | ✅ Yes | ⚠️ Stock: TAAU/FSR3 only<br>Fixed: MetalFX | ✅ | ⭐ **Best** | Direct D3D11→Metal; thinnest layer |
| **D3DMetal** | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 KB | ❌ Shim | ✅ MetalFX | ✅ | 🔶 Good | Forwards to `D3DMetal.framework` |
| **DXVK** | `lib/dxvk/x86_64-windows/d3d11.dll` | 3.1 MB | ✅ Yes | ❌ | ❌ | 🔴 Slow | D3D11→Vulkan→MoltenVK (extra hop) |
| **WineD3D** | `lib/wine/x86_64-windows/d3d11.dll` | 425 KB | ✅ Yes | ❌ | ⚠️ | 🔴 Slowest | Fallback; Vulkan renderer on macOS |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation** — D3D11 API calls map ~1:1 to Metal
2. **GPTK4 synergy** — Metal 4 shader compilation benefits DXMT's direct pipeline
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper chains cleanly through DXMT
4. **Stable frame pacing** — No shader compilation stutter (unlike DXVK)
5. **50% less RAM** — ~8–12 GB vs D3DMetal's ~16 GB (critical on 16 GB machines)

---

## Selecting a Backend in CrossOver

### Via GUI (CrossOver → Bottle → Advanced Settings → Graphics)

| GUI Setting | `cxbottle.conf` Key | Values |
|-------------|---------------------|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` (absent = Auto) |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

### Via Script

```bash

# DXMT (recommended) — creates/updates bottle with DXMT + MSync + DLSS toggle

./scripts/create-bottle.sh

# D3DMetal fallback

BACKEND=d3dmetal ./scripts/create-bottle.sh

# DXVK fallback

BACKEND=dxvk ./scripts/create-bottle.sh

# Disable MSync if launcher crashes (see troubleshooting)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```text

---

## The Renderer: DirectX 11 vs Vulkan vs DirectX 12

**Endfield defaults to Vulkan/DX12.** You **must** force DirectX 11 for the DXMT/D3DMetal path.

| Method | How |
|--------|-----|
| **Gryphline Launcher** | Dropdown next to **Start** → **Launch with DirectX 11** (passes `-force-d3d11`) |
| **Direct Launch** | `scripts/launch-endfield.sh` (appends `-force-d3d11`) |
| **Manual Wine** | `"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11` |

> ⚠️ **Game updates reset the renderer to DirectX 12** → white screen returns. Re-select DirectX 11 in the launcher or use the direct launch script.

### Vulkan Renderer (Alternative)

- Works through **MoltenVK** (Vulkan → Metal)
- Patched MoltenVK 1.4.2+ bundled in FineWine Patcher (fixes swapchain black-screen bug)
- **No DLSS** — offers TAAU and AMD FSR3 instead
- Uses ~half the GPU memory of DX11 path
- Launch: `GFXARGS=-force-vulkan scripts/launch-endfield.sh`

### DirectX 12 — Does Not Work

- `vkd3d` cannot compile Endfield's DXIL/SM6 shaders
- Error: `Cannot load DXIL conversion library` → white screen
- **Do not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114)

---

## GPTK4 / D3DMetal 4 (Optional Upgrade)

> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only upgrades the separate D3DMetal backend.

### When to Install

- **macOS 27 (beta) + CrossOver 26.3** — GPTK4 provides D3DMetal 4.0 (DirectX 12 → Metal 4, MetalFX frame-gen, HDR)
- **macOS 26** — Stay on bundled D3DMetal 3.0 (matched version)
- **DXMT users** — GPTK4 does not affect DXMT performance or behavior

### Installation

**Via FineWine Patcher.app (recommended):**
1. Download "Evaluation environment for Windows games 4.x" DMG from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the DMG
3. In Patcher: enable **GPTK4 / D3DMetal** step, point to mounted volume
4. Patcher copies `redist/lib/external/` into the patched app (never bundled)

**Manual:**
```bash
GPTK_DIR="/Volumes/<mounted GPTK>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**CXPatcher / Procyon:** Drag CrossOver copy in, enable "Integrate D3DMetal (GPTK)", point at DMG. Then run `swap-into-crossover.sh` on the output for anti-cheat patches.

---

## DLSS Compatibility: Stock vs Patched DXMT

| Build | DLSS Status | Recommended Upscaler |
|-------|-------------|---------------------|
| **CrossOver 26.3 stock DXMT 0.80** | ❌ Black screen (`NGX: missing evaluation parameter Color`) | **TAAU** or **AMD FSR3** |
| **DXMT with [NGX fix](https://github.com/3Shain/dxmt/pull/235)** | ✅ Works via MetalFX | **DLSS** (enable `DXMT_ENABLE_NVEXT=1`) |

**Why:** Stock DXMT 0.80 cannot retrieve textures stored via `SetVoidPointer` as `ID3D11Resource*` — the `castable()` conversion is missing. The fix adds resource-pointer conversions preserving the original pointer.

> FineWine 1.2.3 preserves the source app's DXMT modules. Installing FineWine alone does **not** fix this. Follow upstream PR and CrossOver release notes for inclusion.

---

## Hardware Performance Targets

### M4 Pro / M3 Pro / M4 Max (24 GB+)

| Config | Expected FPS |
|--------|--------------|
| Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| Medium, 100% render scale, D3DMetal | ~60 FPS |

### Base M3 / M4 (8-core, 24 GB)

| Metric | Value |
|--------|-------|
| GPU Utilization | 67–99% |
| GPU Memory | ~6.2 GB |
| Game Physical RAM | ~11.8 GB |
| Free Memory | 32–151 MB |
| Compressed Memory | ~9.3 GB |
| Page-ins | ~1,300/s sustained |
| Load Average | 13–16 on 8 cores |
| Game CPU | 265–352% |
| MTLCompilerService | 126–218% continuous |

**Optimizations for 8-core:**
1. **Cap at 60 FPS** — in-game or `D3DM_MAX_FPS=60` (D3DMetal)
2. **Lower render load** — 1080p-class, Texture Quality Medium, Volumetric Fog/Cloud Low/Off
3. **Prefer DXMT** — ~half the RAM of D3DMetal, relieves compressor pressure
4. **Close background apps** — Discord, browsers, Creative Cloud, AI assistants

### 16 GB Macs (M4 / M3 base)

| Session | Backend | Apps Open | Game RAM | GPU Mem | Swap | Outcome |
|---------|---------|-----------|----------|---------|------|---------|
| 1 | D3DMetal 3.0 | Yes | 8.9 GB | 5.4 GB | 6.8 GB | **Froze** (sound continued) |
| 2 | GPTK 4.0b2 | No | 7.7→11 GB | 5.3→6.2 GB | 2.4→4.9 GB | **Playable** |

**Working Settings (16 GB):**
- Graphics: Very Low → Custom
- Texture Quality: **Medium** (main memory lever)
- Shadows/Veg Density: Very Low / Low (draw calls → main thread)
- Volumetric Fog: Off, Volumetric Cloud: Very Low
- Resolution: 1800×1169 or Default (1512×982 — 30% fewer pixels)
- DLSS: **DLAA** (native-res AA) or Quality
- FPS Cap: 60 or 120
- **High Resolution Mode: OFF** (white screen, quadruples pixels)

**Memory-Pressure Freeze Signs:**
- Swap > 6 GB, free memory ~0
- Picture freezes, **sound continues**
- GPU memory collapses (5.4 GB → 0.4 GB)
- **Fix:** Force-quit `Endfield.exe`, free memory, relaunch

> Full 16 GB analysis: [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

### MacBook Air — ❌ NOT SUPPORTED

No active cooling → sustained Rosetta 2 JIT translation causes severe thermal throttling, stuttering, freezes. **Actively cooled Mac required** (MacBook Pro, Mac Studio, Mac mini).

---

## Thermal & CPU Behavior

- **CPU:** Fully maxed — Rosetta 2 JIT + Unity IL2CPP main thread pegs ≥1 core at 100%
- **Temperatures:** ~90 °C sustained on actively cooled machines (normal; throttling at 100–105 °C)
- **Bottleneck:** CPU single-core + RAM capacity/bandwidth, **not GPU**
- **Unified Memory:** GPU VRAM (5–6 GB) competes directly with system RAM

---

## Bottleneck Summary

1. **Rosetta 2 JIT overhead** — VMProtect/TenProtect obfuscation creates massive unique instruction blocks
2. **Unity IL2CPP single-threaded render dispatch** — Main thread extremely hot
3. **Unified memory pressure** — GPU allocations share physical RAM with OS/game

---

## Performance Tuning Checklist

### Before Launch

- [ ] Quit browsers, Discord, Creative Cloud, AI assistants, heavy menu-bar apps
- [ ] Ensure `CX_GRAPHICS_BACKEND=dxmt` (or `d3dmetal` if DXMT unstable)
- [ ] Enable **MSync** in bottle settings
- [ ] Set renderer to **DirectX 11** (launcher dropdown or `-force-d3d11`)
- [ ] On 16 GB: set Texture Quality to **Medium**, cap FPS at **60**

### In-Game Settings Priority (High → Low Impact)

| Setting | Impact | Recommendation |
|---------|--------|----------------|
| **Texture Quality** | 🔴 High (VRAM/RAM) | Medium (16 GB), High (24 GB+) |
| **Resolution / Render Scale** | 🔴 High (GPU) | 1080p-class or 70–80% scale |
| **Volumetric Fog / Cloud** | 🟠 High (GPU) | Off / Very Low |
| **Shadow Quality** | 🟠 Medium (Draw calls) | Very Low |
| **Scene / Ambient Details** | 🟠 Medium (Draw calls) | Low |
| **Vegetation Density** | 🟠 Medium (Draw calls) | Low |
| **DLSS / FSR / TAAU** | 🟢 Low (Quality) | DLSS DLAA (D3DMetal), TAAU/FSR3 (DXMT) |
| **Chromatic Aberration** | 🟢 Free sharpening | Off |
| **Sharpening** | 🟢 Free | 0.3–0.5 with DLSS |
| **Anisotropic Filtering** | 🟢 Low | ×4 or ×8 |
| **Screen Space Reflections** | 🟢 Low | Off |
| **Ambient Occlusion** | 🟢 Low | Very Low |

---

## Monitoring Commands

```bash

# Swap usage

sysctl vm.swapusage

# System memory pressure

memory_pressure | tail -1

# Top memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization & VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU breakdown

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5-second call stack sample (look for MTLCompiler / AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

---

## Troubleshooting Graphics Issues

| Symptom | Cause | Fix |
|---------|-------
