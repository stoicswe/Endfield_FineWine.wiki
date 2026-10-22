# Endfield_FineWine — Arknights: Endfield on Apple Silicon

## Overview and Purpose

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched CrossOver Wine environment. This project addresses the fundamental incompatibility that prevented the game from launching on macOS, specifically the anti-cheat system and graphics translation challenges.

### Project Mission

- **Primary Goal**: Enable Arknights: Endfield to run on Apple Silicon Macs
- **Scope**: Compatibility work (similar to Valve's Proton on Linux) - no in-game advantages, no modified game logic, no DRM circumvention
- **Target Platform**: Apple Silicon (M-series) Macs with macOS 15+ and Rosetta 2

### Key Technical Challenges Solved

1. **VMProtect/TenProtect Anti-Tamper**: Fixed Rosetta 2's rejection of multi-byte NOP instructions
2. **ACE Anti-Cheat**: Ported dw-proton patches to CrossOver's Wine 11.0
3. **Graphics Translation**: Optimized DX11/Vulkan to Apple's D3DMetal pipeline
4. **System Compatibility**: Addressed macOS-specific Wine behavior differences

## Technical Architecture

### Core Components

#### 1. Rosetta 2 Bug Fixes

**Problem**: VMProtect's multi-byte `0F 1F` NOPs caused illegal instruction faults under Rosetta 2

**Solution**: Enhanced `segv_handler` in `dlls/ntdll/unix/signal_x86_64.c` to decode and skip these NOPs

**Impact**: Allows VMProtect to execute smoothly without crashing

#### 2. Anti-Cheat Port (from dw-proton)

**17 ntoskrnl.exe Kernel Backports**:
- Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- Process metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- Security: `PsReferencePrimaryToken`, `SeLocateProcessImageName`
- Memory tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`
- Thread tracking: `PsGetContextThread`, `KeCapturePersistentThreadState`

**Additional Patches**:
- `KiUser*Dispatcher` int3 spoof in `kernel32.dll`
- QPC timing loops in `ntdll.so` for ACE timing checks

#### 3. Surgical Module Swap Architecture

**Strategy**: Minimal 64-bit-only Wine build with surgical replacement of only 3 core modules:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | KiUser*Dispatcher int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### Graphics Translation Pipeline

#### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with NGX fix |

#### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT: Stock and Patched Builds

DXMT's `nvngx.dll` implements DLSS upscaling through MetalFX Temporal. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug:

**Problem**: The game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail.

**Solution**: The fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) preserves the original pointer.

## Installation and Setup

### System Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Quick Start with Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on the main page: it creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app and starts the installer.

### Manual Build and Installation

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# GPTK4 is optional for DXMT; it upgrades the separate D3DMetal backend

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note above.

```text

## Performance Optimization

### Hardware Specs & Real-World Performance

**Tested on:** Apple **M4 Pro** (MacBook Pro, 12-core CPU: 8P + 4E), **24 GB Unified Memory**, macOS 27.0, CrossOver 26.2.0 / 26.3.0.

#### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom; D3DMetal or DXMT — **cap 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — see below | — |

#### ⚠️ MacBook Air — OFF LIMITS

MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

#### Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game\'s main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

#### Tips to Improve Performance

- Close browsers, Discord, and other heavy background apps before launching.
- Use `-force-d3d11` launch flag (or select "Launch with DirectX 11" in the Gryphline launcher). Vulkan is also supported.
- Set in-game resolution to **1080p** or use the **70–80% render scale** slider to reduce GPU memory pressure if you experience VRAM-induced stutters.
- Enable **MSync** in the CrossOver bottle settings (already configured by `create-bottle.sh`).

## Troubleshooting

### Common Failures and Solutions

#### White / Blank Screen (Very Common After a Game Update)

**Problem**: The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can\'t compile the game\'s DXIL/SM6 shaders → `Cannot load DXIL conversion library`). **Fix: run the game in DirectX 11** — start it with the launcher\'s **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`. DirectX 11 uses the mature D3DMetal/DXMT path. **Vulkan also works** through the patched MoltenVK the Patcher bundles ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)). Do **not** try to fix this by overwriting CrossOver\'s `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**); those D3DMetal DLLs are only meant to be loaded through CrossOver\'s own backend mechanism. Background: [graphics-performance.md](graphics-performance.md).

#### DXMT: Enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Problem**: CrossOver 26.3\'s bundled DXMT 0.80 cannot retrieve textures stored through NGX\'s `SetVoidPointer` as D3D resource pointers. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX; see [stock and patched DXMT builds](technical.md#dlss-under-dxmt-stock-and-patched-builds). FineWine 1.2.3 alone does not replace DXMT with a fixed build.

#### Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK

**Problem**: The game\'s Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor data. **Fix (manual):** quit the game, delete the cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile (same cold-cache behaviour as the shader warm-up). Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

## Modding and Compatibility

### XXMI Launcher / EFMI Mod Loading Research

**Status of this sub-package:** research only. **No source-code changes have been made or are planned yet.** The base game is already known to work: it launches, passes ACE, and renders through D3DMetal inside the bottle `Arknights Endfield` using the patched app `/Applications/CrossOver_Endfield_Patch.app` (CrossOver 26.2 base, Wine 11.0).

This folder answers two questions:

1. **Does dwproton (or anything else upstream) already have patches for XXMI / EFMI / 3DMigoto mod injection?** → No. See [04-dwproton-and-related-patches.md](04-dwproton-and-related-patches.md).
2. **How does the mod manager actually load mods, and what would we need to change in our CrossOver context?** → See [01](01-xxmi-efmi-mod-loading.md), [02](02-wine-dll-loading-and-mod-dlls.md), [03](03-crossover-backend-landscape.md) and [06](06-experiment-plan.md).

### Mod Injection Architecture

#### Load Ordering and Chaining

**Answer to the question:** *"the mod platform\'s `d3d11.dll` gets swapped in; since we also need CrossOver\'s D3D→Metal mapping, is there a way to force the ordering so the mod\'s interception is always in front of, and CrossOver\'s mapping always after, the mod?"*

**Short answer: yes — and no Wine patch is required.** The ordering lever already exists *inside 3DMigoto* (`[System] proxy_d3d11`, the chain-load option), and it is the only mechanism that reliably expresses "mod first, CrossOver mapping second". A global "load order" knob does not, and cannot, do this job — the reasons are below, verified against Wine 11.0's loader source and 3DMigoto's source.

### How 3DMigoto Resolves Its "Original"

`InitD311()` (`DirectX11/D3D11Wrapper.cpp`) — the chain-resolution code, abridged:

```c
if (G->CHAIN_DLL_PATH[0])           /* ← [System] proxy_d3d11 was set */
{
    LogInfo("Proxy loading active, Forcing load_library_redirect=0\n");
    G->load_library_redirect = 0;

    /* resolve relative to 3DMigoto\'s own directory first, then as given */
    ... GetModuleFileName(migoto_handle, sysDir, ...); wcscat(sysDir, G->CHAIN_DLL_PATH);
    hD3D11 = LoadLibrary(sysDir);
    if (!hD3D11) hD3D11 = LoadLibrary(G->CHAIN_DLL_PATH);
}
else
{
    /* We\'ll look for this in DLLMainHook to avoid callback to self.
       We need the system d3d11 in order to find the original proc addresses. */
    hD3D11 = LoadLibraryEx(L"original_d3d11.dll", NULL, 0);   /* sentinel name */
    if (hD3D11 == NULL)
    {
        LoadLibraryEx(L"SUPPRESS_3DMIGOTO_REDIRECT", NULL, 0);
        ret = GetSystemDirectoryW(libPath, ...);
        wcscat_s(libPath, ..., L"\\\\d3d11.dll");
        hD3D11 = LoadLibraryEx(libPath, NULL, 0);            /* ← full path */
    }
}
```text

and the sentinel is translated by 3DMigoto\'s own
