# GPTK4 Upgrade Guide

## Overview

This guide covers **Apple's Game Porting Toolkit 4 (GPTK4)** integration with FineWine, specifically for the patched CrossOver build. GPTK4 upgrades the D3DMetal backend from version 3.0 to 4.0, enabling DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support.

> **⚠️ Important:** GPTK4 is **macOS 27-era software**. On macOS 26, CrossOver bundles D3DMetal 3.0, and GPTK4 is not required or recommended for most users.

## When to Use GPTK4

| Scenario | Recommendation |
|----------|----------------|
| **macOS 26** | ❌ **Do not install GPTK4.** Stay on bundled D3DMetal 3.0. |
| **macOS 27** | ✅ **Optional upgrade** for D3DMetal backend only. |
| **DXMT backend** | ❌ **Not needed.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. |
| **Performance tuning** | ✅ May improve D3DMetal frame rates on M4+ chips with 24+ GB RAM. |
| **Frame generation** | ✅ Enables MetalFX frame generation in D3DMetal. |
| **HDR** | ✅ Enables HDR10/scRGB support through D3DMetal 4. |

## Installation Methods

### Method 1: FineWine Patcher (Recommended)

The FineWine Patcher.app can install GPTK4 automatically:

1. Download GPTK4 from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the `"Evaluation environment for Windows games …"` DMG
3. Open FineWine Patcher → **Tools → GPTK4 / D3DMetal** → **Automated Setup…**
4. The patcher will:
  - Copy D3DMetal.framework and `libd3dshared.dylib` to the patched app
  - Re-sign the bundle with ad-hoc signature
  - Verify the bundle

### Method 2: Manual Installation

```bash

# 1. Download GPTK4 from Apple Developer site

# 2. Mount the DMG

GPTK_VOL="/Volumes/<mounted GPTK volume>"

# 3. Apply to patched CrossOver copy

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move old files to backups

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old

# Copy new files from DMG

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 4. Apply DLLs from DMG

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# 5. Re-sign the bundle

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **⚠️ Note:** If macOS refuses modification ("Operation not permitted": App Management), use the scripted path via `swap-into-crossover.sh` which builds a fresh copy.

## Performance Impact

### Reference Machine: M4 Pro (12-core, 24 GB), macOS 27.0

| Metric | D3DMetal 3.0 (baseline) | D3DMetal 4.0 (GPTK4) |
|--------|-------------------------|----------------------|
| **Max-settings FPS** | ~120 FPS (DXMT + `-force-d3d11` + TAAU) | ~115-120 FPS (with frame generation) |
| **RAM use** | ~8-12 GB | ~12-16 GB (increased due to frame gen buffers) |
| **GPU busy** | 55-66% | 55-68% (slightly higher with frame gen) |
| **Shader stutters** | Occasional | Reduced with frame gen warmup |
| **DLSS** | TAAU/FSR3 recommended | DLSS via MetalFX with NGX fix |

### Base M3 (8-core, 24 GB), macOS 27.2

| Metric | D3DMetal 3.0 | D3DMetal 4.0 (GPTK4) |
|--------|--------------|----------------------|
| **Max-settings FPS** | ~45-60 FPS (GPU-bound above 1440p) | ~50-65 FPS (frame gen helps at lower settings) |
| **RAM use** | ~11.8 GB | ~13-15 GB |
| **GPU busy** | 67-99% | 65-95% |
| **Freeze frequency** | Higher (memory pressure) | Reduced with frame gen enabled |

## Backend Comparison

| Backend | GPTK4 Impact | Notes |
|---------|--------------|-------|
| **D3DMetal** | ✅ Upgrades to v4.0 | Frame generation, HDR, MetalFX improvements |
| **DXMT** | ❌ No impact | DXMT has its own D3D11→Metal path; doesn't use D3DMetal |
| **DXVK + MoltenVK** | ❌ No impact | Separate graphics pipeline; GPTK4 only affects D3DMetal |

## DLSS Compatibility

### Stock CrossOver 26.3 DXMT 0.80

| DXMT Build | Recommended Upscaler |
|------------|---------------------|
| Stock 0.80 | **TAAU** or **AMD FSR3** |
| With NGX fix (3Shain/dxmt#235) | **DLSS via MetalFX** |

> **⚠️ Note:** The FineWine Patcher keeps the source CrossOver's DXMT modules, so patching alone does not install the NGX fix. For DLSS on DXMT, you need a DXMT build with the resource-pointer conversion fix.

### D3DMetal + GPTK4

| Setting | Value |
|---------|-------|
| **DLSS toggle** | `DXMT_ENABLE_NVEXT=1` (in bottle settings) |
| **Select DLSS in game** | On → MetalFX upscaling |
| **MetalFX mode** | Automatic (based on `FINEWINE_METALFX_AUTO`) |
| **Frame generation** | On (if supported by game) |

## Troubleshooting

### Common Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| **Game won't launch after GPTK4 install** | Mixed D3DMetal versions (3.0 framework + 4.0b3+ DLLs) | Re-run patcher or manually restore 3.0 DLLs |
| **Black screen on launch** | GPTK4 4.0b3+ without matching DLLs | Ensure `libd3dshared.dylib` and `D3DMetal.framework` are from same GPTK version |
| **DLSS turns scene black** | Missing NGX resource-pointer conversion | Use TAAU/FSR3 on stock DXMT; on D3DMetal+GPTK4, ensure `DXMT_ENABLE_NVEXT=1` |
| **Frame gen not working** | Game doesn't support it or wrong backend | Verify bottle backend is D3DMetal, not DXMT |
| **HDR washed out** | Missing EDR metadata | Ensure GPTK4 4.0b1/4.0b2 (not 4.0b3+) and proper metadata setup |

### Verification Commands

```bash

