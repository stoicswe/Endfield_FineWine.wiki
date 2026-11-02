# Swapping into CrossOver — Engineering Reference

> **Page:** `swapping_into_crossover`
> **Section:** Engineering Reference
> **Project:** Endfield_FineWine
> **Last Updated:** 2026-09-23

This document provides comprehensive engineering guidance for swapping patched Wine modules into CrossOver.app on Apple Silicon macOS. It covers the build pipeline, module deployment, code-signing requirements, and operational considerations for running Arknights: Endfield through a custom-patched CrossOver build.

## Overview

The **swapping_into_crossover** workflow replaces CrossOver's core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with patched equivalents that enable Arknights: Endfield to pass its anti-cheat (ACE) initialization and VMProtect/TenProtect protector. This is distinct from CXPatcher, which only handles graphics payloads (D3DMetal/DXMT/DXVK) and cannot inject low-level Wine components.

> **⚠️ Critical:** The ACE fixes require a custom Wine build and binary swaps — CXPatcher alone is insufficient for the anti-cheat integration.

## 1. Build Pipeline Foundation

Before deploying patched modules, a minimal 64-bit-only Wine must be built. This builds with the standard Apple/Homebrew toolchain (no `cx-llvm`/`win32on64` needed since Endfield is 64-bit only).

### 1.1 Dependencies

| Component | Installation |
|-----------|-------------|
| **bison** (≥3.0) | `brew install bison` (ensure it's first on PATH) |
| **mingw-w64** | `brew install mingw-w64` |
| **meson** | `brew install meson` |
| **pkg-config** | `brew install pkg-config` |
| **flex** | `brew install flex` |
| **clang** (Homebrew) | Default Homebrew clang is sufficient |
| **git** | Pre-installed on macOS |

### 1.2 Build Script

```bash

# From the Endfield_FineWine repository root

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Install build dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine under Rosetta
./scripts/build-wine.sh build      # make -j (build tree)
```python

**Notes:**
- No `cx-llvm`/`win32on64` needed — Endfield is 64-bit only
- Build runs ~10 min on 10-core M4, 1.5–2.5 h on fewer cores
- Full logs land in `build/*.log`; piped output gets plain logs (`NO_UI=1`)

## 2. Module Swap into CrossOver

The core deployment step replaces three Wine modules in a copied CrossOver.app bundle. This is automated via `scripts/swap-into-crossover.sh` but understanding the manual process aids auditing and troubleshooting.

### 2.1 Automated Script (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the three patched modules
3. Re-seals the bundle with an ad-hoc signature
4. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`

### 2.2 Manual Process (For Auditing)

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Define paths

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 3. Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 4. Copy patched modules from build

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 5. Patch ntdll.so rpath for cxcompatdb → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 6. Re-sign and verify

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```javascript

### 2.3 Module Responsibilities

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, `0F 1F` NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

## 3. Code-Signing & Bundle Integrity

Editing binaries inside a signed `.app` invalidates the bundle seal. Two approaches exist:

### 3.1 Ad-Hoc Re-Sign (Recommended)

```bash

# On a fresh copy never launched (staged in $TMPDIR, then mv'd into place)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app && echo "patched app verifies"
```text

**Why this works:** On Apple Silicon, every Mach-O must carry at least an ad-hoc signature to execute. Nested binaries keep CodeWeavers' Developer ID signatures, and the swapped PE modules need no signature of their own.

### 3.2 Signature Stripping (Not Recommended)

Stripping the signature (`removeSignaure = true` in CXPatcher) works only while the copy has no `com.apple.provenance` xattr. Once macOS tags the bundle with `com.apple.macl`, every binary inside is SIGKILLed on launch.

### 3.3 Verification

```bash

# Inspect signature + entitlements

codesign -dv --entitlements :- CrossOver_Endfield_Patch.app

# Gatekeeper assessment

spctl -a -vv CrossOver_Endfield_Patch.app

# Remove quarantine

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```text

## 4. Bundle Identifier & Launcher Seed Templates

CrossOver writes the creating app's bundle identifier into program launchers it generates. To isolate the patched environment:

### 4.1 Change Bundle Identifier

Modify `Contents/Info.plist`:
- Change `CFBundleIdentifier` from `com.codeweavers.CrossOver` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length to stock)

### 4.2 Patch Launcher Seed Templates

The seed launcher templates (`Contents/Resources/Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) must be unpacked, their internal `Contents/Info.plist` and `Contents/MacOS/Bottle Helper` binary patched to target `com.codeweavers.CrossOvEF`, re-signed ad-hoc, and repacked.

### 4.3 Menu Helper Script

Replace `Contents/MacOS/Menu Helper` with a script (`scripts/lib/menu-helper.sh`) that runs the launcher's `CrossOverHelperCommand`. This ensures bottle-created app launchers always target the patched CrossOver.

## 5. Bottle Structure & Per-Bottle Configuration

Bottles (prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/`. Key files:

- `cxbottle.conf` — bottle configuration including `CX_GRAPHICS_BACKEND`, `WINEMSYNC`, DLSS toggles
- `user.reg` / `system.reg` — Windows registry hives
- `drive_c` — Windows drive emulation
- `dosdevices` — DOS device mappings (e.g., `z: -> /`)

### 5.1 Bottle Configuration Keys

| GUI Setting | `cxbottle.conf` Key | Values |
|-------------|---------------------|--------|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |
| High Resolution Mode | (disables pixel doubling) | — |

### 5.2 Setting the Graphics Backend

```bash

# Via script (sets CX_GRAPHICS_BACKEND and backend-specific toggle)

UPDATE=1 ./scripts/create-bottle.sh    # re-applies settings to existing bottle

# Or manually via cxbottle.conf

# Edit ~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf

```yaml

## 6. Graphics Backend Selection

Once the game launches, the graphics backend determines rendering performance and compatibility.

### 6.1 Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |

### 6.2 Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### 6.3 DLSS Under DXMT

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. DLSS produces a black scene due to an NGX resource-parameter bug.
- **DXMT with the NGX fix (3Shain/dxmt#235):** DLSS upscaling works through MetalFX. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

## 7. Optional GPTK4 / D3DMetal 4 Upgrade

GPTK4 upgrades the separate D3DMetal backend from 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR). It is **not** a DXMT dependency — DXMT has its own D3D11→Metal path.

### 7.1 When to Use GPTK4

- **High-performance Macs (M4 Pro/Max, 24 GB+):** GPTK4 can enable 120 FPS with ~50% less RAM
- **Memory-constrained Macs (16 GB):** GPTK4 reduces RAM pressure but is optional; the DXMT path uses ~8–12 GB vs D3DMetal's ~16 GB

### 7.2 Installing GPTK4

```bash

# Download from Apple Developer website

# [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)

# Scripted installation (point swap script at DMG's redist/lib/external)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external"
./scripts/swap-into-crossover.sh

# Or manual steps:

GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**⚠️ Cave
