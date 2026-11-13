# Endfield_FineWine — Engineering Reference: Crossover Wine Architecture

## Overview

This document provides comprehensive technical documentation for the **crossover_wine_architecture** page in the Engineering Reference section of the Endfield_FineWine wiki. It covers the complete architecture, build process, deployment, and technical details required to run Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine.

## Table of Contents

- [Project Overview](#project-overview)
- [Hardware Specifications & Performance](#hardware-specifications--performance)
- [Quick Start Guide](#quick-start-guide)
- [Technical Architecture Overview](#technical-architecture-overview)
- [Build Process](#build-process)
- [Deployment & Installation](#deployment--installation)
- [Graphics & Performance](#graphics--performance)
- [Troubleshooting](#troubleshooting)
- [License & Credits](#license--credits)
- [Contributing & Upstream](#contributing--upstream)

---

## Project Overview

### Purpose

Endfield_FineWine enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom-patched CrossOver Wine**. This project provides necessary compatibility edits to bring the game to a near-native macOS gaming experience.

### Key Features

- ✅ **ACE Anti-Cheat Support**: Allows Endfield's anti-cheat services to operate on macOS
- ✅ **Graphics Translation**: Optimizes DX11/Vulkan calls to Apple's D3DMetal
- ✅ **Two Novel Rosetta 2 Bug Fixes**: Addresses specific Rosetta 2 signal handling issues
- ✅ **Surgical Module Swap**: Only 3 Wine modules are swapped, preserving stock CrossOver components
- ✅ **Performance Optimized**: Achieves 120 FPS on Max settings with DXMT + `-force-d3d11`

### Technical Foundation

The solution combines:
- Two novel Rosetta 2 signal handling fixes
- A port of the Linux dw-proton anti-cheat patches
- Surgical module replacement architecture
- Graphics translation mechanics (DXMT, D3DMetal, Vulkan)

---

## Hardware Specifications & Performance

### Tested Hardware

- **Apple M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3
- **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM
- ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling)
- Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU

### Performance Characteristics

- **CPU Utilization**: Completely maxed out due to Rosetta 2 JIT translation overhead
- **Memory Usage**: ~8–12 GB RAM with DXMT vs ~16 GB with D3DMetal (50% reduction)
- **GPU Utilization**: 55-65% busy on M4 Pro, GPU-bound above ~1440p
- **Swap Pressure**: Significant unified memory pressure due to GPU VRAM sharing

### Thermal Behavior

- Expect **~90 °C** under sustained play on actively cooled machines
- Apple Silicon chips designed to operate up to 100-105 °C before hard throttling

---

## Quick Start Guide

### Prerequisites

- Apple Silicon (M-series) Mac
- macOS 15 (Sequoia) or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- CrossOver 26.3 (licensed, from codeweavers.com)
- Xcode CLT / Homebrew

### Using the Patcher.app

1. Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. **Create Patched Copy…** produces the patched CrossOver
3. **Automated Setup…** does the whole fresh install from the CrossOver selected on its main page
4. Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11**

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app
```text

---

## Technical Architecture Overview

### Core Components

#### 1. Rosetta 2 Bug Fixes

Two novel discoveries in `dlls/ntdll/unix/signal_x86_64.c`:
- **Bug 1**: Rosetta faults on multi-byte `0F 1F` NOPs → decode instruction length and increment RIP
- **Bug 2**: Rosetta mis-classifies privileged `mov rbx, cr3` → deliver `EXCEPTION_PRIV_INSTRUCTION`

#### 2. Anti-Cheat Port (from Linux dw-proton)

- **17 ntoskrnl.exe backports**: Guarded mutex primitives, process metadata, token & security, bug check callbacks, memory & thread tracking
- **`KiUser*Dispatcher` int3 spoof**: `kernel32.dll` int3 dispatcher spoof for tpshell workaround
- **`NtDelayExecution` via QPC timing**: ACE timing checks sensitive to sleep granularity

#### 3. Surgical Module Swap Architecture

Only 3 core modules are swapped:
| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### 4. Graphics Translation Pipeline

- **DXMT (`-force-d3d11`)**: DirectX 11 → Metal translation layer
- **GPTK4/D3DMetal**: Optional upgrade for separate D3DMetal backend
- **Backend Comparison**: DXMT wins due to thinner translation layer and GPTK4 synergy

### Architecture Flow

```text
Endfield.exe (Unity IL2CPP, 64-bit)
       │
       ▼
DXMT (D3D11 → Metal translation)
       │
       ▼
Metal Framework / Apple Silicon GPU
```bash

---

## Build Process

### Dependencies

| Component | Command |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |

### Build Commands

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```yaml

### Build Notes

- **No `cx-llvm` / `win32on64` needed** — Endfield is 64-bit only, builds with standard toolchain
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs)
- The patch set and what each patch does: [patches/README.md](../patches/README.md)

---

## Deployment & Installation

### 2. Deploy into CrossOver — scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

### 3. Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it via:
- CrossOver GUI → *Install Application into Bottle*
- Or command line: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_*.exe`

### 4. Run the game

Start the game from the Gryphline launcher, choosing **Launch with DirectX 11** from the dropdown next to Start.

---

## Graphics & Performance

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Performance | Mod Support | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ⭐ Best | ✅ Working | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | 🔶 Slower | ✅ Working | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | 🔶 OK | ✅ Working | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | `Cannot load DXIL conversion library` — white screen |

### Performance Notes

- On the reference M4 Pro the game runs well at default D3DMetal 3.0 with DX11; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for what changes on 16 GB Macs (memory is the limit, not the GPU), which settings to lower first, and how to spot the memory-pressure freeze.
- **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT rendering behavior.
- **DLSS under DXMT:** DXMT's `nvngx.dll` already implements DLSS upscaling through MetalFX Temporal. In 2026's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.
- **Why DXMT + `-force-d3d11` Wins:** 1. Thinner translation layer: DXMT maps D3D11 API calls almost 1:1 to Metal. 2. GPTK4 synergy: The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, which benefits DXMT's direct pipeline more than D3DMetal's internal pipeline. 3. Mod compatibility: EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation. 4. Stable frame pacing: No shader compilation stutter (unlike DXVK), and frame times are consistent. 5. Dramatically lower memory usage: DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines with headroom to spare.

---

## Troubleshooting

### Common Issues and Solutions

#### Black Screen Issues

- **White/blank screen**: The game shipped an update that reset its renderer to DirectX 12, which does not work under CrossOver 26.3. **Fix: run the game in DirectX 11** — start it with the launcher\'s **Launch with DirectX 11** (in the dropdown next to Start), or launch Unity with `-force-d3d11`. DirectX 11 uses the mature D3DMetal/DXMT path.
- **Vulkan mode**: The game\'s Vulkan renderer runs through MoltenVK. The patched app bundles a patched MoltenVK, so **Vulkan works out of the box** — the version notes below explain what older MoltenVK builds got wrong.
- **DXMT: enabling DLSS turns the scene black**: CrossOver 26.3\'s bundled DXMT 0.80 cannot retrieve textures stored through NGX\'s `SetVoidPointer` as D3D resource pointers. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX; see [stock and patched DXMT builds](technical.md#dlss-under-dxmt-stock-and-patched-builds).

#### Launcher Issues

- **Launcher opens and then immediately closes**: The launcher\'s **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on that GUI path. It\'s unrelated to the ACE fixes, and **no bottle setting fixes it** (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash). **It *does* stay up via the direct `wine --cx-app` path**: run `Launcher.exe` through it instead (command in [installation.md](installation.md#5-run-the-game); details in [15](project-information/15-launcher-qtwebengine-crash.md)). Starting the game directly with `scripts/launch-endfield.sh`, bypassing the launcher, is not a supported way to use FineWine; on recent game builds it can stop at a black window.

#### Graphics Issues

- **DXMT: enabling DLSS turns the scene black**: CrossOver 26.3\'s bundled DXMT 0.80 cannot retrieve textures stored through NGX\'s `SetVoidPointer` as D3D resource pointers. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX; see [stock and patched DXMT builds](technical.md#dlss-under-dxmt-stock-and-patched-builds). FineWine 1.2.3 alone does not replace DXMT with a fixed build.
- **White / blank screen (very common after a game update)**: The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can\'t compile the game\'s DXIL/SM6 shaders → `Cannot load DXIL conversion library`). **Fix: run the game in DirectX 11** — start it with the launcher\'s **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`. DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)). Do **not** try to fix this by overwriting CrossOver\'s `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**); those D3DMetal DLLs are only meant to be loaded through CrossOver\'s own backend mechanism. Background: [graphics-performance.md](graphics-performance.md).
- **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest**: A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)). The patched MoltenVK bundled by the Patcher fixes this; with an older/stock MoltenVK, play that area in DirectX 11.
- **Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK**: The game\'s Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor
