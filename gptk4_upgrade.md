# GPTK4 Upgrade Guide

> **Optional Advanced Upgrade** — Game Porting Toolkit 4 (GPTK4) upgrades CrossOver's bundled D3DMetal from **3.0 → 4.0**, enabling DirectX 12 → **Metal 4** translation, MetalFX frame generation, and HDR support. This is **not required** for Endfield to run — the game works well on the stock D3DMetal 3.0 that CrossOver 26.3 already bundles. Treat GPTK4 as an **optional, advanced** upgrade for users on **macOS 27 (beta)** who want the newest graphics pipeline.

---

## Quick Summary

| Aspect | Details |
|--------|---------|
| **What it upgrades** | CrossOver's `D3DMetal.framework` and `libd3dshared.dylib` (the DirectX→Metal translation layer) |
| **From → To** | D3DMetal **3.0** (GPTK 3.0) → **4.0** (GPTK 4) |
| **Key features** | DirectX 12 → Metal 4, MetalFX frame generation, HDR, improved shader compilation |
| **Required macOS** | **macOS 27 (beta)** + Metal 4 |
| **CrossOver version** | 26.3 (bundles D3DMetal 3.0) |
| **Architecture** | Apple Silicon only; Rosetta 2 required |
| **Redistribution** | **Never bundled** — you must download from Apple Developer yourself |
| **Impact on DXMT** | **None** — DXMT has its own D3D11→Metal implementation and does not load D3DMetal |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** If you use `CX_GRAPHICS_BACKEND=dxmt` (the recommended backend for Endfield), GPTK4 will not affect rendering at all. GPTK4 only upgrades the separate **D3DMetal** backend path.

---

## When Should You Install GPTK4?

### ✅ Install GPTK4 if:

- You are running **macOS 27 (beta)** on Apple Silicon
- You want to test the latest Metal 4 / DirectX 12 translation improvements
- You use the **D3DMetal backend** (`CX_GRAPHICS_BACKEND=d3dmetal`) and want MetalFX frame generation
- You're an advanced user comfortable with manual DMG mounting and bundle modification

### ❌ Skip GPTK4 if:

- You are on **macOS 26 (Sequoia)** or earlier — stay on the bundled **D3DMetal 3.0**
- You use **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) — GPTK4 doesn't affect this path
- You want a stable, tested configuration — the stock D3DMetal 3.0 is well-validated
- You don't need DirectX 12 translation (Endfield runs on DirectX 11 via `-force-d3d11`)

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended — Easiest)

The [FineWine Patcher.app](../patcher-app/README.md) can install GPTK4 automatically during the **Automated Setup…** workflow or as a standalone step.

1. **Download the GPTK4 DMG** from Apple Developer:
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Sign in with an Apple ID (free Apple Developer account works)
  - Search for **"Game Porting Toolkit"** in Downloads
  - Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
  - **Mount the `.dmg`** (appears under `/Volumes/…`)

2. **Run the Patcher**:
  - Open `FineWine Patcher.app`
  - Select your CrossOver 26.3 install on the main page
  - Click **Automated Setup…** (for fresh installs) or use the **GPTK4 / D3DMetal** optional step
  - The patcher detects the mounted DMG automatically (or you can point it at the `redist/lib/external` folder)
  - It replaces **only** `lib64/apple_gptk/external/` in the patched copy, preserves Apple's signatures, and re-seals the bundle

3. **Verify**:
  - The patched app is created at `/Applications/CrossOver_Endfield_Patch.app`
  - Launch it and verify the bottle uses `d3dmetal` backend

> The Patcher **never bundles or redistributes** GPTK4 — it only reads from the DMG you supply.

---

### Method 2: Automated Script (`swap-into-crossover.sh`)

If you prefer the command line or are building manually:

```bash

# 1. Mount the GPTK4 DMG first, then find its volume name:

ls /Volumes/

# Example output: "Evaluation environment for Windows games 4.0 beta 2"

# 2. Run the swap script pointing at the DMG's redist folder:

GPTK_DIR="/Volumes/Evaluation environment for Windows games 4.0 beta 2/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

**Tip**: Copy the DMG's `redist/lib/external` folder to `~/Downloads/GPTK_4/redist/lib/external` — the script uses this as its default `GPTK_DIR`, so future rebuilds work without the DMG mounted.

```bash

# After copying, you can just run:

./scripts/swap-into-crossover.sh

# (It will pick up ~/Downloads/GPTK_4/redist/lib/external automatically)

```bash

To **skip GPTK4** and revert to stock D3DMetal 3.0:
```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

---

### Method 3: Manual Installation (Advanced / Audit)

If you want to understand every step or audit the changes:

