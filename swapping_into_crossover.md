# Swapping Custom Wine into CrossOver.app

**Engineering Reference** | **Endfield_FineWine Project**

---

## Overview

This document details the process of deploying a custom-patched Wine build into a copy of CrossOver.app on Apple Silicon macOS. This is a critical step in the Endfield_FineWine pipeline — after building the patched Wine modules, they must be surgically swapped into CrossOver while preserving the application's code signature integrity and the proprietary graphics stack (D3DMetal/DXMT/DXVK).

> **Key Principle**: We do **not** replace the entire CrossOver Wine tree. We swap only the three modules that require our patches (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) and let CrossOver provide everything else (graphics backends, fonts, TLS, audio, window management).

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **CrossOver Version** | 26.3 exactly (must match the Wine 11.0 ABI used for the build) |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Built Wine Modules** | Output from `./scripts/build-wine.sh all` in `build/wine-build64/` |
| **Code Signing Tools** | `codesign`, `install_name_tool`, `xattr` (standard macOS toolchain) |

---

## Architecture: What Gets Swapped

| Module | Source Location (Built) | Destination in CrossOver | Purpose |
|--------|------------------------|-------------------------|---------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (0F 1F NOP skip, `mov cr3` privilege fault), QPC timing |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof for tpshell/VMProtect |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions for ACE anti-cheat |

> **Why only three modules?** Endfield is 64-bit only. Our minimal Wine build compiles only the core modules we patch. CrossOver's existing `lib64/` provides D3DMetal, DXMT, DXVK, MoltenVK, fonts, gnutls, and all other runtime dependencies.

---

## The Critical Dependency: `cxcompatdb.so` and `LC_RPATH`

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to apply per-bottle graphics backend settings (`CX_GRAPHICS_BACKEND=d3dmetal`, `dxmt`, etc.). This library depends on `@rpath/libgnutls.30.dylib` located in `lib64/`.

**dyld resolves `@rpath` through the calling binary's `LC_RPATH`** — the caller is `ntdll.so`. CodeWeavers' stock `ntdll.so` carries `@loader_path/../../../lib64`. Our minimal build's `ntdll.so` only had `@loader_path/`, causing `cxcompatdb.so` to silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**The fix is mandatory**: inject the correct rpath into the swapped `ntdll.so`.

---

## Method 1: Scripted Deployment (Recommended)

The repository provides a battle-tested script that handles the entire swap, code-signing, and verification process:

```bash

# From the repository root

./scripts/swap-into-crossover.sh
```bash

### What the Script Does

1. **Stages a clean copy** of `/Applications/CrossOver.app` to a temporary location
2. **Backs up original modules** by renaming to `.cxorig` (e.g., `ntdll.so.cxorig`)
3. **Copies patched modules** from `build/wine-build64/` into the staged CrossOver
4. **Injects rpath** into `ntdll.so`:
   ```bash
   install_name_tool -add_rpath "@loader_path/../../../lib64" \
     "$STAGED_CROSSOVER/lib/wine/x86_64-unix/ntdll.so"
```bash
5. **Ad-hoc signs the swapped modules**:
   ```bash
   codesign --force --sign - "$STAGED_CROSSOVER/lib/wine/x86_64-unix/ntdll.so"
```bash
6. **Patches bundle identifier** to `com.codeweavers.CrossOvEF` (isolates launchers from stock CrossOver)
7. **Updates launcher seed templates** (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) to target the new bundle ID
8. **Re-seals the outer bundle** with ad-hoc signature preserving entitlements:
   ```bash
   xattr -drs com.apple.quarantine "$STAGED_APP"
   xattr -rd com.apple.FinderInfo "$STAGED_APP"
   codesign --force --sign - --preserve-metadata=entitlements "$STAGED_APP"
   codesign --verify --deep --strict "$STAGED_APP"
```bash
9. **Moves into place** as `/Applications/CrossOver_Endfield_Patch.app`

### Optional: GPTK4 / D3DMetal 4 Integration

If you have Apple's Game Porting Toolkit 4 DMG mounted, the script can integrate its D3DMetal payload:

```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

This replaces `lib64/apple_gptk/external/{D3DMetal.framework,libd3dshared.dylib}` with GPTK4's versions while preserving Apple's signatures.

---

## Method 2: Manual Deployment (Audit / Learning)

If you prefer to understand or audit each step, here is the complete manual procedure:

### 1. Copy CrossOver (Preserve Original)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### 2. Swap the Three Patched Modules

```bash

# Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 3. Fix `ntdll.so` rpath (Critical!)

