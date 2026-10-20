# CrossOver Wine Architecture

> **Engineering Reference** · Endfield_FineWiki
>
> This document describes the architectural foundation of **Endfield_FineWine**: how Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine build. It covers the Wine fork, the Rosetta 2 translation layer, the surgical module-swap deployment, the anti-cheat patch ports, and the graphics translation pipeline.
>
> **Status:** ✅ Working — verified on Apple M4 Pro (macOS 27.0, CrossOver 26.3), M3 (macOS 26.5), and base M4 with 16 GB RAM.
>
> **Audience:** Engineers, packagers, and advanced users who need to understand *how* the compatibility layer works, not just *how to use it*. For step-by-step setup, see [installation.md](../installation.md). For the full technical deep dive, see [technical.md](../technical.md).

---

## 1. Overview

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

Endfield_FineWine solves this by combining:

- Two novel **Rosetta 2 signal-handling fixes** in Wine's x86_64 Unix signal handler
- A port of the Linux **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing)
- A **surgical module swap** — only three Wine modules are replaced inside a copy of CrossOver
- Dynamic linker `LC_RPATH` corrections so D3DMetal initializes correctly
- Graphics backend selection (DXMT / D3DMetal) tuned for Apple Silicon

```mermaid
flowchart TD
    Game["Endfield.exe<br/>Unity IL2CPP, 64-bit"] --> Armor["Protector Armor<br/>VMProtect / TenProtect"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1:<br/>Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat<br/>ACE-BASE.sys"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2:<br/>EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll<br/>int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe<br/>17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so<br/>NtDelayExecution QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT<br/>D3D11 → Metal"]
    Unity -->|DirectX 12 / Vulkan| D3DMetal["D3DMetal<br/>DirectX → Metal"]
    DXMT --> Metal["Apple Silicon GPU<br/>Metal 3 / 4"]
    D3DMetal --> Metal
```html

---

## 2. Core Architecture Components

### 2.1 CrossOver Wine Fork

CrossOver (CodeWeavers) is a commercial Wine distribution built on a **fork of upstream Wine**, still governed by **LGPL-2.1** for the Wine portions. Key characteristics:

| Property | Value |
|---|---|
| **Wine base** | Wine 11.0 (CrossOver 26.3) |
| **Architecture** | x86_64 under Rosetta 2 on Apple Silicon |
| **32-bit support** | `win32on64` (macOS-specific; retired in CrossOver 27) |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) |
| **Graphics** | D3DMetal, DXMT, DXVK+MoltenVK |
| **Synchronization** | MSync (kqueue / Mach semaphores) |

> ⚠️ **Strategic note:** CrossOver is transitioning toward **native arm64** builds (dropping Rosetta 2 ahead of ~macOS 28). The dw-proton int3 dispatcher spoof is `#ifdef __x86_64__`-guarded, so it only compiles into an x86_64 Wine. Endfield_FineWine targets the current x86_64-under-Rosetta base.

### 2.2 Rosetta 2 Translation Layer

On Apple Silicon, the entire 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64):

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ Graphics:  D3DMetal / DXMT / DXVK+MoltenVK → Metal
                     └─ Sync:      MSync (kqueue / Mach semaphores)
```json

Rosetta 2 introduces two bugs that Endfield_FineWine fixes in `dlls/ntdll/unix/signal_x86_64.c`:

| Bug | Symptom | Fix |
|---|---|---|
| **Multi-byte NOP fault** | Rosetta raises `EXC_BAD_INSTRUCTION` on `0F 1F` NOPs emitted pervasively by VMProtect | Decode instruction length and advance `RIP` past the NOP |
| **Privileged instruction mis-classification** | `mov rbx, cr3` generates invalid-opcode instead of `#GP`; ACE receives wrong exception code and aborts with "driver error 13" | Deliver `EXCEPTION_PRIV_INSTRUCTION` via `is_privileged_instr()` |

