# CrossOver Wine Architecture — Engineering Reference

> **Section:** Engineering Reference · **Page:** `crossover_wine_architecture`  
> **Project:** Endfield_FineWine · **Status:** Stable (verified against CrossOver 26.2 / 26.3 on Apple Silicon)  
> **Related:** [Installation](../installation.md) · [Technical Architecture](../technical.md) [Patches](../patches/README.md) · [Build from Source](04-building-crossover-wine.md) · [Swapping into CrossOver](05-swapping-into-crossover.md)

---

## 1. Overview

CrossOver (CodeWeavers) is a commercial Wine distribution built for macOS. Its Wine is a **fork of upstream Wine** with CodeWeavers patches, and the Wine portions remain governed by **LGPL-2.1** (`COPYING.LIB`). This is why the source must be published and why this project can legally build, patch, and swap Wine modules into a user-supplied CrossOver installation.

### What this page covers

This document describes the internals of CrossOver's Wine on macOS as they relate to the Endfield_FineWine patching workflow:

- The `win32on64` architecture and why it matters on Apple Silicon
- How x86_64 Wine runs under Rosetta 2
- The CrossOver bundle layout and the files the patching scripts touch
- Code-signing, SIP, quarantine, and bundle sealing requirements
- Bottle structure and per-bottle configuration
- Differences from Proton on Linux (relevant when porting dw-proton patches)

> **Scope note:** This is an engineering reference, not a user setup guide. For step-by-step installation, see [installation.md](../installation.md). For the anti-cheat patch details, see [technical.md](../technical.md) and [patches/README.md](../patches/README.md).

---

## 2. What CrossOver Is

| Property | Detail |
|---|---|
| **License** | LGPL-2.1-or-later for Wine portions; proprietary for CodeWeavers-specific components |
| **Source tarballs** | `https://media.codeweavers.com/pub/crossover/source/` (directory listing returns HTTP 403 to automated fetches) |
| **Git mirror** | `github.com/tbodt/crossover-wine` (LGPL-2.1) |
| **Community build fork** | `Gcenx/winecx` (branch `crossover-wine`) |
| **Wine base (CrossOver 26)** | Wine 11.0 |
| **Architecture (Apple Silicon)** | x86_64 Wine translated by Rosetta 2 → arm64 |

CrossOver adds several macOS-specific layers on top of upstream Wine:

- **`winemac.drv`** — mature Cocoa/Quartz/Metal GUI driver (vs. `winex11.drv` / `winewayland.drv` on Linux)
- **D3DMetal** — DirectX → Metal translation directly (Apple Game Porting Toolkit payload)
- **DXMT** — D3D11 → Metal translation layer (3Shain/dxmt, CodeWeavers-funded)
- **MSync** — Mach-semaphore / kqueue synchronization (vs. esync/fsync on Linux)
- **`win32on64`** — 32-bit Windows code inside a single 64-bit macOS process

---

## 3. `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run natively. CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`.
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang cannot build `--enable-win32on64`.
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

> ⚠️ **Architectural note:** This is different from Microsoft/Wine WoW64. `win32on64` is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

### The arm64 Transition (Strategic Risk)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 before Apple removes Rosetta with ~macOS 28 (2027).
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

**Why this matters for Endfield_FineWine:** the dw-proton int3 dispatcher hack is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. The project pins to an x86_64 CrossOver base (26.3) for now.

---

## 4. Apple Silicon: x86_64 Under Rosetta 2

On Apple Silicon, CrossOver Wine is an **x86_64 build**. The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and `win32on64`'s 32-bit guest code is x86-emulated on top of that.

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```json

> ⚠️ **Verifier caution:** Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon. Running 32-bit code there was a fragile custom hack (`win32on64`), not routine Rosetta translation. That difficulty is exactly why 32-bit bottles are being dropped.

### How CrossOver's Wine Differs from Proton's Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

## 5. Bundle Layout — The Files You Will Edit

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

Confirmed from CodeWeavers forum output:

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (Prefixes)

Bottles live at:

```yaml
~/Library/Application Support/CrossOver/Bottles/<name>/
```yaml

Each bottle contains:

- `cxbottle.conf` — bottle configuration (backend, MSync, DLSS toggles, etc.)
- `*.reg` — Windows registry files
- `drive_c` — virtual C: drive
- `dosdevices` — drive mappings (e.g. `z: -> /`)
- `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`

---

## 6. Code-Signing, SIP, and Quarantine

### SIP Does Not Protect CrossOver.app

**SIP filesystem protection in `/Applications` covers only Apple's preinstalled apps** (Safari, Terminal, Console, App Store, Notes, …). User-installed apps like CrossOver are freely modifiable with normal permissions. You do **not** need `csrutil disable` to patch CrossOver.

The real barriers are:

1. **Code-signing integrity** of the bundle (editing binaries invalidates the `CodeResources` seal)
2. **Gatekeeper / quarantine** (`com.apple.quarantine` xattr)

### CXPatcher's Approach (Reference Only)

**CXPatcher** (`italomandara/CXPatcher`) is a SwiftUI drag-and-drop app that upgrades a copy of CrossOver with newer graphics dependencies (DXVK, D3DMetal/GPTK, MoltenVK, optionally DXMT). Mechanism:

- Copies replacement resources into the CrossOver tree, renaming pre-existing targets to `<name>_orig` first.
- **Strips the bundle's code signature by default** — moves/disables `Contents/CodeResources` and `Contents/_CodeSignature`. There is **no `codesign`/`xattr`/`spctl` call** in its source.
- Outputs `CrossOver_patched.app`, leaving the original untouched.

> ⚠️ **CXPatcher alone is insufficient for this project.** It does not replace the Wine binary or inject custom low-level components. The ACE fixes (custom `ntoskrnl.exe`, int3 `kernel32` hack, etc.) require building a custom Wine and swapping actual binaries — see [Swapping into CrossOver](05-swapping-into-crossover.md).

### Ad-Hoc Re-Signing (Recommended)

On Apple Silicon, **every Mach-O must carry at least an ad-hoc signature to execute**. After swapping modules, re-seal the outer bundle:

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

**What this preserves:**

- Nested binaries keep CodeWeavers' Developer ID signatures.
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- Swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.

### ⚠️ Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

Stripping the signature **fails** once the copy carries a `com.apple.provenance` xattr. macOS attaches it to files created by apps that were Gatekeeper-checked after download. With the seal stripped, **every binary inside is SIGKILLed** (`wineserver --version` exits 137, even unmodified ones) and a *"CrossOver_Endfield_Patch is damaged and can't be opened"* dialog appears on every attempt.

**What works cleanly** (and what `scripts/swap-into-crossover.sh` now does) is re-sealing **only the outer bundle** ad-hoc:

```bash

# Stage in $TMPDIR, then move into place — never launch before verification

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo  "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

### Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers
