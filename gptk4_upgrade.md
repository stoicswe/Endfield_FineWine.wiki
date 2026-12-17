# GPTK4 Upgrade Guide

## Overview

This guide covers the optional upgrade to **Apple's Game Porting Toolkit 4 (GPTK4)** for FineWine users. GPTK4 upgrades the D3DMetal backend from version 3.0 to 4.0, bringing DirectX 12 → Metal 4 support, MetalFX frame generation, and HDR capabilities.

> **⚠️ Important:** GPTK4 is evaluation-only software. You must download it yourself from Apple's developer website. This repository cannot bundle or redistribute it.

## When to Upgrade

| Scenario | Recommendation |
|----------|----------------|
| **Default setup** | Stay on bundled D3DMetal 3.0 — sufficient for most games |
| **DXMT users** | Not needed — DXMT has its own D3D11→Metal implementation |
| **D3DMetal users wanting HDR** | Consider GPTK4 for HDR support on EDR screens |
| **Frame generation seekers** | GPTK4 enables MetalFX frame generation |
| **macOS 26+ with newer games** | Recommended for best compatibility |

## Installation Methods

### Option 1: FineWine Patcher (Recommended)

The FineWine Patcher.app can handle GPTK4 installation automatically:

1. Download **"Evaluation environment for Windows games 4.x"** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the `.dmg` file
3. Open FineWine Patcher → **Tools → GPTK4 / D3DMetal 4...**
4. The Patcher will:
  - Create a patched CrossOver copy
  - Install GPTK4's D3DMetal into it
  - Re-sign and verify the bundle

### Option 2: Manual Shell Installation

```bash

# 1. Download GPTK4 DMG from Apple Developer site

# 2. Mount it and get the volume name

GPTK_VOL="/Volumes/<mounted GPTK volume>"

# 3. Apply to your patched CrossOver copy

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 4. Replace DLLs

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

# 5. Re-sign the bundle

cd - >/dev/null
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **⚠️ Note:** Manual installation requires macOS 27+. On macOS 26, stay on D3DMetal 3.0.

## What GPTK4 Changes

### D3DMetal Backend Upgrade

| Feature | D3DMetal 3.0 (Bundled) | D3DMetal 4.0 (GPTK4) |
|---------|------------------------|----------------------|
| **DirectX Version** | 11 | 12 |
| **Metal Version** | Metal 3 | Metal 4 |
| **MetalFX Upscaling** | Available | Enhanced with frame generation |
| **HDR Support** | Limited | Full HDR10/scRGB support |
| **Frame Generation** | Not available | MetalFX frame generation |

### Graphics Pipeline Impact

```python
Endfield engine (DirectX 11)
       │
       ▼
D3DMetal (GPTK4: DX12→Metal 4)
       │
       ▼
Metal framework / Apple Silicon GPU
```html

> **⚠️ Critical:** GPTK4 only affects the D3DMetal backend. DXMT users see no performance or feature changes.

## Performance Considerations

### On M4 Pro (24 GB RAM)

| Metric | D3DMetal 3.0 | D3DMetal 4.0 (GPTK4) |
|--------|--------------|----------------------|
| **Max-settings FPS** | ~120 FPS | ~120 FPS (with frame gen) |
| **RAM Use** | ~8-12 GB | ~8-12 GB + GPTK overhead |
| **Frame Pacing** | Good | Improved with frame gen |

### On Base M3 (16 GB RAM)

| Metric | D3DMetal 3.0 | D3DMetal 4.0 (GPTK4) |
|--------|--------------|----------------------|
| **Max-settings FPS** | ~45-60 FPS | ~45-60 FPS (similar) |
| **RAM Use** | ~7.7-11 GB | ~7.7-11 GB + GPTK overhead |
| **Memory Pressure** | Moderate | Similar |

> **⚠️ Warning:** GPTK4 adds memory overhead. On 16 GB Macs, ensure at least 8 GB free after GPTK4 loads.

## HDR Support

GPTK4 enables proper HDR on EDR (Extended Dynamic Range) screens:

```text
With GPTK4:
- Games can render HDR content
- macOS tone-maps to screen capabilities
- Proper metadata (opticalOutputScale, contentInfo)

