# CrossOver Wine Architecture

> **Engineering Reference** — Deep-dive into how CrossOver's Wine is built, packaged, and integrated on Apple Silicon, and how this project modifies it.

---

## Table of Contents

1. [Overview](#overview)
2. [The win32on64 Mechanism](#the-win32on64-mechanism)
3. [Apple Silicon: x86_64 under Rosetta 2](#apple-silicon-x86_64-under-rosetta-2)
4. [The arm64 Transition](#the-arm64-transition)
5. [Bundle Layout](#bundle-layout)
6. [CrossOver vs. Proton vs. Upstream Wine](#crossover-vs-proton-vs-upstream-wine)
7. [Graphics Integration](#graphics-integration)
8. [Synchronization: MSync](#synchronization-msync)
9. [Build System & Configuration](#build-system--configuration)
10. [Module Swap Architecture](#module-swap-architecture)
11. [Practical Reference](#practical-reference)

---

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution built on a **fork of upstream Wine** with CodeWeavers' proprietary patches. The Wine portions remain **LGPL-2.1**, which is why source must be published.

```text
Windows API calls
       │
       ▼
   Wine (x86_64)          ← our patched layer
       │
       ▼
   Rosetta 2 (x86_64→arm64)  ← Apple Silicon translation
       │
       ▼
   arm64 CPU / Metal GPU
```text

**Key architectural facts:**

| Property | Value |
|---|---|
| License | LGPL-2.1 (Wine portions) |
| Current Wine base | Wine 11.0 (CrossOver 26.3) |
| Source mirror | `github.com/tbodt/crossover-wine` |
| Community fork | `Gcenx/winecx` (branch `crossover-wine`) |
| Source tarball | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz` |

### What makes CrossOver different from stock Wine

CrossOver is not just "Wine + a GUI." It contains:

1. **`win32on64`** — a macOS-specific technology to run 32-bit Windows code inside a 64-bit process (see below)
2. **Custom Clang/LLVM** — patched toolchain that emits 32/64-bit thunk marshalling code
3. **Graphics backends** — D3DMetal (Apple GPTK), DXMT, DXVK+MoltenVK
4. **MSync** — Mach/kqueue-based synchronization primitives
5. **Bottle management** — per-application Windows prefixes with GUI configuration
6. **Code-signed bundle** — hardened runtime, library validation, entitlements

---

## The win32on64 Mechanism

### The problem it solves

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina**:
- No 32-bit `dyld`
- No 32-bit system libraries
- Classic 32-bit Wine and classic WoW64 cannot run

### How win32on64 works

CrossOver's answer is **`win32on64`** — running 32-bit x86 Windows code **inside a single 64-bit macOS process**.

```mermaid
flowchart LR
    subgraph Process["Single macOS Process (64-bit)"]
        subgraph Host["Host Layer (64-bit)"]
            H1["macOS dylibs (64-bit)"]
            H2["Wine support code (64-bit)"]
            H3["D3DMetal / Metal (64-bit)"]
        end
        subgraph Guest["Guest Layer (32-bit x86)"]
            G1["32-bit Windows DLLs"]
            G2["32-bit Windows exe"]
            G3["Wine 32-bit thunk layer"]
        end
    end
    
    G3 -->|"i386 LDT code segment"| G2
    G3 -->|"custom Clang thunks"| H2
```html

**Key technical details:**

- Uses the **i386 LDT** (Local Descriptor Table) kernel feature to set up a **32-bit code segment inside a 64-bit process**
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state
- macOS 10.15.4+ added an **entitlement** removing that need
- All Wine support code and macOS dependencies stay **64-bit**; only guest Windows code runs 32-bit
- 16-bit executables are **unsupported**

### Custom toolchain requirement

`win32on64` **requires CodeWeavers' patched Clang/LLVM** that emits **thunk code** to marshal calls across the 32/64-bit boundary.

```bash

# Stock upstream LLVM/Clang CANNOT build --enable-win32on64

# You must use one of:

# 1. brew install gcenx/wine/cx-llvm          # fast, prebuilt bottle

# 2. Compile clang/llvm from CrossOver tarball # slow, self-contained

```bash

⚠️ **Note:** As of May 2025, the `gcenx/wine/cx-llvm` Homebrew bottle has been reported unavailable (GabLeRoux issue #51). You may need to compile the bundled `clang/llvm` directories from the CrossOver source tarball.

### Build configuration

```bash

# 64-bit tree

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
  <src>/configure --enable-win64 --with-vulkan --disable-tests \
    --without-alsa --without-capi --without-dbus --without-inotify \
    --without-oss --without-pulse --without-udev --without-usb \
    --without-v4l2 --without-gsm --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 32-on-64 tree (built against the 64-bit tree)

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ <same flags> \
  <src>/configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
    --without-cms --without-openal --without-gstreamer --without-gphoto \
    --without-krb5 --without-sane --without-vulkan --disable-vulkan_1 \
    --disable-winedbg --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

### Output binaries

| Binary | Purpose |
|---|---|
| `wine64` | 64-bit Wine loader |
| `wine32on64` | 32-on-64 Wine loader |
| `wine64-preloader` | 64-bit address-space preloader |
| `wine32on64-preloader` | 32-on-64 preloader |
| `wineserver` | Per-prefix daemon (64-bit macOS process) |
| `wineloader` | CrossOver's Wine launcher wrapper |

---

## Apple Silicon: x86_64 under Rosetta 2

### The critical architectural fact

**On Apple Silicon, CrossOver Wine is an x86_64 build translated by Rosetta 2.** This is not a native arm64 application.

```text
┌─────────────────────────────────────────────────────┐
│                   CrossOver.app                     │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │         x86_64 Wine (our patched build)       │   │
│  │  • ntdll.so     • kernel32.dll               │   │
│  │  • ntoskrnl.exe • d3d11.dll                  │   │
│  │  • winemac.drv  • all Wine DLLs              │   │
│  └──────────────────────┬───────────────────────┘   │
│                         │                           │
│  ┌──────────────────────▼───────────────────────┐   │
│  │              Rosetta 2                        │   │
│  │  (x86_64 → arm64 JIT translation)            │   │
│  │  • CPUID: GenuineIntel, Family 6             │   │
│  │  • Brand string: "VirtualApple @ 2.50GHz"    │   │
│  │  • AVX/AVX2 supported (macOS 15+)            │   │
│  │  • AVX-512 NOT supported                      │   │
│  └──────────────────────┬───────────────────────┘   │
│                         │                           │
│  ┌──────────────────────▼───────────────────────┐   │
│  │           arm64 CPU + Metal GPU               │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```python

### Why this matters for the int3 hack

The dw-proton `KiUser*Dispatcher` int3 spoof is guarded by `#ifdef __x86_64__`:

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    // ... process name check for Endfield.exe / EM-Win64-Shipping.exe
}
static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n");
}

# endif

```bash

**This only compiles into an x86_64 Wine build.** The DIY FOSS build path (`arch -x86_64 bash`) produces exactly that — an x86_64 Wine under Rosetta 2 — so the hack *will* compile in.

A future **native arm64** CrossOver would **not** include it, and `asm("int3")` is meaningless on ARM. This is a strategic risk for the project.

### Rosetta 2 detection surface

x86_64 code running under Rosetta 2 has a fingerprint surface that anti-cheat systems *could* detect:

| Tell | Confidence | Notes |
|---|---|---|
| CPUID brand string contains `VirtualApple` | **high** | The single strongest Rosetta tell |
| AVX-512 unsupported | **high** | macOS 15+ added AVX/AVX2, but not AVX-512 |
| Memory-ordering (Apple TSO) | **medium** | Theoretically usable, no evidence ACE uses it |
| Instruction-timing side channels | **medium** | Theoretically usable, no evidence ACE uses it |

---

## The arm64 Transition

### CodeWeavers' direction

CodeWeavers has announced **native arm64 CrossOver** builds:

- **Linux preview** since November 2025
- **Mac in progress** — intended to drop Rosetta 2 before Apple removes it with ~macOS 28 (2027)
- **CrossOver 27** retires `win32on64` / 32-bit bottles, drops Intel Mac support, requires Apple Silicon on macOS 14 Sonoma+

### Implications for this project

| Aspect | x86_64 CrossOver (current) | Native arm64 CrossOver (future) |
|---|---|---|
| int3 hack (`#ifdef __x86_64__`) | ✅ Compiles in | ❌ Compiles out entirely |
| em-backports (portable C) | ✅ Works | ✅ Works |
| `NtDelayExecution` QPC | ✅ Works | ✅ Works |
| Rosetta detection surface | Present | **Eliminated** |
| AVX-512 unavailable | ✅ Present | ✅ Native ARM has it |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists.

---

## Bundle Layout

This is the structure you will edit when swapping modules:

```text
/Applications/CrossOver.app/
└── Contents/
    ├── Info.plist              # Bundle metadata, version, entitlements
    ├── PkgInfo                # Package info
    ├── CodeResources          # Code signature resources
    ├── _CodeSignature/        # Code signature directory
    └── SharedSupport/
        └── CrossOver/          # ← CX_ROOT (exposed at runtime)
            ├── bin/             # Added to PATH by CrossOver
            │   ├── wine             # Wineloader wrapper (Perl)
            │   ├── wineloader       # Actual Wine loader
            │   ├── wine64           # 64-bit Wine binary
            │   ├── wine64-preloader # Address-space preloader
            │   ├── wineserver       # Per-prefix daemon
            │   └── wine32on64       # 32-on-64 loader (if present)
            ├── lib/wine/          # 32-bit-side PE + .so libraries
            │   ├── x86_64-unix/    # 64-bit Unix .so files
            │   │   └── ntdll.so    # ← SWAPPED: Rosetta fixes + QPC timing
            │   └── x86_64-windows/ # 64-bit Windows PE modules
            │       ├── kernel32.dll # ← SWAPPED: int3 dispatcher spoof
            │       ├── ntoskrnl.exe # ← SWAPPED: 17 em-backports
            │       ├── d3d11.dll
            │       ├── d3d12.dll
            │       └── dxgi.dll
            ├── lib64/wine/        # 64-bit-side PE + .so libraries
            │   └── apple_gpt/     # GPTK / D3DMetal payload
            │       ├── D3DMetal.framework
            │       ├── libd3dshared.dylib
            │       └── wine/      # CrossOver's D3DMetal glue
            ├── lib64/             # 64-bit shared libraries
            │   ├── libMoltenVK.dylib
            │   ├── libgnutls.30.dylib
            │   └── apple_gpt/
            └── etc/
                └── CrossOver.conf  # [Bottle Defaults]/[EnvironmentVariables]
```bash

### Runtime environment

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```yaml

### Bottles (prefixes)

```yaml
~/Library/Application Support/CrossOver/Bottles/<name>/
├── cxbottle.conf          # Configuration (backend, env vars, etc.)
├── *.reg                 # Registry hives
├── drive_c/              # C: drive
├── dosdevices/           # DOS device mappings
├── cxassoc.conf          # File associations
├── cxmenu.conf           # Menu registrations
├── cxnsplugin.conf       # NSPlugin config
├── desktopdata/          # Desktop integration
└── windata/              # Window data
```yaml

---

## CrossOver vs. Proton vs. Upstream Wine

| Aspect | CrossOver (macOS) | Proton (Linux) | Upstream Wine |
|---|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | Classic multilib / WoW64 | `--enable-archs=i386,x86_64` |
| GUI driver | `winemac.drv` (Cocoa/Quartz/Metal) | `winex1
