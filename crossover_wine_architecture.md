# CrossOver Wine Architecture on macOS

> **Engineering Reference** — This document provides a comprehensive technical overview of CrossOver's Wine implementation on macOS, with particular focus on Apple Silicon architecture. It serves as the authoritative reference for understanding how CrossOver translates Windows API calls to macOS, the `win32on64` innovation, and the implications for compatibility layers like Endfield_FineWine.

---

## Table of Contents

1. [What CrossOver Is](#what-crossover-is)
2. [The `win32on64` Architecture](#the-win32on64-architecture)
3. [Apple Silicon: x86_64 Under Rosetta 2](#apple-silicon-x86_64-under-rosetta-2)
4. [The arm64 Transition](#the-arm64-transition)
5. [CrossOver vs. Proton: Key Differences](#crossover-vs-proton-key-differences)
6. [Bundle Layout](#bundle-layout)
7. [Runtime Environment](#runtime-environment)
8. [Bottle Structure](#bottle-structure)
9. [Open Questions](#open-questions)
10. [Primary Sources](#primary-sources)

---

## What CrossOver Is

**CrossOver** (by CodeWeavers) is a commercial distribution of Wine that packages the Windows compatibility layer with a macOS-native GUI, bottle management, and proprietary graphics integration. Key characteristics:

- **Wine Fork**: CrossOver maintains a fork of upstream Wine with CodeWeavers-specific patches
- **License**: Wine portions governed by **LGPL-2.1** (`COPYING.LIB`), requiring source publication
- **Source Availability**: Tarballs at `media.codeweavers.com/pub/crossover/source/` (directory listing returns HTTP 403 to automated fetchers)
- **Community Git Mirror**: `tbodt/crossover-wine` (LGPL-2.1)
- **Active Build Fork**: `Gcenx/winecx` (branch `crossover-wine`)

> **Note**: The LGPL obligation means CodeWeavers must publish Wine source modifications, which enables community analysis and projects like Endfield_FineWine.

---

## The `win32on64` Architecture

### The Problem

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run on modern macOS.

### The Solution: `win32on64`

CrossOver's answer is **`win32on64`**, a macOS-specific architecture that runs 32-bit x86 Windows code inside a single 64-bit macOS process.

| Aspect | Description |
|--------|-------------|
| **Core Mechanism** | Uses a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (Local Descriptor Table)** / `i386_set_ldt` |
| **SIP History** | On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need |
| **Process Model** | All of Wine's support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit |
| **16-bit Support** | Unsupported |
| **Compiler Requirement** | Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`** |
| **Build Flag** | Enabled with `./configure --enable-win32on64` |
| **Binary Names** | Resulting loaders: `wine32on64` and `wine32on64-preloader` |

### Architectural Distinction

`win32on64` is **architecturally different from Microsoft/Wine WoW64**:
- WoW64 uses separate 32-bit and 64-bit processes with IPC
- `win32on64` runs everything in one 64-bit process with LDT-based 32-bit segments
- This is macOS-specific and compiler-dependent, which is why upstream Wine never merged it

---

## Apple Silicon: x86_64 Under Rosetta 2

### Current Architecture (CrossOver 26.x and earlier)

On Apple Silicon, CrossOver Wine is an **x86_64 build**. The entire 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and `win32on64`'s 32-bit guest code is x86-emulated on top of that.

```json
Windows API
    │
    ▼
Wine (x86_64)
    │
    ├─► Rosetta 2 (x86_64 → arm64)
    │       │
    │       ▼
    │   arm64 CPU
    │
    ├─► Graphics: D3DMetal / DXMT / DXVK+MoltenVK ──► Metal
    │
    └─► Sync: MSync (kqueue / Mach semaphores)
```python

> ⚠️ **VERIFIER CAUTION**: The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (see below).

### Implications for Endfield_FineWine

- The **dw-proton int3 hack** that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine build**
- This build path (x86_64 under Rosetta 2) is exactly where that hack compiles in
- The architecture concern is about CrossOver's *future* native-arm64 direction, not the current x86_64 build

---

## The arm64 Transition

### CodeWeavers' Announced Direction

CodeWeavers has announced **native arm64 CrossOver** builds:
- **Linux preview**: Since November 2025
- **Mac**: In progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**
- **CrossOver 27**: Retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**

### Strategic Risk for This Project

| Risk | Impact |
|------|--------|
| **Int3 hack vanishes** | The `#ifdef __x86_64__` guard means the fix won't compile in native arm64 Wine |
| **Platform trend** | CrossOver is moving toward native arm64 exactly where the fix would vanish |
| **Timeline** | CrossOver 27 retires 32-bit bottles; macOS 28 (~2027) removes Rosetta 2 |

> **Mitigation**: The DIY FOSS build produces x86_64 Wine under Rosetta 2 — exactly where the int3 hack compiles. This is the current working path. Native arm64 support would require a separate ARM64EC implementation of the int3 spoof (using `brk #0` instead of `int3`).

---

## CrossOver vs. Proton: Key Differences

Understanding these differences is critical because **dw-proton patches cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

| Component | CrossOver (macOS) | Proton (Linux) |
|-----------|-------------------|----------------|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI Driver** | Mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/Anti-cheat Hacks** | CrossOver-specific | Proton/dw-proton-specific |

### Why This Matters

- **D3DMetal** is Apple-proprietary and does DirectX 11/12 → Metal directly (skipping Vulkan)
- **DXMT** is open-source, CodeWeavers-funded, targets D3D11 only
- **MSync** uses Mach semaphores instead of Linux eventfd/futex
- These differences mean patch rebasing is non-trivial and requires understanding both codebases

---

## Bundle Layout

The CrossOver.app bundle structure is essential for understanding where patches are applied and how the swap process works.

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← Added to PATH by CrossOver
            │   ├── wine                     # wineloader
            │   ├── wine64
            │   ├── wine64-preloader         # (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               # Per-prefix daemon, 64-bit macOS process
            │   └── wineloader
            ├── lib/wine/                    # 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  # 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               # GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           # [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```sql

### Key Module Locations for Patching

| Module | Path in Bundle | Purpose |
|--------|----------------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Core NT DLL, signal handling, syscall dispatch |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Kernel32 exports, `GetProcAddress` hooking |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Kernel executive exports for anti-cheat |
| `cxcompatdb.so` | `lib/wine/x86_64-unix/cxcompatdb.so` | Per-process graphics backend selector |
| D3DMetal Framework | `lib64/apple_gptk/external/D3DMetal.framework` | Apple's DirectX→Metal translation |

---

## Runtime Environment

CrossOver sets up a specific runtime environment for Wine processes:

```bash
CX_ROOT            = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH              += .../SharedSupport/CrossOver/bin
WINESERVER         = .../bin/wineserver
WINELOADER         = .../bin/wineloader
DYLD_LIBRARY_PATH  = .../lib64
```text

### Critical Implementation Detail: `cxcompatdb.so` Loading

CrossOver applies the bottle's graphics backend **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start (CW Hack 24067, `start_main_thread` in `dlls/ntdll/unix/loader.c`).

**The rpath dependency chain**:
```bash
ntdll.so (caller) → dlopen(cxcompatdb.so) → depends on @rpath/libgnutls.30.dylib → in lib64/
```bash

**dyld resolves `@rpath` through the calling image's `LC_RPATH`** — the caller is `ntdll.so`. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64`; a minimal Wine build's `ntdll.so` only has `@loader_path/`. This causes silent fallback to wined3d if not fixed.

**Fix** (automated in `swap-into-crossover.sh`):
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" .../x86_64-unix/ntdll.so
codesign --force --sign - .../x86_64-unix/ntdll.so
```bash

---

## Bottle Structure

Bottles (Wine prefixes) live at:
```yaml
~/Library/Application Support/CrossOver/Bottles/<name>/
```yaml

### Per-Bottle Files

| File | Purpose |
|------|---------|
| `cxbottle.conf` | Bottle configuration (backend, MSync, DLSS, etc.) |
| `*.reg` | Registry files (`user.reg`, `system.reg`, etc.) |
| `drive_c` | C: drive contents |
| `dosdevices` | DOS device mappings (symlinks) |
| `cxassoc.conf` | File associations |
| `cxmenu.conf` | Menu entries |
| `cxnsplugin.conf` | Browser plugin config |
| `desktopdata` | Desktop integration data |
| `windata` | Window management data |

### Bottle Configuration Keys (Verified CrossOver 26.3.0)

The GUI stores settings in the bottle's `[EnvironmentVariables]` section in `cxbottle.conf`:

| GUI Setting | Key | Values |
|-------------|-----|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

**Legacy keys** (migrated by bottle templates' `upgrade_graphics_settings()`):
- `WINED3DMETAL=1` → `CX_GRAPHICS_BACKEND=d3dmetal`
- `WINEDXVK=1` → `CX_GRAPHICS_BACKEND=dxvk`
- `WINEESYNC=1` → `WINEMSYNC=1`

**ROSETTA_ADVERTISE_AVX** needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless explicitly set to `0`.

### Bottle Path Override

`Contents/SharedSupport/CrossOver/etc/CrossOver.conf` → `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`

---

## Open Questions

| Question | Status | Impact |
|----------|--------|--------|
| Exact newest CrossOver source tarball filename/version | Directory listing returns 403 | Source acquisition |
| Whether modern CrossOver (26/27) still ships `wine32on64` or has moved to WoW64-style | Unverified | 32-bit support strategy |
| Upstream Wine base version each CrossOver release forks from | Needed for patch rebasing | Patch compatibility |
| Whether CrossOver v20.0.0 shipped modified LLVM/Clang in-tarball and v20.0.1+ removed them | **UNVERIFIABLE** from primary sources | Build toolchain availability |
| Whether CrossOver ships hardened runtime + library validation on current versions | Unverified | Affects whether unsigned swapped libs load |

---

## Primary Sources

| Source | Description |
|--------|-------------|
| [Gcenx/wine-on-mac README](https://github.com/Gcenx/wine-on-mac) | Community documentation of Wine on macOS |
| [Gcenx/winecx `configure.ac`](https://github.com/Gcenx/winecx/blob/crossover-wine/configure.ac) | Build configuration |
| [sarimarton compile gist](https://gist.github.com/sarim
