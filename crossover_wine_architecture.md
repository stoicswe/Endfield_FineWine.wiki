# CrossOver Wine Architecture

## Overview

This document details the architecture of CrossOver's Wine implementation on macOS, with specific focus on how the Endfield_FineWine patches integrate into this architecture. Understanding this foundation is essential for troubleshooting, building custom Wine components, and appreciating how the compatibility layer enables **Arknights: Endfield** to run on Apple Silicon.

> **Prerequisite reading:** For the end-to-end deployment workflow, see [installation.md](installation.md). For the specific anti-cheat patches that make Endfield launch, see [13-working-solution.md](project-information/13-working-solution.md).

---

## 1. What Is CrossOver's Wine?

CrossOver (CodeWeavers) is a commercial Wine distribution built on a fork of upstream Wine, governed by **LGPL-2.1** for the Wine portions. Its defining characteristic on macOS is the **`win32on64`** mechanism — a way to run 32-bit x86 Windows code inside a single 64-bit macOS process, which became necessary when Apple removed all 32-bit support starting with macOS 10.15 Catalina.

```mermaid
flowchart LR
    A["Windows API Calls"] --> B["Wine x86_64 Layer"]
    B --> C["Rosetta 2 Translation<br>x86_64 → arm64"]
    C --> D["Apple Silicon CPU"]
    
    B -.-> E["Graphics:<br>D3DMetal / DXMT / DXVK+MoltenVK"]
    E -.-> F["Metal Framework"]
    F -.-> D
    
    B -.-> G["Sync:<br>MSync<br>kqueue / Mach semaphores"]
```html

### Key Architectural Facts

| Property | Value |
|---|---|
| Wine base version (CrossOver 26.3) | Wine 11.0 |
| CrossOver source fork | `Gcenx/winecx` (branch `crossover-wine`) |
| macOS GUI driver | `winemac.drv` (Cocoa/Quartz/Metal) |
| Synchronization | MSync (kqueue / Mach semaphores) |
| Graphics | D3DMetal (DX→Metal directly), DXMT, DXVK+MoltenVK |
| 32-bit support | `win32on64` (macOS-specific, compiler-dependent) |

> ⚠️ **Important:** CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** — it is *not* a native arm64 Wine. This distinction is critical because the dw-proton int3 hack that makes Endfield launch is guarded by `#ifdef __x86_64__`, meaning it only compiles into an x86_64 build.

---

## 2. The `win32on64` Mechanism

### How It Works

Apple's removal of 32-bit dyld and system libraries in macOS Catalina made classic Wine and classic WoW64 impossible. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (Local Descriptor Table) / `i386_set_ldt`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary
- Enabled with `./configure --enable-win32on64`
- Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`)

### Why This Matters for Endfield

**Arknights: Endfield is 64-bit only.** `Endfield.exe` loads at `0x140000000`, and all game DLLs use 64-bit addresses. The `win32on64`/`cx-llvm` machinery exists only to run **32-bit** guest code. This means:

- A **64-bit-only Wine** can be built with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the (now-unavailable) patched CrossOver clang
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs) because we only swap 3 core modules into CrossOver, which already provides everything else
- The Rosetta 2 x86_64→arm64 translation path is preserved, which is where the `#ifdef __x86_64__` int3 hack compiles

### The arm64 Transition Risk

CodeWeavers has announced **native arm64 CrossOver** builds (Linux preview since Nov 2025, Mac in progress), intended to drop Rosetta 2 before Apple removes it with ~macOS 28 (2027). **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles and drops Intel Mac support entirely.

> ⚠️ **This is a strategic risk for the project:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. Pin to an x86_64 CrossOver base for now.

---

## 3. Bundle Layout

The CrossOver application bundle has a specific structure that the FineWine patching tools must understand and modify:

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader         (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime Environment

The following environment is established by CrossOver at runtime (confirmed from CodeWeavers forum output):

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```yaml

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/`, each containing:

| File | Purpose |
|---|---|
| `cxbottle.conf` | Bottle configuration (backend, MSync, etc.) |
| `*.reg` | Registry files |
| `drive_c` | The C: drive prefix |
| `dosdevices` | Drive letter mappings (e.g., `z:` → `/`) |
| `cxassoc.conf` | File associations |
| `cxmenu.conf` | Menu configuration |
| `cxnsplugin.conf` | NSPlugin configuration |

---

## 4. The Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The fix (now automated in `swap-into-crossover.sh`):

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

This ensures D3DMetal initializes correctly in every process.

---

## 5. Graphics Translation Pipeline

### Backend Options

CrossOver provides multiple graphics backends, selectable per-bottle via `CX_GRAPHICS_BACKEND`:

| Backend | Flag | Mechanism | DLSS | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | D3D11 → Metal directly | Via MetalFX (with NGX fix) | **Recommended.** Thinner translation layer, lower memory |
| **D3DMetal** | `-force-d3d11` | D3D11 → Metal via GPTK shim | Via MetalFX | Works but higher CPU overhead |
| **DXVK** | `-force-d3d11` | D3D11 → Vulkan → MoltenVK | No DLSS | Extra hop, heavy shader compilation |
| **WineD3D** | (default) | Wine's built-in D3D11 | No | Fallback only |

### The Four `d3d11.dll` Files Inside CrossOver

There are four different `d3d11.dll` implementations in CrossOver 26.x:

| # | `d3d11.dll` | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425,552 B | Wine **wined3d** D3D11 (the "stock" one) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114,240 B | **D3DMetal / GPTK shim** — forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4,772,768 B | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3,165,760 B | **DXVK** — full native D3D11→Vulkan implementation |

The backend is applied by redirecting the *load*, not by copying files into the prefix. The bottle's `system33/d3d11.dll` remains the stock wined3d file (hash-verified identical to CrossOver's copy).

### Backend Selection Mechanism

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. Strings from the patched app's copy reveal:

```sql
CX_ACTIVE_GRAPHICS_BACKEND
CX_GRAPHICS_BACKEND
d3dmetal
dxmt
dxvk
lib/dxmt
lib/dxvk
lib/vkd3d-proton
redirect_nvngx_to_d3dmetal
set_graphics_backend
using %s as the graphics backend
```text

The backend is chosen **per process** from the bottle's `CX_GRAPHICS_BACKEND`, applied by `cxcompatdb.so`, which the patched `ntdll.so` dlopens.

---

## 6. The Rosetta 2 Signal Handling Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

---

## 7. The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. These patches were ported to CrossOver's Wine 11.0:

### 7.1 `ntoskrnl.exe` Backports (17 Kernel Routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. The backports implement:

| Function | Category |
|---|---|
| `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex` | Guarded mutex primitives |
| `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart` | Process and session metadata |
| `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName` | Process/thread identification |
| `PsReferencePrimaryToken` | Token & security |
| `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` | Bug check callbacks |
| `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges` | Memory tracking |
| `PsGetContextThread`, `KeCapturePersistentThreadState` | Thread context |

### 7.2 `KiUser*Dispatcher` int3 Spoof (`kernel32.dll`)
