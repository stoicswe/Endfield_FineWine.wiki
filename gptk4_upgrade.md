# GPTK4 Upgrade Guide

> **⚠️ GPTK4 (Game Porting Toolkit v4) is highly recommended** for optimal performance. The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB vs ~16 GB) were achieved with the GPTK4 patch installed. Without GPTK4, you may experience shader translation stalls, lower framerates, and increased memory pressure.

> **⚠️ macOS Version Dependency:** GPTK4 requires **macOS 27 (beta)** + Metal 4. On **macOS 26**, CrossOver ships **D3DMetal 3.0** (matched to GPTK 3.0) — no action needed. Upgrading to GPTK4 on macOS 26 is possible but may require reverting if stability issues arise.

> **⚠️ Not Bundled:** This project does **not** bundle or redistribute GPTK4. You must download it yourself from Apple's developer site. The patcher only reads it from the copy you supply.

> **⚠️ DLSS Warning:** Do **not** enable NVIDIA DLSS in-game when using DXMT — it causes a complete black screen. Use **TAAU** or **AMD FSR3** for upscaling even with GPTK4.

---

## 1. Why Upgrade to GPTK4?

| Feature | D3DMetal 3.0 (CrossOver 26 bundled) | D3DMetal 4.0 (GPTK4) |
|---|---|---|
| **DirectX Version** | DX11 → Metal 3 | DX12 → Metal 4 |
| **Frame Generation** | Not available | MetalFX frame generation |
| **HDR Support** | Limited | Full HDR support |
| **Performance** | ~120 FPS max settings (M4 Pro, 24 GB) | Similar FPS, but with frame-generation headroom |
| **RAM Usage** | ~8–12 GB (with GPTK4 patch) | Similar, but GPTK4 may reduce shader stalls |
| **Compatibility** | Works on macOS 26 & 27 | macOS 27 only |

> **Key Takeaway:** GPTK4 upgrades the bundled D3DMetal from version 3.0 → 4.0, enabling DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR. On the tested M4 Pro / macOS 27.0, Endfield runs at ~120 FPS max settings with DX11 + `-force-d3d11` regardless, but GPTK4 provides the newest Metal pipeline and future-proofing.

---

## 2. System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| **macOS** | 26.5 (D3DMetal 3.0) | 27.0 (D3DMetal 4.0 / GPTK4) |
| **Hardware** | Apple Silicon (M-series) | M4 Pro / M4 Max (24 GB+) for full GPTK4 benefits |
| **CrossOver** | 26.3 (licensed) | 26.3 or 27-Preview |
| **Game** | Licensed Arknights: Endfield | Licensed Arknights: Endfield |
| **GPTK4 DMG** | N/A (read-only from user-supplied DMG) | Downloaded from Apple Developer site |

> **Important:** GPTK4 is **evaluation-only software**. You must have an Apple ID (free Developer account historically sufficient) to download it from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).

---

## 3. Downloading GPTK4

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Sign in with your Apple ID.
3. Find **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
4. Download the `.dmg` file. It will mount as a volume under `/Volumes/...`.

> **Alternative:** If you already have the DMG from a previous download, locate it in `/Volumes/` or `~/Downloads/`.

---

## 4. Installation Methods

### 4.1 Scripted Installation (Recommended)

The `swap-into-crossover.sh` script can install GPTK4's D3DMetal libraries into your patched CrossOver copy if you point it at the mounted DMG's `redist/lib/external` folder.

```bash

# After mounting the GPTK4 DMG, get its volume name

ls /Volumes/

# Example: if the volume is named "GPTK4_Eval"

GPTK_DIR="/Volumes/GPTK4_Eval/redist/lib/external"

# Run the swap script with GPTK4 pointed at

MOD_CHAIN=1 GPTK_DIR="$GPTK_DIR" ./scripts/swap-into-crossover.sh
```bash

> **What this does:** Copies `D3DMetal.framework` and `libd3dshared.dylib` from the GPTK4 DMG into `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/`, re-signs the bundle, and verifies it.

> **Alternative path:** Copy the folder to `~/Downloads/GPTK_4/redist/lib/external` and run the script without `GPTK_DIR` — the script defaults to that location.

### 4.2 Manual Installation

If you prefer manual control or the script doesn't work with your setup:

