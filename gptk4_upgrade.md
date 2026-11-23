# GPTK4 Upgrade Guide

> **User Guide** → **Graphics & Performance** → **GPTK4 Upgrade**

---

## Overview

**Game Porting Toolkit 4 (GPTK4)** is Apple's latest graphics translation technology that upgrades the **D3DMetal** backend from version 3.0 to 4.0, enabling **DirectX 12 → Metal 4** translation with **MetalFX frame generation** and **HDR support**.

> ⚠️ **Important**: GPTK4 is **not required** for Arknights: Endfield. The game runs on **DirectX 11** via **DXMT** (recommended) or **D3DMetal 3.0** (bundled with CrossOver 26.3). GPTK4 only affects the **D3DMetal/DirectX 12** path.

---

## When You Need GPTK4

| Scenario | GPTK4 Required? |
|----------|-----------------|
| Running Endfield via **DXMT + `-force-d3d11`** (recommended) | ❌ No |
| Running Endfield via **D3DMetal + `-force-d3d11`** | ❌ No (D3DMetal 3.0 works) |
| Running Endfield via **D3DMetal + `-force-metal`** (DirectX 12) | ✅ **Yes, for best performance** |
| Other DirectX 12 games requiring Metal 4 features | ✅ Yes |
| Vulkan games (via MoltenVK) | ❌ No |

---

## Requirements

| Component | Requirement |
|-----------|-------------|
| **macOS** | **27.0 (Tahoe) or later** — GPTK4 is macOS 27-era software |
| **CrossOver** | 26.3 (patched) or 27+ |
| **Hardware** | Apple Silicon (M1/M2/M3/M4) |
| **Apple Developer Account** | Free account sufficient for download |

---

## Installation Methods

### Method 1: FineWine Patcher (Recommended)

The **FineWine Patcher.app** can install GPTK4 automatically:

1. Download the **"Evaluation environment for Windows games 4.x"** DMG from [Apple Developer Downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)
2. Mount the DMG (appears under `/Volumes/`)
3. Open **FineWine Patcher.app**
4. Run **Automated Setup…** — it detects the mounted DMG and offers **GPTK4 / D3DMetal 4** installation
5. The patcher copies `D3DMetal.framework`, `libd3dshared.dylib`, and the Wine DLLs from the DMG into your patched CrossOver copy

> ✅ **Advantage**: Handles code-signing, bundle sealing, and version matching automatically.

---

### Method 2: Manual Installation via Script

If you prefer the command line or need to integrate into a custom workflow:

```bash

# 1. Mount the GPTK4 DMG and note the volume name

ls /Volumes/

# Example: /Volumes/Game Porting Toolkit 4.0 beta 3

# 2. Run the swap script with GPTK_DIR pointing to the DMG's external folder

GPTK_DIR="/Volumes/Game Porting Toolkit 4.0 beta 3/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```yaml

The script will:
- Replace `D3DMetal.framework` and `libd3dshared.dylib` in `lib64/apple_gptk/external/`
- Replace the Wine DLLs in `lib64/apple_gptk/wine/x86_64-windows/`
- Create proper symlinks in `lib64/apple_gptk/wine/x86_64-unix/`
- Re-seal the bundle with an ad-hoc signature

---

### Method 3: Fully Manual Installation

For complete control or auditing:

```bash

# Variables

GPTK_VOL="/Volumes/Game Porting Toolkit 4.0 beta 3"  # Adjust to your mounted volume
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# 1. Backup existing D3DMetal 3.0

cd "$CXR/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old

# 2. Copy GPTK4 framework and shared library

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 3. Replace Wine DLLs (critical for 4.0b3+)

cd "$CXR/lib64/apple_gptk/wine"
mv x86_64-windows x86_64-windows-old
mv x86_64-unix x86_64-unix-old
mkdir x86_64-unix

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Create symlinks for unix-side DLLs

for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# 4. Re-seal the bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

---

## Critical Version Compatibility

> ⚠️ **D3DMetal 4.0b3+ requires matching DLLs from the same DMG**

| GPTK4 Version | Framework | DLLs Required? | Notes |
|---------------|-----------|----------------|-------|
| **4.0b1 / 4.0b2** | Works with CrossOver 26.3's 3.0 DLLs | Optional | Tested working on M4/macOS 27.0 |
| **4.0b3+** | **Requires matching DLLs from DMG** | **Mandatory** | 3.0 DLLs pass garbage to 4.0b3+ jump table → crashes in `d3d11.dll` |
| **CrossOver 27** | Ships 4.0b3 with matching DLLs | N/A | Use CrossOver 27 as source instead |

The FineWine Patcher and `swap-into-crossover.sh` **automatically install the DMG's DLLs** and **refuse a 4.0b3+ framework without them**.

---

## Verifying Installation

After installation, verify GPTK4 is active:

```bash

# Check the framework version

defaults read "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Info.plist" CFBundleShortVersionString

# Should output: 4.0b3 (or your installed version)

# Launch a DirectX 11 app with D3DMetal backend and check logs

CX_LOG=~/gptk4-test.log \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" \
  --debugmsg "+d3d,+dxgi" \
  --cx-app "C:/Windows/System32/dxdiag.exe" 2>&1 | head -50
