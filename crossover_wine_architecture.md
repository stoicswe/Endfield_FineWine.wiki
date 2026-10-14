# CrossOver Wine Architecture

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution that enables Windows applications and games to run on macOS. Its Wine implementation is a fork of upstream Wine with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions. This document covers the architectural details relevant to running **Arknights: Endfield** through a custom-patched CrossOver Wine on Apple Silicon.

> **Related:** [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) — full engineering reference · [13-working-solution.md](project-information/13-working-solution.md) — the working solution · [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) — building from source

---

## What CrossOver Is

CrossOver is built atop the **Wine** project but diverges significantly from upstream Wine and from Valve's **Proton** (Linux). Key characteristics:

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

### Source Availability

- Source tarballs: <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetchers)
- Git mirror: `github.com/tbodt/crossover-wine` (LGPL-2.1)
- Active community build fork: **`Gcenx/winecx`** (branch `crossover-wine`)

---

## The `win32on64` Mechanism — Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How It Works

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are unsupported

### Custom Compiler Requirement

`win32on64` requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**

Enabled with:
```bash
./configure --enable-win32on64
```bash

Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader`).

> ⚠️ This is architecturally different from Microsoft/Wine WoW64: win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

---

## Apple Silicon: x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

### Why This Matters for the dw-proton Patches

The dw-proton `int3` hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The DIY FOSS build path produces an x86_64 Wine under Rosetta 2, exactly where the `#ifdef __x86_64__` hack compiles in.

> ⚠️ **VERIFIER CAUTION:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped.

---

## The arm64 Transition — Strategic Risk

CodeWeavers has announced **native arm64 CrossOver** builds:

- Linux preview since Nov 2025
- Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**

### Implications for This Project

The dw-proton int3 hack (`#ifdef __x86_64__`) is the load-bearing fix for Endfield's ACE anti-cheat. On a native arm64 CrossOver build:

- The int3 hack **compiles out entirely** — `needs_int3_hack()`, `int3_stub`, and the spoof branch vanish
- `asm("int3")` is meaningless on ARM — would need a `brk #0`-style ARM equivalent written from scratch
- The em-backports and QPC fix are portable C and survive

**Bottom line:** target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. The platform trend undermines the compile path long-term; pin to an x86_64 CrossOver base for now.

---

## Bundle Layout — The Files You Will Edit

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
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime Environment

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

---

## The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), the project builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## Code-Signing After Modification

Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`). Under **hardened runtime + library validation**, replacement dylibs not signed by Apple or the **same Team ID** won't load.

### Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

Re-sealing **only the outer bundle** works cleanly:

```bash

# on a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

Key details:

- Nested binaries keep CodeWeavers' Developer ID signatures
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them
- The main executable keeps its entitlements but loses the hardened runtime
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`

### Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both original `CrossOver.app` and `CrossOver_Endfield_Patch.app` interchangeable, frequently delegating to the original and bypassing the anti-cheat wine modules.

The patched app changes `CFBundleIdentifier` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length) and patches the seed launcher templates (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) to target the new identifier.

---

## CrossOver 26 Graphics Stack

```sql
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan) · DXMT v0.72 · D3DMetal 3.0
```sql

### Backend Selection

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

The `cxbottle.conf` keys (verified 2026-09 against CrossOver 26.3.0):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

`ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless you set it to `0`.

---

## Key References

- **[03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md)** — full engineering reference
- **[04-building-crossover-wine.md](project-information/04-building-crossover-wine.md)** — building CrossOver's Wine from source
- **[05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md)** — swapping modules into CrossOver
- **[13-working-solution.md](project-information/13-working-solution.md)** — the working solution
- **[patches/README.md](patches/README.md)** — the Wine patch inventory + licensing
- **[scripts/README.md](scripts/README.md)** — the build/swap/bottle/launch/capture scripts

### External Sources

- Gcenx/wine-on-mac — <https://github.com/Gcenx/wine-on-mac>
- Gcenx/winecx `configure.ac` — <https://github.com/Gcenx/winecx/blob/crossover-wine/configure.ac>
- carette.xyz CrossOver deep-dive — <https://carette.xyz/posts/deep_dive_into_crossover/>
- CodeWeavers "What's in and out for CrossOver 27" — <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27>
- CrossOver source — <https://www.codeweavers.com/crossover/source>
- AppleGamingWiki: CrossOver — <https://www.applegamingwiki.com/wiki/CrossOver>
