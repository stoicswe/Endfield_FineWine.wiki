# CrossOver Wine Architecture — Endfield_FineWine Engineering Reference

> **Section:** Engineering Reference  
> **Status:** ✅ Current as of CrossOver 26.3 / Wine 11.0 / macOS 27.0  
> **Related:** [Technical Architecture](technical.md) · [Installation](installation.md) · [Graphics & Performance](graphics-performance.md) · [Troubleshooting](troubleshooting.md)

---

## 1. Overview

This page documents the **CrossOver Wine architecture on Apple Silicon** and how **Endfield_FineWine** modifies it to run Arknights: Endfield. It is the engineering reference for understanding *why* the patches exist and *how* they integrate with CrossOver's bundle structure.

**Key architectural facts:**

- CrossOver on Apple Silicon runs an **x86_64 Wine** translated by **Rosetta 2** (not native arm64)
- The game uses **VMProtect/TenProtect** ("tpshell") armor that triggers Rosetta 2 exception-handling bugs
- **ACE anti-cheat** requires kernel-function backports and privileged-instruction handling
- Graphics run through **D3DMetal** (DirectX → Metal) with a surgical `LC_RPATH` fix

---

## 2. CrossOver Wine Architecture on macOS

### 2.1 Bundle Layout

CrossOver is a modified Wine distribution with a specific macOS bundle structure:

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                    ← CX_ROOT (runtime environment)
            ├── bin/                       # Wine binaries (wine, wine64, wineserver)
            │   ├── wine                   # Perl wrapper (sets WINEDEBUG, CX_LOG)
            │   ├── wine64                 # 64-bit Wine loader
            │   ├── wine64-preloader       # 64-bit preloader
            │   ├── wineserver             # Per-prefix daemon
            │   └── wineloader
            ├── lib/wine/                  # 32-bit PE + .so libraries
            ├── lib64/wine/                # 64-bit PE + .so libraries
            │   └── apple_gpt/             # GPTK/D3DMetal payload (CXPatcher target)
            ├── lib64/libMoltenVK.dylib    # Vulkan-on-Metal layer
            └── etc/CrossOver.conf        # Bottle defaults, environment variables
```bash

**Runtime environment variables** (set by CrossOver wrapper):
```bash
CX_ROOT=/Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH+=.../SharedSupport/CrossOver/bin
WINESERVER=$CX_ROOT/bin/wineserver
WINELOADER=$CX_ROOT/bin/wineloader
DYLD_LIBRARY_PATH=$CX_ROOT/lib64
```bash

### 2.2 The `win32on64` Scheme

Apple removed 32-bit support in macOS 10.15 (Catalina). CrossOver's solution is **`win32on64`**:

- Runs 32-bit x86 Windows code inside a **single 64-bit macOS process**
- Uses the i386 LDT (Local Descriptor Table) / `i386_set_ldt` kernel feature
- Requires a **custom-patched Clang/LLVM** that emits thunk code for 32/64-bit boundary marshaling
- Stock upstream LLVM/Clang **cannot** build `--enable-win32on64`

**Apple Silicon implication:** On M-series Macs, CrossOver Wine is an **x86_64 build** translated by Rosetta 2. The `win32on64` 32-bit guest code is x86-emulated on top of that.

### 2.3 Graphics Stack

CrossOver 26.x provides three D3D11 backends:

| Backend | Location | Implementation | Size |
|---------|----------|----------------|------|
| **wined3d** | `lib/wine/x86_64-windows/d3d11.dll` | Wine's software renderer | 425 KB |
| **D3DMetal** | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | GPTK shim → `D3DMetal.framework` | 114 KB |
| **DXMT** | `lib/dxmt/x86_64-windows/d3d11.dll` | Native D3D11→Metal (3Shain) | 4.7 MB |
| **DXVK** | `lib/dxvk/x86_64-windows/d3d11.dll` | Native D3D11→Vulkan→MoltenVK | 3.1 MB |

**Backend selection** is per-process via `cxcompatdb.so`, which reads the bottle's `CX_GRAPHICS_BACKEND` setting.

---

## 3. Endfield_FineWine Architecture

### 3.1 Why Standard CrossOver Fails

Arknights: Endfield was rated *"Installs, Will Not Run"* by CodeWeavers due to three independent blockers:

1. **VMProtect/TenProtect ("tpshell")** — emits multi-byte `0F 1F` NOPs that Rosetta 2 incorrectly faults
2. **ACE anti-cheat** — probes privileged instructions (`mov cr3`) and expects Linux-style exceptions
3. **Graphics** — defaults to Vulkan/DX12, neither works well under CrossOver 26.3

### 3.2 Solution Architecture

The fix combines **two novel Rosetta 2 signal-handling fixes**, a port of Linux **dw-proton** anti-cheat patches, dynamic linker corrections, and surgical module replacement.

```mermaid
flowchart TD
    Game["Endfield.exe Unity IL2CPP"] --> Armor["VMProtect/TenProtect"]
    Armor -->|0F 1F NOPs| RosettaFix1["Rosetta Fix 1: Skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 probe| RosettaFix2["Rosetta Fix 2: PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher| Spoof["kernel32.dll int3 spoof"]
    ACE -->|Kernel calls| Ntoskrnl["ntoskrnl.exe 17 backports"]
    ACE -->|Timing| QPC["ntdll.so QPC waits"]
    Game --> Unity["Unity Renderer"]
    Unity -->|DX11| D3DMetal["D3DMetal"]
    D3DMetal --> Metal["Apple Silicon GPU"]
```html

---

## 4. Technical Deep Dive

### 4.1 Rosetta 2 Bug Fixes (`patches/stage1-macos/`)

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`, `TRAP_x86_PRIVINFLT` case).