```html

Look for:
```html
set_graphics_backend using d3dmetal as the graphics backend
D3DMetal version: 4.x
```text

---

## Performance Impact

| Metric | D3DMetal 3.0 (Stock) | D3DMetal 4.0 (GPTK4) |
|--------|---------------------|---------------------|
| **DirectX 12 → Metal** | Metal 3 | **Metal 4** |
| **MetalFX Frame Generation** | ❌ | ✅ |
| **HDR Support** | Limited | ✅ Full |
| **Shader Compilation** | Standard | Improved |
| **Endfield (DX11 via DXMT)** | No change | No change |
| **Endfield (DX12 via D3DMetal)** | Baseline | **Potential gains** |

> 📝 **Note**: For Arknights: Endfield specifically, **DXMT + `-force-d3d11` remains the recommended path** (120 FPS on M4 Pro). GPTK4 only benefits the DirectX 12/D3DMetal path.

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause**: Bundle signature seal broken after manual file replacement.

**Fix**: Re-seal the bundle:
```bash
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```bash

### DirectX 11 apps crash on launch with `EXCEPTION_ACCESS_VIOLATION` in `d3d11.dll`

**Cause**: D3DMetal 4.0b3+ framework installed **without matching DLLs** (using CrossOver 26.3's 3.0 DLLs).

**Fix**: Re-run installation with the DMG's DLLs:
```bash

# Using script (recommended)

GPTK_DIR="/Volumes/<GPTK Volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or use FineWine Patcher's "Repair D3DMetal" button

```bash

### GPTK4 not showing in CrossOver's graphics backend list

**Cause**: CrossOver reads backend availability from `cxcompatdb.so` at process start.

**Fix**: Ensure `ntdll.so` has the correct `LC_RPATH`:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
```bash

Then re-seal the outer bundle (see above).

### "Operation not permitted" when modifying the app

**Cause**: macOS App Management protects launched apps.

**Fix**: Use the scripted path which stages a fresh copy:
```bash
./scripts/swap-into-crossover.sh  # Stages in $TMPDIR, then moves into place
```bash

---

## Reverting to D3DMetal 3.0

If GPTK4 causes issues, revert to the stock CrossOver 26.3 D3DMetal 3.0:

```bash

# Via script

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Or manually restore backups

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

cd "$CXR/lib64/apple_gptk/external"
rm -rf D3DMetal.framework libd3dshared.dylib
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib

cd "$CXR/lib64/apple_gptk/wine"
rm -rf x86_64-windows x86_64-unix
mv x86_64-windows-old x86_64-windows
mv x86_64-unix-old x86_64-unix

# Re-seal

xattr -rd com.apple.FinderInfo "$APP"
xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

---

## Using with CXPatcher / Procyon

[CXPatcher](https://github.com/italomandara/CXPatcher) and its successor **[Procyon](https://github.com/italomandara/Procyon)** can install GPTK4 graphically:

1. Drag your `CrossOver_Endfield_Patch.app` into CXPatcher/Procyon
2. Enable **"Integrate D3DMetal (GPTK)"**
3. Point it at your GPTK4 DMG
4. Apply

> ⚠️ **Important**: These tools only patch **graphics**. You **still need** FineWine's Wine-module swap (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) for anti-cheat. Apply **both** to the same CrossOver copy.

---

## Frequently Asked Questions

### Does GPTK4 improve DXMT performance?

**No.** DXMT has its own independent D3D11→Metal implementation and does not load D3DMetal. GPTK4 only upgrades the **D3DMetal** backend (DirectX 11/12 → Metal).

### Can I use GPTK4 on macOS 26 (Sequoia)?

**Not recommended.** CrossOver 26.3 bundles **D3DMetal 3.0** matched to macOS 26. GPTK4 requires **macOS 27+** for Metal 4 APIs. On macOS 26, stay on the bundled D3DMetal 3.0.

### Is GPTK4 redistributable?

**No.** Apple's GPTK is **evaluation-only software**. You must download it yourself from Apple Developer. FineWine does not bundle or redistribute it — the Patcher reads the DMG you provide.

### Does GPTK4 fix the DXMT DLSS black screen bug?

**No.** The DLSS bug is in **DXMT's `nvngx.dll`** (NGX resource-parameter conversion), tracked in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). GPTK4 updates the separate **D3DMetal** backend only.

### What about CrossOver 27?

CrossOver 27 ships with **D3DMetal 4.0b3** and matching DLLs in `lib/apple_gptk/`. You can use CrossOver 27 as the source for `swap-into-crossover.sh` instead of patching 26.3 + GPTK4 separately.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [graphics-performance.md](graphics-performance.md) | Graphics backends, DXMT, D3DMetal, Vulkan comparison |
| [technical.md](technical.md) | Technical architecture, Rosetta fixes, anti-cheat patches |
| [installation.md](installation.md) | Full installation guide for patched CrossOver |
| [troubleshooting.md](troubleshooting.md) | Common issues and fixes |
| [patcher-app/README.md](../patcher-app/README.md) | FineWine Patcher.app documentation |
| [scripts
