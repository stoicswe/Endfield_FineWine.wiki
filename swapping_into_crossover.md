# Swapping into CrossOver

## Overview

The module swap is the core deployment mechanism that replaces three critical Wine modules inside a copy of CrossOver with the patched versions containing the Rosetta 2 signal fixes, ACE anti-cheat backports, and timing patches. This page covers both the scripted and manual approaches.

> **What gets swapped:** Only three modules are replaced — `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe`. All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

---

## Why a Surgical Swap?

Instead of compiling and replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only the three core modules**. This approach:

- Preserves CodeWeavers' proprietary components, custom Clang builds, and graphics runtimes
- Keeps the D3DMetal/Metal integration intact
- Minimizes the surface area for signature and compatibility issues
- Allows the original CrossOver.app to remain untouched

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

---

## Prerequisites

Before starting, ensure you have:

| Requirement | Details |
|---|---|
| **CrossOver** | **26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI) |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Architecture** | Apple Silicon (M-series); Intel not supported |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **Patched Wine build** | Built via `./scripts/build-wine.sh all` |

---

## Method 1: Scripted Swap (Recommended)

The simplest approach uses the automated swap script:

```bash
./scripts/swap-into-crossover.sh
```bash

### What the script does:

1. **Stages a fresh copy** of `/Applications/CrossOver.app`
2. **Swaps the three patched modules** into the copy
3. **Optionally installs GPTK4/D3DMetal** if `GPTK_DIR` points at a mounted GPTK DMG
4. **Re-seals the bundle** with an ad-hoc signature
5. **Verifies the signature** before moving it into place
6. **Installs the `Arknights Endfield.app`** launcher alias beside it

### GPTK4 Integration (Optional)

To include Apple's Game Porting Toolkit 4 D3DMetal upgrade:

```bash

# Mount the "Evaluation environment for Windows games" DMG first

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy the folder to the default location:

```bash

# The script's default GPTK_DIR

cp -r "/Volumes/<GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external
./scripts/swap-into-crossover.sh
```html

> **Note:** GPTK4 is optional for DXMT. It upgrades the separate D3DMetal backend only.

---

## Method 2: Manual Swap

If you prefer to perform the swap by hand (for auditing or customization), follow these steps:

### Step 1: Copy CrossOver

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
```bash

### Step 2: Swap the Three Patched Modules

```bash
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Move the originals aside as backups

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy the patched modules into place

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Fix the `ntdll.so` Rpath

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal build lacks this rpath, so it must be added:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

> **Why this matters:** Without this rpath, `cxcompatdb.so` silently fails to load, causing D3DMetal to fall back to wined3d and producing DirectX device creation error `80004005`.

### Step 4: Re-seal the Bundle

```bash

# Remove quarantine and Finder info xattrs

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"

# Re-seal the outer bundle ad-hoc (preserves nested signatures and entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Critical:** Never just delete the seal. A bundle with a broken seal gets flagged as "damaged" and every binary inside is killed. Re-sealing preserves CodeWeavers' nested signatures and the app's entitlements.

### Step 5: Create the Launcher Alias

```bash
./scripts/make-launcher-app.sh
```python

This creates a double-clickable `Arknights Endfield.app` next to the patched CrossOver that opens the Gryphline launcher through the direct wine path.

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

This is one of the most subtle and important parts of the swap. Here's the full chain:

1. CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at process startup
2. `cxcompatdb.so` configures graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`)
3. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`
4. dyld resolves rpaths through the **calling binary's** `LC_RPATH` — the caller is `ntdll.so`
5. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64`
6. Our minimal build's `ntdll.so` only had `@loader_path/`

Without the rpath fix, `cxcompatdb.so` fails to load silently, no backend is applied, and d3d11 falls through to wined3d — all without an obvious error.

---

## Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both original and patched apps interchangeable. This can cause bottle-created launchers to delegate to the original CrossOver, bypassing the anti-cheat modules.

The swap script handles this by:

1. Changing `CFBundleIdentifier` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length)
2. Patching the seed launcher templates (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) to target the new identifier
3. Re-signing the patched launchers ad-hoc

---

## Verification Checklist

After the swap, verify everything before launching the game:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"

# 1. Verify the bundle signature

codesign --verify --deep --strict "$APP" && echo "✓ Bundle verifies"

# 2. Check the swapped modules are in place

ls -la "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
ls -la "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll"
ls -la "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Verify the rpath on ntdll.so

otool -l "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so" | grep -A2 LC_RPATH

# 4. Check the launcher alias exists

ls -la "/Applications/Arknights Endfield.app"
```bash

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

If you edited files inside the patched app by hand, re-seal it manually:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Binaries killed with exit 137

This typically means the bundle's signature is broken. macOS kills every binary in a damaged bundle. Re-seal as above.

### DirectX device creation fails (error 80004005)

The `ntdll.so` rpath is missing, causing `cxcompatdb.so` to fail loading and D3DMetal to be bypassed. Verify the rpath with:

```bash
otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A1 "lc_rpath"
```bash

You should see `@loader_path/../../../lib64` in the output.

### "Operation not permitted" when modifying the app

App Management protects apps that have been launched. Use the scripted path, which builds a fresh copy. If you must modify an existing patched app, you'll need to rebuild from scratch.

---

## Related Documentation

- **[Installation Guide](installation.md)** — Full setup including bottle creation and game installation
- **[Graphics & Performance](graphics-performance.md)** — Backend selection and GPTK4 integration
- **[Troubleshooting](troubleshooting.md)** — Common failures and fixes
- **[Technical Architecture](technical.md)** — Deep dive into the module swap architecture
- **[Building CrossOver Wine](project-information/04-building-crossover-wine.md)** — Building the patched Wine from source
- **[Patcher App](patcher-app/README.md)** — GUI alternative to the manual swap

---

## Quick Reference

```bash

# Full pipeline (build → swap → bottle → launch)

./scripts/build-wine.sh all          # 1. Build patched Wine
./scripts/swap-into-crossover.sh     # 2. Swap into CrossOver
./scripts/create-bottle.sh           # 3. Create game bottle
./scripts/launch-endfield.sh         # 4. Launch the game

# Or use the GUI patcher

open /Applications/FineWine\ Patcher.app
```text
