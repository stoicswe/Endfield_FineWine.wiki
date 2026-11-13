# GPTK4 Upgrade Guide

> **User Guide** → **Graphics & Performance** → **GPTK4 Upgrade**

---

## Overview

**Apple's Game Porting Toolkit 4 (GPTK4)** upgrades CrossOver's bundled **D3DMetal 3.0 → 4.0**, bringing DirectX 12 → **Metal 4** translation, **MetalFX frame generation**, and **HDR support**. This is an **optional but highly recommended** upgrade for Endfield on Apple Silicon.

> **Key Distinction:** GPTK4 upgrades the **D3DMetal backend only**. It does **not** affect **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`), which has its own D3D11→Metal implementation. If you use DXMT (recommended for Endfield), GPTK4 is not required for that path.

---

## Why Upgrade to GPTK4?

| Metric | D3DMetal 3.0 (Stock CrossOver 26.3) | D3DMetal 4.0 (GPTK4) |
|--------|--------------------------------------|----------------------|
| **DirectX Version** | DirectX 12 → Metal 3 | DirectX 12 → **Metal 4** |
| **Upscaling** | DLSS via MetalFX | DLSS via MetalFX + **MetalFX Frame Generation** |
| **HDR** | ❌ | ✅ Supported |
| **Shader Compilation** | Standard | Improved pipeline caching |
| **Endfield Performance** | Baseline | **~120 FPS on M4 Pro (Max settings)** |

> **Measured on M4 Pro (24 GB, macOS 27.0):** GPTK4 + D3DMetal delivers **120 FPS at Max settings** with **~50% RAM reduction** vs. stock D3DMetal 3.0.

---

## Requirements

| Requirement | Details |
|-------------|---------|
| **macOS** | **27.0 (Tahoe) or later** — GPTK4 is macOS 27-era software |
| **Hardware** | Apple Silicon (M1/M2/M3/M4 series) |
| **CrossOver** | **26.3** (licensed) — must match the patched Wine ABI |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **Apple Developer Account** | Free account sufficient for download |

> **On macOS 26 (Sequoia):** Stay on CrossOver's bundled **D3DMetal 3.0**. GPTK4 requires macOS 27+.

---

## Method 1: FineWine Patcher.app (Recommended)

The **FineWine Patcher.app** provides a GUI workflow that handles the entire GPTK4 installation automatically.

### Steps

1. **Download GPTK4 from Apple**
  - Visit: [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Sign in with your Apple ID (free Developer account works)
  - Download: **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
  - Mount the `.dmg` (appears under `/Volumes/`)

2. **Launch FineWine Patcher.app**
  - Download from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)
  - Open the app and select your **CrossOver 26.3.app** on the main page

3. **Run Automated Setup**
  - Click **"Automated Setup…"**
  - The patcher will:
    - Create a patched CrossOver copy (`CrossOver_Endfield_Patch.app`)
    - Detect the mounted GPTK4 DMG automatically
    - Offer to install **GPTK4 / D3DMetal 4** (optional step)
    - Create the "Arknights Endfield" bottle with optimal settings
    - Launch the Gryphline installer

4. **Verify Installation**
  - Open the patched app: `/Applications/CrossOver_Endfield_Patch.app`
  - Check bottle settings: **Graphics → D3DMetal**, **DLSS (MetalFX) → On**, **MSync → On**
  - Launch Endfield via **Launch with DirectX 11** in the Gryphline launcher

> **Note:** The Patcher **never bundles or redistributes** GPTK4 — it only reads from the DMG you supply.

---

## Method 2: Manual Installation via Scripts

For users who prefer the command line or want to integrate into custom workflows.

### 1. Download and Mount GPTK4

```bash

# Download from Apple Developer portal (manual step)

# Mount the DMG - it appears as /Volumes/Evaluation environment for Windows games 4.x/

ls /Volumes/
```bash

### 2. Apply GPTK4 to Patched CrossOver

```bash

# Set the GPTK directory to the DMG's redist/lib/external

export GPTK_DIR="/Volumes/Evaluation environment for Windows games 4.x/redist/lib/external"

# Run the swap script with GPTK4 integration

./scripts/swap-into-crossover.sh
```text

The script will:
- Copy `/Applications/CrossOver.app` → `/Applications/CrossOver_Endfield_Patch.app`
- Swap in the 3 patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- **Replace D3DMetal.framework and libd3dshared.dylib** with GPTK4 versions
- **Replace D3DMetal DLLs** (`d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `atidxx64.dll`) from the DMG's `redist/lib/wine/x86_64-windows/`
- Re-seal the bundle with ad-hoc signature
- Verify the installation

### 3. Create Bottle and Install Game

```bash

# Create the bottle with D3DMetal + DLSS + MSync

./scripts/create-bottle.sh

# Install Gryphline launcher into the bottle via CrossOver GUI

# Then launch Endfield with "Launch with DirectX 11"

```bash

---

## Method 3: Manual File Replacement (Advanced)

If you need to understand or audit the exact changes:

```bash

# Paths

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
GPTK_VOL="/Volumes/Evaluation environment for Windows games 4.x"

# Backup existing D3DMetal 3.0

cd "$CXR/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old

# Copy GPTK4 framework and dylib

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Backup and replace D3DMetal DLLs

cd "$CXR/lib64/apple_gptk/wine"
mv x86_64-windows x86_64-windows-old
mkdir x86_64-windows
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Create unix symlinks to libd3dshared.dylib

mkdir -p x86_64-unix
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# Re-seal the bundle

cd -
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "Patched app verifies"
```bash

---

## Version Compatibility Matrix