```bash

# 1. Mount GPTK4 DMG and identify the volume

# 2. Navigate to the external D3DMetal libraries

GPTK_VOL="/Volumes/<GPTK4 volume name>"

# 3. Copy to the patched CrossOver app (keep backups)

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Move originals aside as backups

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib libd3dshared.dylib-old

# Copy new libraries from GPTK4 DMG

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 4. Re-sign the bundle (critical — without this, macOS flags the app as damaged)

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **If macOS blocks modification** ("Operation not permitted" — App Management protects launched apps), use the scripted path instead, which builds a fresh copy.

> **Preferred approach:** Use the scripted method first (`GPTK_DIR=... ./scripts/swap-into-crossover.sh`), as it handles re-signing and verification automatically.

---

## 5. Verifying the Installation

After installing GPTK4, verify the patched app:

```bash

# Check that D3DMetal 4.0 is present

ls -la "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# Verify the app signature

codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"

# Check the graphics backend is active

# Launch the game and check logs, or inspect cxbottle.conf

grep "CX_GRAPHICS_BACKEND" "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

Expected output after GPTK4 install:
```bash
"CX_GRAPHICS_BACKEND" = "d3dmetal"
```text

And the `external/` directory should contain the GPTK4 libraries (not the CrossOver 3.0 defaults).

---

## 6. Performance Expectations with GPTK4

| Metric | Without GPTK4 (D3DMetal 3.0) | With GPTK4 (D3DMetal 4.0) |
|---|---|---|
| **Max Settings FPS** | ~120 FPS (M4 Pro, 24 GB) | ~120 FPS (same, but with frame-generation headroom) |
| **RAM Usage** | ~8–12 GB | ~8–12 GB (similar, but fewer shader stalls) |
| **Thermal Behavior** | ~90 °C sustained | Similar, but frame generation may reduce CPU load |
| **Upscaling** | TAAU or FSR3 only | TAAU or FSR3 only (DLSS still black-screened) |
| **HDR** | Not supported | Supported (if monitor + game support it) |

> **Note:** The FPS target remains ~120 FPS on max settings because the game is CPU/Rosetta-bound, not GPU-bound. GPTK4's primary benefit is reducing shader translation bottlenecks and enabling future Metal 4 features, not necessarily increasing FPS beyond what the hardware can sustain.

---

## 7. Reverting to D3DMetal 3.0

If you experience instability after GPTK4 installation:

```bash

# Restore the original libraries from backups

APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Restore from -old backups

mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib

# Re-seal the bundle

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "reverted to D3DMetal 3.0"
```bash

> **Alternative:** Use `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` to rebuild the patched app without GPTK4.

---

## 8. Troubleshooting

### 8.1 "CrossOver_Endfield_Patch is damaged and can't be opened"

This usually means the code signature is broken or missing after GPTK4 installation.

**Fix:**
```bash

# Remove quarantine xattr (if present)

xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"

# Re-seal the bundle ad-hoc

codesign --force --sign - --preserve-metadata=entitlements "/Applications/CrossOver_Endfield_Patch.app"

# Verify before first launch

codesign --verify --deep --strict "/Applications/CrossOver_Endfield_Patch.app"
```text

### 8.2 Black screen after launching with GPTK4

- **Cause:** Game defaults to Vulkan/DX12; GPTK4 only helps DX11/DX12 → Metal 4 path.
- **Fix:** Ensure you're launching with `-force-d3d11` (via the Gryphline launcher's "Launch with DirectX 11" dropdown, or `GFXARGS=-force-d3d11`).

### 8.3 Game update resets renderer

Game updates can reset the in-game renderer back to Vulkan/DX12, causing a white screen.

**Fix:** Re-select "Launch with DirectX 11" in the Gryphline launcher, or launch with `-force-d3d11` flag.

### 8.4 GPTK4 not appearing after install

Verify the DMG was mounted correctly and the `redist/lib/external` folder was copied. Check the app signature verification passes.

---

## 9. Related Documentation

| Document | Topic |
|---|---|
| [graphics-performance.md](graphics-performance.md) | Full graphics backend comparison, GPTK4 details, performance numbers |
| [installation.md](installation.md) | Full build, deploy, and launch instructions |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac performance data |
| [project-information/06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | Technical architecture of graphics pipelines |
| [project-information/13-working-solution.md](project-information/13-working-solution.md) | The complete working solution including GPTK4 integration |

---

## 10. Frequently Asked Questions

### Q: Do I need GPTK4 to run Endfield?

**A:** No. Endfield runs on D3DMetal 3.0 (bundled with CrossOver 26) without GPTK4. However, GPTK4 is **highly recommended** for the documented 120 FPS benchmark and to avoid shader translation stalls.

### Q: Can I install GPTK4 on macOS 26?

**A:** Technically yes, but it's not recommended. GPTK4 requires macOS 27 + Metal 4. On macOS 26, CrossOver ships D3DMetal 3.0, and forcing GPTK4 may cause instability. Stay on D3DMetal 3.0 if on macOS 26.

### Q: Does
