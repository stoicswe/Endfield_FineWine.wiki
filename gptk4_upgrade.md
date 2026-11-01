# GPTK4 Upgrade Guide

## Overview

Apple's **Game Porting Toolkit 4 (GPTK4)** provides a major upgrade to the D3DMetal graphics backend used by CrossOver on Apple Silicon Macs. While CrossOver 26.3 bundles **D3DMetal 3.0** by default, installing GPTK4 upgrades this to **D3DMetal 4**, bringing:

- **DirectX 12 → Metal 4** translation (Apple's newest graphics API)
- **MetalFX frame generation** support
- **HDR** output support
- Improved shader compilation and resource management
- Better performance for modern game rendering pipelines

> **Note:** GPTK4 is **optional** when using the DXMT graphics backend (`CX_GRAPHICS_BACKEND=dxmt`), as DXMT has its own independent D3D11→Metal implementation and does not load D3DMetal. GPTK4 only affects the separate D3DMetal backend path.

---

## When Should You Install GPTK4?

| Scenario | Recommendation |
|---|---|
| Using **D3DMetal** backend (`CX_GRAPHICS_BACKEND=d3dmetal`) | ✅ **Highly recommended** — significant performance gains |
| Using **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`) | ⚠️ Optional — GPTK4 does not affect DXMT rendering |
| Using **DXVK** backend | ❌ Not applicable — DXVK uses Vulkan→MoltenVK, not D3DMetal |
| macOS 26 (Sequoia) or earlier | ❌ Stay on bundled D3DMetal 3.0 — GPTK4 requires macOS 27+ |
| macOS 27 (beta) or newer | ✅ GPTK4 is designed for this version |

---

## Prerequisites

Before upgrading to GPTK4, ensure you have:

| Requirement | Details |
|---|---|
| **macOS** | 27.0 or newer (GPTK4 is macOS 27-era software) |
| **CrossOver** | 26.3 (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Patched CrossOver** | Built via `scripts/swap-into-crossover.sh` or the FineWine Patcher.app |
| **Apple Developer Account** | Free Apple Developer account is sufficient to download GPTK |
| **Disk Space** | ~500 MB for the GPTK DMG |

---

## Method 1: Using the FineWine Patcher.app (Recommended)

The FineWine Patcher.app can handle the entire GPTK4 installation process automatically.

### Step 1: Download GPTK4 from Apple

1. Navigate to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Sign in with your Apple Developer account
3. In the Downloads list, search for **"Game Porting Toolkit"**
4. Download **"Evaluation environment for Windows games 4.x"** (the DMG contains the D3DMetal redistributable in `redist/lib/external/`)
5. Mount the `.dmg` (it appears under `/Volumes/…`)

> GPTK4 is **evaluation-only software** — you must download it yourself from Apple. It is never bundled or redistributed by this project.

### Step 2: Run the Patcher's Automated Setup

1. Open the **FineWine Patcher.app**
2. Select **Automated Setup…** from the main page
3. When prompted, mount the GPTK4 DMG (the patcher detects it automatically)
4. The patcher will:
  - Create a patched copy of CrossOver
  - Install GPTK4's D3DMetal into the patched copy (only `lib64/apple_gptk/external/` is replaced)
  - Create the game bottle with optimal settings
  - Start the Gryphline installer

The patcher reads the DMG you supply — it is never bundled or redistributed.

---

## Method 2: Scripted Installation

If you prefer the shell script workflow, use `scripts/swap-into-crossover.sh` with the `GPTK_DIR` environment variable.

### Step 1: Download and Mount GPTK4

Follow the same download steps as Method 1. After mounting, note the volume name:

```bash
ls /Volumes/

# Example output: "Evaluation environment for Windows games 4.0 beta 2"

```bash

### Step 2: Point the Swap Script at GPTK4

```bash

# Option A: Use the mounted DMG directly

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Option B: Copy the folder first (recommended — no DMG dependency)

# Copy the folder to ~/Downloads/GPTK_4/redist/lib/external

cp -r "/Volumes/<mounted GPTK volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external

# Then the script uses the default GPTK_DIR automatically

./scripts/swap-into-crossover.sh
```html

The script will:
1. Copy `/Applications/CrossOver.app` into a staging folder
2. Swap in the patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
3. Replace D3DMetal libraries with GPTK4's versions (keeping `-old` backups)
4. Re-seal the bundle with an ad-hoc signature
5. Verify the bundle before moving it into place

### Step 3: Verify the Installation

After the swap completes, verify GPTK4 is installed:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Check D3DMetal framework version

strings D3DMetal.framework/D3DMetal | grep -i "version\|4\."
```bash

---

## Method 3: Manual Installation

If you prefer full control over the process, follow these steps manually.

### Step 1: Prepare the GPTK4 Files

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
```bash

### Step 2: Replace D3DMetal Libraries

```bash
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move existing D3DMetal libraries aside as backups

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's D3DMetal redistributable

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
```bash

### Step 3: Re-seal the Bundle

After modifying the app, you must re-seal it or macOS will flag it as damaged:

```bash
cd - >/dev/null

# Remove quarantine and Finder info attributes

xattr -rd com.apple.FinderInfo "$APP"

# Re-sign the bundle ad-hoc (preserves CodeWeavers' entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the signature

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> **Important:** If macOS refuses to modify the app ("Operation not permitted"), App Management protects apps that have been launched. Use the scripted path (Method 2) which builds a fresh copy instead.

### Step 4: What NOT to Copy

The GPTK DMG contains more than just the D3DMetal libraries. Only copy from `redist/lib/external/`:

| Folder | Purpose | Copy it? |
|---|---|---|
| `redist/lib/external/` | D3DMetal redistributable libraries | ✅ **Yes** |
| `redist/lib/wine/` | Standalone Wine DLLs | ❌ No — CrossOver has its own D3DMetal glue |
| Homebrew/Wine paths | Standalone GPTK environment | ❌ No — for standalone use only |

---

## Method 4: CXPatcher / Procyon

If you use [CXPatcher](https://github.com/italomandara/CXPatcher) or its successor [Procyon](https://github.com/italomandara/Procyon), these tools can automatically integrate GPTK4's D3DMetal into a CrossOver copy.

### Using Procyon (Recommended for GPTK4)

1. Download Procyon's pre-release version (GPTK4 support has moved to Procyon)
2. Drag your CrossOver app into Procyon
3. Keep **"Integrate D3DMetal (GPTK)"** enabled
4. Point it at your GPTK4 DMG
5. Procyon applies the D3DMetal upgrade automatically

### Important: Apply Both Patches

CXPatcher/Procyon patch **graphics only**. You still need this project's Wine-module swap for the anti-cheat fixes. Apply **both** to the same CrossOver copy:

```bash

# First: apply CXPatcher/Procyon graphics patch

# (drag CrossOver into Procyon, point at GPTK4 DMG)

# Then: apply FineWine's anti-cheat module swap

./scripts/swap-into-crossover.sh
```text

---

## Verifying GPTK4 is Working

After installation, verify GPTK4 is active:

### Check the D3DMetal Version

```bash

# In the patched app

strings /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal | grep -i "4\."

# Or check at runtime

CX_LOG=1 ./scripts/launch-endfield.sh 2>&1 | grep -i "d3dmetal\|gptk\|metal"
```html

### Check the Game's Graphics Backend

In CrossOver, navigate to your **Arknights Endfield** bottle → **Advanced Settings → Graphics** and confirm:

| Setting | Expected Value |
|---|---|
| Graphics Backend | `D3DMetal` |
| DLSS (MetalFX) | Enabled |
| MSync | Enabled |

---

## Performance Expectations with GPTK4

Based on testing with an **M4 Pro (24 GB, macOS 27.0)**:

| Metric | Without GPTK4 (D3DMetal 3.0) | With GPTK4 (D3DMetal 4) |
|---|---|---|
| Max Settings FPS | ~60 FPS | **~120 FPS** |
| RAM Usage | ~16 GB | **~8–12 GB** |
| Shader Compilation | Standard | Improved (Metal 4) |
| MetalFX/DLSS | Via MetalFX 3 | Via MetalFX 4 (frame generation) |

> GPTK4 provides the most significant performance gains when used with the **D3DMetal backend** and **DirectX 11** rendering (`-force-d3d11`).

---

## Caveats and Known Issues

### macOS Version Compatibility

| macOS Version | GPTK4 Support |
|---|---|
| macOS 26 (Sequoia) | ❌ Stay on bundled D3DMetal 3.0 |
| macOS 27 (beta) | ✅ GPTK4 is designed for this version |
| macOS 27.0+ | ✅ Verified working (2026-09-23) |

### CrossOver Version Compatibility

- **CrossOver 26.3 + GPTK4 (D3DMetal 4.0b2):** Verified working on M4 / macOS 27.0
- **CrossOver 27 / Procyon:** May provide a smoother experience — consider this path if you encounter issues

### GPTK4 Does NOT Affect DXMT

> **GPTK4 upgrades the separate D3DMetal backend.** It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour. If you are using `CX_GRAPHICS_BACKEND=dxmt`, GPTK4 has no effect on rendering.

### Reverting GPTK4

If you need to revert to the stock D3DMetal 3.0:

```bash

# Rebuild without GPTK4

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

Or manually restore the backups:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Restore D3DMetal 3.0 backups

rm -rf D3DMetal.framework libd3dshared.dylib
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib

# Re-seal

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

---

## Troubleshooting

### "Operation not permitted" when modifying the app

This is caused by App Management protecting apps that have been launched. Solutions:

1. **Use the scripted path** — `swap-into-crossover.sh` builds a fresh copy in a staging folder
2. **Quit CrossOver completely** before modifying
3. **Never launch the patched app before it verifies** — a failed first launch leaves it tagged and read-only

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The bundle's signature seal is broken. Re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### GPTK4 Installed But No Performance Improvement

1. Verify you are using the **D3DMetal** backend, not DXMT
2. Verify the game is running in **DirectX 11** mode (`-force-d3d11`)
3. Check that the bottle's `CX_GRAPHICS_BACKEND` is set to `d3dmetal`
4. Confirm macOS is 27.0 or newer

### White Screen After GPTK4 Installation

A game update may have reset the renderer to DirectX 12. Fix:

1. Open the Gryphline launcher
2. Use the dropdown next to **Start** → select **"Launch with DirectX 11"**
3. Or launch with `-force-d3d11`

See [troubleshooting.md](troubleshooting.md) for more common failures.

---

## Related Documentation

| Document | Topic |
|---|---|
| [graphics-performance.md](graphics-performance.md) | Graphics backends, D3DMetal vs DXMT, GPTK4 overview |
| [installation.md](installation.md) | Full installation and setup guide |
| [technical.md](technical.md) | Technical architecture and under-the-hood details |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac performance |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |

---

## References

- Apple Game Porting Toolkit: [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- GPTK4 coverage: [AppleInsider](https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders/)
- CXPatcher: [github.com/italomandara/CXPatcher](https://github.com/italomandara/CXPatcher)
- Procyon: [github.com/italomandara/Procyon](https://github.com/italomandara/Procyon)
- CrossOver 26 Advanced Settings: [support.codeweavers.com](https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26)
