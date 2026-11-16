# Swapping into CrossOver — Engineering Reference

> **Part of:** [Engineering Reference](../README.md) → [CrossOver Wine Architecture](03-crossover-wine-architecture.md) → **Swapping into CrossOver**
>
> **Status:** Verified on CrossOver 26.3.0 / macOS 27.0 (M4) and CrossOver 26.2.0 / macOS 26.5 (M3)
>
> **Prerequisites:** [Building CrossOver Wine from Source](04-building-crossover-wine.md) — you must have a working `build/wine-build64` tree before attempting the swap.

---

## Overview

This document describes the **complete, verified procedure** for taking a custom-built Wine (containing the Endfield_FineWine patches) and deploying it into a copy of the CrossOver application bundle. The result is a standalone `CrossOver_Endfield_Patch.app` that contains:

- Your patched `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` (the anti-cheat fixes)
- CrossOver's original graphics stack (D3DMetal, DXMT, DXVK, MoltenVK)
- CrossOver's original fonts, TLS, gstreamer, and all other runtime dependencies
- A re-sealed, ad-hoc signed bundle that macOS will launch without Gatekeeper interference

> **Why not just replace the whole CrossOver.app?**  
> CrossOver bundles proprietary components (custom Clang, licensed fonts, CodeWeavers-signed Sparkle/Python frameworks, the D3DMetal/GPTK payload). Building a full CrossOver from source is not practical. The **surgical module swap** — replacing only the three core modules that need our patches — preserves everything else and is the supported deployment model.

---

## Architecture: What Gets Swapped

| Module | Source Location (in `build/wine-build64`) | Destination in CrossOver | Responsibility |
|--------|-------------------------------------------|--------------------------|----------------|
| `ntdll.so` | `dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (`0F 1F` NOP skip, `mov cr3` → `PRIV_INSTRUCTION`), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` int3 spoof (defeats tpshell probe) |
| `ntoskrnl.exe` | `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports (ACE kernel driver imports) |

**Everything else stays stock:** `lib/wine/`, `lib64/wine/`, `lib64/apple_gpt/`, `bin/`, `lib64/libMoltenVK.dylib`, fonts, gstreamer, etc.

---

## The Verified Recipe (2026-09, CrossOver 26.3 / macOS 27 / M4)

> **Critical finding:** Simply stripping the code signature (CXPatcher's approach) **fails** on macOS 27 once the copy acquires a `com.apple.provenance` extended attribute (added when any non-Apple-signed app creates the copy). The bundle then gets `SIGKILL` on every binary at first launch.  
> **The only reliable method:** re-seal the **outer bundle only** with an ad-hoc signature, preserving CodeWeavers' Developer ID signatures on all nested binaries.

### Prerequisites

```bash

# 1. CrossOver 26.3 installed at /Applications/CrossOver.app

# 2. Patched Wine built at build/wine-build64 (see 04-building-crossover-wine.md)

# 3. Xcode Command Line Tools (for codesign, install_name_tool, ditto)

# 4. ~5 GB free space for the staging copy

```bash

### Step-by-Step Procedure

```bash

# !/usr/bin/env bash

# swap-into-crossover.sh — reference implementation

# Run from the repository root (where build/wine-build64 exists)

set -euo pipefail

SRC_APP="/Applications/CrossOver.app"
DEST_APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$DEST_APP/Contents/SharedSupport/CrossOver"
BUILD="$PWD/build/wine-build64"

# 0. Sanity checks

[[ -d "$SRC_APP" ]] || { echo "CrossOver 26.3 not found at $SRC_APP"; exit 1; }
[[ -f "$BUILD/dlls/ntdll/ntdll.so" ]] || { echo "Patched Wine not built; run ./scripts/build-wine.sh all first"; exit 1; }

# 1. Stage a fresh copy in /tmp (avoids provenance xattr from Finder/IDE)

STAGE="$(mktemp -d)/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn "$SRC_APP" "$STAGE"

# 2. Back up the three modules we're replacing

