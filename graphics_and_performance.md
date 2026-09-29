# Graphics & Performance

> **Status:** ✅ Working — Endfield renders through Apple's D3DMetal on tested hardware (M4 Pro, macOS 27.0, CrossOver 26.3).  
> **Critical rule:** Endfield **must** run in DirectX 11 mode. The game defaults to Vulkan/DX12, both of which fail under CrossOver 26.3 without specific workarounds.

---

## The Graphics Stack

Endfield's Unity IL2CPP engine offers three renderers, but only **DirectX 11** works reliably on macOS through CrossOver:

| Renderer | Translation Path | Status |
|---|---|---|
| **DirectX 11** | D3DMetal (GPTK) → Metal | ✅ **Recommended** — stable, full feature support |
| **DirectX 12** | vkd3d → Vulkan → MoltenVK → Metal | ❌ White screen — `vkd3d` cannot compile DXIL/SM6 shaders |
| **Vulkan** | MoltenVK → Metal | ⚠️ Experimental — requires MoltenVK 1.4.2+ for swapchain stability |

### Why DirectX 11 is Mandatory

The game's default Vulkan/DX12 path hits a compilation barrier: CrossOver's bundled `vkd3d` (1.18) cannot compile Endfield's DXIL shaders (Shader Model 6), resulting in a white screen with the error `Cannot load DXIL conversion library`. The DirectX 11 path routes through **D3DMetal**, which translates DX11 directly to Metal without the Vulkan hop, avoiding the DXIL issue entirely.

> **Note:** Setting the CrossOver backend to D3DMetal **does not** reroute the game's DX12 off `vkd3d`. The game itself must be launched in DirectX 11 mode via the launcher's dropdown or the `-force-d3d11` flag.

---

## Selecting a Backend

CrossOver 26's Advanced Settings expose five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

### Recommended Configuration

1. **Graphics Backend:** `D3DMetal` (DirectX 11 → Metal)
2. **DLSS-powered-by-MetalFX:** `On` (only with D3DMetal or DXMT)
3. **MSync:** `On` (Mach-semaphore synchronization)
4. **High Resolution Mode:** `Off` (causes white screen, see [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

### Backend Details

**D3DMetal (Recommended)**
- Apple's official DirectX → Metal translator (part of Game Porting Toolkit)
- CrossOver 26 bundles **D3DMetal 3.0**; GPTK4 upgrades to **D3DMetal 4** (DirectX 12 → Metal 4)
- Presents GPU as NVIDIA adapter (spoofed `vendorID=10de`) to enable MetalFX DLSS
- Trade-off: GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines

**DXMT**
- Open-source Metal-based D3D11/10 translation layer (`3Shain/dxmt`)
- Good alternative for DirectX 11 titles
- Supports DLSS/MetalFX toggle
- Shader converter `airconv` transpiles DXBC → LLVM IR / Apple AIR

**DXVK**
- Classic two-hop: DirectX 9/10/11 → Vulkan (DXVK) → Metal (MoltenVK)
- Fallback option; extra hop means higher latency
- No DLSS support

---

## The DirectX 11 Launch Procedure

### Via Gryphlink Launcher (Recommended)

1. Launch **CrossOver_Endfield_Patch.app** (not stock CrossOver)
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**
  - This passes `-force-d3d11` to Unity
  - The plain **Start** button uses the default Vulkan renderer (experimental)

### Direct Launch

```bash

# Using the project's launch script (handles wineserver cleanup + debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly with -force-d3d11

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Override Graphics Arguments

The launch script respects the `GFXARGS` environment variable:

```bash

# Force Vulkan (experimental — see below)

GFXARGS=-force-vulkan ./scripts/launch-endfield.sh

# Force DirectX 11 (default behavior)

GFXARGS=-force-d3d11 ./scripts/launch-endfield.sh
```html

---

## GPTK4 Upgrade (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repo cannot bundle it.

GPTK4 upgrades the bundled D3DMetal 3.0 → 4.0, adding DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support. It is **macOS 27-era software** and requires macOS 27 (Sequoia) or newer.

### Installation

**Prerequisites:**
- macOS 27 (beta or release)
- CrossOver 26.3 (the patched app must already be deployed)
- GPTK4 DMG downloaded from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)

**Scripted (Recommended):**

```bash

# Point the swap script at the DMG's redist folder

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

**Manual:**

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Via FineWine Patcher.app:**
Mount the GPTK DMG and use the patcher's optional GPTK4 step — it installs into the copy it creates (only `lib64/apple_gptk/external/` is replaced).

### Verification

After GPTK4 installation, verify D3DMetal 4 is active:

```bash

# Check the framework version

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/Current/Info.plist CFBundleShortVersionString
```bash

### Caveats

- **macOS 26:** Stay on bundled D3DMetal 3.0. GPTK4 requires macOS 27.
- **CrossOver 27/Procyon:** May provide smoother GPTK4 integration — watch for updates.
- **Revert:** Keep the `-old` backups. If issues arise: `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0.
- Only the `redist/lib/external/` libraries are needed — ignore the DMG's Homebrew/Wine path.

---

## Experimental: Vulkan Renderer

> **Warning:** Vulkan is experimental. The game's Vulkan renderer runs through MoltenVK (Vulkan → Metal), not the bottle's D3DMetal setting. The MoltenVK version in the patched app determines stability.

### Requirements

- **CrossOver's bundled MoltenVK (1.2.10):** Renders, but crashes on swapchain recreation (FPS/V-Sync changes). Black screen requires force-quit.
- **Stock MoltenVK 1.4.2:** Fixes the black screen. Three remaining issues:
  - Teleporting to Snowy Forest can hang GPU (macOS kills WindowServer → logout)
  - TAAU/FSR3 artifacts near Recycling Stations
  - Stutter until Metal's pipeline cache builds
- **This repo's patched MoltenVK** (`patches/moltenvk`): Addresses all three issues above.

### Building MoltenVK

```bash

# Build the patched MoltenVK (requires full Xcode)

./scripts/build-moltenvk.sh

# Install into the patched app

./scripts/package.sh
./scripts/apply-modules.sh
```bash

### Launching Vulkan

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

### Vulkan Performance (16 GB M4, measured)

| Metric | CrossOver MoltenVK 1.2.10 | Stock MoltenVK 1.4.2 | DX11 GPTK 4.0b2 |
|---|---|---|---|
| Endfield.exe memory | 7.9–8.4 GB | 8.7–9.0 GB | 7.7–11 GB |
| GPU memory in use | 1.1–3.1 GB | 2.8–3.6 GB | 5.3–6.2 GB |
| GPU busy | 26–94% | 39–98% | 54–66% |
| Swap used | 5.6–5.8 GB | 5.6 GB | 2.4–4.9 GB |
| Outcome | Smooth until FPS change | Smooth; FPS/V-Sync changes fine | "Seriously very playable" |

Vulkan used ~half the GPU memory of DX11 and felt smoother with better frame pacing, but the main thread remains at ~100% under Rosetta. No DLSS under Vulkan — use TAAU or AMD FSR3 instead.

---

## Performance Optimization

### Hardware Considerations

| Mac Tier | Settings | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

**Critical:** MacBook Air is **off-limits**. No active cooling means severe thermal throttling into heavy stuttering within minutes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

### Bottleneck Analysis

Gameplay performance is **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block translated to ARM64 at runtime; VMProtect obfuscation dramatically increases unique blocks
2. **Unity IL2CPP single-threaded render dispatch** — main thread pegged at ~100%
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes with OS/game for same physical RAM

### Optimization Tips

**Memory Management (16 GB Macs):**
- Quit browsers, Discord, Creative Cloud, AI assistants before launching
- Monitor swap: `sysctl vm.swapusage` — if swap climbs past 6 GB with free memory near zero, expect freezes
- Texture Quality is the main memory lever — Low or Medium on 16 GB

**Graphics Settings (in-game):**
- **Texture Quality:** Medium (main memory saver)
- **Shadows/Scene Details/Vegetation:** Low (adds draw calls to already-hot main thread)
- **Resolution/Anti-aliasing:** GPU has headroom — DLSS works via MetalFX
- **Chromatic Aberration:** Off (free sharpness)
- **Sharpening:** 0.3–0.5 (helps DLSS quality)
- **Frame cap:** 60 for steadier pacing if 120 doesn't hold

**Display Resolution:**
- macOS **Displays → Default** size (1512×982 on 14") is ~30% fewer pixels than "More Space" (1800×1169)
- High Resolution Mode **must stay off** (white screen bug, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

**Launch Flags:**
- Always use `-force-d3d11` (or "Launch with DirectX 11")
- Enable MSync in CrossOver bottle settings (already configured by `create-bottle.sh`)

### Monitoring Tools

```bash

# Swap usage

sysctl vm.swapusage

# System-wide free memory percentage

memory_pressure | tail -1

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization and memory

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of the game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

---

## Troubleshooting Graphics Issues

### White/Blank Screen (Very Common After Game Updates)

**Cause:** Game update reset renderer to Vulkan or DX12.

**Fix:** Re-select DirectX 11 in launcher dropdown or launch with `-force-d3d11`.

**⚠️ Do NOT overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies.** Those DLLs are only meant to load through CrossOver's backend mechanism. Dropping them in as defaults breaks `unityplayer.dll` initialization (Windows error 1114). Restore from stock CrossOver if you did this.

### Vulkan Black Screen After FPS/V-Sync Change

**Cause:** CrossOver's MoltenVK doesn't survive swapchain recreation.

**Fix:**
```bash

# Kill wineserver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/C
