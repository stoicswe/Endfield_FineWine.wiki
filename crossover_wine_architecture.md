# Endfield_FineWine — CrossOver Wine Architecture

## Engineering Reference: `crossover_wine_architecture`

> **Status**: ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB.

This page provides a comprehensive technical overview of the CrossOver Wine architecture as it relates to the Endfield_FineWine project. It documents the foundational concepts, bundle layout, architecture decisions, and deployment mechanics that underpin the project's success running Arknights: Endfield on Apple Silicon macOS.

---

## 1. Overview

Arknights: Endfield runs on Apple Silicon macOS through a **custom-patched CrossOver Wine** build. The project achieves this by:

- Building a minimal 64-bit-only Wine from source
- Swapping **only three core modules** into a copy of CrossOver
- Applying surgical code-signing and bundle modifications
- Leveraging Apple's **D3DMetal** graphics backend for rendering

The architecture avoids replacing the entire CrossOver app, instead focusing on targeted module swaps that enable the anti-cheat (ACE) to function while preserving CrossOver's graphics stack.

> **Key insight:** The project builds a custom Wine and surgically swaps only `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into CrossOver, letting CrossOver provide D3DMetal, fonts, TLS, and other dependencies. This minimal approach is what makes the deployment feasible and maintainable.

---

## 2. CrossOver Fundamentals

### 2.1 What CrossOver Is

CrossOver (CodeWeavers) is a commercial **Wine distribution** governed by **LGPL-2.1** for the Wine portions. Its Wine is a fork of upstream Wine with CodeWeavers patches still governed by LGPL-2.1 (`COPYING.LIB`).

- **Source tarballs**: `https://media.codeweavers.com/pub/crossover/source/` (directory listing returns HTTP 403 to automated fetches)
- **Git mirror**: `github.com/tbodt/crossover-wine` (LGPL-2.1). The active build fork used by the community is **`Gcenx/winecx`** (branch `crossover-wine`)

### 2.2 `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina**. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are unsupported
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`**

> **⚠️ VERIFIER CAUTION:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation.

### 2.3 Apple Silicon: It's x86_64 Under Rosetta 2

On Apple Silicon, CrossOver Wine is an **x86_64 build**. The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```text
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```

> **⚠️ VERIFIER CAUTION:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation.

### 2.4 CrossOver vs. Proton Wine Comparison

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

> **This divergence is why dw-proton patches cannot be assumed to apply cleanly to CrossOver's tree** — they were written against Proton's Wine.

### 2.5 Bundle Layout — The Files You Will Edit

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
```

**Runtime environment (confirmed from CodeWeavers forum output):**

```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```

Bottles (prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

---

## 3. Key Architecture Concepts

### 3.1 The Surgical Module Swap Architecture

Instead of compiling and replacing the entire CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), the project builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.2 The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

> **Critical finding:** dyld resolves rpaths through the **calling image's** `LC_RPATH`. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives). The project's minimal Wine build only had `@loader_path/`, causing `cxcompatdb.so` to silently fail, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

> **Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds.

### 3.3 Graphics Translation Pipeline

The project supports multiple graphics backends, with **DXMT + `-force-d3d11`** being the recommended configuration:

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

> **⚠️ Important:** Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does **NOT** reroute the game's DX12 off `vkd3d` — it helps DX11 go to D3DMetal, but it will not save you from the game choosing DX12. The game-side DX11 setting is the fix.

### 3.4 Runtime Environment Variables

Key bottle configuration keys (verified 2026-09 against CrossOver 26.3.0):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High Resolution Mode | — | 192 DPI, disables pixel doubling |

The older `WINED3DMETAL=1` / `WINEDXVK=1` / `WINEESYNC=1` keys are legacy: the bottle templates' `upgrade_graphics_settings()` migrates them to `CX_GRAPHICS_BACKEND` / `WINEMSYNC`.

> **`ROSETTA_ADVERTISE_AVX`** needs no key — CrossOver's `bin/wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1`.

---

## 4. Deployment and Signing

### 4.1 Swapping Modules into CrossOver

The deployment is automated in `scripts/swap-into-crossover.sh`:

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build)
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
   - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
   - `x86_64-windows/kernel32.dll` (int3 hack)
   - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives so bottle launchers always route to the patched CrossOver
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen

### 4.2 Code-Signing After Modification

Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`). Two approaches:

**(A) Strip the signature** (what CXPatcher does): remove/disable `Contents/CodeResources` + `Contents/_CodeSignature` so the loader falls back to unsigned-load behavior.

**(B) Ad-hoc re-sign the whole bundle:**

```bash
codesign --force --deep --sign - CrossOver_patched.app     # '-' = ad-hoc, no certificate
```

On **Apple Silicon every Mach-O must carry at least an ad-hoc signature to execute**, so (B) is the more robust route for swapped x86_64/arm64 binaries.

> **Verified recipe (2026-09, CrossOver 26.3.0 / macOS 27