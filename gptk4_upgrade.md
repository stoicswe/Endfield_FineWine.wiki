# GPTK4 Upgrade Guide

> **User Guide** — Installing and configuring Apple's Game Porting Toolkit 4 (GPTK4) for optimal Arknights: Endfield performance on Apple Silicon Macs.

---

## Overview

**Game Porting Toolkit 4 (GPTK4)** is Apple's latest graphics translation technology, released in June 2026. It upgrades the **D3DMetal** backend from version 3.0 to 4.0, enabling **DirectX 12 → Metal 4** translation with support for **MetalFX frame generation**, **HDR**, and improved shader compilation.

> [!IMPORTANT]
> **GPTK4 is optional but highly recommended.** CrossOver 26.3 bundles D3DMetal 3.0 (GPTK 3.0), which works well for Endfield. GPTK4 provides significant performance gains (~120 FPS on M4 Pro, ~50% RAM reduction) but requires macOS 27 (beta) and manual installation.

---

## Requirements

| Requirement | Details |
|-------------|---------|
| **macOS** | 27.0 (beta) or newer — GPTK4 is macOS 27-era software |
| **Hardware** | Apple Silicon (M1/M2/M3/M4/M5) |
| **CrossOver** | 26.3 (licensed) — patched with FineWine modules |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Apple Developer Account** | Free account sufficient for downloading GPTK |

---

## What GPTK4 Provides

| Feature | D3DMetal 3.0 (CrossOver 26.3 bundled) | D3DMetal 4.0 (GPTK4) |
|---------|----------------------------------------|----------------------|
| **DirectX 12 → Metal** | Metal 3 | **Metal 4** |
| **MetalFX Upscaling** | Basic temporal | **Temporal + Spatial + Denoised + Frame Interpolation** |
| **HDR Support** | Limited | Full HDR pipeline |
| **Shader Compilation** | Standard | Optimized for Apple Silicon |
| **Frame Generation** | ❌ | ✅ MetalFX Frame Interpolation |
| **Ray Tracing** | ❌ | Via Metal 4 acceleration structures |

> [!NOTE]
> **GPTK4 only affects the D3DMetal backend.** It does **not** change DXMT (DirectX 11 → Metal) behavior. For Endfield, the recommended path is **DXMT + `-force-d3d11`**, which does not use D3DMetal at all. GPTK4 benefits D3DMetal/DX12 paths.

---

## Installation Methods

### Method 1: FineWine Patcher App (Recommended)

The FineWine Patcher app automates GPTK4 installation during **Automated Setup**:

