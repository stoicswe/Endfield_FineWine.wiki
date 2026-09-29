# GPTK4 Upgrade Guide

> **What this is:** Upgrade your patched CrossOver installation from the bundled **D3DMetal 3.0** (GPTK 3.0) to **GPTK4 / D3DMetal 4** for DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support.
>
> **Important:** GPTK4 is **evaluation-only software** from Apple. You must download it yourself; this repo cannot bundle or redistribute it. The FineWine Patcher.app can perform this upgrade automatically if you mount the GPTK4 DMG first.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | **27 (Sequoia) or newer** — GPTK4 requires Metal 4. On macOS 26, stay on the bundled D3DMetal 3.0. |
| **CrossOver** | **26.3** (the patched modules must match the build's Wine 11.0 ABI) |
| **Patched App** | `CrossOver_Endfield_Patch.app` already built and deployed |
| **Disk Space** | ~5 GB for GPTK4 redistributable |
| **Apple ID** | Free Apple Developer account historically sufficient for download |

> ⚠️ **Rosetta 2 required** — the patched Wine is x86_64. Ensure `softwareupdate --install-rosetta --agree-to-license` is run.

---

## Download GPTK4

1. Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Click **Downloads** (or search "Game Porting Toolkit" in the Apple Developer download portal)
3. Locate **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
4. Download and mount the `.dmg`
5. Note the mount point (e.g. `/Volumes/Game Porting Toolkit 4.0`)

The DMG contains the D3DMetal redistributable in `redist/lib/external/`.

---

## Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

If you have the [FineWine Patcher.app](../patcher-app/README.md):

1. Mount the GPTK4 DMG
2. Launch **FineWine Patcher.app**
3. Select your CrossOver copy
4. Enable the **GPTK4 / D3DMetal** optional step
5. The patcher will:
  - Copy the patched modules into a fresh CrossOver copy
  - Replace `lib64/apple_gpt/external/` with the GPTK4 files from the DMG
  - Re-seal the bundle with an ad-hoc signature
  - Verify the signature before moving into place

> The patcher **never bundles or redistributes** GPTK4 — it only reads from the DMG you supply.

### Method 2: Scripted Upgrade (`swap-into-crossover.sh`)

If you built the patched Wine manually:

```bash

# 1. Mount the GPTK4 DMG and note the volume name

ls /Volumes/

# 2. Point GPTK_DIR at the redistributable and re-run the swap

GPTK_DIR="/Volumes/Game Porting Toolkit 4.0/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```text

What the script does:
- Copies `/Applications/CrossOver.app` to a staging folder
- Swaps in the 3 patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Replaces `lib64/apple_gpt/external/` with the GPTK4 files
- Re-seals the bundle ad-hoc
- Verifies the signature
- Moves the result to `/Applications/CrossOver_Endfield_Patch.app`

### Method 3: Manual Installation

For full control or if using CXPatcher/Procyon for the graphics layer:

```bash

# Mount GPTK4 DMG first, then:

GPTK_VOL="/Volumes/Game Porting Toolkit 4.0"
APP="/Applications/CrossOver_Endfield_Patch.app"

# Backup existing D3DMetal files

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4 files

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null

# Re-seal the bundle (editing broke the signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> **Important:** Only replace the `redist/lib/external/` libraries. Do **not** copy the DMG's `redist/lib/wine/` DLLs — CrossOver has its own D3DMetal glue in `apple_gpt/wine/` with native `.so` halves, and Apple's standalone-Wine DLLs are not interchangeable with it.

---

## Verification

After installation, confirm GPTK4 is active:

```bash

# Check the framework version

/usr/bin/defaults read "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external/D3DMetal.framework/Resources/Info" CFBundleShortVersionString
```bash

Expected output: **4.0b2** (or the version you installed).

In the game:
- Launch via **CrossOver_Endfield_Patch.app** (not stock CrossOver)
- Select **Arknights Endfield** bottle
- Use **"Launch with DirectX 11"** from the launcher dropdown (DX11 mode works with D3DMetal 3.0 and 4.0)
- For full GPTK4 benefit, force **DirectX 12** in the game's graphics settings — this routes through D3DMetal 4 → Metal 4

---

## Troubleshooting

### "Operation not permitted" when replacing files

macOS App Management protects apps that have been launched. Use the scripted path (`GPTK_DIR=... ./scripts/swap-into-crossover.sh`) which builds a fresh copy, or reboot and try again before launching any CrossOver app.

### D3DMetal version mismatch

If the game reports the wrong D3DMetal version:
```bash

# Rebuild without GPTK to fall back to stock 3.0

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### CXPatcher / Procyon users

These tools patch **graphics only**. You still need this project's Wine-module swap for the anti-cheat fixes. Apply **both** to the same CrossOver copy:
1. Run `swap-into-crossover.sh` first (anti-cheat modules)
2. Then run CXPatcher/Procyon for the GPTK4 graphics layer
  - Or use the `GPTK_DIR` method above to do it in one step

### macOS 26 (Sonoma) users

GPTK4 requires macOS 27. On macOS 26, CrossOver's bundled **D3DMetal 3.0** is the matched version. Do **not** install GPTK4 on macOS 26 — it will fail or behave unpredictably.

### Reverting

To return to the bundled D3DMetal 3.0:
```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash
Or manually restore the backups:
```bash
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

---

## Performance Expectations

| Feature | D3DMetal 3.0 (bundled) | D3DMetal 4 (GPTK4) |
|---|---|---|
| DirectX 11 → Metal | ✅ Metal 3 | ✅ Metal 3 (fallback) |
| DirectX 12 → Metal | ❌ Not supported | ✅ **Metal 4** |
| MetalFX Frame Generation | ❌ | ✅ (spoofed as NVIDIA DLSS) |
| HDR | ❌ | ✅ |
| CPU overhead | Moderate | Higher for D3D12 pipelines |

> **Note on CPU overhead:** D3DMetal's GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines. On an M4 Pro at Medium settings, expect similar CPU-bound performance as D3DMetal 3.0. The GPU is not the bottleneck — Rosetta 2 translation overhead and Unity's single-threaded render dispatch are.

---

## Related Documentation

- **[Installation & Setup](installation.md)** — Full build and deployment instructions
- **[Graphics & Performance](graphics-performance.md)** — Backend selection, D3DMetal vs DXMT vs DXVK, Vulkan renderer
- **[Troubleshooting](troubleshooting.md)** — White screen fixes, error 1114, damaged bundle recovery
- **[Technical Architecture](technical.md)** — Deep dive into the module swap and RPATH mechanics
- **[FineWine Patcher.app](../patcher-app/README.md)** — GUI alternative for module swapping and GPTK4 integration

---

## License & Ethics

- GPTK4 is Apple's evaluation software — **do not redistribute** the DMG or its contents
- This project's scripts and documentation are [MIT](../../LICENSE)
- The patched Wine modules remain **LGPL-2.1-or-later**
- Running Endfield in an unsupported configuration may violate its Terms of Service — that risk is yours
