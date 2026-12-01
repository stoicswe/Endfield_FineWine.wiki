# CrossOver Wine Architecture

**Engineering Reference — Endfield_FineWine wiki**

This page documents the architecture of CrossOver's Wine on macOS, how FineWine surgically swaps patched Wine modules into a CrossOver copy, and the deployment, code-signing, and bottle mechanics that make it work. It is the engineering companion to the user-facing [installation guide](../installation.md) and the [technical deep-dive](../technical.md).

---

## 1. Overview

CrossOver (CodeWeavers) is a commercial Wine distribution built as a **fork of upstream Wine** (governed by LGPL-2.1 for the Wine portions). On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2** to arm64, with a Metal graphics stack (D3DMetal / DXMT / DXVK+MoltenVK) and Mach-based synchronization (MSync).

FineWine does not replace the entire CrossOver application. Instead, it builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a licensed copy of CrossOver 26.3:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling, NOP-skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (ACE support) |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

> [!NOTE]
> This surgical swap is what distinguishes FineWine from tools like CXPatcher. CXPatcher upgrades graphics dependencies (DXVK, D3DMetal/GPTK, MoltenVK) but **cannot inject low-level components** such as custom `ntoskrnl.exe` functions or the int3 dispatcher spoof. See [05 — Swapping Modules into CrossOver](../project-information/05-swapping-into-crossover.md).

---

## 2. What CrossOver Is

### Source and licensing

- CrossOver's Wine is a fork of upstream Wine with CodeWeavers patches.
- Wine portions are **LGPL-2.1** (`COPYING.LIB`), which is why source must be published.
- Source tarballs: <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetches).
- Community Git mirror: `github.com/tbodt/crossover-wine`; active build fork: **`Gcenx/winecx`** (branch `crossover-wine`).

### CrossOver vs. Proton (Linux)

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

## 3. Core Architecture Components

### 3.1 win32on64 — 32-bit code in a 64-bit process

Apple removed all 32-bit code and libraries starting with macOS 10.15 Catalina — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** / `i386_set_ldt`.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits thunk code to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang cannot build `--enable-win32on64`.
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

> ⚠️ **Architectural note:** win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

### 3.2 Apple Silicon: x86_64 under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

> ⚠️ **VERIFIER CAUTION:** Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a fragile custom hack, not routine Rosetta translation. That difficulty is why 32-bit bottles are being dropped in CrossOver 27.

### 3.3 The arm64 transition (strategic risk)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 before Apple removes Rosetta with ~macOS 28 (2027).
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

**Why this matters:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. FineWine currently pins to an x86_64 CrossOver base for this reason.

---

## 4. Graphics Backends

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`. Enabling D3DMetal or DXVK applies to all apps in the bottle.

### Backend comparison for Endfield

| Backend | Flag | Rendering | Performance | Notes |
|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ⭐ Best | **Recommended.** Thinner translation layer, ~8–12 GB RAM |
| **D3DMetal** | `-force-metal` / `-force-d3d11` | ✅ Full 3D | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | 🔴 Slow | Heavy shader compilation stutter; EFMI mods won't load |
| **DirectX 12** | N/A | ❌ Broken | N/A | `Cannot load DXIL conversion library` — white screen |

### The `cxbottle.conf` keys

The GUI stores backend settings in the bottle's `[EnvironmentVariables]` section (`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

`ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless you set it to `0`.

### GPTK / D3DMetal

- Apple's **Game Porting Toolkit** pairs a Wine environment with **`D3DMetal.framework`** (~134 MiB), which translates **Direct3D 11 and 12 directly to Metal**.
- **GPTK4** (released June 2026): its **D3DMetal 4** translator converts **DirectX 12 → Metal 4**; DX11 titles fall back to Metal 3.
- ⚠️ **CrossOver 26 bundles D3DMetal 3.0, NOT GPTK4.** GPTK4 postdates CrossOver 26, so using it with CrossOver likely requires **manual integration** (CXPatcher-style payload swap into `/lib64/apple_gpt`) or a later CrossOver point release.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.

---

## 5. Bundle Layout

```text
Applications/CrossOver.app/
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

### Runtime environment (confirmed from CodeWeavers forum output)

```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

---

## 6. The FineWine Module Swap Architecture

FineWine's core technical contribution is a **surgical module swap**: instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), FineWine builds a minimal 64-bit-only Wine and swaps only the three core modules listed above.

### Why this approach

- CrossOver bundles proprietary components, custom Clang builds, and graphics runtimes that are difficult to rebuild from source.
- Swapping only `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` keeps D3DMetal/Metal integration, fonts, TLS, and all other CodeWeavers-provided subsystems intact.
- The patched modules contain the two Rosetta 2 signal-handling fixes, the `KiUser*Dispatcher` int3 spoof, and the 17 `ntoskrnl.exe` em-backports required by ACE anti-cheat.

### The `LC_RPATH` / `cxcompatdb.so` dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because FineWine's minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** `swap-into-crossover.sh` and `PatcherEngine.swift` bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntd
