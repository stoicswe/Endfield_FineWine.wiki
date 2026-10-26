# Endfield_FineWine Troubleshooting Documentation

## Overview

This document provides comprehensive troubleshooting guidance for running **Arknights: Endfield** on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine build. It consolidates known issues, diagnostic procedures, and solutions from the project's research and implementation.

---

## 🔧 Common Error Messages and Solutions

| Error Message | Cause | Solution |
|--------------|-------|----------|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken code signature after module swap | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If manually edited, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"This app was built for a different architecture"** | Running stock CrossOver instead of patched version | Delete old launchers from `~/Applications/CrossOver/...` and create bottle/program from `CrossOver_Endfield_Patch.app` |
| **White/blank screen on launch** | Game defaulted to DirectX 12 which doesn't work under CrossOver 26.3 | Force DirectX 11: `-force-d3d11` launch flag, or select "Launch with DirectX 11" in Gryphline launcher dropdown |
| **Black screen after game update** | Update reset renderer to DirectX 12 | Re-select DirectX 11 mode. The game defaults to DX12 after updates; `-force-d3d11` is required |
| **Error 1114: "unityplayer.dll missing or corrupt"** | Overwriting graphics DLLs with Apple GPTK copies | Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock `CrossOver.app`; launch via Gryphline launcher |
| **Game runs but ACE reports "driver error 13"** | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify you launched the *patched* app (`CrossOver_Endfield_Patch.app`), not stock CrossOver |
| **"Two copies of the game running"** | Conflicting processes fighting over files | Quit all instances and start fresh via `scripts/launch-endfield.sh` |
| **Freeze with sound still playing** | Memory-pressure freeze (16 GB Macs) | Force-quit `Endfield.exe`, free memory, relaunch. Early warning: swap climbing past ~6 GB with near-zero free memory |
| **Launcher opens then immediately closes** | QtWebEngine renderer crash under Wine | Use direct wine path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of GUI Start button |
| **DLSS turns scene black** | CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug | Use TAAU or AMD FSR3 with stock DXMT 0.80. DLSS works only with DXMT build containing the [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix |
| **Vulkan mode: GPU hang kills WindowServer** | Older/stock MoltenVK swapchain recreation bug | Use patched MoltenVK bundled by Patcher, or play that area in DirectX 11 mode |
| **Vulkan: bushes/grass render as stretched polygons** | Stale pipeline cache from previous module build | Delete `…/vulkan_pso_cache.bin` and let game rebuild on next launch |
| **`proxy_d3d11` not working with EFMI mods** | Chain-load target resolves to wrong `d3d11.dll` | Use `[System] proxy_d3d11` in `d3dx.ini` pointed at CrossOver's backend `d3d11.dll` (DXMT or D3DMetal shim). See [08-patcher-integration-plan.md](08-patcher-integration-plan.md) |

---

## 🔍 Diagnostic Steps and Tools

### Basic Diagnostics

```bash

# Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check for quarantine attributes

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# List patched modules

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
```bash

### Performance Diagnostics

```bash

# Check swap usage

sysctl vm.swapusage

# System memory pressure

memory_pressure | tail -1

# GPU utilization

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-game CPU

ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"

# Sample call stacks (5 second)

sample "$(pgrep -f 'Endfield\.exe' | head -1)" 5 1
```bash

### Graphics Backend Diagnostics

```bash

# Check current backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Enable Metal HUD overlay

METAL_HUD=1 ./scripts/create-bottle.sh

# Debug logging (lightweight)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug log

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Module Verification

```bash

# Verify all 3 patched modules exist

for f in ntdll.so kernel32.dll ntoskrnl.exe; do
  echo "$f: $(test -f /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/$f && echo 'PRESENT' || echo 'MISSING')"
done
```bash

---

## 📦 Installation and Setup Issues

### Fresh Install Order Matters

> **Critical:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps launchers with the creating app's bundle identifier.

### Required Components

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Mac** | Apple Silicon (M-series) | M4 Pro/Max |
| **macOS** | 15 (Sequoia) or newer | 27.0 |
| **Rosetta 2** | Required | Installed via `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 licensed | 26.3 |
| **Xcode CLT** | `xcode-select --install` | |
| **Homebrew** | [brew.sh](https://brew.sh) | |
| **Disk space** | ~5 GB build tree | |
| **GPTK4** | Optional (highly recommended) | For 120 FPS, ~50% less RAM |

### Build and Deploy Steps

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # ~20-60 min

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# 4. Install Gryphline launcher via CrossOver GUI

# Or use direct wine path for launcher

# 5. Launch game

./scripts/launch-endfield.sh         # Or: CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"$CXR/bin/wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Manual Build and Installation

```bash

# Manual module swap (if not using script)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Move originals aside

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-sign and verify

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### GPTK4/D3DMetal Installation (Optional but Recommended)

```bash

# Mount Apple's GPTK DMG first

# Then apply via script

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh

# Or manual apply

GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## ⚙️ Runtime and Performance Problems

### Frame Rate and Quality Settings

| Configuration | Expected FPS |
|--------------|--------------|
| **M4 Pro/M3 Pro/M4 Max (24 GB+), DXMT + `-force-d3d11` + TAAU** | **~120 FPS** (max settings) |
| **M4 Pro/M3 Pro, D3DMetal fallback, 100% render scale** | ~60 FPS |
| **M3 base (8-core), 24 GB, D3DMetal or DXMT** | ~45–60 FPS (GPU-bound above ~1440p) |
| **Base M1/M2/M3/M4 (16 GB), DXMT + `-force-d3d11` + TAAU** | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — severe thermal throttling |

### Thermal and CPU Behavior

- **CPU Utilization:** Expect one core at ~100% sustained (Rosetta 2 JIT overhead + Unity IL2CPP render thread)
- **Temperatures:** ~90 °C under sustained play (normal for Apple Silicon; throttles at 100–105 °C)
- **Swap Pressure:** Performance dictated by CPU single-core strength and RAM capacity/bandwidth, not GPU
- **Unified memory:** 5–6 GB GPU VRAM competes with OS and game for same physical RAM pool

### Memory Management (16 GB Macs)

```bash

# Check current state

sysctl vm.swapusage
memory_pressure | tail -1

# Monitor during play

top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield\.exe' | head -1)"
```bash

### Performance Tips

1. **Close background apps** (browsers, Discord, heavy apps) — every GB held by another app increases compressor pressure
2. **Cap frame rate** at 60 FPS via in-game setting or `D3DM_MAX_FPS=60` export
3. **Lower render scale** to 70–80% and reduce Texture Quality first (main memory lever)
4. **Set Volumetric Fog/Cloud to Low/Very Low** — most expensive GPU effects
5. **Prefer DXMT backend** for ~50% RAM reduction vs D3DMetal
6. **Enable MSync** in bottle settings (already configured by `create-bottle.sh`)
7. **Use TAAU or FSR3** for upscaling on stock DXMT 0.80

### MacBook Air — OFF LIMITS

> **MacBook Airs have no active cooling fans.** Sustained CPU translation under Rosetta generates intense heat, causing severe thermal throttling, stuttering, and freezes very quickly. **Actively cooled Mac (Pro, Studio, mini) required.**

---

## 🛠️ Configuration and Environment Issues

### Graphics Backend Selection

CrossOver → bottle → Advanced Settings → Graphics:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ **Best** | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `vkd3d` can't compile DXIL shaders |

### DLSS/Upscaling Configuration

| Build | DXMT Stock 0.80 | DXMT with NGX Fix |
|-------|-----------------|-------------------|
| **CrossOver 26.3** | Use **TAAU** or **AMD FSR3** | DLSS via MetalFX with the [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix |
| **FineWine 1.2.3** | Retains stock DXMT bug | Does not replace
