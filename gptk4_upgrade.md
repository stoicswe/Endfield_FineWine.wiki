# GPTK4 Upgrade Guide

## Overview

Apple's **Game Porting Toolkit 4 (GPTK4)** provides the **D3DMetal 4** runtime, which translates DirectX 12 directly to Metal 4 and offers significant performance improvements over the D3DMetal 3.0 that ships with CrossOver 26.3. For *Arknights: Endfield* running on an Apple Silicon Mac, installing GPTK4 can raise frame rates and reduce memory usage, especially when using the **DXMT** graphics backend.

> **Note:** GPTK4 is **optional**. The DXMT backend (with `-force-d3d11`) does **not** depend on D3DMetal or GPTK4 — it has its own D3D11→Metal implementation. GPTK4 only upgrades the separate **D3DMetal** backend, which is used when the bottle's graphics backend is set to `d3dmetal`.

---

## When to Install GPTK4

| Scenario | Recommendation |
|----------|----------------|
| You want the highest possible frame rates on D3DMetal | ✅ Install GPTK4 |
| You are using DXMT (`CX_GRAPHICS_BACKEND=dxmt`) | ❌ Not required; GPTK4 does not affect DXMT |
| You are on macOS 26 (Tahoe) or earlier | ❌ Stay with the bundled D3DMetal 3.0; GPTK4 requires macOS 27 |
| You want to experiment with Metal 4 features (HDR, frame generation) | ✅ Install GPTK4 |

> **Prerequisites:**
> - Apple Silicon Mac (M-series)
> - macOS **27.0** (Sequoia) or newer
> - CrossOver **26.3** (licensed)
> - The patched CrossOver app built by this project (`CrossOver_Endfield_Patch.app`)

---

## Downloading GPTK4

GPTK4 is **evaluation-only software** from Apple. You must download it yourself; it is **not** bundled or redistributed by this project.

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Sign in with an Apple ID (a free Apple Developer account is sufficient).
3. In the Downloads list, find **"Evaluation environment for Windows games 4.x"** (the DMG contains the D3DMetal redistributable in `redist/lib/external/`).
4. Mount the DMG. Note the volume name (e.g., `/Volumes/GPTK_4`).

---

## Installation Methods

### Method 1: FineWine Patcher.app (Easiest)

If you are using the **FineWine Patcher.app** GUI:

1. Mount the GPTK4 DMG.
2. In the patcher, select the optional **GPTK4 / D3DMetal** step.
3. Point the patcher at the mounted DMG's `redist/lib/external` folder.
4. The patcher will install GPTK4 into the copy it creates, replacing only the D3DMetal libraries. It is never bundled or redistributed.

### Method 2: Using the Swap Script (Recommended for Script Users)

The `swap-into-crossover.sh` script can rebuild the patched app with GPTK4 integrated. Point it at the DMG's `redist/lib/external` folder:

```bash

# While the DMG is mounted

GPTK_DIR="/Volumes/<GPTK4 volume name>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Or copy the folder to ~/Downloads/GPTK_4/redist/lib/external and use the default

./scripts/swap-into-crossover.sh
```html

The script will:
- Copy `/Applications/CrossOver.app` to a staging folder.
- Swap in the patched Wine modules (anti-cheat fixes).
- Replace the D3DMetal libraries with GPTK4's versions.
- Re-seal the bundle with an ad-hoc signature.
- Move it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Method 3: Manual Installation

If you prefer to do it by hand (e.g., to audit the process):

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Replace the two D3DMetal libraries (keep the -old backups)

GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 3. Re-seal the outer bundle ad-hoc (editing the app broke its seal)

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> **Important:** Only the `redist/lib/external/` libraries are needed. Do **not** copy the DMG's `redist/lib/wine/` DLLs — CrossOver has its own D3DMetal glue in `apple_gptk/wine/` with native `.so` halves, and Apple's standalone-Wine DLLs are not interchangeable.

---

## Verifying the Installation

After installing GPTK4, launch the game and check the log for the backend line:

```bash

# In the bottle, launch Endfield.exe with DirectX 11

DEBUG=light ./scripts/launch-endfield.sh
```bash

Look for a line like:

```bash
set_graphics_backend using d3dmetal as the graphics backend
```bash

The D3DMetal version should now be **4.0b2** (or newer). You can also verify the framework version:

```bash
otool -L /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal

# Should show @rpath/libD3DMetal.dylib (version 4.x)

```bash

---

## Performance Expectations

With GPTK4 installed and the game running in **DirectX 11** mode (`-force-d3d11`):

| Metric | Without GPTK4 (D3DMetal 3.0) | With GPTK4 (D3DMetal 4.0b2) |
|--------|------------------------------|------------------------------|
| Max Settings FPS (M4 Pro) | ~60-90 FPS | **~120 FPS** |
| RAM Usage | ~16 GB | **~8-12 GB** |
| Shader Compilation | Slower | Faster (Metal 4 improvements) |

> **Note:** These numbers are from an M4 Pro / 24 GB / macOS 27.0 test machine. Results may vary on other configurations.

---

## Caveats & Known Issues

### macOS Version Requirement

GPTK4 is **macOS 27-era software**. On macOS 26, stay with the bundled D3DMetal 3.0 — it is the matched version for CrossOver 26.3.

### D3DMetal vs. DXMT

- GPTK4 only upgrades the **D3DMetal** backend. It does **not** affect DXMT rendering.
- If you are using DXMT (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 provides no benefit.

### DLSS on DXMT

DLSS upscaling on DXMT depends on the installed DXMT build. CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

### Reverting GPTK4

To rebuild the patched app with the stock D3DMetal 3.0:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

Keep the `-old` / `external.cxorig` backups if you want to manually revert.

### CXPatcher / Procyon

If you prefer a GUI tool, [CXPatcher](https://github.com/italomandara/CXPatcher) (or its successor [Procyon](https://github.com/italomandara/Procyon)) can drop a GPTK DMG's D3DMetal into a CrossOver copy automatically. These tools patch **graphics only** — you still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| **"CrossOver_Endfield_Patch is damaged"** after GPTK4 install | Bundle seal broken | Re-run `swap-into-crossover.sh` or manually re-seal with `codesign --force --sign - --preserve-metadata=entitlements` |
| **White/blank screen** after GPTK4 install | Game reset to Vulkan/DX12 | Force DirectX 11: use the launcher's "Launch with DirectX 11" or `-force-d3d11` |
| **Error 1114 (unityplayer.dll)** | Overwriting D3D DLLs incorrectly | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; GPTK4 only replaces the D3DMetal framework, not the Wine D3D DLLs |
| **No performance improvement** | DXMT backend active | Switch bottle to D3DMetal: `CX_GRAPHICS_BACKEND=d3dmetal` |
| **macOS refuses to modify app** ("Operation not permitted") | App Management protection | Use the scripted path, which builds a fresh copy |

---

## See Also

- **[installation.md](installation.md)** — Full build, deploy, and bottle setup instructions.
- **[graphics-performance.md](graphics-performance.md)** — Graphics backends, DXMT vs. D3DMetal, and the experimental Vulkan renderer.
- **[technical.md](technical.md)** — Deep dive into the graphics translation pipeline and DLSS under DXMT.
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes.
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Mac measurements.

---

> **Disclaimer:** Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it. This project cannot bundle it. The steps above assume you have a licensed copy of CrossOver and a licensed copy of *Arknights: Endfield*.
