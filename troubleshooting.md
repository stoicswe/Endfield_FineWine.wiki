# Endfield_FineWine Troubleshooting Documentation

## Overview

This documentation provides comprehensive troubleshooting guidance for **Arknights: Endfield** running on Apple Silicon macOS via a custom-patched CrossOver Wine build (Endfield_FineWine). It covers common errors, installation issues, runtime problems, performance tuning, and debugging procedures.

> **⚠️ Important:** This project provides compatibility patches "as-is." Using these patches carries risks associated with running games in unsupported configurations. Always own licensed copies of the game, CrossOver, and macOS.

---

## 1. Common Error Messages and Solutions

### 1.1 Protector/VMProtect Faults

| Error | Cause | Solution |
|-------|-------|----------|
| `c0000005` execute-fault at `0x6CD268` → collided unwind → stack overflow | VMProtect/TenProtect `EndfieldBase.dll` emits multi-byte `0F 1F` NOPs that Rosetta 2 incorrectly faults on | **Stage 1 fix:** The `0F 1F` NOP-skip patch in `dlls/ntdll/unix/signal_x86_64.c` decodes NOP length and skips past it. Applied via `scripts/build-wine.sh` + `patches/stage1-macos/`. |
| `EXCEPTION_ILLEGAL_INSTRUCTION` when ACE reads `mov rbx, cr3` | Rosetta 2 mis-classifies privileged `mov cr3` as illegal opcode instead of General Protection Fault | **Stage 1 fix:** In `segv_handler`, inspect opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |
| Game launches to white/blank screen after update | Game reset renderer to Vulkan/DX12 | **Fix:** Select **DirectX 11** in launcher (dropdown next to Start button) or launch with `-force-d3d11`. DX12 → `vkd3d` can't compile DXIL shaders; Vulkan needs newer MoltenVK. |
| `err:ntoskrnl:KeBugCheckEx 65636157` | New `ACE-CORE*.sys` driver validates kernel image integrity | **Fix:** Ported via `patches/stage2-dwproton/ace-core/0002-0007` — implements 17 ntoskrnl exports + `lsass.exe` stub + MDL/section-view fixes. See [14-ace-core-regression.md](14-ace-core-regression.md). |
| `err:virtual:virtual_setup_exception stack overflow` | Protector exception loop before ACE loads | **Fix:** Two Rosetta 2 signal-handling fixes in `signal_x86_64.c` (NOP-skip + privileged-instruction classification). See [12-stage1-protector-fault.md](12-stage1-protector-fault.md). |

### 1.2 Graphics/Rendering Errors

| Error | Cause | Solution |
|-------|-------|----------|
| White/blank screen after game update | Renderer reset to Vulkan/DX12 | **Force DirectX 11:** Use launcher's "Launch with DirectX 11" dropdown or `-force-d3d11` flag. |
| `err:wined3d:d3d11_device_create failed with error 80004005` | Missing `LC_RPATH` on `ntdll.so` → `cxcompatdb.so` fails to load | **Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" .../ntdll.so` then re-sign. Automated in `scripts/swap-into-crossover.sh`. |
| Black screen after FPS/V-Sync change in Vulkan mode | MoltenVK swapchain recreation bug | **Fix:** Upgrade to MoltenVK 1.4.2+ (default in `swap-into-crossover.sh`). Delete `vulkan_pso_cache.bin` after module changes. |
| `err:module:import_dll No implementation for ntoskrnl.exe.PsGetProcessImageFileName` | Missing ntoskrnl export | **Fix:** Em-backports in `patches/stage2-dwproton/` implement this and 16+ other exports. |
| DLSS turns scene black with `NGX: missing evaluation parameter Color` | DXMT 0.80 parameter-conversion bug | **Fix:** Use TAAU or AMD FSR3 on stock DXMT 0.80. DLSS works with NGX fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). |
| Game runs but ACE reports "driver error 13" | Patched ntdll.so/ntoskrnl.exe not loading | **Fix:** Verify you launched the *patched* CrossOver_Endfield_Patch.app, not stock CrossOver. Re-run `swap-into-crossover.sh`. |

### 1.3 Launcher/Installation Errors

