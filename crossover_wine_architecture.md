# CrossOver Wine Architecture on macOS

## Engineering Reference

This document provides a comprehensive technical overview of CrossOver's Wine architecture on macOS, specifically as it relates to the Endfield_FineWine project. Understanding this architecture is essential for building, patching, and deploying the custom Wine build that enables Arknights: Endfield to run on Apple Silicon.

---

## Table of Contents

1. [Overview](#overview)
2. [What is CrossOver?](#what-is-crossover)
3. [The win32on64 Architecture](#the-win32on64-architecture)
4. [Apple Silicon: x86_64 Under Rosetta 2](#apple-silicon-x86_64-under-rosetta-2)
5. [CrossOver vs. Proton: Key Differences](#crossover-vs-proton-key-differences)
6. [Bundle Layout](#bundle-layout)
7. [Runtime Environment](#runtime-environment)
8. [Bottle Structure](#bottle-structure)
9. [Graphics Stack](#graphics-stack)
10. [Building CrossOver Wine from Source](#building-crossover-wine-from-source)
11. [Swapping Custom Wine into CrossOver](#swapping-custom-wine-into-crossover)
12. [Code Signing and Security](#code-signing-and-security)
13. [Open Questions](#open-questions)
14. [Related Documentation](#related-documentation)

---

## Overview

CrossOver is CodeWeavers' commercial distribution of Wine, optimized for macOS and Linux. On macOS, CrossOver implements a unique architecture called **`win32on64`** that allows 32-bit Windows applications to run on macOS 10.15+ (Catalina and later), which removed all 32-bit system support.

For the Endfield_FineWine project, we build a custom version of CrossOver's Wine (specifically the 64-bit components) with patches that enable the ACE anti-cheat and VMProtect/TenProtect protector to function correctly on Apple Silicon.

---

## What is CrossOver?

| Aspect | Details |
|--------|---------|
| **License** | Wine portions: LGPL-2.1; CrossOver proprietary components: Commercial |
| **Source Availability** | Source tarballs published at `media.codeweavers.com/pub/crossover/source/` |
| **Git Mirror** | `github.com/tbodt/crossover-wine` (LGPL-2.1) |
| **Community Build Fork** | `Gcenx/winecx` (branch: `crossover-wine`) |
| **Wine Base** | CrossOver 26.x → Wine 11.0; CrossOver 27.x → Wine 11.x+ |

CrossOver's Wine is a fork of upstream Wine with CodeWeavers' patches for macOS integration, graphics (D3DMetal, DXMT), synchronization (MSync), and application compatibility.

---

## The win32on64 Architecture

### The Problem

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina**:
- No 32-bit dyld
- No 32-bit system libraries
- Classic 32-bit Wine and classic WoW64 cannot run

### The Solution: win32on64

CrossOver's `win32on64` runs 32-bit x86 Windows code **inside a single 64-bit macOS process**:

```text
┌─────────────────────────────────────────────────────────────┐
│                    64-bit macOS Process                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Wine 64-bit Support Code                │    │
│  │  (All Wine internals, macOS deps, graphics stack)   │    │
│  └─────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │           32-bit Code Segment (via LDT)              │    │
│  │         Guest Windows 32-bit Code Runs Here          │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```text

**Key Characteristics:**
- Uses a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**
- Set up via the **i386 LDT (Local Descriptor Table)** / `i386_set_ldt`
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state
- macOS 10.15.4 added an entitlement removing that need
- All Wine's own support code and every macOS dependency library stay **64-bit**
- Only guest Windows code runs 32-bit
- 16-bit executables are unsupported

### Compiler Requirement

`win32on64` **requires a custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary.

> **Critical:** Stock upstream LLVM/Clang **cannot** build `--enable-win32on64`. This is why upstream Wine never merged `win32on64` — it's macOS-specific and compiler-dependent.

**Build Flag:** `./configure --enable-win32on64`

**Resulting Binaries:**
- `wine32on64` — the 32-on-64 loader
- `wine32on64-preloader` — preloader variant (naming consistent with upstream conventions)

---

## Apple Silicon: x86_64 Under Rosetta 2

### The Execution Stack

On Apple Silicon, CrossOver Wine is an **x86_64 build** translated by Apple's **Rosetta 2**:

```json
Windows API Calls
       │
       ▼
┌──────────────────┐
│   Wine (x86_64)  │  ← Built as x86_64 Mach-O binaries
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Rosetta 2      │  ← x86_64 → arm64 dynamic binary translation
│   (x86_64→arm64) │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Apple Silicon  │  ← ARM64 CPU (M1/M2/M3/M4)
│   (ARM64)        │
└──────────────────┘
         │
    ┌────┴────┐
    ▼         ▼
Graphics    Sync
    │         │
    ▼         ▼
D3DMetal/   MSync
DXMT/DXVK   (kqueue/
+MoltenVK   Mach semaphores)
    │         │
    ▼         ▼
Metal      Kernel
Framework
```text

### The arm64 Transition (Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds:
- Linux preview since November 2025
- Mac in progress
- Intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**

**CrossOver 27** will:
- Retire `win32on64` / 32-bit bottles in favor of 64-bit bottles
- Drop Intel Mac support entirely
- Require Apple Silicon on **macOS 14 Sonoma or later**

> **⚠️ Critical for This Project:** The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine build**. The platform is trending toward native arm64 exactly where that fix would vanish. We must target an x86_64 CrossOver base under Rosetta 2 for now.

---

## CrossOver vs. Proton: Key Differences

| Component | CrossOver (macOS) | Proton (Linux) |
|-----------|-------------------|----------------|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI Driver** | Mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/Anti-cheat Hacks** | CrossOver-specific | Proton/dw-proton-specific |

**Why This Matters:** dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine with different architecture, graphics stack, and synchronization primitives.

---

## Bundle Layout

The files you will edit when building and deploying a custom Wine:

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← Added to PATH by CrossOver
            │   ├── wine                     # wineloader (Perl wrapper)
            │   ├── wine64                   # 64-bit wine loader
            │   ├── wine64-preloader         # 64-bit preloader
            │   ├── wine32on64               # 32-on-64 loader (if built)
            │   ├── wine32on64-preloader     # 32-on-64 preloader
            │   ├── wineserver               # Per-prefix daemon (64-bit macOS process)
            │   └── wineloader               # Symlink to wine
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries
            │   └── ...                      # (incl. dxvk 32-bit)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries
            │   ├── x86_64-windows/          # 64-bit Windows DLLs (PE format)
            │   │   ├── ntdll.dll
            │   │   ├── kernel32.dll
            │   │   ├── ntoskrnl.exe
            │   │   ├── d3d11.dll
            │   │   ├── dxgi.dll
            │   │   └── ...
            │   ├── x86_64-unix/             # 64-bit Unix .so libraries
            │   │   ├── ntdll.so
            │   │   └── ...
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            │       └── ...                  # (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            ├── lib64/libMoltenVK-latest.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime Environment (Confirmed)

```bash
CX_ROOT=/Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH+=.../SharedSupport/CrossOver/bin
WINESERVER=.../bin/wineserver
WINELOADER=.../bin/wineloader
DYLD_LIBRARY_PATH=.../lib64
```html

---

## Bottle Structure

Bottles (Wine prefixes) live at:
```javascript
~/Library/Application Support/CrossOver/Bottles/<name>/
```javascript

Per-bottle files:
- `cxbottle.conf` — Bottle configuration (JSON-like)
- `*.reg` — Registry hives (`user.reg`, `system.reg`, `userdef.reg`)
- `drive_c/` — C: drive (`Program Files`, `Windows`, `users`, etc.)
- `dosdevices/` — DOS device mappings (`c:` → `../drive_c`, `z:` → `/`)
- `cxassoc.conf` — File associations
- `cxmenu.conf` — Menu entries
- `cxnsplugin.conf` — Browser plugin config
- `desktopdata/` — Desktop integration data
- `windata/` — Window manager data

### Bottle Path Override

Configured in `Contents/SharedSupport/CrossOver/etc/CrossOver.conf`:
```ini
[Bottle Defaults]
CX_BOTTLE_PATH = /custom/path/to/bottles

[EnvironmentVariables]

# Global environment variables for all bottles

```text

---

## Graphics Stack

CrossOver 26.x includes multiple graphics backends:

| Backend | Description | Status |
|---------|-------------|--------|
| **D3DMetal** | Apple's Game Porting Toolkit (GPTK) — DirectX 11/12 → Metal directly | Bundled (v3.0 in CX 26) |
| **DXMT** | `3Shain/dxmt` — Open-source D3D11/D3D10 → Metal | Bundled (v0.72 in CX 26) |
| **DXVK** | DirectX 9/10/11 → Vulkan → MoltenVK → Metal | Bundled |
| **vkd3d-proton** | DirectX 12 → Vulkan → MoltenVK → Metal | Bundled (v1.18 in CX 26) |
| **WineD3D** | Wine's built-in D3D implementation (software/fallback) | Always available |

### Backend Selection

Controlled per-bottle via `cxbottle.conf`:
```json
{
  "CX_GRAPHICS_BACKEND": "d3dmetal",
  "CX_ACTIVE_GRAPHICS_BACKEND": "d3dmetal",
  "DXMT_ENABLE_NVEXT": "1",
  "D3DM_ENABLE_METALFX": "1",
  "WINEMSYNC": "1"
}
```text

The backend is applied **per-process** by `cxcompatdb.so`, which our patched `ntdll.so` dlopens at process start.

---

## Building CrossOver Wine from Source

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series) |
| **macOS** | 15 (Sequoia) or newer |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **CrossOver** | 26.3, licensed, from codeweavers.com |

### Dependencies (Homebrew)

```bash

# Toolchain

brew install bison mingw-w64 meson pkg-config flex git make

# Runtime libraries

brew install freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base krb5 sane-backends

# Optional (for DXVK)

brew install meson glslang
```yaml

> **⚠️ Critical:** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old". Verify with `which bison` (must NOT be `/usr/bin/bison`).

### The cx-llvm Problem

**`cx-llvm` (the prebuilt patched CrossOver clang bottle) is GONE.** `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula.

**The CrossOver 26.3 source tarball does NOT bundle `clang`/`llvm`.** It's ~142 MB and contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang`, no `llvm`**.

### Good News: We Don't Need win32on64

Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, all game DLLs at 64-bit addresses. A **64-bit-only Wine** builds with the **standard toolchain**
