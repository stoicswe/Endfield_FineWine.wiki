# GPTK4 Upgrade Guide

> **Section:** User Guide · **Applies to:** FineWine Patcher (patched CrossOver) · **Status:** Optional, advanced upgrade

Upgrading to Apple's **Game Porting Toolkit 4 (GPTK4)** replaces the D3DMetal 3.0 backend bundled with CrossOver 26.3 with D3DMetal 4.0. This page explains what GPTK4 is, when it helps, and how to install it safely into your patched CrossOver copy.

---

## Contents

- [What GPTK4 is](#what-gptk4-is)
- [When to upgrade (and when not to)](#when-to-upgrade-and-when-not-to)
- [Prerequisites](#prerequisites)
- [Method 1: FineWine Patcher app (recommended)](#method-1-finewine-patcher-app-recommended)
- [Method 2: Manual installation via scripts](#method-2-manual-installation-via-scripts)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Known issues and caveats](#known-issues-and-caveats)
- [Related documentation](#related-documentation)

---

## What GPTK4 is

**Game Porting Toolkit 4** is Apple's evaluation software for porting Windows games to macOS. Its graphics component, **D3DMetal 4**, translates DirectX 11 and 12 directly to Metal (Metal 4 on macOS 27).

CrossOver 26.3 bundles **D3DMetal 3.0** (GPTK 3.0). Installing GPTK4 upgrades that payload to **D3DMetal 4.0**, which adds:

- DirectX 12 → Metal 4 translation
- MetalFX frame generation
- HDR output support on EDR displays

> [!NOTE]
> **GPTK4 is not a DXMT dependency.** DXMT (Direct3D 11 → Metal) has its own implementation and does **not** load D3DMetal. If you use the recommended **DXMT + `-force-d3d11`** configuration, GPTK4 changes nothing for you. See [DXMT vs D3DMetal](#dxmt-vs-d3dmetal) below.

---

## When to upgrade (and when not to)

| Situation | Recommendation |
|---|---|
| You use **DXMT + `-force-d3d11`** (recommended) | **Not needed.** DXMT doesn't load D3DMetal. |
| You use **D3DMetal** and want MetalFX frame generation or HDR | **Optional upgrade.** |
| You are on **macOS 26** | **Stay on D3DMetal 3.0.** GPTK4 requires macOS 27. |
| You want the simplest, most stable setup | **Skip it.** The bundled D3DMetal 3.0 is well-tested. |
| You are an advanced user testing bleeding-edge graphics | **Try it.** Treat as experimental. |

> [!IMPORTANT]
> GPTK4 is **Apple evaluation-only software**. You must download it yourself from Apple's developer site. FineWine cannot bundle or redistribute it.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 27 (or later). GPTK4 is macOS 27-era software. On macOS 26, use the bundled D3DMetal 3.0. |
| **Hardware** | Apple Silicon (M-series). Intel Macs are not supported. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed), already patched by the FineWine Patcher |
| **Apple Developer account** | Free account is typically sufficient to download GPTK4 |
| **Disk space** | ~1–2 GB for the GPTK DMG and extracted files |

---

## Method 1: FineWine Patcher app (recommended)

The FineWine Patcher app can download and install GPTK4 for you during patching or as a separate step.

### During Automated Setup

1. Open the **FineWine Patcher** app.
2. Choose **Automated Setup…**.
3. When prompted, select the optional **GPTK4 / D3DMetal 4** step.
4. The Patcher will:
  - Detect a mounted GPTK DMG (or prompt you to mount one)
  - Install D3DMetal 4 and its matching DLLs into the patched CrossOver copy
  - Re-seal and verify the bundle

### As a standalone upgrade

If you already have a patched CrossOver copy:

1. Download the GPTK4 DMG from Apple (see [Download from Apple](#download-from-apple)).
2. Mount the DMG.
3. Open the FineWine Patcher app.
4. Choose **Tools → GPTK4 / D3DMetal Upgrade…** (or equivalent menu option).
5. Point it at the mounted DMG's `redist/lib/external` folder.
6. The Patcher applies the upgrade, re-seals the app, and verifies it.

---

## Method 2: Manual installation via scripts

If you prefer the command line, use `scripts/swap-into-crossover.sh` with the `GPTK_DIR` environment variable.

### 1. Download from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Sign in with your Apple ID (a free Apple Developer account is typically sufficient).
3. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
4. Mount the `.dmg`. Note its volume name:
   ```bash
   ls /Volumes/
```bash

### 2. Apply to your patched CrossOver copy

Apply GPTK4 to the **patched** copy so you keep both the anti-cheat fixes and GPTK4:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

The script will:

1. Rebuild the patched app with D3DMetal 4 and its DLLs replaced
2. Preserve Apple's signatures and re-seal the bundle
3. Verify the bundle before placing it at `/Applications/CrossOver_Endfield_Patch.app`

### Rebuilding without the DMG

If you want to rebuild later without the DMG mounted, copy the DMG's `redist/lib` folder:

```bash
cp -r "/Volumes/<GPTK volume>/redist/lib" ~/Downloads/GPTK_4/redist/lib
```bash

The script's default `GPTK_DIR` is `~/Downloads/GPTK_4/redist/lib/external`. Use `GPTK_GLUE_DIR` to override where DLLs are read from.

### Manual replacement (advanced)

If you need to do it entirely by hand:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd ../wine
mv x86_64-windows x86_64-windows-old
mv x86_64-unix x86_64-unix-old
mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done
cd - >/dev/null

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> If macOS refuses to modify the app ("Operation not permitted": App Management protects apps that have been launched), use the scripted path instead, which builds a fresh copy.

---

## Verification

After installation, verify the upgrade took effect:

```bash

# Check the bundle signature is intact

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Confirm D3DMetal 4 is present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/
```text

Then launch Arknights: Endfield through the patched CrossOver and check:

- The game starts and renders (DirectX 11 via DXMT or D3DMetal)
- No "damaged app" or Gatekeeper errors
- Frame rates are stable (compare against your baseline before the upgrade)

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `"CrossOver_Endfield_Patch is damaged and can't be opened"` | Broken code signature after manual file edits | Re-run `./scripts/swap-into-crossover.sh` to re-seal, or re-sign manually with `codesign --force --sign - --preserve-metadata=entitlements` |
| DirectX 11 programs crash inside `d3d11.dll` on load | D3DMetal 4.0b3+ framework paired with CrossOver 26.3's D3DMetal 3.0 DLLs | Re-patch with the GPTK DMG mounted so matching DLLs are installed, or downgrade to 4.0b1/b2 |
| `codesign` fails with "detritus not allowed" | Extended attributes on files inside the bundle | Run `xattr -drs com.apple.FinderInfo "$APP"` before signing |
| Game won't launch after GPTK4 install | macOS version too old (GPTK4 requires macOS 27) | Revert to D3DMetal 3.0: `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` |
| Black screen or white screen | Game reset to DirectX 12 renderer after update | Launch with **Launch with DirectX 11** in the Gryphline launcher (`-force-d3d11`) |

---

## Known issues and caveats

### DXMT vs D3DMetal

| Backend | Uses GPTK4? | Recommendation |
|---|---|---|
| **DXMT** (`-force-d3d11`) | No | **Recommended.** Best performance and memory use. |
| **D3DMetal** (`-force-metal`) | Yes | Optional. Only if you need MetalFX frame generation or HDR. |

> [!NOTE]
> GPTK4 upgrades the **D3DMetal** backend only. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. Installing GPTK4 will not change DXMT frame rates or shader translation.

### D3DMetal version compatibility

| D3DMetal version | Compatible DLLs | Notes |
|---|---|---|
| 3.0 (CrossOver 26.3 bundled) | CrossOver 3.0 DLLs | Default, well-tested |
| 4.0b1 / 4.0b2 | CrossOver 3.0 DLLs work | Tested on M4 / macOS 27.0 |
| 4.0b3 and later | **Must** use matching 4.0b3+ DLLs | 3.0 DLLs cause crashes in `d3d11.dll` |

The FineWine Patcher and `swap-into-crossover.sh` install the DMG's DLLs automatically and refuse a 4.0b3+ framework without them.

### macOS version

- **macOS 27:** GPTK4 is supported and tested.
- **macOS 26:** Stay on the bundled D3DMetal 3.0. GPTK4 is not intended for macOS 26.

### Licensing

GPTK4 is Apple evaluation software. You may not redistribute it. The FineWine Patcher reads the DMG you supply; nothing from Apple is bundled in FineWine releases.

---

## Related documentation

| Topic | Document |
|---|---|
| Patched CrossOver setup | [installation.md](../installation.md) |
| Graphics backends and renderers | [graphics-performance.md](../graphics-performance.md) |
| Performance expectations | [performance.md](../performance.md) |
| 16 GB Mac tuning | [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) |
| Troubleshooting | [troubleshooting.md](../troubleshooting.md) |
| Technical architecture | [technical.md](../technical.md) |
| FineWine Patcher app | [patcher-app/README.md](../patcher-app/README.md) |
| Main project README | [README.md](../README.md) |

---

## Quick reference

```bash

# 1. Download GPTK4 DMG from Apple developer site

# 2. Mount it, then:

GPTK_DIR="/Volumes/Game Porting Toolkit 4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh

# 3. Verify

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 4. Launch the game from CrossOver_Endfield_Patch.app

# → Gryphline launcher → Launch with DirectX 11

```yaml

> [!TIP]
> If you're unsure whether you need GPTK4, **skip it**. The default D3DMetal 3.0 (or DXMT) configuration is the most-tested path for Arknights: Endfield. GPTK4 is an optional, advanced upgrade for specific graphics features.