Without GPTK4:
- HDR content gets clipped to SDR range
- Washed-out appearance
- No metadata passed to macOS
```html

> **Note:** HDR requires an EDR-capable display (Apple XDR ProMotion displays). Standard Retina displays show SDR content only.

## Compatibility Notes

### Backward Compatibility

- **Existing prefixes:** Keep using D3DMetal 3.0 unless you recreate the bottle
- **New prefixes:** Can choose D3DMetal 4.0 during creation
- **DXMT users:** No changes needed — DXMT doesn't load GPTK4

### Known Issues

| Issue | Status | Workaround |
|-------|--------|------------|
| **4.0b3+ requires matching DLLs** | Fixed in Patcher | Use Patcher or manual DLL matching |
| **macOS 26 incompatibility** | Stay on 3.0 | No GPTK4 on macOS 26 |
| **Black screen with 4.0b3+** | DLL mismatch | Re-patch with matching DLLs |
| **Launcher crashes** | D3DMetal mismatch | Re-sign and verify bundle |

## Step-by-Step: Upgrading an Existing Setup

### Using the Patcher

1. Open FineWine Patcher
2. Click **Tools → GPTK4 / D3DMetal 4...**
3. Mount your GPTK4 DMG when prompted
4. Click **Apply**
5. Restart the Patcher
6. Create new bottles or upgrade existing ones

### Manual Upgrade

```bash

# 1. Backup your current setup

cp -a /Applications/CrossOver_Endfield_Patch.app \
      /Applications/CrossOver_Endfield_Patch_backup.app

# 2. Apply GPTK4 (choose method above)

# 3. Test with a new bottle

./scripts/create-bottle.sh    # Select D3DMetal 4.0 backend

# 4. Test existing bottles

# May need recreation for full GPTK4 benefits

```bash

## Verifying the Upgrade

```bash

# Check D3DMetal version

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist \
  CFBundleShortVersionString

# Or via terminal

/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -dump \
  | grep -i "CrossOver_Endfield_Patch"

# Check GPTK4 is loaded

CX_LOG=1 wine --bottle "Arknights Endfield" --debugmsg +module \
  2>&1 | grep -i "d3dmetal\|gptk\|apple_gptk"
```html

## Related Documentation

| Page | Topic |
|------|-------|
| [graphics-performance.md](graphics-performance.md) | Backend comparison, DLSS, GPTK4 details |
| [installation.md](installation.md) | Full installation steps |
| [troubleshooting.md](troubleshooting.md) | GPTK4-specific issues |
| [project-information/06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | Technical background |
| [project-information/46-hdr.md](project-information/46-hdr.md) | HDR implementation details |
| [project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md) | ACE-CORE interaction with graphics |

## Frequently Asked Questions

### Q: Do I need GPTK4 to run Arknights: Endfield?

**A:** No. The game runs perfectly on D3DMetal 3.0 with DXMT or the default backend.

### Q: Will GPTK4 improve my FPS?

**A:** Generally no. GPTK4 may slightly change performance but the main benefit is HDR and frame generation, not raw FPS.

### Q: Can I toggle GPTK4 on/off per game?

**A:** Yes — each prefix has its own graphics backend setting. You can have some prefixes on 3.0 and others on 4.0.

### Q: What if I installed GPTK4 and want to revert?

**A:** Restore from backup or re-run the Patcher without the GPTK4 step. The original CrossOver.app is never modified.

### Q: Does GPTK4 work with Vulkan?

**A:** No. GPTK4 only affects the D3DMetal backend. Vulkan uses MoltenVK unchanged.

### Q: I have a non-Apple GPU. Does GPTK4 help?

**A:** GPTK4 is Apple Silicon-specific. Non-Apple GPUs should stay on their native solutions.

## Troubleshooting

### Black Screen After GPTK4 Upgrade

1. **Check the version:** Ensure you're not on 4.0b3+ without matching DLLs
2. **Re-patch:** Use the Patcher's **Repair D3DMetal** button
3. **Manual fix:** Re-install matching DLLs from the GPTK4 DMG

### Game Won't Launch

1. Verify the patched app signature: `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`
2. Check for quarantine: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`
3. Recreate the bottle: `./scripts/create-bottle.sh UPDATE=1`

### HDR Not Working

1. Confirm you have an EDR-capable display
2. Check the game's graphics settings — HDR must be enabled in-game
3. Verify GPTK4 is actually loaded (see verification steps above)

### Performance Degradation

1. Check free memory: `memory_pressure | tail -1`
2. Ensure at least 8 GB free after GPTK4 loads
3. Consider lowering in-game settings if on 16 GB Mac

## Conclusion

GPTK4 is an **optional upgrade** that enhances D3DMetal with HDR and frame generation capabilities. For most users running Arknights: Endfield, the bundled D3DMetal 3.0 provides excellent compatibility and performance. Upgrade to GPTK4 only if you:

- Have an EDR-capable display and want HDR
- Specifically need MetalFX frame generation
- Are running macOS 27+ and want the latest D3DMetal features

For the majority of users, staying on the default setup provides the best balance of compatibility, performance, and simplicity.
