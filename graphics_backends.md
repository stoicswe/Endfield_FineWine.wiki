# Graphics Backends — Engineering Reference

> **Scope:** This document details the graphics translation architectures available for running Arknights: Endfield on Apple Silicon via CrossOver Wine. It covers backend selection, configuration, GPTK integration, and the rendering pipeline from DirectX/Vulkan to Metal.

---

## Table of Contents

- [Overview](#overview)
- [Backend Architecture Comparison](#backend-architecture-comparison)
- [D3DMetal (Apple Game Porting Toolkit)](#d3dmetal-apple-game-porting-toolkit)
- [DXMT (DirectX Metal Translation)](#dxmt-directx-metal-translation)
- [DXVK + MoltenVK](#dxvk--moltenvk)
- [wined3d (Software Fallback)](#wined3d-software-fallback)
- [Backend Selection & Configuration](#backend-selection--configuration)
- [GPTK4 Integration](#gptk4-integration)
- [Endfield-Specific Renderer Requirements](#endfield-specific-renderer-requirements)
- [Performance Characteristics](#performance-characteristics)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield is a **Unity 2021.3.34f5 IL2CPP** title with a heavily customized rendering system. It offers three rendering backends:

| Renderer | Status on CrossOver 26.3 | Translation Path |
|----------|--------------------------|------------------|
| **DirectX 11** | ✅ **Works** (recommended) | DX11 → D3DMetal / DXMT → Metal |
| **DirectX 12** | ❌ White screen | DX12 → vkd3d → Vulkan → MoltenVK → Metal |
| **Vulkan** | ⚠️ Experimental | Vulkan → MoltenVK → Metal |

**Critical Rule:** Endfield **must run in DirectX 11 mode** (`-force-d3d11`) for stable rendering. The game defaults to Vulkan/DX12, which fail under CrossOver 26.3.

---

## Backend Architecture Comparison

```mermaid
flowchart LR
    subgraph "DirectX 11 Path (Recommended)"
        DX11[DirectX 11] --> D3DMetal[D3DMetal<br/>(GPTK 3.0/4.0)]
        DX11 --> DXMT[DXMT v0.80+]
        D3DMetal --> Metal[Metal 3/4]
        DXMT --> Metal
    end
    
    subgraph "DirectX 12 Path (Broken)"
        DX12[DirectX 12] --> VKD3D[vkd3d 1.18]
        VKD3D --> Vulkan[Vulkan]
        Vulkan --> MoltenVK[MoltenVK]
        MoltenVK --> Metal
    end
    
    subgraph "Vulkan Path (Experimental)"
        VK[Vulkan] --> MoltenVK2[MoltenVK 1.4.2+]
        MoltenVK2 --> Metal
    end
    
    subgraph "Software Fallback"
        DX11_SW[DirectX 11] --> WineD3D[wined3d]
        WineD3D --> Vulkan_SW[Vulkan Renderer]
        Vulkan_SW --> MoltenVK_SW[MoltenVK]
        MoltenVK_SW --> Metal
    end
```html

| Backend | DirectX 11 | DirectX 12 | Vulkan | DLSS/MetalFX | MSync | Maturity |
|---------|------------|------------|--------|--------------|-------|----------|
| **D3DMetal** | ✅ Native | ✅ Native (GPTK4) | ❌ | ✅ | ✅ | Production |
| **DXMT** | ✅ Native | ❌ | ❌ | ✅ | ✅ | Production |
| **DXVK** | ✅ Via VK | ❌ | ✅ Native | ❌ | ✅ | Mature |
| **wined3d** | ✅ Software | ❌ | ✅ Software | ❌ | ❌ | Fallback only |

---

## D3DMetal (Apple Game Porting Toolkit)

### What It Is

Apple's **Game Porting Toolkit (GPTK)** provides `D3DMetal.framework` — a closed-source, high-performance translation layer that converts **Direct3D 11 and 12 directly to Metal**, bypassing Vulkan entirely.

### Versions

| GPTK Version | D3DMetal Version | Metal Version | DX12 Support | Release |
|--------------|------------------|---------------|--------------|---------|
| GPTK 3.0 | 3.0 | Metal 3 | ❌ | Bundled in CrossOver 26 |
| **GPTK 4.0** | **4.0** | **Metal 4** | ✅ | June 2026 (macOS 27+) |

### Key Characteristics

- **Direct translation:** DX11/DX12 → Metal (no intermediate Vulkan hop)
- **Best CPU efficiency** for DX11 titles (lower driver overhead than DXVK→MoltenVK)
- **DLSS via MetalFX:** Spoofs NVIDIA adapter (`vendorID=10de`) to enable NVIDIA Streamline/DLSS, backed by Apple's MetalFX upscaling/frame generation
- **HDR support:** GPTK4 adds HDR10/scRGB output paths
- **Closed source:** Cannot be debugged or modified; distributed as evaluation-only

### CrossOver Integration

CrossOver 26 bundles **D3DMetal 3.0** at:
```sql
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
├── D3DMetal.framework
└── libd3dshared.dylib
```sql

The `cxcompatdb.so` module (loaded by `ntdll.so` at process start) selects the backend per-process based on `CX_GRAPHICS_BACKEND`.

---

## DXMT (DirectX Metal Translation)

### What It Is

**DXMT** (`3Shain/dxmt`) is an **open-source**, CodeWeavers-funded Metal-based translation layer for **Direct3D 11 / 10**. It uses the `airconv` shader compiler (DXBC → LLVM IR / Apple AIR).

### Key Characteristics

| Property | Value |
|----------|-------|
| **Scope** | D3D11.1 feature level only (no D3D12) |
| **Shader Compiler** | `airconv` (DXBC → AIR) |
| **Latest Version** | v0.80 (2026-04-23) |
| **CrossOver 26 Version** | v0.72 |
| **DLSS/MetalFX** | Supported via `DXMT_ENABLE_NVEXT=1` |
| **License** | MIT |

### When to Use DXMT

- DirectX 11 titles where D3DMetal shows regressions
- Open-source debugging/tuning needs
- Titles that hit D3DMetal-specific bugs

### Limitations

- **No D3D12 support** (experimental `d3d12` directory exists but not shipping)
- Slightly higher CPU overhead than D3DMetal for some workloads
- Requires MoltenVK for any Vulkan workloads (not relevant for Endfield DX11)

---

## DXVK + MoltenVK

### Architecture

```text
DirectX 9/10/11 → DXVK (Vulkan) → MoltenVK (Metal) → GPU
DirectX 12      → vkd3d (Vulkan) → MoltenVK (Metal) → GPU
```text

### Components

| Component | Version (CrossOver 26) | Role |
|-----------|------------------------|------|
| **DXVK** | Built into Wine | D3D9/10/11 → Vulkan |
| **vkd3d** | 1.18 | D3D12 → Vulkan |
| **MoltenVK** | 1.2.10 (bundled) | Vulkan → Metal |
| **MoltenVK (upgraded)** | 1.4.2+ (via swap) | Fixes swapchain recreation bugs |

### Characteristics

- **Mature, broad compatibility** — largest test base in Wine/Proton ecosystem
- **Two translation hops** = higher CPU overhead than direct Metal paths
- **No DLSS/MetalFX** — NVIDIA extensions not exposed through this path
- **Vulkan 1.3+ support** in MoltenVK 1.4.2+ enables VK_EXT_swapchain_maintenance1 (fixes resize/recreation bugs)

### Endfield on DXVK

Endfield's Vulkan renderer **does not work reliably** on CrossOver 26.3's bundled MoltenVK 1.2.10 (black window after FPS change). Upgrading to MoltenVK 1.4.2+ makes Vulkan *experimentally* functional, but **DX11 via D3DMetal remains superior**.

---

## wined3d (Software Fallback)

The legacy WineD3D software rasterizer path, now with an experimental **Vulkan backend** (`wined3d_vulkan`). Not recommended for gaming — used only when all other backends fail.

```bash

# Forces wined3d (avoid unless debugging)

CX_GRAPHICS_BACKEND=wined3d
```bash

---

## Backend Selection & Configuration

### Per-Bottle Configuration (cxbottle.conf)

CrossOver stores graphics settings in the bottle's `cxbottle.conf` under `[EnvironmentVariables]`:

```ini
[EnvironmentVariables]
; Graphics backend: d3dmetal | dxmt | dxvk | wined3d (absent = Auto)
CX_GRAPHICS_BACKEND=d3dmetal

; DLSS/MetalFX for D3DMetal
D3DM_ENABLE_METALFX=1

; DLSS/MetalFX for DXMT
DXMT_ENABLE_NVEXT=1

; Mach semaphore synchronization (lower latency)
WINEMSYNC=1

; High DPI mode (192 DPI) — CAUSES WHITE SCREEN ON ENDFIELD
; CX_HIDPI=1
```bash

### Scripted Configuration

The [`create-bottle.sh`](../scripts/create-bottle.sh) script applies optimal settings:

```bash
./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle with:

# - Windows 11 64-bit

# - CX_GRAPHICS_BACKEND=d3dmetal

# - D3DM_ENABLE_METALFX=1

# - WINEMSYNC=1

```bash

### Runtime Override

```bash

# Override for a single launch

CX_GRAPHICS_BACKEND=dxmt \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Verification

Check active backend in logs:
```bash

# Look for this line in Wine debug output (+process channel)

set_graphics_backend using d3dmetal as the graphics backend
```bash

---

## GPTK4 Integration

### Why GPTK4?

| Feature | GPTK 3.0 (CrossOver 26) | GPTK 4.0 |
|---------|------------------------|----------|
| **Metal Version** | Metal 3 | **Metal 4** |
| **DX12 Support** | ❌ | ✅ |
| **Frame Generation** | ❌ | ✅ (MetalFX) |
| **HDR** | Limited | Full HDR10/scRGB |
| **Shader Compilation** | Standard | Improved DXIL/SM6 |

### Installation

> ⚠️ **GPTK is Apple evaluation-only software.** Download yourself; do not redistribute.

#### Method 1: Automated (Recommended)

```bash

# Mount GPTK4 DMG, then:

GPTK_DIR="/Volumes/<GPTK_VOLUME>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script:
1. Backs up existing `D3DMetal.framework` and `libd3dshared.dylib`
2. Copies GPTK4's `redist/lib/external/` into `lib64/apple_gptk/external/`
3. Re-seals the patched CrossOver bundle with ad-hoc signature

#### Method 2: Manual

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

#### Method 3: CXPatcher / Procyon (GUI)

1. Download [Procyon](https://github.com/italomandara/Procyon) (GPTK4 support moved from CXPatcher)
2. Drag `CrossOver_Endfield_Patch.app` into Procyon
3. Enable "Integrate D3DMetal (GPTK)" and select your GPTK4 `.dmg`
4. Apply — then run `swap-into-crossover.sh` on the result for anti-cheat patches

### Reverting GPTK4

```bash

# Restore stock D3DMetal 3.0

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### Compatibility Notes

| macOS Version | Recommended D3DMetal |
|---------------|---------------------|
| **macOS 27 (beta)** | GPTK 4.0b2+ |
| **macOS 26 (Sequoia)** | Bundled 3.0 (GPTK4 unsupported) |

---

## Endfield-Specific Renderer Requirements

### The DirectX 11 Mandate

Endfield **must** be launched with `-force-d3d11`:

```bash

# Via launcher (recommended)

# Gryphlink Launcher → Dropdown next to "Start" → "Launch with DirectX 11"

# Via command line

./scripts/launch-endfield.sh

# or manually:

wine Endfield.exe -force-d3d11
```text

### Why Not DX12/Vulkan?

| Path | Failure Mode |
|------|--------------|
| **DX12 → vkd3d** | `Cannot load DXIL conversion library` — game's DXIL/SM6 shaders fail to compile |
| **Vulkan → MoltenVK 1.2.10** | Black window after FPS change (swapchain bug) |
| **Vulkan → MoltenVK 1.4.2+** | Experimental; lower performance than DX11/D3DMetal |

### Game Updates Reset Renderer

Game patches frequently reset the renderer to Vulkan/DX12 → white screen returns.

**Fix:** Re-select "Launch with DirectX 11" in the launcher dropdown.

### Do NOT Overwrite Graphics DLLs

```bash

# ❌ WRONG — breaks unityplayer.dll init (error 1114)

cp /path/to/apple_gptk/d3d11.dll lib/wine/x86_64-windows/
cp /path/to/apple_gptk/d3d12.dll lib/wine/x86_64-windows/
cp /path/to/apple_gptk/dxgi.dll lib/wine/x86_64-windows/
```yaml

The `apple_gptk` DLLs are **only loaded through CrossOver's backend mechanism** (`cxcompatdb.so`). Dropping them in as defaults causes `unityplayer.dll` to fail with **Windows error 1114** ("missing or corrupt").

---

## Performance Characteristics

### Tested Configuration (M4 Pro, 24 GB, macOS 27.0)

| Setting | Value |
|---------|-------|
| **Backend** | D3DMetal 3.0 / 4.0b2 |
| **Renderer** | DirectX 11 (`-force-d3d11