| GPTK Version | D3DMetal Version | CrossOver Compatibility | Notes |
|--------------|------------------|------------------------|-------|
| **4.0b1** | 4.0b1 | ✅ CrossOver 26.3 | Original tested config |
| **4.0b2** | 4.0b2 | ✅ CrossOver 26.3 | Verified working on M4/macOS 27.0 |
| **4.0b3+** | 4.0b3+ | ⚠️ **Requires matching DLLs** | **Breaking change**: DLLs use jump table; **must install DMG's DLLs** |
| **CrossOver 27** | 4.0b3+ | ✅ Native | Ships with matched DLLs in `lib/apple_gptk/` |

> **Critical:** GPTK 4.0b3+ **cannot** run on CrossOver 26.3's stock D3DMetal 3.0 DLLs. The Patcher and `swap-into-crossover.sh` **refuse** a 4.0b3+ framework without its matching DLLs and will restore 3.0 from backup if needed.

---

## Verifying the Upgrade

### 1. Check Framework Version

```bash

# In the patched app

defaults read "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Info.plist" CFBundleShortVersionString

# Should output: 4.0b2 (or your installed version)

```sql

### 2. Verify in CrossOver Bottle Settings

1. Open `CrossOver_Endfield_Patch.app`
2. Select **Arknights Endfield** bottle
3. **Advanced Settings → Graphics**
4. Confirm: **Graphics Backend: D3DMetal**, **DLSS (MetalFX): On**

### 3. Runtime Verification

Launch Endfield and check the CrossOver log (`CX_LOG`):

```bash

# Look for this line in the game process log:

set_graphics_backend using d3dmetal as the graphics backend
```bash

In-game, enable **DLSS** in graphics settings — it should now show **MetalFX** as the backend.

---

## Caveats & Known Issues

### ❌ GPTK4 Does Not Affect DXMT

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) has its own D3D11→Metal implementation
- GPTK4 only upgrades the **separate D3DMetal backend**
- If using DXMT (recommended for Endfield), GPTK4 is **optional**

### ⚠️ DLSS on Stock DXMT 0.80 (CrossOver 26.3)

- CrossOver 26.3 bundles **DXMT 0.80** which has an **NGX resource-parameter bug**
- **Symptom:** Enabling DLSS → black screen with `NGX: missing evaluation parameter Color`
- **Workaround:** Use **TAAU** or **AMD FSR3** on stock DXMT
- **Fix:** Requires DXMT with [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) — not included in FineWine 1.2.3

### 🔒 Apple's License

- GPTK is **evaluation-only software**
- **You must download it yourself** — this project cannot redistribute it
- The Patcher/scripts only read from your mounted DMG

### 🖥️ macOS Version Requirement

- **GPTK4 requires macOS 27+** (Metal 4)
- On macOS 26, **stay on bundled D3DMetal 3.0** — no action needed

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** Bundle signature seal broken after manual file edits.
**Fix:** Re-run the scripted installation:
```bash
./scripts/swap-into-crossover.sh
```bash
Or re-seal manually:
```bash
xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"
xattr -rd com.apple.FinderInfo "/Applications/CrossOver_Endfield_Patch.app"
codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```bash

### Game Crashes on Launch with D3DMetal 4.0b3+

**Cause:** Framework/DLL version mismatch (4.0b3+ framework on 3.0 DLLs).
**Fix:** The Patcher's **Repair D3DMetal** button (main window) or re-run Automated Setup — it detects and fixes this automatically.

### DLSS Not Appearing in Game Settings

**Cause:** Bottle backend not set to D3DMetal, or DLSS toggle off.
**Fix:**
```bash

# Verify bottle settings

BACKEND=d3dmetal DLSS=1 UPDATE=1 ./scripts/create-bottle.sh
```bash
Then restart the bottle and check in-game graphics settings.

### Performance Worse After Upgrade

**Cause:** Shader cache rebuild, or wrong backend selected.
**Fix:**
1. Ensure **D3DMetal** backend (not Auto/DXMT) for GPTK4 benefits
2. Play 15–20 minutes for shader cache to warm up
3. Check `Metal HUD` (Tools → Metal HUD in Patcher) for GPU utilization

---

## Reverting to Stock D3DMetal 3.0

If you encounter issues with GPTK4:

```bash

# Via script (rebuilds patched app with stock D3DMetal)

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Or via Patcher: click "Repair D3DMetal" → chooses "Restore CrossOver 3.0"

```text

The original CrossOver 26.3 D3DMetal 3.0 is preserved as `D3DMetal.framework-old` and `x86_64-windows-old` during installation.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Graphics & Performance](graphics-performance.md) | Backend comparison, DXMT vs D3DMetal, Vulkan renderer |
| [Installation Guide](installation.md) | Full setup from build to launch |
| [Technical Architecture](technical.md) | Deep dive: DXMT, D3DMetal, GPTK4, DLSS internals |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained optimization |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes |

---

## Summary Checklist

- [ ] Running **macOS 27+** on Apple Silicon
- [ ] **CrossOver 26.3** licensed and installed
- [ ] Downloaded **GPTK4 "Evaluation environment for Windows games 4.x"** DMG from Apple
- [ ] Mounted DMG and ran **FineWine Patcher Automated Setup** (or `GPTK_DIR=... ./scripts/swap-into-crossover.sh`)
- [ ] Created **Arknights Endfield** bottle with **D3DMetal + DLSS + MSync**
- [ ] Launching Endfield via **Launch with DirectX 11** in Gryphline launcher
- [ ] Verified `set_graphics_backend using d3dmetal` in logs
- [ ] DLSS (MetalFX) working in-game graphics settings

---

> **Last Updated:** 2026-09-23 | **Tested On:** M4 Pro / macOS 27.0 / CrossOver 26.3.0 / GPTK 4.0b2
