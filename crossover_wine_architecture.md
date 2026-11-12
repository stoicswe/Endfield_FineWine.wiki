# CrossOver Wine Architecture

> **Audience:** engineers and advanced users who want to understand how CrossOver's Wine runs on Apple Silicon macOS, and how Endfield_FineWine modifies it. For the end-user setup path, see [Installation & setup](#related-documentation). For the anti-cheat and graphics layers that sit *on top of* this architecture, see [Technical Architecture](technical.md).

This page documents the foundation that the entire FineWine project builds on: **CodeWeavers CrossOver's fork of Wine** as it runs on Apple Silicon. Understanding this layer is prerequisite to understanding the [Rosetta 2 signal fixes](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes), the [dw-proton anti-cheat port](technical.md#3-the-anti-cheat-port-from-linux-dw-proton), and the [surgical module swap](technical.md#4-the-surgical-module-swap-architecture) that FineWine performs.

---

## What CrossOver Is

CrossOver is a commercial Wine distribution maintained by CodeWeavers. Its Wine is a **fork of upstream Wine** carrying CodeWeavers patches, and the Wine portions remain governed by **LGPL-2.1** (`COPYING.LIB`) — which is why the source must be published and why FineWine's patches to it stay LGPL.

| Resource | Location |
|---|---|
| Source tarballs | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz` |
| Source listing page | <https://www.codeweavers.com/crossover/source> (returns HTTP 403 to automated fetchers — use a browser) |
| Git mirror | [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) (LGPL-2.1) |
| Community build fork | [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`) |

FineWine targets **CrossOver 26.3 specifically**, because the modules FineWine swaps in must match the Wine ABI of the installed CrossOver build. CrossOver 26.3 is built on **Wine 11.0**.

> [!IMPORTANT]
> **Version pinning is load-bearing.** The swapped modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) link against CrossOver's `ntdll` and `wineserver`. A module built for a different Wine base will load but misbehave — on CrossOver ARM this manifests as renumbered wineserver requests being misinterpreted (see [19 — CrossOver ARM on Wine 11.21](project-information/19-arm-wine-11.21.md#why-the-modules-must-match-that-base)). Always build against the Wine base of the CrossOver you actually have installed.

---

## The macOS Execution Model

Running Windows software on macOS is harder than on Linux because of two Apple platform decisions: the removal of 32-bit support, and the x86_64-on-ARM64 translation requirement. CrossOver solves each with a dedicated mechanism.

### `win32on64` — 32-bit code in a 64-bit process

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — there is no 32-bit `dyld` and no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature that allows a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`.
  - On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement that removed that requirement.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**
- Enabled with `./configure --enable-win32on64`; the resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

This is **architecturally different from Microsoft/Wine WoW64**: `win32on64` is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

> [!NOTE]
> **FineWine does not need `win32on64`.** Arknights: Endfield is a **64-bit-only** title (`Endfield.exe` loads at `0x140000000`; all game DLLs are 64-bit). FineWine therefore builds a **64-bit-only Wine** with the standard toolchain, sidestepping the (now-unavailable) patched CrossOver clang entirely. See [04 — Building CrossOver's Wine from Source](project-information/04-building-crossover-wine.md).

### Rosetta 2 and the x86_64 translation layer

**On Apple Silicon, CrossOver's Wine is an x86_64 build.** The whole 64-bit Wine process is translated from x86_64 to arm64 by Apple's **Rosetta 2**, and any 32-bit guest code handled by `win32on64` is x86-emulated on top of that.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (Mach semaphores)
```python

This has a critical consequence for FineWine: the dw-proton anti-cheat fix that makes Endfield launch is guarded by `#ifdef __x86_64__`, so it **only compiles into an x86_64 Wine** — exactly the build that runs under Rosetta 2. A native arm64 CrossOver would compile that fix out entirely. See [02 — The dw-proton ACE patches](project-information/02-dwproton-ace-patches.md#architecture-portability-the-crux-for-macos).

Rosetta 2 is also the source of the two novel bugs FineWine fixes: it raises spurious faults on multi-byte `0F 1F` NOPs and mis-classifies the privileged `mov cr3` instruction. Both are documented in [Technical Architecture §2](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes).

### The arm64 transition (a strategic risk)

CodeWeavers has announced **native arm64 CrossOver** builds intended to drop Rosetta 2 **before Apple removes it (~macOS 28, 2027)**:

- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.
- An **ARM64 preview** pairs ARM64 Wine with [FEX](https://github.com/FEX-Emu/FEX) for x86 emulation and ships **ARM64 DXMT**.

**Why this matters:** the platform is trending toward native arm64 exactly where the `#ifdef __x86_64__` int3 dispatcher spoof would vanish. FineWine tracks CrossOver ARM separately — see [19 — CrossOver ARM on Wine 11.21](project-information/19-arm-wine-11.21.md) and [CrossOver ARM (experimental)](graphics-performance.md#crossover-arm-experimental-recommended-settings).

---

## CrossOver vs. Proton

FineWine ports patches originally written for Linux's **dw-proton** (a Proton fork). Because CrossOver's Wine and Proton's Wine diverge, those patches **cannot be assumed to apply cleanly** — this is the central porting challenge.

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

The GUI-driver divergence has a concrete consequence: dw-proton's `wintrust` bypass targeted `winex11.drv`/`winewayland.drv`, which is **irrelevant on macOS** because CrossOver uses `winemac.drv`. See [02 — the wintrust bypass](project-information/02-dwproton-ace-patches.md#the-wintrust-bypass-real-but-removed-and-macos-irrelevant).

---

## Bundle Layout — The Files FineWine Edits

CrossOver is a macOS `.app` bundle. The Wine runtime lives under `Contents/SharedSupport/CrossOver` (exposed at runtime as `CX_ROOT`).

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

Runtime environment (as set by CrossOver's `bin/wine` wrapper):

```html
CX_ROOT           = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH             += .../SharedSupport/CrossOver/bin
WINESERVER        = .../bin/wineserver
WINELOADER        = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

Bottles (Wine prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/`, each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

> [!NOTE]
> The `apple_gpt` folder carries the trailing **k** (`apple_gptk` in current builds). It holds Apple's Game Porting Toolkit / D3DMetal payload and is where the optional GPTK4 upgrade lands. See [Graphics & performance](graphics-performance.md#installing-gptk4-optional).

---

## How FineWine Integrates

FineWine does **not** replace the entire CrossOver bundle. It builds a **minimal 64-bit-only Wine** and swaps **only the patched modules** into a *copy* of CrossOver, letting CrossOver provide everything else (graphics, audio, fonts, TLS). This is the [surgical module swap](technical.md#4-the-surgical-module-swap-architecture).

### The three swapped modules

| Patched module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

All other libraries remain stock CodeWeavers binaries. The `ace-core/` patch set additionally ships an `lsass.exe` stub and a patched `wineboot.exe` for the late-2026 ACE-CORE driver — see [14 — The ACE-CORE regression](project-information/14-ace-core-regression.md).

### The `LC_RPATH` / `cxcompatdb.so` dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

`dyld` resolves a `dlopen`'d library's `@rpath` entries through the **calling image's** `LC_RPATH` — and the caller here
