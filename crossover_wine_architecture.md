# Crossover Wine Architecture

## Overview

The `crossover_wine_architecture` page documents the technical architecture of how Endfield_FineWine patches CrossOver's Wine to run **Arknights: Endfield** on Apple Silicon macOS. This page covers the underlying Wine architecture, the surgical module-swap mechanism, dynamic linking corrections, and the build pipeline.

> **Related:** [Technical Architecture (Under The Hood)](technical.md) · [Building CrossOver Wine from Source](project-information/04-building-crossover-wine.md) · [Swapping Modules into CrossOver](project-information/05-swapping-into-crossover.md)

---

## 1. CrossOver's Wine on macOS: The Foundation

### 1.1 What Is CrossOver's Wine?

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions.

| Component | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |

> ⚠️ This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

### 1.2 `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina**. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang cannot build `--enable-win32on64`.

```bash

# Enable during configure

./configure --enable-win32on64

# Resulting loader binaries: wine32on64, wine32on64-preloader

```json

### 1.3 Apple Silicon: x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64).

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

> ⚠️ **Critical for the port:** The dw-proton int3 hack is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The DIY FOSS build produces exactly this (x86_64 under Rosetta 2), so the hack *will* compile in. A future native arm64 CrossOver would **not** contain it.

### 1.4 The arm64 Transition (Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds, intending to drop Rosetta 2 before Apple removes it with ~macOS 28 (2027). **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles and drops Intel Mac support entirely.

> The platform is trending toward native arm64 exactly where the int3 fix would vanish. **Pin to an x86_64 CrossOver base for now.**

---

## 2. Bundle Layout: The Files We Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables]
```bash

**Runtime environment:**
```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

**Bottles (prefixes)** live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

---

## 3. The Surgical Module Swap Architecture

### 3.1 Why Only Three Modules?

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), Endfield_FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.2 What Each Patched Module Contains

#### `ntdll.so` — The Rosetta Signal Fixes + Timing

This module carries the **two novel Rosetta 2 bug fixes** plus the QPC timing patch:

**Fix 1: Multi-byte NOP (`0F 1F`) skip**
VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault. The fix decodes the instruction length and increments `RIP` past it.

**Fix 2: Privileged instruction (`mov reg, cr3`) classification**
ACE's kernel driver reads the `CR3` control register as an anti-VM probe. On Linux this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2 it arrives as an *invalid opcode* fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. The fix inspects the faulting opcode and delivers the correct exception code.

**QPC Timing:** `NtDelayExecution` reimplemented using high-resolution `QueryPerformanceCounter` spin loops.

#### `kernel32.dll` — The int3 Dispatcher Spoof

tpshell (VMProtect/TenProtect) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub.

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
{ FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```javascript

#### `ntoskrnl.exe` — 17 Kernel Backports

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Backported implementations include:

- `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`
- `PsGetThreadProcess`, `PsGetProcessImageFileName`
- `SeLocateProcessImageName`, `PsReferencePrimaryToken`
- `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`
- `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`
- `PsGetContextThread`, `KeCapturePersistentThreadState`

---

## 4. The `LC_RPATH` / `cxcompatdb.so` Dependency

### 4.1 The Problem

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

### 4.2 The Fix

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

**Verification:** After the fix, every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, and the game renders.

### 4.3 Why This Matters

This is a subtle but critical detail. The rpath injection ensures that:

1. `cxcompatdb.so` loads correctly at process startup
2. The bottle's `CX_GRAPHICS_BACKEND` setting takes effect
3. D3DMetal/DXMT initializes properly instead of silently falling back to wined3d

---

## 5. Graphics Translation Pipeline

### 5.1 Backend Selection

CrossOver selects the graphics backend **per process** from the bottle's `CX_GRAPHICS_BACKEND` setting, applied by `cxcompatdb.so`:

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | Recommended. 120fps max settings with GPTK4 |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | 🔶 Slower | Works but lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation stutter |
| **DirectX 12** | N/A | ❌ Broken | N/A | `Cannot load DXIL conversion library` |

### 5.2 The `cxbottle.conf` Keys

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND = d3dmetal      # or dxmt, dxvk, wined3d
D3DM_ENABLE_METALFX = 1            # DLSS (D3DMetal)
DXMT_ENABLE_NVEXT = 1              # DLSS (DXMT)
WINEMSYNC = 1                      # MSync
```json

### 5.3 Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy:** Metal shader compilation and resource management improvements
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper chains correctly
4. **Stable frame pacing:** No shader compilation stutter
5. **Dramatically lower memory usage:** ~8–12 GB RAM vs D3DMetal's ~16 GB (~50% reduction)

---

## 6. The Build Pipeline

### 6.1 Build Steps

```bash

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```python

### 6.2 Key Build Characteristics

- **64-bit-only build** — Endfield is 64-bit only, so no `cx-llvm` / `win32on64` needed
- **Standard toolchain** — Apple/Homebrew clang + `mingw-w64`, sidestepping the unavailable patched CrossOver clang
- **Minimal build** — No bundled fonts/TLS/graphics libs; only 3 core modules are swapped into CrossOver
- **x86_64 under Rosetta** — The `#ifdef __x86_64__` int3 hack compiles in

### 6.3 Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from codeweavers.com |
| **Xcode CLT / Homebrew** | `xcode-select --install` · brew.sh |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

---

## 7. The Swap & Deployment Process

### 7.1 Scripted Deployment

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Optionally replaces D3DMetal with GPTK4's version (if `GPTK_DIR` is set)
4. Adds the `LC_RPATH` to `ntdll.so`
5. Re-seals the whole bundle with an ad-hoc signature
6. Verifies the bundle before moving it into place

### 7.2 Manual Deployment

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"
