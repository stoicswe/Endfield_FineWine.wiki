# CrossOver Wine Architecture

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution built on top of [Wine](https://www.winehq.org/), the open-source compatibility layer for running Windows applications on non-Windows platforms. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

This page documents the architecture of CrossOver's Wine as it relates to the **Endfield_FineWine** project: how it runs on Apple Silicon, how it differs from Proton's Wine, how the surgical module swap works, and how to build and deploy a patched copy.

> **Context:** The Endfield_FineWine project builds a **minimal 64-bit-only Wine** and swaps only **three core modules** into a copy of CrossOver, leaving all other libraries (graphics, audio, window management, fonts, TLS) as stock CodeWeavers binaries. Full background is in [03 — CrossOver Wine Architecture](project-information/03-crossover-wine-architecture.md).

---

## 1. What CrossOver Is

| Property | Value |
|---|---|
| Base | Upstream Wine (LGPL-2.1 fork) |
| Community build fork | [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`) |
| Git mirror | [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) |
| Source tarballs | <https://media.codeweavers.com/pub/crossover/source/> (⚠️ directory listing returns HTTP 403 to automated fetchers) |
| Current line (as of this project) | CrossOver **26.3** atop Wine **11.0** + NTSync |

---

## 2. `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`.
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

This is **architecturally different from Microsoft/Wine WoW64**: win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

> ⚠️ **For Endfield_FineWine specifically:** Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs load at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the (now-unavailable) patched CrossOver clang entirely. See [04 — Building CrossOver Wine from Source](project-information/04-building-crossover-wine.md).

---

## 3. Apple Silicon: It's x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

⚠️ **Verifier caution:** the phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (below).

### Why the x86_64 Build Matters for This Project

The dw-proton `KiUser*Dispatcher` int3 spoof — a load-bearing fix for Endfield's ACE anti-cheat — is guarded by `#ifdef __x86_64__`. It **only compiles into an x86_64 Wine build**. The DIY FOSS build path (`#!/usr/bin/env arch -x86_64 bash`) produces exactly that configuration, so the hack *will* compile in. A future **native arm64** CrossOver would not include it.

---

## 4. The arm64 Transition (Strategic Risk)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

**Why this matters:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. Pin to an **x86_64 CrossOver base** (26.3) for this project.

---

## 5. How CrossOver's Wine Differs from Proton's Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. The Endfield_FineWine patch set is rebased onto CrossOver 26.3 / Wine 11.0 and tested to apply cleanly.

---

## 6. Bundle Layout — The Files You Will Edit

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
```text

### Runtime Environment (confirmed from CodeWeavers forum output)

```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`. See [05 — Swapping Modules into CrossOver](project-information/05-swapping-into-crossover.md) for editing these.

---

## 7. The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), Endfield_FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This is documented in detail in [13 — The Working Solution](project-information/13-working-solution.md) §"The 2026-07-16 regression: ntdll.so rpath → cxcompatdb → no D3DMetal (SOLVED)".

---

## 8. Building CrossOver's Wine from Source

Full build details: [04 — Building CrossOver Wine from Source](project-information/04-building-crossover-wine.md).

### Key Findings (verified 2026-07-14 on target Mac — Apple M3, macOS 26.5)

1. **`cx-llvm` (the prebuilt patched CrossOver clang bottle) is GONE.** `brew tap gcenx/wine` now provides **only casks**, no `cx-llvm` formula.
2. **The CrossOver 26.3.0 source tarball does NOT bundle `clang`/`llvm`.** It's ~142 MB and its `sources/` contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang`, no `llvm`**.
3. **We don't need `win32on64` at all.** Endfield is 64-bit only. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm` blocker. **This is the recommended path.**
4. **Toolchain gaps on this machine:** system `bison` is 2.3 (need ≥3.0 → `brew install bison` and put it first on PATH); `mingw-w64` and `meson` are missing (`brew install mingw-w64 meson`).
5. Build target = **CrossOver 26.3 source** (the release whose `CrossOver.app` is installed; source is available).

### The Single Most Important Fact

**The DIY FOSS build produces x86_64 (Intel) Wine binaries that run under Rosetta 2 — it is NOT a native arm64 Wine.**

- GabLeRoux's `build_local.sh` hard-forces this with the shebang `#!/usr/bin/env arch -x86_64 bash`.
- ✅ **Good news for the port:** the dw-proton int3 hack is `#ifdef __x86_64__`, and this build path is exactly an x86_64 build — so the hack *will* compile in.

### Build Steps (scripted)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

Notes:

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain**.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](patches/README.md).

---

## 9. Swapping into CrossOver — Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

###