# Check GPTK4 version in patched app

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/D3DMetal.framework/D3DMetal 2>/dev/null | grep -i "version\|4\."

# Verify DLLs are loaded

CX_LOG="$HOME/endfield-cxlog.txt" "$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > "$HOME/endfield-debug/cxlog.txt" 2>&1
grep -i "d3dmetal\|apple_gptk\|GPTK" "$HOME/endfield-debug/cxlog.txt" | head -20

# Check bottle backend

grep "CX_GRAPHICS_BACKEND" ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```python

## Related Documentation

| Document | Topic |
|----------|-------|
| [graphics-performance.md](graphics-performance.md) | Backend selection, renderer choices, GPTK4 installation |
| [performance.md](performance.md) | FPS targets by Mac tier, memory constraints |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac behavior |
| [technical.md](technical.md) | Graphics pipeline, DLSS, backend details |
| [installation.md](installation.md) | Full setup, bottle creation, game installation |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [18-d3dmetal-glue-mismatch.md](18-d3dmetal-glue-mismatch.md) | D3DMetal version compatibility |
| [21-metal4-and-ray-tracing.md](21-metal4-and-ray-tracing.md) | Metal 4 and ray tracing assessment |

## Quick Decision Guide

```mermaid
graph TD
    A[macOS version?] -->|26| B[Don't install GPTK4]
    A -->|27| C[Proceed to D]
    C --> D[Backend in use?]
    D -->|D3DMetal| E[Install GPTK4 if desired]
    D -->|DXMT| F[GPTK4 not needed]
    C --> G[Performance goals?]
    G -->|Frame gen/HDR| E
    G -->|Max FPS on DXMT| F
```html

## Best Practices

1. **Always back up** your patched CrossOver app before installing GPTK4
2. **Test on a copy** first - never install GPTK4 directly on your only working copy
3. **Keep 3.0 DLLs as backups** - the patcher preserves `wine.cxorig` copies
4. **Monitor RAM usage** - GPTK4 increases memory requirements; 16 GB Macs may experience more pressure
5. **Use TAAU/FSR3 on DXMT** - GPTK4 doesn't affect DXMT path
6. **Re-sign after manual installs** - ad-hoc signatures expire; use `codesign --force --sign -`
7. **Check for 4.0b3+ DLLs** - only 4.0b1 and 4.0b2 are compatible with CrossOver 26.3's D3DMetal 3.0 DLLs

## Frequently Asked Questions

**Q: Can I install GPTK4 on macOS 26?**  
A: No. GPTK4 requires macOS 27+. On macOS 26, CrossOver bundles D3DMetal 3.0, and installing GPTK4 will cause compatibility issues.

**Q: Does GPTK4 improve DXMT performance?**  
A: No. GPTK4 only upgrades the D3DMetal backend. DXMT has its own D3D11→Metal implementation and does not load D3DMetal.

**Q: Will GPTK4 enable DLSS in Endfield?**  
A: On D3Metal + GPTK4 with the NGX fix, yes. On stock DXMT 0.80, use T