1. Download the GPTK4 DMG from Apple (see [Download GPTK4](#download-gptk4))
2. Mount the DMG
3. Open **FineWine Patcher.app**
4. Choose **Automated Setup…**
5. When prompted for **GPTK4 / D3DMetal 4**, select the mounted DMG volume
6. The patcher will:
  - Create the patched CrossOver copy
  - Install GPTK4's D3DMetal framework and DLLs
  - Re-seal the bundle with ad-hoc signature
  - Create the bottle and start the game installer

### Method 2: Command Line (`swap-into-crossover.sh`)

```bash

# Mount the GPTK4 DMG first, then:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script will:
1. Copy `/Applications/CrossOver.app` to a staging area
2. Replace `lib64/apple_gptk/external/` with GPTK4's framework
3. Replace `lib64/apple_gptk/wine/x86_64-windows/` DLLs with GPTK4's versions
4. Re-seal the bundle as `/Applications/CrossOver_Endfield_Patch.app`

### Method 3: Manual Installation

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# Replace framework

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Replace DLLs

cd ../wine
mv x86_64-windows x86_64-windows-old
mv x86_64-unix x86_64-unix-old
mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# Re-seal bundle

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Download GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with an Apple ID (free Apple Developer account works)
3. Search for **"Game Porting Toolkit"** in the Downloads list
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
5. Mount the `.dmg` — it appears under `/Volumes/…`

> [!WARNING]
> **Apple's GPTK is evaluation-only software.** You may not redistribute it. This repository cannot bundle it — you must download and provide the DMG yourself.

---

## Version Compatibility Matrix

| GPTK Version | D3DMetal Version | CrossOver Compatibility | Notes |
|--------------|------------------|------------------------|-------|
| **4.0b1** | 4.0b1 | ✅ Works with CrossOver 26.3 DLLs | Original tested config |
| **4.0b2** | 4.0b2 | ✅ Works with CrossOver 26.3 DLLs | Verified 2026-09-23 on M4/macOS 27.0 |
| **4.0b3+** | 4.0b3+ | ⚠️ **Requires matching DLLs** | Framework uses jump table; CrossOver 26.3 DLLs incompatible |

### Critical: GPTK 4.0b3+ DLL Requirement

Starting with **D3DMetal 4.0b3**, Apple changed the DLL-framework interface to use a **jump table** (`jump_table.h` embedded in DLLs). CrossOver 26.3's D3DMetal 3.0 DLLs use `__wine_unix_call` instead.

**Result:** Mixing 4.0b3+ framework with 3.0 DLLs causes **every DirectX 11 program to crash** in `d3d11.dll` → loader lock hang.

**FineWine Patcher handles this automatically:**
- Refuses to install 4.0b3+ framework without matching DLLs
- Copies DLLs from the DMG's `redist/lib/wine/x86_64-windows/`
- Shows **Repair D3DMetal** button for already-broken copies
- Accepts CrossOver 27 as a source (ships matched 4.0b3+ set)

---

## Configuration for Endfield

### Recommended: DXMT Path (Does Not Use GPTK4)

For Arknights: Endfield, the **best performance** comes from **DXMT + DirectX 11**, which bypasses D3DMetal entirely:

```bash

# In bottle's cxbottle.conf (set by create-bottle.sh):

CX_GRAPHICS_BACKEND = "dxmt"
DXMT_ENABLE_NVEXT = "1"          # DLSS via MetalFX (needs NGX fix)
WINEMSYNC = "1"
```yaml

Launch with **`-force-d3d11`** (via Gryphline launcher's "Launch with DirectX 11").

> [!NOTE]
> With this configuration, **GPTK4 provides no benefit** because DXMT doesn't use D3DMetal. Install GPTK4 only if you plan to use the D3DMetal backend.

### Alternative: D3DMetal Path (Uses GPTK4)

If you prefer D3DMetal backend:

```bash

# In bottle's cxbottle.conf:

CX_GRAPHICS_BACKEND = "d3dmetal"
D3DM_ENABLE_METALFX = "1"        # DLSS via MetalFX
WINEMSYNC = "1"
```text

Launch with **`-force-metal`** or **`-force-d3d11`** (both route through D3DMetal).

---

## Verification

### Check GPTK4 Installation

```bash

# Verify framework version

APP="/Applications/CrossOver_Endfield_Patch.app"
plutil -p "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Info.plist" | grep CFBundleShortVersionString

# Should show 4.0b2 or later

# Verify DLLs match framework

ls -la "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows/d3d11.dll"

# Should be ~114 KB for 3.0, different size for 4.0b3+

```bash

### Test in Game

1. Launch Endfield via Gryphline launcher
2. Open **Metal HUD** (Option-F12 or View → Show Metal HUD)
3. Verify backend shows `d3dmetal` or `dxmt` as expected
4. Check FPS and frame time graphs

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Bundle signature seal broken after manual file edits.

**Fix:**
```bash

# Re-seal the bundle

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```text

### Game Crashes on Launch with D3DMetal Backend

**Symptom:** `d3d11.dll` fault → stack overflow → loader lock hang.

**Cause:** D3DMetal 4.0b3+ framework with CrossOver 26.3 (3.0) DLLs.

**Fix:** Use FineWine Patcher's **Repair D3DMetal** button, or re-run `swap-into-crossover.sh` with the GPTK4 DMG mounted.

### "Operation not permitted" When Editing Patched App

**Cause:** macOS App Management protects launched apps.

**Fix:** Use the scripted path (`swap-into-crossover.sh` or Patcher's Automated Setup), which builds a fresh copy instead of editing in place.

### DLSS Not Working on DXMT

**Cause:** CrossOver 26.3 bundles DXMT 0.80 with an NGX parameter-conversion bug.

**Workaround:** Use **TAAU** or **AMD FSR3** upscaling instead of DLSS.

**Fix:** Wait for DXMT update with [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix, or build DXMT from source with the patch.

---

## Performance Expectations

| Configuration | M4 Pro (24 GB) | M3 Base (24 GB) | M1/M2/M3/M4 Base (16 GB) |
|---------------|----------------|-----------------|--------------------------|
| **DXMT + `-force-d3d11` + TAAU** (recommended) | **~120 FPS Max** | ~45–60 FPS Custom | ~45–60 FPS Medium/Low |
| **D3DMetal 3.0 + `-force-metal`** | ~60 FPS Medium | ~30–45 FPS | ~30–45 FPS Low |
| **D3DMetal 4.0b2 (GPTK4) + `-force-metal`** | ~80–90 FPS High | ~40–55 FPS | ~35–50 FPS Medium |

> [!TIP]
> **For 16 GB Macs:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for detailed tuning.

---

## Uninstalling / Reverting GPTK4

### Via FineWine Patcher

Click **Repair D3DMetal** → choose "Restore CrossOver 3.0" to revert to stock D3DMetal 3.0.

### Via Command Line

```bash

# Rebuild patched app without GPTK4

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### Manual Revert

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
rm -rf D3DMetal.framework libd3dshared.dylib
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib
cd ../wine
rm -rf x86_64-windows x86_64-unix
mv x86_64-windows-old x86_64-windows
mv x86_64-unix-old x86_64-unix

# Re-seal

codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Graphics & Performance](graphics-performance.md) | Backend comparison, DXMT vs D3DMetal, Vulkan |
| [Installation Guide](installation.md) | Full setup from build to launch |
| [Technical Architecture](technical.md) | Deep dive on graphics pipeline |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained optimization |
| [Troubleshooting](troubleshooting.md) | Common issues and fixes |
| [Metal 4 & Ray Tracing](project-information/21-metal4-and-ray-tracing.md) | Metal 4 backend implementation details |

---

## Summary Checklist

- [ ] macOS 27.0+ installed
- [ ] CrossOver 26.3 licensed and installed
- [ ] Rosetta 2 installed
- [ ] GPTK4 DMG downloaded from Apple Developer
- [ ] FineWine patches applied to CrossOver (via Patcher or scripts)
- [ ] GPTK4 installed into patched CrossOver copy
- [ ] Bottle created with desired backend (`dxmt` recommended)
- [ ] Game launched with `-force-d3d11` (for DXMT) or appropriate flag
- [ ] Metal HUD verified backend selection
- [ ] Performance tested and settings tuned

---

> **Last Updated:** 2026-11-18  
> **Tested On:** M4 Pro / macOS 27.0 / CrossOver 26.3 / GPTK 4.0b2