| Error | Cause | Solution |
|-------|-------|----------|
| "CrossOver_Endfield_Patch is damaged and can't be opened" | Broken code-signature seal | **Fix:** Re-seal with `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. If macOS blocks deletion, re-run `swap-into-crossover.sh`. |
| Launcher opens then immediately closes (QtWebEngine crash) | Chromium renderer under Wine fails | **Workaround:** Use direct `wine --cx-app` path. Double-click generated `Arknights Endfield.app` (created by installer) which launches launcher via direct path. Or use `scripts/launch-endfield.sh` to skip launcher. |
| "The process cannot access the file..." (two game instances running) | Two processes fighting over same files | **Fix:** Quit both instances and start one. Avoid running `launch-endfield.sh` plus launcher simultaneously. |
| GRYPHLINK not listed in bottle | Launcher shortcuts not registered | **Fix:** `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| Black screen on later launches | Registry data corrupted | **Fix:** Delete `HKCU\\Software\\Gryphline\\Endfield` and `...\\sdk_data\\...` via CrossOver → Run Command → `regedit`, then log in again. |

### 1.4 Performance Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Freeze with sound still playing (16 GB Macs) | Memory-pressure freeze: swap climbs past ~6 GB, free memory near zero | **Fix:** Force-quit `Endfield.exe` (progress saved server-side), free memory, relaunch. Early warning: swap >6 GB with free memory near zero. |
| Stutter on large area teleports | GPU memory collapsed, main thread spinning | **Fix:** Quit, free memory, relaunch. Monitor `vm.swapusage` and `memory_pressure`. |
| Low FPS on 16 GB Macs | Unified memory: game's 5-6 GB GPU allocations share pool with OS | **Fix:** Quit other apps (browsers, Discord, Creative Cloud). Lower Texture Quality to Medium/Low. Cap FPS at 60. |
| High temperatures (~90 °C) | Rosetta 2 JIT + Unity main thread maxing CPU | **Fix:** Normal for this workload. Actively cooled Mac (Pro, Studio, mini) required. MacBook Air OFF-LIMITS. |
| Vulkan mode black screen after swapchain recreation | CrossOver 26.2 bundled MoltenVK 1.2.10 bug | **Fix:** Upgrade to MoltenVK 1.4.2+ (default in `swap-into-crossover.sh`). Or play in DX11. |

---

## 2. Installation & Setup Issues

### 2.1 Build Dependencies

| Requirement | Minimum | Notes |
|-------------|---------|-------|
| **Mac** | Apple Silicon (M-series); Intel not supported | Rosetta 2 required for x86_64 Wine |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 | |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` | Required: patched Wine is x86_64 |
| **CrossOver** | **26.3** specifically (licensed from codeweavers.com) | Modules must match Wine 11.0 ABI |
| **Xcode CLT** | `xcode-select --install` | |
| **Homebrew** | `brew.sh` (Apple Silicon, `/opt/homebrew`) | `bison ≥3.0`, `mingw-w64`, `meson`, `pkg-config` |
| **Disk / time** | ~5 GB build tree; ~20-60 min build time | ~10 min on 10-core M4, 1.5-2.5 h on 3-vCPU CI runner |
| **GPTK4** *(highly recommended)* | Apple's Game Porting Toolkit 4 for 120 FPS, ~50% less RAM | See [technical.md](technical.md) |

### 2.2 Build & Deploy Steps

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all   # deps → fetch → patch → configure → build (~20-60 min)

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh   # creates /Applications/CrossOver_Endfield_Patch.app + launcher alias

# 3. Create bottle and install game

./scripts/create-bottle.sh   # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# Then: CrossOver → Arknights Endfield → Install Application into Bottle

# Download Windows launcher from endfield.gryphline.com, log in, let it download game

# 4. Run the game

open /Applications/CrossOver_Endfield_Patch.app   # NOT stock CrossOver

# Or: ./scripts/launch-endfield.sh   # handles wineserver cleanup, graphics args, debug logging

```bash

### 2.3 Manual Build & Install (if needed)

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap 3 patched modules

CXR="$APP/Contents/SharedSupport/CrossOver"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$PWD/build/wine-build64/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Patch rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 2.4 GPTK4 Installation (optional but recommended)

```bash

# Download from developer.apple.com/games/game-porting-toolkit/

# Mount "Evaluation environment for Windows games …" DMG

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"

# Scripted (recommended)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Manual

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

## 3. Runtime & Performance Problems

### 3.1 Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|----------|--------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| M3 base (8-core), 14" MBP, 24 GB | Custom; D3DMetal or DXMT — cap 60 FPS, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

### 3.2 Graphics Backend Selection

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 3.3 Performance Tuning for 16 GB Macs

- **Quit other apps** before playing (browsers, chat, Creative Cloud, AI assistants)
- **Lower Texture Quality** to Medium or Low (textures live in unified memory)
- **Drop Shadow Quality**, **Scene Details**, **Vegetation Density** to Very Low
