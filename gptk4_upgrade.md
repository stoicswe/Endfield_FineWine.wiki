# GPTK4 Upgrade Guide

## Overview

The **Game Porting Toolkit 4 (GPTK4)** upgrade is an optional but highly recommended enhancement for running Arknights: Endfield on Apple Silicon macOS with CrossOver Wine. GPTK4 upgrades the bundled D3DMetal from version 3.0 to 4.0, providing significant performance improvements including:

- **~120 FPS on Max settings** (vs. ~60 FPS without GPTK4 on M4 Pro)
- **~50% RAM reduction** (from ~16 GB to ~8-12 GB)
- **Metal 4 support** with frame generation and HDR
- **DirectX 12 → Metal 4** pipeline for newer games

> **⚠️ Important:** GPTK4 is **macOS 27-era software**. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed.

---

## Why Upgrade to GPTK4?

| Metric | Without GPTK4 (D3DMetal 3.0) | With GPTK4 (D3DMetal 4.0) |
|---|---|---|
| **Max FPS (M4 Pro)** | ~60 FPS | **~120 FPS** |
| **RAM Usage** | ~16 GB | **~8–12 GB** |
| **GPU Utilization** | Higher (co-bottleneck) | **Lower, more efficient** |
| **Shader Compilation** | More frequent stutters | **Warmer cache, fewer stutters** |
| **Upscaling** | TAAU/FSR3 only | **DLSS via MetalFX** (with NGX fix) |

> **Note:** GPTK4 upgrades the **separate D3DMetal backend** only. It does **not** affect the DXMT (`-force-d3d11`) path, which has its own independent D3D11→Metal implementation.

---

## Prerequisites

Before installing GPTK4, ensure you have:

| Requirement | Details |
|---|---|
| **macOS** | 27 (beta) or newer. GPTK4 requires Metal 4. |
| **CrossOver** | **26.3** specifically (matching Wine 11.0 ABI). |
| **Hardware** | Apple Silicon Mac (M1/M2/M3/M4). Metal 4 requires Apple Silicon. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **Disk space** | ~2+ GB for the GPTK4 payload. |
| **Apple ID** | Free account sufficient for downloading from developer.apple.com. |

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The FineWine Patcher provides a graphical interface for GPTK4 installation:

1. **Download GPTK4** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Search for **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
  - Sign in with your Apple ID (free Developer account historically sufficient)

2. **Mount the DMG** — it appears under `/Volumes/...`; run `ls /Volumes/` to get its exact name

3. **Run the patcher** and select **Automated Setup...** or use the GPTK4/D3DMetal step in the Tools menu

4. The patcher will:
  - Detect your mounted GPTK4 DMG
  - Copy `D3DMetal.framework`, `libd3dshared.dylib`, and associated DLLs
  - Re-sign and re-seal the CrossOver bundle
  - Verify the patched app

> **⚠️ Never redistribute GPTK** — the app reads the DMG you supply; it is never bundled or redistributed.

### Method 2: Manual Installation via Script

If you prefer the shell script approach:

```bash

# 1. Mount GPTK4 DMG and get its volume name

GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"

# 2. Point the swap script at the DMG's redist/lib/external

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# 3. Or manual steps (equivalent to above):

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move old backups

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy new D3DMetal from GPTK4

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Copy wine DLLs from GPTK4 redist/lib/wine/x86_64-windows/

mkdir x86_64-windows
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Create symlinks for unix-side .so files

mkdir -p x86_64-unix
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# Re-sign and verify

cd - >/dev/null
xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

### Method 3: CXPatcher / Procyon (Easier Alternative)

- [CXPatcher](https://github.com/italomandara/CXPatcher) can drop GPTK4's D3DMetal into a CrossOver copy automatically
- Its successor **[Procyon](https://github.com/italomandara/Procyon)** has pre-release GPTK4 support
- **Important:** You still need this project's Wine-module swap for the anti-cheat. Apply **both** to the same CrossOver copy.

---

## Performance Expectations

### M4 Pro (24 GB, macOS 27.0)

| Configuration | Expected FPS | Notes |
|---|---|---|
| **Max Settings, DXMT + `-force-d3d11` + TAAU** | **~120 FPS** | GPTK4 not required for DXMT path |
| **Max Settings, D3DMetal + GPTK4** | **~120 FPS** | Performance gains from D3DMetal 4.0 |
| **Medium Settings, D3DMetal (no GPTK4)** | ~60 FPS | Baseline without upgrade |

> **GPTK4 note:** The 120 FPS figures were achieved with GPTK4 installed. Without it, expect ~60 FPS on the same hardware.

### 16 GB Macs

| Configuration | Expected FPS | Notes |
|---|---|---|
| **Low/Medium Settings, D3DMetal + GPTK4** | **~45–60 FPS** | Memory is the limit, not GPU |
| **Very Low Settings, D3DMetal + GPTK4** | **~60+ FPS** | Playable with settings adjusted |

> **⚠️ 16 GB caveat:** Unified memory means the game's 5–6 GB GPU allocations share the same pool as the OS. Quit background apps before playing.

---

## DLSS & Upscaling Considerations

### GPTK4 + DLSS

With GPTK4 (D3DMetal 4.0), DLSS upscaling works through **MetalFX**:

1. Enable **DLSS (MetalFX)** toggle in the bottle settings
2. Select DLSS in the game's graphics settings
3. The log will show `redirect_nvngx_to_d3dmetal`

### Stock CrossOver 26.3 / DXMT 0.80 (without GPTK4)

- **DLSS is broken** — causes black screen due to NGX resource-parameter bug
- **Use TAAU or AMD FSR3** instead
- DLSS works only with a DXMT build containing the [NGX fix](https://github.com/3Shain/dxmt/pull/235)

> **⚠️ FineWine 1.2.3 alone does not install this DXMT fix.** If you want DLSS on DXMT, you need the upstream PR applied.

---

## Reverting to D3DMetal 3.0

If you need to revert:

```bash