```bash

# 1. Define paths

GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# 2. Navigate to the D3DMetal payload location in the patched app

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# 3. Back up the stock D3DMetal 3.0 files

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# 4. Copy GPTK4's D3DMetal 4.0 files (preserves Apple's signatures)

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 5. Return and re-seal the bundle (editing the app broke its seal)

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# 6. Verify the signature

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> **Important**: The folder is `apple_gptk` (with a trailing **k**). Only the `redist/lib/external/` libraries are needed — **ignore** the DMG's Homebrew/Wine path (for standalone GPTK) and **don't copy** `redist/lib/wine/` DLLs. CrossOver has its own D3DMetal glue in `apple_gptk/wine/` with native `.so` halves; Apple's standalone-Wine DLLs are not interchangeable.

---

### Method 4: CXPatcher / Procyon (Alternative GUI Tools)

- **[CXPatcher](https://github.com/italomandara/CXPatcher)**: Drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point at your GPTK DMG
- **[Procyon](https://github.com/italomandara/Procyon)**: Successor to CXPatcher with GPTK4 support in pre-release

> **Note**: These tools patch **graphics only**. You still need this project's Wine-module swap for the anti-cheat fixes. Apply **both** to the same CrossOver copy (e.g., run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

---

## Verification

After installation, verify GPTK4 is active:

1. **Check the bundle contents**:
   ```bash
   ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# Should show D3DMetal.framework and libd3dshared.dylib from GPTK4 (newer timestamps)

```bash

2. **Launch the game with D3DMetal backend** and check logs:
  - Set bottle backend to `d3dmetal` (`CX_GRAPHICS_BACKEND=d3dmetal`)
  - Enable `D3DM_ENABLE_METALFX=1` for MetalFX upscaling
  - Run with debug logging: `DEBUG=light ./scripts/launch-endfield.sh`
  - Look for: `using d3dmetal as the graphics backend` and MetalFX initialization messages

3. **In-game**: The graphics settings should show **DLSS (MetalFX)** as an upscaling option when using D3DMetal backend.

---

## Caveats & Known Issues

| Issue | Details |
|-------|---------|
| **macOS 27 required** | GPTK4 is built for macOS 27 (beta) + Metal 4. On macOS 26, **stay on bundled D3DMetal 3.0**. |
| **CrossOver 26.3 + GPTK4 4.0b2** | Verified working on M4 / macOS 27.0 (2026-09-23). GPTK 4.0b1 was the original tested config. |
| **Keep backups** | The `-old` / `external.cxorig` backups let you revert instantly. `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock 3.0. |
| **App Management protection** | If macOS refuses to modify the app ("Operation not permitted"), use the **scripted path** (Method 2), which builds a fresh copy in a staging directory. |
| **Not for DXMT** | If you use `CX_GRAPHICS_BACKEND=dxmt` (recommended for Endfield), GPTK4 has **no effect** — DXMT uses its own D3D11→Metal translator. |
| **DLSS on D3DMetal** | With GPTK4, DLSS upscaling via MetalFX should work on the D3DMetal backend. Enable `D3DM_ENABLE_METALFX=1` in the bottle. |

---

## Reverting to Stock D3DMetal 3.0

If you encounter issues or want to go back:

### Via Script (Easiest)

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Rebuilds the patched app with CrossOver's original D3DMetal 3.0

```bash

### Manual Revert

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
rm -rf D3DMetal.framework libd3dshared.dylib
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib
cd - >/dev/null
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "reverted to stock D3DMetal 3.0"
```bash

---

## Performance Expectations

| Configuration | Expected Behavior |
|---------------|-------------------|
| **D3DMetal 3.0 (stock) + DX11** | Baseline — works well on M4 Pro (120 FPS max settings) |
| **D3DMetal 4.0 (GPTK4) + DX11** | Similar FPS; potential improvements in frame pacing, shader compilation, memory management |
| **D3DMetal 4.0 (GPTK4) + DX12** | **Not recommended for Endfield** — game's DX12 path fails under CrossOver (`vkd3d` can't compile DXIL shaders → white screen) |
| **DXMT (any GPTK version)** | **Unaffected** — DXMT doesn't load D3DMetal |

> [!NOTE]
> The performance gains documented in this project (120 FPS, 50% RAM reduction) were achieved with **DXMT + `-force-d3d11`** on stock D3DMetal 3.0. GPTK4 is not required for those results.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` — it re-seals the bundle. If you edited manually, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **GPTK4 not detected** | Ensure you mounted the correct DMG ("Evaluation environment for Windows games 4.x", not the main GPTK DMG). Check `ls /Volumes/` for the exact volume name. |
| **Game crashes on launch** | Revert to stock D3DMetal 3.0 (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`) and verify the game works. GPTK4 on macOS 26 is unsupported. |
| **DLSS still not working on D3DMetal** | Ensure `D3DM_ENABLE_METALFX=1` is set in the bottle (`cxbottle.conf` or via `create-bottle.sh`). GPTK4 enables the capability but the toggle must be on. |
| **MetalFX frame generation causes issues** | Disable frame generation in-game; use DLSS upscaling only. Frame generation support varies by title. |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Installation Guide](installation.md) | Full setup including bottle creation and game installation |
| [Graphics & Performance](graphics-performance.md) | Backend comparison, DXMT vs D3DMetal, upscaling options |
| [Technical Architecture](technical.md) | Deep dive on graphics translation pipeline |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained optimization |
| [Troubleshooting](troubleshooting.md) | Common issues and fixes |
| [Patcher App README](../patcher-app/README.md) | GUI patcher usage and licensing |

---

## Summary Checklist

- [ ] Running **macOS 27 (beta)** on Apple Silicon
- [ ] Have **CrossOver 26.3** licensed and installed
- [ ] Downloaded **"Evaluation environment for Windows games 4.x"** DMG from Apple Developer
- [ ] Mounted the DMG (verify with `ls /Volumes/