for f in \
  x86_64-unix/ntdll.so \
  x86_64-windows/kernel32.dll \
  x86_64-windows/ntoskrnl.exe; do
  mv "$STAGE/Contents/SharedSupport/CrossOver/lib/wine/$f" \
     "$STAGE/Contents/SharedSupport/CrossOver/lib/wine/$f.cxorig"
done

# 3. Copy in our patched modules

cp "$BUILD/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. CRITICAL: ntdll.so must find CrossOver's lib64 (cxcompatdb → gnutls → D3DMetal)

# CrossOver's stock ntdll.so carries @loader_path/../../../lib64; our minimal build does not.

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Ad-hoc sign the swapped Mach-O files (required on Apple Silicon)

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-windows/kernel32.dll"
codesign --force --sign - "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 6. Bundle identifier separation — prevents macOS Launch Services from

# routing bottle launchers to the stock CrossOver.app

/usr/libexec/PlistBuddy -c "Set :CFBundleIdentifier com.codeweavers.CrossOvEF" \
  "$STAGE/Contents/Info.plist"

# 7. Re-seed launcher templates so new bottle launchers target our bundle ID

# (Menu Helper.cpbz2 and Bottle Helper.cpbz2 in Contents/Resources)

# See "Bundle Identifier Separation & Launcher Seed Templates" below for details.

# The scripts/swap-into-crossover.sh implementation handles this automatically.

# 8. Re-seal the OUTER BUNDLE ONLY (preserves nested CodeWeavers signatures)

xattr -drs com.apple.quarantine "$STAGE"
xattr -rd com.apple.FinderInfo "$STAGE"
codesign --force --sign - --preserve-metadata=entitlements "$STAGE"

# 9. Verify before first launch — a broken seal = "damaged app" dialog + SIGKILL

codesign --verify --deep --strict "$STAGE" && echo "✅ Bundle verifies"

# 10. Move into place (atomic replace)

mv "$STAGE" "$DEST_APP"
echo "✅ Deployed to $DEST_APP"
```python

### Why This Works

| Step | Purpose | What Breaks If Skipped |
|------|---------|------------------------|
| `ditto --noextattr --noqtn` | Clean copy without Finder metadata / quarantine | `com.apple.provenance` xattr → stripped signature kills all binaries |
| `install_name_tool -add_rpath` | `ntdll.so` → `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal | Silent fallback to wined3d → `80004005` device creation failure |
| `codesign --force --sign -` on swapped modules | Apple Silicon requires at least ad-hoc signature on every Mach-O | `SIGKILL` (exit 137) on module load |
| Outer bundle re-seal with `--preserve-metadata=entitlements` | Keeps `disable-library-validation`, `allow-unsigned-executable-memory`, camera/mic entitlements | Hardened runtime + ad-hoc signature would reject CodeWeavers-signed Python/Sparkle frameworks |
| `CFBundleIdentifier` change | Isolates Launch Services routing | Bottle launchers open stock CrossOver → wrong Wine modules → instant ACE crash |

---

## Bundle Identifier Separation & Launcher Seed Templates

CrossOver writes the **creating app's bundle identifier** into every program launcher it generates (`Menu Helper`, `Bottle Helper`). If the patched app keeps `com.codeweavers.CrossOver`, macOS Launch Services treats it as interchangeable with the stock app — and frequently delegates to the stock app, bypassing your patched modules.

### The Fix

1. **Change the outer bundle's `CFBundleIdentifier`** to a unique value of the **same byte length** (25 chars):
   ```bash

# Stock:  com.codeweavers.CrossOver  (25 bytes)

# Patched: com.codeweavers.CrossOvEF  (25 bytes)

   /usr/libexec/PlistBuddy -c "Set :CFBundleIdentifier com.codeweavers.CrossOvEF" \
     "$DEST_APP/Contents/Info.plist"
```bash

