# CrossOver Wine Architecture

> **Engineering Reference** — Deep-dive into how CrossOver's Wine is structured on macOS, how the FineWine patches integrate with it, and what that means for building, deploying, and troubleshooting the patched build.

---

## Table of Contents

1. [What CrossOver's Wine Is](#what-crossovers-wine-is)
2. [The `win32on64` macOS Innovation](#the-win32on64-macos-innovation)
3. [Apple Silicon: x86_64 Under Rosetta 2](#apple-silicon-x86_64-under-rosetta-2)
4. [The arm64 Transition (Strategic Risk)](#the-arm64-transition-strategic-risk)
5. [Bundle Layout — The Files You Edit](#bundle-layout--the-files-you-edit)
6. [CrossOver vs. Proton: Key Divergences](#crossover-vs-proton-key-divergences)
7. [Graphics Integration](#graphics-integration)
8. [Sync Mechanisms (MSync)](#sync-mechanisms-msync)
9. [How the FineWine Patches Integrate](#how-the-finewine-patches-integrate)
10. [The `cxcompatdb.so` Backend Selector](#the-cxcompatdbso-backend-selector)
11. [The `LC_RPATH` Dependency](#the-lcrpath-dependency)
12. [Build Architecture Overview](#build-architecture-overview)
13. [Module Swap Architecture](#module-swap-architecture)
14. [Troubleshooting: Architecture-Related Failures](#troubleshooting-architecture-related-failures)

---

## What CrossOver's Wine Is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

| Property | Detail |
|---|---|
| **License** | LGPL-2.1 (Wine portions) |
| **Source tarballs** | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz` |
| **Community git mirror** | `github.com/tbodt/crossover-wine` |
| **Active build fork** | `Gcenx/winecx` (branch `crossover-wine`) |
| **Current Wine base** | Wine 11.0 (CrossOver 26.x) |

The FineWine project builds a **minimal 64-bit-only Wine** from the CrossOver 26.3 source, applies its patches, and then surgically swaps only the affected modules into a copy of `CrossOver.app`. This avoids rebuilding the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes).

> **Key fact:** The DIY FOSS build produces **x86_64 (Intel) Wine binaries** that run under Rosetta 2 — it is **NOT** a native arm64 Wine. This is intentional and load-bearing for the patches.

---

## The `win32on64` macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How It Works

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are unsupported

### The Custom Compiler Requirement

`win32on64` requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**

Enabled with:
```bash
./configure --enable-win32on64
```bash

Resulting loader binaries are named `wine32on64` and `wine32on64-preloader`.

> ⚠️ **FineWine note:** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the (now-unavailable) patched CrossOver clang.

---

## Apple Silicon: x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

### Why This Matters for the Patches

The dw-proton `int3` hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The x86_64-under-Rosetta build path is exactly where that hack compiles in. This is a deliberate design choice of the FineWine build, not a limitation.

### Rosetta 2 Detection Surface

x86_64 code (Wine's x86_64 build **and** ACE's obfuscated x86_64 user-mode module) runs under Rosetta 2, which translates x86_64 → arm64. Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. However, there are concrete tells:

1. **CPUID brand string contains `VirtualApple`** (CPUID leaves `0x80000002`–`0x80000004`; `machdep.cpu.brand_string` → "VirtualApple @ 2.50GHz"). The single strongest Rosetta tell an x86 process can self-detect.
2. **AVX / AVX2 / AVX-512** were unsupported under Rosetta 2 before macOS 15, raising **SIGILL**. macOS 15 (Sequoia) added AVX and AVX2 — but **AVX-512 is still unsupported**.
3. Memory-ordering (Apple TSO mode) and instruction-timing side channels are theoretically usable, but no evidence ACE uses them.

> **Net:** Rosetta adds a modest, real fingerprint surface, but it is **not** why the game fails to launch. The actual blockers are the protector exception loop and the ACE kernel driver checks — both addressed by the FineWine patches.

---

## The arm64 Transition (Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.

- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

**Why this matters:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. The FineWine project pins to an **x86_64 CrossOver base** (CrossOver 26.3) for this reason.

---

## Bundle Layout — The Files You Edit

```text
/Applications/CrossOver_Endfield_Patch.app/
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
            │   ├── apple_gpt/               ← GPTK / D3DMetal payload
            │   │   └── external/            ← where GPTK4 D3DMetal lives
            │   │       ├── D3DMetal.framework
            │   │       └── libd3dshared.dylib
            │   └── libMoltenVK.dylib
            ├── lib/dxmt/                    ← DXMT backend (D3D11→Metal)
            │   └── x86_64-windows/
            │       ├── d3d11.dll
            │       ├── dxgi.dll
            │       ├── nvapi64.dll
            │       ├── nvngx.dll
            │       └── winemetal.dll
            ├── lib/dxvk/                    ← DXVK backend (D3D11→Vulkan)
            │   └── x86_64-windows/
            │       └── d3d11.dll
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables]
```bash

### Runtime Environment

```bash
CX_ROOT      = /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

---

## CrossOver vs. Proton: Key Divergences

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| **GUI driver** | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. The FineWine project handles this by building from the CrossOver 26.3 source and rebasing patches carefully.

---

## Graphics Integration

CrossOver 26.x bundles four different `d3d11.dll` implementations:

| # | `d3d11.dll` | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425,552 B | Wine **wined3d** D3D11 (stock, also copied into bottle's `system32`) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114,240 B | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4,772,768 B | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3,165,760 B | **DXVK** — full native D3D11→Vulkan implementation |

### Backend Selection

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. It reads the bottle's `CX_GRAPHICS_BACKEND` setting and applies the appropriate backend. The bottle's `system32/d3d11.dll` is **NOT rewritten** — the backend is applied by redirecting the *load*, not by copying files into the prefix.

### GPTK4 Integration

Apple's **Game Porting Toolkit 4** upgrades the bundled D3DMetal **3.0 → 4** (DirectX 12 → **Metal 4**, MetalFX frame-generation, HDR). GPTK4 is **macOS 27-era software** and is treated as an **optional, advanced** upgrade. The FineWine Patcher can install it if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

---

## Sync Mechanisms (MSync)

**MSync** (Mach-semaphore synchronization) is CrossOver's macOS-specific sync primitive, replacing Linux's esync/fsync. It is enabled via the bottle's `WINEMSYNC` key (set to `1` by `create-bottle.sh`).

MSync is important for performance — it reduces the overhead of Wine's cross-process synchronization by using Mach semaphores instead of the default pipe-based mechanism. However, in some configurations (particularly with D3DMetal), MSync can interact poorly with Rosetta/ACE timing paths. The workaround is to disable it:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```python

---

## How the FineWine Patches Integrate

The FineWine patch set is applied to CrossOver 26.3's Wine 11.0 source tree. Only **three core modules** are swapped into the deployed CrossOver copy:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes (NOP-skip + privileged-instruction classification), QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17+ backported NT kernel functions for ACE |

With the ACE-CORE patches, a **fourth** and **fifth** module are also shipped:

| Module | Location | Responsibility |
|---|---|---|
| `lsass.exe` | `lib/w