### 2.3 Graphics Backend Landscape

CrossOver 26.x ships four `d3d11.dll` implementations inside the bundle:

| # | Path | Size | Implementation |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | ~425 KB | Wine **wined3d** (stock) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | ~114 KB | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | ~4.7 MB | **DXMT** — full native D3D11→Metal implementation (3Shain/dxmt) |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | ~3.1 MB | **DXVK** — D3D11→Vulkan→MoltenVK |

The backend is selected **per process** by `lib/wine/x86_64-unix/cxcompatdb.so`, which our patched `ntdll.so` dlopens at startup. The bottle's `CX_GRAPHICS_BACKEND` key (`cxbottle.conf`) controls this.

> **Recommended for Endfield:** `DXMT` + `-force-d3d11`. DXMT maps D3D11 API calls almost 1:1 to Metal, uses ~8–12 GB RAM (vs ~16 GB for D3DMetal), and achieves ~120 FPS on Max settings on M4 Pro.

### 2.4 Bundle Layout

```json
CrossOver_Endfield_Patch.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/              ← CX_ROOT
            ├── bin/                ← wineloader, wine64, wineserver, ...
            ├── lib/wine/           ← 32-bit-side PE + .so libraries
            ├── lib64/wine/         ← 64-bit-side PE + .so libraries
            │   └── apple_gpt/      ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf  ← [Bottle Defaults] / [EnvironmentVariables]
```bash

Runtime environment:
```bash
CX_ROOT      = /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```text

---

## 3. The FineWine Patch Architecture

Instead of replacing the entire CrossOver application, Endfield_FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a copy of CrossOver. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.1 Swapped Modules

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### 3.2 Patch Provenance

| Patch Set | Origin | License |
|---|---|---|
| `stage1-macos/` | Endfield_FineWine (novel Rosetta 2 fixes) | LGPL-2.1-or-later |
| `stage2-dwproton/` | dw-proton / Dawn Winery | Upstream authors' rights |
| `ace-core/` | mary-ext/crossover-wine-endfield (ACE-CORE regression fixes) | Upstream authors' rights |

See [patches/README.md](../patches/README.md) for the full inventory and licensing details.

### 3.3 The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the **calling binary** (`ntdll.so`). Because the minimal FineWine build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** The deployment scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures D3DMetal initializes correctly and the bottle's graphics backend is applied per-process.

---

## 4. Build Architecture

### 4.1 Build Target

Endfield is **64-bit only** (`Endfield.exe` loads at `0x140000000`, all game DLLs at 64-bit addresses). Therefore the project builds a **64-bit-only Wine** with the standard toolchain — no `cx-llvm` / `win32on64` custom compiler required.

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3, licensed (the swapped modules must match the Wine 11.0 ABI) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `brew.sh` (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; ~10–60 min build |

### 4.2 Build Pipeline

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps       # bison, mingw-w64, meson, pkg-config, ...

# 2. Fetch CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64-bit-only, under arch -x86_64 / Rosetta host)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build      # make -j
```python

Or run the full pipeline in one shot:
```bash
./scripts/build-wine.sh all
```python

### 4.3 Build Output

The build produces a minimal Wine tree under `build/wine-build64/` containing only the modules needed for the swap:
- `dlls/ntdll/ntdll.so`
- `dlls/kernel32/x86_64-windows/kernel32.dll`
- `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe`

No bundled fonts, TLS, or graphics libraries — CrossOver already provides everything else.

---

## 5. Deployment Architecture

### 5.1 Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This performs the following steps:

1. **Copies** `/Applications/CrossOver.app` into a staging folder (original stays intact)
2. **Swaps** the 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`
3. **Adds** the `LC_RPATH` entry to `ntdll.so` for `cxcompatdb.so` / `libgnutls`
4. **Re-seals** the bundle with an ad-hoc signature (`codesign --force --sign - --