```bash

# Inject CrossOver's lib64 path so cxcompatdb.so can load libgnutls.30.dylib

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Ad-hoc sign the modified ntdll.so

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### 4. Patch Bundle Identifier & Launcher Seeds

```bash

# Change CFBundleIdentifier to isolate from stock CrossOver

plutil -replace CFBundleIdentifier -string "com.codeweavers.CrossOvEF" \
  "$APP/Contents/Info.plist"

# Update launcher seed templates (Menu Helper.cpbz2, Bottle Helper.cpbz2)

# These are .cpbz2 archives containing nested app bundles that need their

# Info.plist and binaries patched to target com.codeweavers.CrossOvEF

# See scripts/lib/patch-launcher-seeds.sh for the exact procedure

./scripts/lib/patch-launcher-seeds.sh "$APP"
```bash

### 5. Re-seal the Bundle (Verified Recipe)

```bash

# Remove quarantine and Finder metadata

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-seal outer bundle ONLY (preserves nested CodeWeavers signatures and entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify before first launch — a broken seal kills every binary in the bundle

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of strip?**  
> Stripping the signature (CXPatcher's default) fails on macOS 27+ if the copy carries a `com.apple.provenance` extended attribute (attached when created by non-Terminal.app processes). With the seal stripped, **every binary inside is SIGKILLed** (exit 137) and macOS shows "CrossOver_Endfield_Patch is damaged and can't be opened". Re-sealing the outer bundle ad-hoc works reliably and preserves nested Developer ID signatures and entitlements (including `com.apple.security.cs.disable-library-validation` on `wineloader`/`wineserver`).

---

## Bundle Identifier Isolation: Why It Matters

CrossOver bakes the **creating app's bundle identifier** into every program launcher it generates (`.app` stubs in `~/Applications/CrossOver/`). If you create a bottle or install the Gryphline launcher using the **stock** CrossOver, those launchers will forever open the stock CrossOver — bypassing your patched modules.

**The fix**: Change the patched app's `CFBundleIdentifier` to a unique value (`com.codeweavers.CrossOvEF`) and patch the launcher seed templates so newly created launchers target the patched app.

| Scenario | Result |
|----------|--------|
| Bottle created in stock CrossOver, launched from patched | ❌ Opens stock CrossOver (wrong modules) |
| Bottle created in patched CrossOver, launched from patched | ✅ Uses patched modules |
| Old launchers in `~/Applications/CrossOver/` | ❌ Must be deleted and recreated from patched app |

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Verification Checklist

After deployment, verify the patched app is correct:

```bash

# 1. Bundle verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Bundle ID is changed

plutil -p /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist | grep CFBundleIdentifier

# Should show: "com.codeweavers.CrossOvEF"

# 3. Patched modules present and signed

codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# 4. ntdll.so has correct rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

# 5. Original modules backed up

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so.cxorig
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll.cxorig
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe.cxorig
```text

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened" (Repeated)

**Cause**: The bundle seal is broken or missing. macOS kills all binaries inside (exit 137).

**Fix**:
1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh` — it stages a fresh copy and re-seals correctly
3. If you edited files manually, re-seal:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### "ACE driver error 13" Returns After Swap

**Cause**: Patched modules aren't loading. Common reasons:
- Wrong CrossOver version (must be 26.3)
- Launched stock CrossOver instead of patched copy
- `ntdll.so` rpath not injected (cxcompatdb.so fails silently → D3DMetal not applied → wrong code path)

**Fix**: Verify all steps in [Verification Checklist](#verification-checklist). Ensure you're launching from `CrossOver_Endfield_Patch.app`.

### Clicking Bottle Launcher Opens Stock CrossOver

**Cause**: Launcher was created before patching, or bundle ID not patched.

**Fix**:
1. Quit both CrossOver apps
2. Delete stubs: `rm -rf ~/Applications/CrossOver/Arknights* ~/Applications/CrossOver/GRYPHLINK*`
3. Open `CrossOver_Endfield_Patch.app`, create bottle and install launcher from there

### Wine Programs Return Exit Code 11 with Only `msync:` Lines in Error Dialog

**Cause**: The CrossOver error dialog truncates the real error. The two `msync:` lines are normal wineserver startup output (appear on success too).

**Fix**: Run the program via Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
Status 11 = `SIGSEGV` (process killed by segfault). Include macOS version and CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in bug reports.

### GPTK4 Integration Fails ("Operation not permitted")

**Cause**: App Management protects apps that have been launched. You cannot modify a running/
