# Endfield_FineWine Wiki — Engineering Reference

## crossover_wine_architecture

> **This page provides a comprehensive technical overview of the CrossOver Wine architecture as it relates to the Endfield_FineWine project.** It covers the architectural decisions, module swapping mechanisms, and underlying systems that enable Arknights: Endfield to run on Apple Silicon macOS.

> **Status (2026-09-23):** ✅ Working on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

### 1. Overview

CrossOver (CodeWeavers) is a commercial distribution of Wine, the compatibility layer that allows Windows applications to run on macOS, Linux, and other POSIX-compliant operating systems. The Endfield_FineWine project modifies CrossOver's Wine to support Arknights: Endfield, which was previously rated *"Installs, Will Not Run"* by CodeWeavers.

This documentation covers the architectural foundations, module swapping mechanisms, and deployment workflows that make this compatibility possible.

---

### 2. CrossOver and Wine Relationship

| Aspect | CrossOver | Proton (Steam) |
|--------|-----------|----------------|
| **Base** | Fork of upstream Wine with CodeWeavers patches | Based on Wine with Valve/Proton-specific patches |
| **32-on-64** | `win32on64` — custom 32-bit emulation inside 64-bit process | Classic WoW64 multilib |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | D3DMetal, DXMT, DXVK+MoltenVK | DXVK/VKD3D over native Vulkan |
| **Sync** | MSync (kqueue/Mach semaphores) | esync/fsync (eventfd/futex) |

> **Key insight:** The dw-proton patches that make Endfield launch on Linux **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine, which has a different architecture.

---

### 3. Apple Silicon and Rosetta 2

On Apple Silicon, CrossOver Wine is an **x86_64 build** translated by Apple's **Rosetta 2** (x86_64 → arm64). The architecture flow is:

```text
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```json

> **VERIFIER CAUTION:** The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code**; running 32-bit code was a **fragile custom hack** (win32on64), not routine Rosetta translation. This difficulty is *why* 32-bit bottles are being dropped.

#### Rosetta 2 Detection Surface

Rosetta reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. However, ACE could detect:

1. **CPUID brand string contains `VirtualApple`** (strongest tell via CPUID leaves `0x80000002`–`0x80000004`)
2. **AVX/AVX2 support** — unsupported under Rosetta 2 before macOS 15, raising SIGILL
3. **AVX-512** — still unsupported on macOS 15+, residual SIGILL persists

> **Net:** Rosetta adds a modest fingerprint surface, but it is **not** the primary launch blocker for Endfield.

---

### 4. The `win32on64` Architecture

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina**. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- Requires a **custom-patched Clang/LLVM** that emits **thunk code** to marshal calls across the 32/64-bit boundary
- Enabled with `./configure --enable-win32on64`

> **Note:** This is **architecturally different from Microsoft/Wine WoW64**: win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

---

### 5. Bundle Layout — Files You Will Edit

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
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```text

#### Runtime Environment (confirmed from CodeWeavers forum):

```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

Bottles (prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

---

### 6. Module Swapping — The Core Deployment Mechanism

Instead of compiling and replacing the entire CrossOver app (which bundles proprietary components), the project builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (`CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

> **Critical:** Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

### 7. Graphics Backend Selection

CrossOver 26 exposes **five per-bottle backends** in Advanced Settings: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

#### Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---------|-------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended for performance |
| **Launch Flag** | `-force-d3d11` | Required — DX12 white-screens |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) | Optional — upgrades D3DMetal 3.0 → 4.0 |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT | DLSS needs NGX fix |
| **MSync** | `on` (default) | Mach-semaphore sync |

#### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Thinner translation, lower RAM |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Shader stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `vkd3d` can't compile DXIL |

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior.

#### DXMT vs. D3DMetal vs. DXVK

| Aspect | DXMT | D3DMetal | DXVK |
|--------|------|----------|------|
| **Translation** | D3D11 → Metal (direct) | D3D11/12 → Metal (via framework) | D3D10/11 → Vulkan → MoltenVK |
| **Full implementation** | ✅ Yes (4.7 MB `d3d11.dll`) | ❌ No (114 KB shim) | ✅ Yes |
| **DLSS support** | ✅ Via MetalFX (with NGX fix) | ✅ Via MetalFX | ❌ No |
| **Mod compatibility** | ✅ Works with EFMI | ✅ Works | ❌ Fails |
| **Memory usage** | ~8–12 GB | ~16 GB | Variable |
| **ReShade precedent** | ✅ Reported working on macOS | ⚠️ Unknown | ✅ Works on Linux |

> **Working hypothesis:** DX11 + **DXMT** is the backend that structurally resembles "Linux/Proton with DXVK" and is most likely to accept a 3DMigoto hook. D3DMetal is kept for unmodded play.

---

### 8. Code-Signing and Deployment

#### Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

Two approaches exist, but only one works cleanly:

**(A) Strip the signature** (what CXPatcher does):
- Remove/disable `Contents/CodeResources` + `Contents/_CodeSignature`
- **Fails** once the copy carries a `com.apple.provenance` xattr
- macOS attaches provenance to files created by apps Gatekeeper-checked after download
- With seal stripped, **every binary inside is SIGKILLed** (exit 137)

**(B) Ad-hoc re-sign the whole bundle** (recommended):
```bash

# On a fresh copy that has never been launched (staged in $TMPDIR, then mv'd into place)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app   # "resource fork..." detritus

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

- Nested binaries keep CodeWeavers' Developer ID signatures
- Swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --
