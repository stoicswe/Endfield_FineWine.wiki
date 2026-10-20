# Crossover Wine Architecture

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable (verified on CrossOver 26.3 / Wine 11.0)
>
> This page documents the architectural relationship between **CodeWeavers CrossOver Wine** and the **Endfield_FineWine** patches. It covers CrossOver's native macOS/Wine architecture, the surgical module-swap approach FineWine uses, the build and deployment pipeline, and how the patched modules integrate with CrossOver's graphics backends, bottle system, and code-signing model.

---

## 1. Overview

### 1.1 What CrossOver Wine Is

CrossOver (CodeWeavers) is a commercial Wine distribution built on a **fork of upstream Wine** with CodeWeavers patches. The Wine portions remain governed by **LGPL-2.1-or-later**, which is why the source must be published.

- **Source:** <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetches)
- **Git mirror:** `github.com/tbodt/crossover-wine` (LGPL-2.1)
- **Active community build fork:** `Gcenx/winecx` (branch `crossover-wine`)

CrossOver on Apple Silicon is **not** a native arm64 Wine. It is an **x86_64 Wine build translated by Rosetta 2** to arm64, with a macOS-specific `win32on64` scheme for 32-bit guest code.

### 1.2 What FineWine Changes

FineWine does **not** replace CrossOver wholesale. Instead, it:

1. Builds a **minimal 64-bit-only Wine** from CrossOver 26.3 source with custom patches applied.
2. **Surgically swaps only three core modules** into a copy of `CrossOver.app`.
3. Re-seals the bundle with an ad-hoc signature so macOS Gatekeeper allows it to run.
4. Creates a double-clickable launcher (`Arknights Endfield.app`) that starts the game through the direct Wine path.

> **Scope & ethics:** FineWine patches Wine (compatibility work, same category as Valve's Proton). It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield. You bring your own licensed copies of each.

---

## 2. CrossOver Wine on Apple Silicon: Native Architecture

### 2.1 Execution Stack

```json
Windows API
    │
    ▼
Wine (x86_64 PE/.so modules)
    │
    ▼
Rosetta 2 (x86_64 → arm64 translation)
    │
    ▼
Apple Silicon CPU (arm64)
```json

| Layer | Responsibility |
|-------|----------------|
| **Wine (x86_64)** | Windows API implementation, PE loading, exception dispatch, ntoskrnl/kernel32/ntdll emulation |
| **Rosetta 2** | Runtime x86_64 → arm64 instruction translation |
| **Graphics** | D3DMetal / DXMT / DXVK + MoltenVK → Apple Metal |
| **Synchronization** | MSync (kqueue / Mach semaphores) |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) |

### 2.2 win32on64 (32-bit on 64-bit)

Apple removed all 32-bit code and libraries starting with macOS 10.15 Catalina. Classic 32-bit Wine and WoW64 cannot run. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** / `i386_set_ldt`.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits thunk code to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang cannot build `--enable-win32on64`.
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

> **Important for FineWine:** Arknights: Endfield is **64-bit only** (`Endfield.exe` loads at `0x140000000`; all game DLLs are 64-bit). FineWine therefore builds a **64-bit-only Wine** with the standard toolchain, sidestepping the now-unavailable patched CrossOver clang and the `win32on64` complexity entirely.

### 2.3 Bundle Layout

```python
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

**Runtime environment (confirmed from CodeWeavers forum output):**

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```yaml

### 2.4 Bottle Structure

Bottles (Wine prefixes) live at:

```yaml
~/Library/Application Support/CrossOver/Bottles/<name>/
├── cxbottle.conf          ← bottle configuration (backend, MSync, DLSS, etc.)
├── user.reg               ← registry
├── drive_c/               ← virtual C: drive
├── dosdevices/            ← device mappings (z: → /, etc.)
├── cxassoc.conf
├── cxmenu.conf
├── desktopdata
└── windata
```text

Bottle-path override: `Contents/SharedSupport/CrossOver/etc/CrossOver.conf` → `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`.

---

## 3. FineWine Patch Architecture: Surgical Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing (`NtDelayExecution`) |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (ACE driver interface) |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.1 What the Patched Modules Contain

| Patch Family | File | Origin | Purpose |
|--------------|------|--------|---------|
| **Rosetta Fix 1** | `dlls/ntdll/unix/signal_x86_64.c` | FineWine (novel) | Skip multi-byte `0F 1F` NOPs that Rosetta 2 erroneously faults on (VMProtect/TenProtect protector) |
| **Rosetta Fix 2** | `dlls/ntdll/unix/signal_x86_64.c` | FineWine (novel) | Deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged `mov cr3` probes (ACE anti-VM check) |
| **dw-proton int3 spoof** | `dlls/kernel32/module.c` | dw-proton | Return `int3` stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` via `GetProcAddress` |
| **dw-proton QPC timing** | `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via high-resolution QPC spin loops (ACE timing checks) |
| **dw-proton em-backports** | `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,...}` | dw-proton | 17 `ntoskrnl.exe` exports ACE's driver calls (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, etc.) |
| **Build fix** | `dlls/win32u/vulkan.c` | FineWine | `SONAME_LIBVULKAN` fallback for minimal 64-bit build |

### 3.2 The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because FineWine's minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** The deployment scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```python

---

## 4. Build Pipeline

### 4.1 Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from codeweavers.com |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

Homebrew packages: `bison` (≥3.0, ahead of system bison 2.3 on PATH), `mingw-w64`, `meson`, `pkg-config`, `freetype`, `gnutls`, `molten-vk`, `sdl2`.

### 4.2 Build Steps

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

---

## 5. Deployment into CrossOver

### 5.1 Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at a mounted Apple GPTK DMG).
3. Adds the `@loader_path/../../../lib64` rpath to `ntdll.so`.
4. Re-seals the whole bundle with an ad-hoc signature (`codesign --force --sign - --preserve-metadata=entitlements`).
5.
