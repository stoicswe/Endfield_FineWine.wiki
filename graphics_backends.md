# Graphics Backends — Engineering Reference

> **Part of the Endfield_FineWine Engineering Reference.** This document provides a comprehensive technical overview of the graphics translation backends available in CrossOver for running Arknights: Endfield on Apple Silicon, their architecture, performance characteristics, and configuration.

---

## Table of Contents

- [Overview](#overview)
- [Backend Architecture](#backend-architecture)
- [Available Backends](#available-backends)
- [Backend Selection & Configuration](#backend-selection--configuration)
- [GPTK / D3DMetal Integration](#gptk--d3dmetal-integration)
- [DXMT Deep Dive](#dxmt-deep-dive)
- [DXVK + MoltenVK Path](#dxvk--moltenvk-path)
- [Performance Comparison](#performance-comparison)
- [DLSS / Upscaling Support](#dlss--upscaling-support)
- [Troubleshooting](#troubleshooting)
- [Related Documentation](#related-documentation)

---

## Overview

Arknights: Endfield is a **Unity 2021.3.34f5 (IL2CPP)** game that offers three rendering backends on Windows:

| Renderer | Windows API | Status on macOS (CrossOver 26.3) |
|---|---|---|
| **DirectX 11** | D3D11 | ✅ **Recommended** — via DXMT or D3DMetal |
| **DirectX 12** | D3D12 | ❌ Broken — `vkd3d` cannot compile game's DXIL/SM6 shaders |
| **Vulkan** | Vulkan 1.2+ | ✅ Works — via MoltenVK (patched) |

CrossOver translates these Windows graphics APIs to Apple's **Metal** framework through several backend implementations. The choice of backend significantly impacts performance, memory usage, feature support (DLSS, mods), and stability.

> **Key Principle:** The game **must run in DirectX 11 mode** (`-force-d3d11`) for the best experience on macOS. The CrossOver backend setting (`CX_GRAPHICS_BACKEND`) controls *how* D3D11 is translated to Metal, not *whether* the game uses D3D11.

---

## Backend Architecture

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ENDFIELD.EXE (Unity IL2CPP)                          │
│                              │                                              │
│                    ┌─────────┴─────────┐                                    │
│                    ▼                   ▼                                    │
│            DirectX 11              Vulkan                                   │
│            (-force-d3d11)          (-force-vulkan)                          │
│                    │                   │                                    │
│         ┌──────────┴──────────┐       │                                    │
│         ▼                     ▼       ▼                                    │
│   ┌─────────┐           ┌─────────┐ ┌─────────┐                           │
│   │  DXMT   │           │D3DMetal │ │ DXVK    │                           │
│   │(D3D11→  │           │(D3D11/12│ │(D3D11→  │                           │
│   │ Metal)  │           │ →Metal) │ │ Vulkan) │                           │
│   └────┬────┘           └────┬────┘ └────┬────┘                           │
│        │                     │            │                                │
│        ▼                     ▼            ▼                                │
│   ┌─────────────────────────────────────────────────┐                      │
│   │              Apple Metal Framework              │                      │
│   │              (Metal 3 / Metal 4)                │                      │
│   └─────────────────────────────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────────────────┘
```json

### How Backend Selection Works

CrossOver uses **`cxcompatdb.so`** (loaded by `ntdll.so` at process startup) to intercept D3D11/D3D12/Vulkan API calls and route them to the selected backend. This happens **per-process**, not globally.

The backend is configured via the bottle's `cxbottle.conf`:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = "dxmt"        # or "d3dmetal", "dxvk", "wined3d"
DXMT_ENABLE_NVEXT = "1"             # Enable DLSS via MetalFX on DXMT
D3DM_ENABLE_METALFX = "1"           # Enable DLSS via MetalFX on D3DMetal
WINEMSYNC = "1"                     # Mach semaphore sync (recommended)
```html

> **Critical:** The `ntdll.so` module **must have the correct `LC_RPATH`** (`@loader_path/../../../lib64`) to load `cxcompatdb.so` and its dependencies (`libgnutls.30.dylib`, etc.). Without this, the backend falls back to `wined3d` (Vulkan) silently. See [13-working-solution.md](13-working-solution.md#the-2026-07-16-regression-ntdllso-rpath--cxcompatdb--no-d3dmetal-solved).

---

## Available Backends

### 1. DXMT (DirectX 11 → Metal) — **RECOMMENDED**

| Property | Value |
|---|---|
| **Source** | [3Shain/dxmt](https://github.com/3Shain/dxmt) (CodeWeavers-funded, open source) |
| **Version in CrossOver 26.3** | 0.80 (bundled) |
| **API Coverage** | D3D11.1 feature level, D3D10/10.1 |
| **Shader Translation** | `airconv`: DXBC → LLVM IR → Apple AIR → Metal |
| **DLSS Support** | Via MetalFX Temporal (requires NGX fix — see [DLSS section](#dlss--upscaling-support)) |
| **Memory Usage** | ~8–12 GB (50% less than D3DMetal) |
| **Mod Support (EFMI/3DMigoto)** | ✅ Full — `proxy_d3d11` chains correctly |
| **Frame Pacing** | Stable, minimal shader compilation stutter |

**Why DXMT wins:**
- **Thinner translation layer** — near 1:1 D3D11→Metal mapping
- **No Vulkan hop** — avoids DXVK→MoltenVK double translation
- **GPTK4 synergy** — Metal 4 shader compiler improvements benefit DXMT directly
- **Dramatically lower RAM** — critical for 16 GB machines

### 2. D3DMetal / GPTK (DirectX 11/12 → Metal)

| Property | Value |
|---|---|
| **Source** | Apple Game Porting Toolkit (closed source) |
| **Version in CrossOver 26.3** | D3DMetal 3.0 (GPTK 3.0) |
| **GPTK4 Version** | D3DMetal 4.0 (Metal 4, DX12→Metal 4, MetalFX frame-gen) — **optional install** |
| **Architecture** | Thin shim (`~114 KB d3d11.dll`) → `D3DMetal.framework` |
| **DLSS Support** | ✅ Native MetalFX integration |
| **Memory Usage** | ~16 GB (higher due to framework overhead) |
| **Mod Support** | ⚠️ Limited — shim architecture complicates hooking |
| **DX12 Support** | ✅ Only backend with native DX12→Metal (but Endfield's DX12 fails on `vkd3d`) |

**D3DMetal Shim Details:**
```text
CrossOver/lib64/apple_gptk/wine/x86_64-windows/d3d11.dll  (114 KB forwarder)
        │
        ▼
D3DMetal.framework (134 MB) — does the actual D3D11→Metal translation
```text

### 3. DXVK + MoltenVK (DirectX 11 → Vulkan → Metal)

| Property | Value |
|---|---|
| **DXVK** | D3D9/10/11 → Vulkan translation |
| **MoltenVK** | Vulkan → Metal translation (bundled by CrossOver) |
| **Version in CrossOver 26.3** | MoltenVK 1.2.10 (has swapchain bug) |
| **Patched MoltenVK** | 1.4.2+ (fixes black screen on swapchain recreation) — bundled in FineWine Patcher |
| **DLSS Support** | ❌ Not available |
| **Upscaling** | TAAU, AMD FSR3 only |
| **Mod Support** | ❌ EFMI injection fails |
| **Performance** | Heavy shader compilation stutter, extra translation hop |

### 4. WineD3D (Software / Vulkan Fallback)

| Property | Value |
|---|---|
| **Implementation** | Wine's built-in D3D11→OpenGL/Vulkan |
| **Performance** | Poor — not hardware-accelerated on macOS |
| **Use Case** | Debugging only |

---

## Backend Selection & Configuration

### Via CrossOver GUI

1. Open **CrossOver_Endfield_Patch.app**
2. Select bottle **"Arknights Endfield"**
3. Click **Advanced Settings** → **Graphics**
4. Choose backend: **DXMT** (recommended), **D3DMetal**, **DXVK**, or **Auto**
5. Enable **MSync** (Mach synchronization)
6. For DLSS: enable **DLSS (MetalFX)** on D3DMetal, or **DXMT_ENABLE_NVEXT=1** on DXMT

### Via `create-bottle.sh` (Scripted)

```bash

# Create bottle with DXMT backend, MSync, DLSS via MetalFX

./scripts/create-bottle.sh

# Override backend for existing bottle

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Disable MSync if launcher crashes

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```text

### Via `cxbottle.conf` (Manual)

```ini

# ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

[EnvironmentVariables]
CX_GRAPHICS_BACKEND = "dxmt"
DXMT_ENABLE_NVEXT = "1"
WINEMSYNC = "1"
ROSETTA_ADVERTISE_AVX = "1"   # Set by CrossOver's wine wrapper automatically
```bash

### Launch Flags (Required)

The game **must** be launched with `-force-d3d11` to use the DirectX 11 path:

```bash

# Via launch script (recommended)

./scripts/launch-endfield.sh

# Or directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** The Gryphline launcher's **"Launch with DirectX 11"** dropdown button passes this flag automatically. The plain "Start" button uses the game's default renderer (Vulkan/DX12).

---

## GPTK / D3DMetal Integration

### What is GPTK?

Apple's **Game Porting Toolkit (GPTK)** provides the `D3DMetal.framework` — a closed-source DirectX 11/12 → Metal translation layer. CrossOver bundles a version of D3DMetal; GPTK4 upgrades it.

| CrossOver Version | Bundled D3DMetal | GPTK Version |
|---|---|---|
| 26.2 / 26.3 | 3.0 | GPTK 3.0 |
| 27+ (future) | 4.0+ | GPTK 4.0+ |

### Installing GPTK4 (Optional, macOS 27+ Only)

> **GPTK4 is NOT required for DXMT.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only upgrades the separate D3DMetal backend path.

**Prerequisites:**
- macOS 27 (beta) or later
- Apple Developer account (free tier works)
- CrossOver 26.3+ patched with FineWine modules

**Steps:**

1. **Download GPTK4** from [Apple Developer Downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) → "Evaluation environment for Windows games 4.x"
2. **Mount the DMG** (appears under `/Volumes/`)
3. **Apply to patched CrossOver:**

```bash

# Scripted (recommended) — point at the DMG's redist/lib/external

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or copy locally for repeat builds

mkdir -p ~/Downloads/GPTK_4/redist/lib/external
ditto --noextattr --noqtn "/Volumes/<GPTK volume>/redist/lib/external/" ~/Downloads/GPTK_4/redist/lib/external/
./scripts/swap-into-crossover.sh  # picks up ~/Downloads/GPTK_4 by default
```html

**What the script does:**
- Replaces `CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/`:
  - `D3DMetal.framework` → GPTK4 version
  - `libd3dshared.dylib` → GPTK4 version
- Preserves Apple's signatures on the framework
- Re-seals the outer bundle with ad-hoc signature
- Keeps FineWine's patched `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` intact

**Manual equivalent:**
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<GPTK volume>"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd -
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

### CXPatcher / Procyon Alternative

[CXPatcher](https://github.com/italomandara/CXPatcher) / [Procyon](https://github.com/italomandara/Procyon) can automate GPTK integration:
1. Drag `CrossOver.app` into CXPatcher/Procyon
2. Enable "Integrate D3DMetal (GPTK)"
3. Point at your GPTK4 DMG
4. **Then** run `./scripts/swap-into-crossover.sh` on the output to add FineWine's anti-cheat modules

---

## DXMT Deep Dive

### Architecture

DXMT (`DirectX 11 to Metal Translator`) is a **user-space D3D11 implementation** that translates API calls directly to Metal. It runs entirely within the Wine process — no separate framework.

```python
Game (D3D11 calls)
       │
       ▼
DXMT d3d11.dll (4.7 MB, full implementation)
       │
       ├── Shader Compiler: airconv (DXBC → LLVM IR → AIR → Metal)
       ├── Resource Management: MTLBuffer, MTLTexture, MTLHeap
       ├── Pipeline State: MTLRenderPipelineState, MTLComputePipelineState
       └── Command Encoding: MTLRenderCommandEncoder, MTLComputeCommandEncoder
       │
       ▼
Metal Framework / Apple GPU
```python

### Key Files in CrossOver

| File | Size | Purpose |
|---|---|---|
| `lib/dxmt/x86_64-windows/d3d11.dll` | 4.
