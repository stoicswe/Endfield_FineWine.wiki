# GPTK4 Upgrade

This guide explains how to upgrade the **D3DMetal** graphics backend in your patched CrossOver installation to **Apple's Game Porting Toolkit 4 (GPTK4)**, which provides DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support.

> **⚠️ Important:** GPTK4 is **optional** and only affects the **D3DMetal** backend. If you are using **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 has no effect — DXMT has its own D3D11→Metal implementation and does not load D3DMetal. See [Graphics Backends](graphics-performance.md#pick-the-graphics-backend) for details.

---

## When to Use GPTK4

| Scenario | GPTK4 Needed? |
|---|---|
| Using **DXMT** backend (`-force-d3d11`) | ❌ No — DXMT is independent |
| Using **D3DMetal** backend (default) | ✅ Recommended for best performance |
| Using **DXVK** backend | ❌ No — uses Vulkan → MoltenVK |
| On **macOS 26 (Tahoe)** | ❌ No — CrossOver 26.3 bundles D3DMetal 3.0, which is the matched version |
| On **macOS 27 (beta)** | ✅ Recommended |

---

## Prerequisites

### System Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series) — Intel not supported |
| **macOS** | 27 (beta) or newer for GPTK4. On macOS 26, use the bundled D3DMetal 3.0 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3 (must match your patched build) |
| **Patched CrossOver** | Already created via `swap-into-crossover.sh` or the Patcher.app |

### Download GPTK4

1. Visit [Apple's Game Porting Toolkit page](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple ID (free account is sufficient)
3. Download **"Evaluation environment for Windows games 4.x"** (the DMG containing D3DMetal 4)
4. Mount the `.dmg` file

> **Note:** Apple's GPTK is evaluation-only software. You must download it yourself — it is never bundled or redistributed by this project.

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The easiest way to install GPTK4 is through the GUI:

1. **Mount the GPTK4 DMG** before starting
2. Open **FineWine Patcher.app**
3. Select your CrossOver installation on the main page
4. Click **"Automated Setup…"**
5. When prompted, the patcher will detect the mounted GPTK4 DMG and offer to install it
6. Review the bottle settings and proceed with the setup

The patcher will:
- Create the patched CrossOver copy
- Install GPTK4's D3DMetal into the patched app
- Create the bottle with appropriate settings
- Start the Gryphline installer

### Method 2: Scripted Installation

Use the swap script with the `GPTK_DIR` environment variable:

```bash

# Mount the GPTK4 DMG first, then find its path

ls /Volumes/

# Run the swap script pointing to the GPTK4 external libraries

GPTK_DIR="/Volumes/<GPTK Volume Name>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html

The script will:
1. Replace the D3DMetal libraries in your patched CrossOver
2. Preserve Apple's signatures on the D3DMetal framework
3. Re-seal the patched app bundle

### Method 3: Manual Installation

If you prefer to do it by hand:

```bash

# Variables

GPTK_VOL="/Volumes/<GPTK Volume Name>"  # Check with: ls /Volumes/
APP="/Applications/CrossOver_Endfield_Patch.app"

# Navigate to the D3DMetal external directory

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Backup existing files

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4 files

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Return to previous directory

cd - >/dev/null

# Remove Finder metadata that can cause issues

xattr -rd com.apple.FinderInfo "$APP"

# Re-seal the app bundle (editing broke the signature)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the signature

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## Verification

After installation, verify GPTK4 is active:

```bash

# Check the D3DMetal version in your patched app

ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# Launch the game and check the log for D3DMetal version

DEBUG=light ./scripts/launch-endfield.sh
```yaml

Look for log entries indicating D3DMetal 4.x is loaded.

---

## Configuration

### Set the Graphics Backend

Ensure your bottle is configured to use D3DMetal:

1. Open CrossOver
2. Select the **Arknights Endfield** bottle
3. Go to **Advanced Settings → Graphics**
4. Set **Graphics Backend** to **D3DMetal**
5. Enable **DLSS (MetalFX)** if desired
6. Enable **MSync** for better synchronization

Or use the script:

```bash

# Re-apply bottle settings with D3DMetal backend

BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

### Launch with DirectX 11

Even with GPTK4, you should launch the game in DirectX 11 mode:

```bash

# Using the launch script (recommended)

./scripts/launch-endfield.sh

# Or manually with the -force-d3d11 flag

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Performance Benefits

With GPTK4 installed on the D3DMetal backend:

| Metric | Without GPTK4 (D3DMetal 3.0) | With GPTK4 (D3DMetal 4) |
|---|---|---|
| **Frame Rate** | Good | **~120 FPS** (max settings) |
| **Memory Usage** | Higher | **~50% reduction** |
| **Shader Compilation** | Standard | Improved with Metal 4 |
| **HDR Support** | ❌ No | ✅ Yes |
| **Frame Generation** | ❌ No | ✅ MetalFX (if supported) |

> **Note:** These improvements are specific to the D3DMetal backend. If using DXMT, see [Performance](performance.md) for DXMT-specific optimizations.

---

## Troubleshooting

### GPTK4 Not Detected

If the patcher or script doesn't detect your mounted GPTK4 DMG:

1. Verify the DMG is mounted: `ls /Volumes/`
2. Check the path structure: the D3DMetal libraries should be at `<GPTK Volume>/redist/lib/external/`
3. Copy the `external` folder to a known location:
   ```bash
   cp -r "/Volumes/<GPTK Volume>/redist/lib/external" ~/Downloads/GPTK_4_external
   GPTK_DIR="~/Downloads/GPTK_4_external" ./scripts/swap-into-crossover.sh
```bash

### "Operation Not Permitted" Errors

If macOS refuses to modify the app:

1. Ensure you haven't launched the patched app yet (launching triggers App Management protection)
2. Use the scripted path instead of manual commands
3. If already launched, delete the app and re-run the swap script

### Black Screen After GPTK4 Installation

1. **Ensure you're using DirectX 11**: Launch with `-force-d3d11` or select "Launch with DirectX 11" in the Gryphline launcher
2. **Check the backend**: Verify the bottle is set to D3DMetal, not DXMT
3. **Revert to D3DMetal 3.0**:
   ```bash
   SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### Signature Verification Fails

If `codesign --verify` fails after manual installation:

```bash

# Remove quarantine attributes

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"

# Re-seal with entitlements preserved

codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"

# Verify again

codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```bash

---

## Reverting GPTK4

To revert to the stock D3DMetal 3.0:

```bash

# Rebuild the patched app without GPTK4

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

Or manually restore the backups:

```bash
cd "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib
```bash

---

## Related Documentation

- [Graphics & Performance](graphics-performance.md) — Full guide to graphics backends and optimization
- [Installation](installation.md) — Complete setup instructions
- [Troubleshooting](troubleshooting.md) — Common issues and solutions
- [Technical Architecture](technical.md) — Deep dive into the compatibility layer

---

## Legal Notes

- Apple's Game Porting Toolkit is **evaluation-only software** — download it yourself from Apple
- This project **does not bundle or redistribute** GPTK4 or any Apple software
- GPTK4 is only compatible with **macOS 27 (beta)** and newer
- On **macOS 26**, use the D3DMetal 3.0 bundled with CrossOver 26.3
