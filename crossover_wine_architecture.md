# Crossover Wine Architecture

> **Engineering Reference** — How CrossOver's Wine is built, packaged, and modified for the Endfield_FineWine project.

---

## Table of Contents

1. [What CrossOver Is](#what-crossover-is)
2. [The `win32on64` macOS Innovation](#the-win32on64-macos-innovation)
3. [Apple Silicon: x86_64 Under Rosetta 2](#apple-silicon-x86_64-under-rosetta-2)
4. [The arm64 Transition (Strategic Risk)](#the-arm64-transition-strategic-risk)
5. [CrossOver vs. Proton: Key Differences](#crossover-vs-proton-key-differences)
6. [Bundle Layout — The Files We Edit](#bundle-layout--the-files-we-edit)
7. [Runtime Environment](#runtime-environment)
8. [The Surgical Module Swap Architecture](#the-surgical-module-swap-architecture)
9. [The `LC_RPATH` / `cxcompatdb.so` Dependency](#the-lcrpath-cxcompatdbso-dependency)
10. [Code-Signing After Modification](#code-signing-after-modification)
11. [Bottle Structure](#bottle-structure)
12. [Building CrossOver's Wine from Source](#building-crossovers-wine-from-source)

---

## What CrossOver Is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

| Property | Detail |
|---|---|
| License | LGPL-2.1 (Wine portions) |
| Source tarballs | `https://media.codeweavers.com/pub/crossover/source/` |
| Community git mirror | `github.com/tbodt/crossover-wine` |
| Active build fork | `Gcenx/winecx` (branch `crossover-wine`) |
| Current Wine base (CrossOver 26.x) | Wine 11.0 |
| Current Wine base (CrossOver 27) | Wine 11.x (native arm64 transition) |

> **Key fact for this project:** The patches we apply (dw-proton anti-cheat ports, Rosetta 2 signal fixes) are written against **upstream/Proton Wine**, not CrossOver's `winecx` fork. Rebase conflicts are expected — this is where the real engineering lives.

---

## The `win32on64` macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How It Works

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`.
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit.
- 16-bit executables are **unsupported**.

### The Custom Compiler Requirement

`win32on64` requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**

> ⚠️ **Toolchain risk:** The `gcenx/wine/cx-llvm` Homebrew bottle was reported unavailable (GabLeRoux issue #51, May 2025). The recommended path for this project is a **64-bit-only build** — Arknights: Endfield is 64-bit only, so `win32on64` is not needed. See [Building from Source](#building-crossovers-wine-from-source).

### Architectural Distinction

`win32on64` is **architecturally different from Microsoft/Wine WoW64** — it is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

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

The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The DIY FOSS build produces an x86_64 Wine under Rosetta 2, which is exactly where the `#ifdef __x86_64__` hack compiles in. This is the configuration the project targets.

> ⚠️ **Verification note:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" oversimplifies. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a fragile custom hack, not routine Rosetta translation. That difficulty is *why* 32-bit bottles are being dropped.

---

## The arm64 Transition (Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds:

| Milestone | Status |
|---|---|
| Linux preview | Since Nov 2025 |
| Mac in progress | Targeting macOS 27+ |
| Rosetta 2 drop | Before Apple removes Rosetta with ~macOS 28 (2027) |

**CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

### Why This Is a Risk for Endfield_FineWine

The dw-proton int3 hack is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish:

- A native arm64 CrossOver would **not** contain the int3 spoof — `needs_int3_hack`, `int3_stub`, and the spoof branch all vanish.
- `asm("int3")` is meaningless on ARM — a `brk #0`-style ARM equivalent would need to be written from scratch.
- **This is the most arch-fragile patch in the entire set.**

**Mitigation:** Pin to an x86_64 CrossOver base (26.3) for now. The DIY FOSS build path produces x86_64 Wine under Rosetta 2, which is the only configuration where the load-bearing int3 dispatcher spoof exists.

---

## CrossOver vs. Proton: Key Differences

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

### Why Patches Don't Apply Cleanly

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. The implementer must expect rebase conflicts between `winecx` and Proton's Wine.

---

## Bundle Layout — The Files We Edit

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

### The Three Patched Modules

The Endfield_FineWine project swaps only **three core modules** into a copy of CrossOver:

| Module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports + ACE-CORE fixes |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

> **ACE-CORE update (Oct 2026):** The installers now carry **five** Wine modules. The `ace-core/` patch set adds `lsass.exe` (a stub ACE-CORE scans for) and a patched `wineboot.exe`, plus the `wineserver` binary for kernel-object token/directory support. See [14 — The ACE-CORE Regression](project-information/14-ace-core-regression.md).

---

## Runtime Environment

```html
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

Bottles (prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/`.

---

## The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), the project builds a **minimal 64-bit-only Wine** and swaps **only the patched modules**:

1. **`cp -a /Applications/CrossOver.app build/CrossOver_patched.app`** (must be **26.3**, matching the build).
2. Copy the patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`.
3. Patch the bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and seed launcher templates so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle.

This is automated in [`scripts/swap-into-crossover.sh`](../scripts/README.md).

### Why Only Three Modules?

The custom Wine build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else. The patched modules contain:

- **Rosetta 2 signal handling fixes** (NOP skip + privileged instruction classification)
- **`KiUser*Dispatcher` int3 spoof** (tpshell workaround)
- **17 backported NT kernel functions** (dw-proton em-backports)

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**dyld resolves rpaths through the calling binary (`ntdll.so`).** Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

### The Fix

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

**Verified:** every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, and the game renders.

---

## Code-Signing After Modification

Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`). Under **hardened runtime + library validation**, replacement dylibs not signed by Apple or the **same Team ID** won't load.

### The Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

**(A) Signature stripping alone fails** once the copy carries a `com.apple.provenance` xattr. With the seal stripped, **every binary inside is SIGKILLed** (`wineserver --version` exits 137) and a *"CrossOver_Endfield_Patch is damaged and can't be opened"* dialog appears.

**(B) Re-sealing the outer bundle ad-hoc works:**

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

### What the Re-seal Does

- **Nested binaries** keep CodeWeavers' Developer ID signatures.
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- The **swapped PE modules** (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- The **main executable** keeps its entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic) but loses the hardened runtime.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.

### Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both original `CrossOver.app` and `CrossOver_Endfield_Patch.app` interchangeable — and frequently delegates to the original