2. **Patch the seed launcher templates** (`Contents/Resources/Menu Helper.cpbz2`, `Bottle Helper.cpbz2`):
  - Unpack each `.cpbz2` (it's a `pbzx` + `bzip2` archive containing a `.app`)
  - In the inner `Contents/Info.plist`, change `CFBundleIdentifier` to `com.codeweavers.CrossOvEF`
  - In `Contents/MacOS/Bottle Helper` (Mach-O), patch the bundle ID string it passes to `LSOpenURLsWithRole`
  - Re-sign the inner binaries ad-hoc, repack to `.cpbz2`
  - **`Menu Helper` is replaced entirely** with a small script (`scripts/lib/menu-helper.sh`) that invokes the launcher's `CrossOverHelperCommand` — this avoids:
    - CrossOver ARM's `Menu Helper` having a custom `__PAGEZERO` + `WINE_TOP_DOWN` segment that macOS kills unless it keeps CodeWeavers' signature + `com.apple.developer.cross-architecture-support` entitlement
    - x86_64 `Menu Helper` needing Rosetta on an ARM Mac

3. **Result:** New bottle launchers created from `CrossOver_Endfield_Patch.app` target `com.codeweavers.CrossOvEF` and always launch your patched Wine.

---

## CXPatcher Comparison (What It Does / Doesn't Do)

| Aspect | CXPatcher (`italomandara/CXPatcher`) | FineWine `swap-into-crossover.sh` |
|--------|--------------------------------------|-----------------------------------|
| **Target** | Graphics payloads (DXVK, D3DMetal/GPTK, MoltenVK) | Core Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) |
| **Mechanism** | `safeResCopy` / `safeFileCopy`, renames originals to `_orig` / `_disabled` | `mv` + `cp` with `.cxorig` backups, `install_name_tool`, `codesign` |
| **Code Signing** | **Strips signature by default** (removes `CodeResources` + `_CodeSignature`) | **Re-seals outer bundle ad-hoc** with `--preserve-metadata=entitlements` |
| **Bundle ID** | Not changed | Changed to `com.codeweavers.CrossOvEF` |
| **Launcher Seeds** | Not patched | Patched to match new bundle ID |
| **Can deliver anti-cheat fixes?** | ❌ No — maintainer confirmed no path for low-level components (Discussion #239) | ✅ Yes — this is the only way |

> **Use both:** Run `swap-into-crossover.sh` first (anti-cheat fixes), then CXPatcher/Procyon on the resulting `CrossOver_Endfield_Patch.app` for graphics upgrades (GPTK4, newer DXMT, MoltenVK 1.4.2+).

---

## Bottle Structure (Reference)

```sql
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/
├── cxbottle.conf          # Backend selection, MSync, DLSS toggles
├── system.reg             # HKLM registry
├── user.reg               # HKCU registry
├── userdef.reg            # Default user registry
├── drive_c/               # C:\ drive
│   ├── Program Files/
│   │   ├── GRYPHLINK/     # Launcher + game
│   │   └── ...
│   ├── windows/
│   │   └── system32/      # Wine's system32 (d3d11.dll = wined3d stub)
│   └── users/crossover/   # User profile
├── dosdevices/
│   ├── c: -> ../drive_c
│   ├── z: -> /            # Unix root access (required for D3DMetal rpath)
│   └── ...
├── cxmenu.conf            # Menu entries
├── cxassoc.conf           # File associations
└── cxnsplugin.conf        # Browser plugin config
```yaml

**Key `cxbottle.conf` keys for Endfield:**
```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "d3dmetal"      # or "dxmt"
"CX_ACTIVE_GRAPHICS_BACKEND" = "d3dmetal"
"DXMT_ENABLE_NVEXT" = "1"               # DLSS via MetalFX on DXMT
"D3DM_ENABLE_METALFX" = "1"             # DLSS via MetalFX on D3DMetal
"WINEMSYNC" = "1"                       # Mach semaphore sync (lower latency)
```bash

---

## Verification Checklist

After deployment, verify **before launching the game**:

```bash

# 1. Bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# → "valid on disk" / "satisfies its Designated Requirement"

# 2. Bundle identifier

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier

# → com.codeweavers.CrossOvEF

# 3. Swapped modules present and signed

for f in \
  lib/wine/x86_64-unix/ntdll.so \
  lib/wine/x86_64-windows/kernel32.dll \
  lib/wine/x86_64-windows/ntoskrnl.exe; do
  codesign -dv "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/$f" 2>&1 | grep -E "Authority|Signature"

# → Authority=Adhoc (or your ad-hoc signature)

done

# 4. ntdll.so rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine
