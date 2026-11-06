# Endfield_FineWine — CrossOver Wine Architecture

## Overview

This page provides a comprehensive technical overview of the CrossOver Wine architecture as implemented in the Endfield_FineWine project. It covers the fundamental concepts, patching strategies, module swapping mechanisms, and graphics backend configurations that enable Arknights: Endfield to run on Apple Silicon macOS.

> **Note:** This documentation assumes you have read the [project README](../README.md) and are familiar with the basic setup process. For step-by-step installation instructions, see [installation.md](installation.md).

## 1. Project Architecture Overview

### 1.1 Core Components

The Endfield_FineWine project consists of several key components working together:

| Component | Description |
|-----------|-------------|
| **Patched Wine** | A minimal 64-bit-only Wine build (Wine 11.0) running under Rosetta 2 on Apple Silicon |
| **Module Swap** | Surgical replacement of only 3 core Wine modules into CrossOver.app |
| **Anti-Cheat Patches** | Ports of dw-proton patches for ACE (Anti-Cheat Expert) compatibility |
| **Graphics Backends** | DXMT, D3DMetal, or DXVK for rendering translation |
| **Code-Signing** | Ad-hoc signatures for patched binaries to bypass SIP |

### 1.2 High-Level Architecture Diagram

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] -->|x86_64 code| Rosetta["Rosetta 2 Translation"]
    Rosetta -->|Wine x86_64 loader| Wine["Patched Wine (x86_64 under Rosetta)"]
    Wine -->|3 swapped modules| AntiCheat["ACE Anti-Cheat (passes)"]
    Wine -->|Graphics backend| Render["Graphics Translation"]
    Render -->|D3D11→Metal| Metal["Apple Silicon GPU (Metal 3/4)"]
    Render -->|D3D11→Vulkan→Metal| DXVK["DXVK + MoltenVK"]
```bash

## 2. The Patched Wine Build

### 2.1 Build Configuration

The project builds a **minimal 64-bit-only Wine** using the standard Apple/Homebrew toolchain, avoiding the now-unavailable `cx-llvm` compiler:

```bash

# Dependencies (Homebrew)

brew install bison gnutls mingw-w64 pkg-config flex molten-vk

# Build Wine 64-bit only (no win32on64 needed - Endfield is 64-bit only)

./scripts/build-wine.sh all
```json

**Key configure flags:**
```json
--enable-win64 --with-vulkan --disable-tests \
--without-alsa --without-capi --without-dbus --without-inotify \
--without-oss --without-pulse --without-udev --without-usb \
--without-v4l2 --without-gsm
```json

### 2.2 Architecture Decisions

- **x86_64 under Rosetta 2**: The DIY FOSS build produces x86_64 binaries that run under Rosetta 2 — this is **not** a native arm64 Wine
- **No `win32on64`**: Endfield is 64-bit only, so the custom `win32on64` compiler is unnecessary
- **Standard clang**: Uses Homebrew `clang` instead of CodeWeavers' patched compiler

### 2.3 Rosetta 2 Bug Fixes (Critical)

Two novel Rosetta 2 signal-handling fixes reside in `dlls/ntdll/unix/signal_x86_64.c`:

#### Fix 1: Multi-byte NOP (`0F 1F`) Skip

- **Problem**: VMProtect emits `0F 1F` NOPs that Rosetta erroneously faults on
- **Solution**: Decode instruction length and advance `RIP` past the NOP
- **Result**: VMProtect executes smoothly without crashing

#### Fix 2: Privileged Instruction Classification

- **Problem**: `mov rbx, cr3` generates invalid opcode under Rosetta instead of `#GP`
- **Solution**: Check `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`
- **Result**: ACE's anti-VM check passes completely

> **Both fixes are general CrossOver-on-Apple-Silicon bugs** and worth upstreaming to CodeWeavers (reference WineHQ Bug 45083).

## 3. Module Swapping Architecture

### 3.1 The Three Patched Modules

Instead of replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management) remain stock CodeWeavers binaries.

### 3.2 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. Because the minimal build didn't carry the custom rpath, `cxcompatdb.so` would silently fail.

**Fix**: Bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
    /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

### 3.3 Deployment Workflow

```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle

./scripts/create-bottle.sh

# 4. Install game via Gryphline launcher

# 5. Launch with -force-d3d11

```yaml

## 4. Graphics Backend Configuration

### 4.1 Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter, EFMI won't load |

### 4.2 Recommended Configuration

**DXMT + `-force-d3d11`** is the recommended setup:

```bash

# Set bottle backend to DXMT

CX_GRAPHICS_BACKEND=dxmt

# Launch with DirectX 11

-force-d3d11
```text

**Performance benefits:**
- ~120 FPS on Max settings (M4 Pro)
- ~8-12 GB RAM usage (vs ~16 GB for D3DMetal)
- Thinner translation layer: DXMT maps D3D11→Metal 1:1

### 4.3 GPTK4 (Optional Upgrade)

GPTK4 upgrades the separate D3DMetal backend from 3.0 → 4.0:

```bash

# Mount Apple's GPTK DMG

# Then apply via script

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python

> **Important**: GPTK4 is not a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal.

### 4.4 DXMT DLSS Fix

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug:

```bash

# Use TAAU or FSR3 on stock DXMT 0.80

# Or apply the fix from 3Shain/dxmt#235 for DLSS upscaling

```javascript

## 5. Anti-Cheat Patching

### 5.1 ACE Anti-Cheat Port

The project ports patches from dw-proton (Dawn Winery) to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines)**: Implement functions ACE's kernel driver expects
2. **`KiUser*Dispatcher` int3 spoof**: Return `int3` stubs for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
3. **`NtDelayExecution` via QPC**: Replace relative waits with high-resolution QPC spin loops

### 5.2 Patch Inventory

| Patch Family | Functions | Status |
|-------------|-----------|--------|
| `em-backports` | 18 ntoskrnl exports | ✅ Implemented |
| `misc-dw` | int3 hack + QPC timing | ✅ Implemented |
| `wintrust bypass` | Removed (macOS-irrelevant) | ❌ Dropped |

### 5.3 Code-Signing Considerations

The swapped modules need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them. However, the outer bundle must be re-signed:

```bash

# Re-seal the outer bundle ad-hoc

codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app

# Verify it passes before first launch

codesign --verify --deep --strict \
    /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```yaml

## 6. Bottle Configuration

### 6.1 Bottle Settings

The bottle `Arknights Endfield` is configured with:

```conf

# cxbottle.conf

"DXMT_ENABLE_NVEXT" = "1"
"CX_GRAPHICS_BACKEND" = "d3dmetal"
"CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
"WINEMSYNC" = "0"
```sql

### 6.2 Backend Selection in CrossOver GUI

1. Open CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**
2. Select desired backend: `D3DMetal`, `DXMT`, or `DXVK`
3. Enable toggles: `DLSS (MetalFX)`, `MSync`, `High Resolution Mode`

### 6.3 Mod Chain Support (Experimental)

The project includes experimental mod-chain support via `[System] proxy_d3d11` in `d3dx.ini`:

```ini
[System]
proxy_d3d11=Z:\\Applications\\CrossOver_Endfield_Patch.app\\Contents\\SharedSupport\\CrossOver\\lib\\dxmt\\x86_64-windows\\d3d11.dll
load_library_redirect = 2
```html

> **Note**: This is research-only. No source-code changes have been made yet.

## 7. Code-Signing & SIP Bypass

### 7.1 SIP Does Not Protect CrossOver

> **SIP does not protect `CrossOver.app`, so you do not need `csrutil disable` to patch it.** SIP filesystem protection in `/Applications` covers only Apple's *preinstalled* apps.

### 7.2 Code-Signing Workflow

```bash

# 1. Copy CrossOver (must be 26.3)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$B/dlls/$f" "$CXR/lib/wine/$f"
done

# 3. Patch rpath for cxcompatdb

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-sign

codesign --force --sign - --preserve-metadata=entitlements "$APP"
xattr -drs com.apple.quarantine "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 7.3 Bundle Identifier Separation

Change `CFBundleIdentifier` to `com.codeweavers.CrossOvEF` to isolate the patched environment:

```bash

# In Contents/Info.plist

CFBundleIdentifier: com.codeweavers.CrossOvEF
```bash

Also patch the seed launcher templates (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) to target the new bundle ID.

## 8. Troubleshooting Guide

### 8.1 Common Failures

| Symptom | Cause | Fix |
|---------|-------|-----|
| **"CrossOver_Endfield_Patch is damaged"** | Broken code-signature seal | Re-run `swap-into-crossover.sh` which re-seals it |
| **ACE "driver error 13"** | Patched modules not loading | Verify you launched the *patched* app, not stock CrossOver |
| **Stock CrossOver opens instead of patched** | Bottle launchers bound to stock app | Delete stock launchers, recreate from patched app |
| **White/blank screen after game update** | Renderer reset to DX12 | Re-select "Launch with DirectX 11" in launcher |
| **Black screen on direct `Endfield.exe` launch** | Not a supported launch method | Use Gryphline launcher instead |

### 8.2 Debug Logging

```bash

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+seh,+unwind,+threadname" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