**Bug 1: Multi-byte NOP (`0F 1F`) fault**

VMProtect emits hundreds of thousands of `0F 1F` NOPs (e.g., `0F 1F C1` = `nop ecx`). Rosetta 2 erroneously raises `EXCEPTION_ILLEGAL_INSTRUCTION` on some forms.

**Fix:** Decode instruction length (mod/rm, SIB, displacement) and advance `RIP` past it.

**Bug 2: Privileged instruction misclassification**

ACE's driver reads `mov rbx, cr3` (ring-0 only) as an anti-VM probe. On Linux this is `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, it arrives as an *invalid opcode* fault → `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE aborts with "driver error 13".

**Fix:** In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux behavior).

### 4.2 Anti-Cheat Port (`patches/stage2-dwproton/`)

Ported from Linux dw-proton (Dawn Winery):

| Component | File | Purpose |
|-----------|------|---------|
| **ntoskrnl.exe backports** | `dlls/ntoskrnl.exe/` | 17 kernel routines ACE calls (mutexes, process info, token security) |
| **KiUser*Dispatcher spoof** | `dlls/kernel32/module.c` | Return `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` (defeats tpshell hooking) |
| **QPC timing** | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` via `QueryPerformanceCounter` busy-wait |

### 4.3 Surgical Module Swap

Instead of replacing the entire CrossOver app (which contains proprietary CodeWeavers components), we swap **only three core modules**:

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 ntoskrnl backports |

**Critical: `LC_RPATH` injection**

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` (graphics backend selector). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

Our minimal build's `ntdll.so` only had `@loader_path/` rpath, so `cxcompatdb.so` silently failed → d3d11 fell through to wined3d → error `80004005`.

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so`

### 4.4 Graphics Translation Pipeline

```python
Endfield Engine (DirectX 11)
       │
       ▼
CrossOver D3DMetal (Apple GPTK)
       │ (Direct translation: DX11 → Metal)
       ▼
Metal Framework / Apple Silicon GPU
```text

**Why DirectX 11 is required:**
- **DX12:** CrossOver uses `vkd3d`; game's DXIL/SM6 shaders fail to compile → white screen
- **Vulkan (experimental):** MoltenVK swapchain bug causes black screen after FPS/V-Sync changes (fixed in 1.4.2+)
- **DX11:** Direct path to D3DMetal, stable frame times, supports MetalFX upscaling

---

## 5. Build & Deployment Architecture

### 5.1 Build Process

```bash

# Full build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Build characteristics:**
- **64-bit-only** (no `win32on64` needed — Endfield is x64 only)
- **Minimal** (no bundled fonts/TLS/graphics libs — CrossOver provides these)
- Uses **standard toolchain** (Apple clang + mingw-w64), sidestepping the unavailable `cx-llvm`

### 5.2 Deployment Process

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh

# Creates: /Applications/CrossOver_Endfield_Patch.app

# - Copies CrossOver 26.3

# - Swaps 3 patched modules

# - Adds LC_RPATH to ntdll.so

# - Re-seals bundle ad-hoc (preserves CodeWeavers entitlements)

# - Verifies signature before first launch

```text

**Manual deployment steps:**
1. `ditto` copy CrossOver.app → CrossOver_Endfield_Patch.app
2. Move original modules to `.cxorig` backups
3. Copy patched `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
4. `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so`
5. `codesign --force --sign - --preserve-metadata=entitlements` (outer bundle only)
6. Verify: `codesign --verify --deep --strict`

### 5.3 Bottle Creation

```bash
./scripts/create-bottle.sh

# Creates "Arknights Endfield" bottle:

# - Windows 11 64-bit

# - CX_GRAPHICS_BACKEND=d3dmetal

# - D3DM_ENABLE_METALFX=1 (DLSS)

# - WINEMSYNC=1

```text

---

## 6. Code Structure

```text
Endfield_FineWine/
├── patches/
│   ├── stage1-macos/           # Rosetta 2 fixes (our work)
│   │   └── signal_x86_64.c     # 0F 1F NOP skip + privileged instr fix
│   └── stage2-dwproton/        # dw-proton port (LGPL)
│       ├── ntoskrnl.exe/       # 17 kernel backports
│       ├── kernel32/module.c   # int3 spoof
│       └── ntdll/unix/sync.c   # QPC timing
├── scripts/
│   ├── build-wine.sh           # Full build pipeline
│   ├── swap-into-crossover.sh  # Module swap + re-sign
│   ├── create-bottle.sh        # Bottle setup
│   └── launch-endfield.sh      # Game launcher with