# Restore the old D3DMetal from backup

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move new files aside

mv D3DMetal.framework D3DMetal.framework-new
mv libd3dshared.dylib  libd3dshared.dylib-new

# Restore old backups

mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib

# Re-sign and verify

xattr -drs com.apple.quarantine "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "reverted app verifies"
```bash

> **Alternative:** Set `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` to rebuild with stock 3.0.

---

## Troubleshooting

### Common Issues

| Problem | Solution |
|---|---|
| **Game won't launch after GPTK4 install** | Ensure you're using the **patched CrossOver app** (`CrossOver_Endfield_Patch.app`), not stock CrossOver. |
| **White/blank screen** | Verify `-force-d3d11` launch flag is set. GPTK4 only affects D3DMetal, not DXMT. |
| **DLSS turns scene black** | On stock DXMT 0.80, use TAAU/FSR3. With GPTK4 + D3DMetal, DLSS should work via MetalFX. |
| **Performance didn't improve** | Confirm GPTK4 is actually installed: check `About CrossOver` → should report D3DMetal 4.0. |
| **macOS refuses to modify the app** | Use the scripted path (`swap-into-crossover.sh`), which builds a fresh copy. Manual edits may be blocked by App Management. |
| **GPTK4 not detected** | Ensure you downloaded the correct DMG: **"Evaluation environment for Windows games 4.x"** (not just "Game Porting Toolkit 4.x"). |

### Verifying GPTK4 Installation

After installation, verify:

```bash

# Check D3DMetal version

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleShortVersionString

# Look for GPTK4 payload

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/

# Check in-game: should see "using d3dmetal as the graphics backend" in logs

```html

> **Expected:** `lib64/apple_gptk/` contains `D3DMetal.framework`, `libd3dshared.dylib`, and associated DLLs.

---

## Related Documentation

| Document | Topic |
|---|---|
| [installation.md](installation.md) | Full build, deploy, and launch instructions |
| [graphics-performance.md](graphics-performance.md) | Backend selection, GPTK4 vs. DXMT vs. D3DMetal comparison |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac behavior |
| [project-information/06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | Technical architecture deep dive |
| [project-information/13-working-solution.md](project-information/13-working-solution.md) | The working solution summary |
| [notproton.md](notproton.md) | Running Endfield through Steam with NotProton |

---

## Quick Start Checklist

```text
□ Download GPTK4 DMG from developer.apple.com
□ Ensure CrossOver 26.3 is installed and licensed
□ Run swap-into-crossover.sh with GPTK_DIR pointing at DMG
□ Create bottle and install game via Gryphline launcher
□ Set bottle backend to D3DMetal (or keep DXMT with TAAU/FSR3)
□ Enable DLSS (MetalFX) if desired (requires GPTK4 + D3DMetal)
□ Launch game from patched CrossOver app
□ Verify: "using d3dmetal as the graphics backend" in logs
```text

---

## Frequently Asked Questions

**Q: Do I need GPTK4 to run Endfield?**
A: No. Endfield runs on stock CrossOver 26.3 with D3DMetal 3.0. GPTK4 provides performance gains but is optional.

**Q: Can I use GPTK4 with DXMT (`-force-d3d11`)?**
A: No. GPTK4 only upgrades the separate D3DMetal backend. DXMT has its own independent D3D11→Metal implementation and does not load D3DMetal.

**Q: Will GPTK4 work on macOS 26?**
A: On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version. GPTK4 (which requires Metal 4) is macOS 27-era software.

**Q: Does GPTK4 affect the ACE anti-cheat?**
A: No. GPTK4 only affects the graphics backend. The anti-cheat patches remain unchanged.

**Q: Can I install GPTK4 on an existing CrossOver copy without rebuilding?**
A: The patcher and `swap-into-crossover.sh` handle the full rebuild and re-signing process. Manual installation requires swapping the D3DMetal payload and re-signing the bundle.

**Q: What if I upgrade CrossOver to a newer version?**
A: You'll need to re-apply the GPTK4 payload, as newer CrossOver versions may
