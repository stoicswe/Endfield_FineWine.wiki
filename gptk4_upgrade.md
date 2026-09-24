# GPTK4 Upgrade — Game Porting Toolkit 4

> **Optional advanced guide.** GPTK4 is *not* required to run Arknights: Endfield. CrossOver 26.3 already bundles **D3DMetal 3.0**, which is what Endfield renders on out of the box and runs well on the tested hardware. GPTK4 upgrades that to **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR) — the newest and fastest graphics path, but it targets **macOS 27-era** software. Treat this as an optional, advanced upgrade.

---

## Table of Contents

- [What is GPTK4?](#what-is-gptk4)
- [Do you need it?](#do-you-need-it)
- [Requirements](#requirements)
- [Downloading GPTK4](#downloading-gptk4)
- [Installing GPTK4](#installing-gptk4)
  - [Scripted (recommended)](#scripted-recommended)
  - [Manual](#manual)
  - [Via CXPatcher / Procyon](#viacxpatcher--procyon)
- [Verifying the install](#verifying-the-install)
- [Reverting to D3DMetal 3.0](#reverting-to-d3dmetal-30)
- [Known issues and caveats](#known-issues-and-caveats)
- [See also](#see-also)

---

## What is GPTK4?

Apple's **Game Porting Toolkit 4** (GPTK4), released **June 2026**, is the successor to the original Game Porting Toolkit. Its headline feature is **D3DMetal 4**, a graphics translator that converts **DirectX 12 → Metal 4** (Apple's newest graphics API). For DirectX 11 titles, it falls back to Metal 3.

Key improvements over the bundled D3DMetal 3.0:

| Feature | D3DMetal 3.0 (CrossOver 26 bundled) | D3DMetal 4 (GPTK4) |
|---|---|---|
| DirectX 12 target | Metal 3 | **Metal 4** |
| Frame generation | — | **MetalFX** |
| HDR | — | **Supported** |
| DLSS path | Via MetalFX spoof | Native MetalFX integration |

> **Important:** GPTK4 does **not** provide Vulkan. Vulkan on Apple GPUs comes from **MoltenVK**, which CrossOver bundles separately. GPTK4 is purely a DirectX → Metal translator.

## Do you need it?

**Probably not.** Here's the practical picture:

- **CrossOver 26.3's bundled D3DMetal 3.0 works well** for Endfield on the tested hardware (Apple M4 Pro / macOS 27.0, Apple M3 / macOS 26.5, and base M4 / 16 GB). The game runs at DirectX 11 with no extra graphics work.
- GPTK4 is **macOS 27-era software** — it targets the newest Metal 4 API. On **macOS 26**, stay on the bundled D3DMetal 3.0.
- The primary benefit of GPTK4 is **DirectX 12 → Metal 4** support and **MetalFX frame generation**. Endfield's default renderer is Vulkan, and under CrossOver 26.3 you must force **DirectX 11** anyway (DX12 and Vulkan both white-screen). So GPTK4's DX12 advantage is only relevant once the game-side DX11 requirement is addressed.
- **DLSS via MetalFX** works with D3DMetal 3.0 already (CrossOver presents the GPU as an NVIDIA adapter), so the DLSS path is not exclusive to GPTK4.

**TL;DR:** GPTK4 is an optional, advanced upgrade for users who want the newest graphics features (Metal 4, MetalFX frame generation, HDR) and are running macOS 27. For most users, the bundled D3DMetal 3.0 is sufficient.

## Requirements

| | |
|---|---|
| **macOS** | **macOS 27 (Sequoia) or newer** for GPTK4. On macOS 26, use the bundled D3DMetal 3.0 — no action needed. |
| **CrossOver** | **26.3** (the patched copy from this project). GPTK4 is applied *on top of* the anti-cheat patches — you still need this project's Wine-module swap. |
| **Apple Silicon** | Required. GPTK4 is Apple Silicon only. |
| **Apple ID** | Required to download from Apple's developer site. A free Apple Developer account has historically been sufficient. |
| **Disk space** | ~134 MiB for the D3DMetal framework + supporting libraries. |

> ⚠️ **Apple's GPTK is evaluation-only software.** You may not redistribute it. This repo cannot bundle it. You download it yourself from Apple.

## Downloading GPTK4

1. Go to **[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)**.
2. Navigate to the **Downloads** list (search "Game Porting Toolkit" if needed). Sign in with your Apple ID.
3. Download the file labeled **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x"). This is the DMG containing the D3DMetal redistributable.
4. Mount the `.dmg` (it appears under `/Volumes/…`). Run `ls /Volumes/` to get its exact name.

> **What you want inside the DMG:** The `redist/lib/external/` folder, which contains `D3DMetal.framework` and `libd3dshared.dylib`. Ignore the DMG's Homebrew/Wine path — that's for *standalone* GPTK usage, not for integration into CrossOver. **Do not copy** the DMG's `redist/lib/wine/` DLLs either — CrossOver has its own D3DMetal glue in `apple_gptk/wine/` with native `.so` halves, and Apple's standalone-Wine DLLs are not interchangeable with it.

**Recommended:** Copy the `redist/lib/external/` folder to a permanent location so you can reinstall without re-mounting the DMG:

```bash
mkdir -p ~/Downloads/GPTK_4/redist/lib/external
cp -R "/Volumes/<mounted GPTK volume>/redist/lib/external/" ~/Downloads/GPTK_4/redist/lib/external/
```bash

The `swap-into-crossover.sh` script's default `GPTK_DIR` is `~/Downloads/GPTK_4/redist/lib/external`, so later rebuilds pick it up without the DMG.

## Installing GPTK4

### Scripted (recommended)

The project's `swap-into-crossover.sh` supports GPTK4 integration via the `GPTK_DIR` environment variable. Point it at the DMG's `redist/lib/external` folder (or your copied version), and it rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or, if you copied the folder to the default location:

```bash
./scripts/swap-into-crossover.sh
```bash

The script handles the entire process: copying the patched modules, replacing D3DMetal, re-sealing the bundle, and verifying the signature. It also preserves the original files as `-old` backups so you can revert if needed.

### Manual

If you prefer to do it by hand, apply GPTK4 to your **patched** CrossOver copy (so you keep both the anti-cheat fixes **and** GPTK4):

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Keep backups of the stock D3DMetal

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's D3DMetal libraries in

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null

# Re-seal the bundle (editing the app broke its seal)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **If macOS refuses to modify the app** ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path instead, which builds a fresh copy.

### Via CXPatcher / Procyon

**CXPatcher** (`italomandara/CXPatcher`) drops a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically — drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK DMG. Its author has moved **GPTK4** support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4.

> ⚠️ These tools patch **graphics only**. They do **not** replace the Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe) that carry the anti-cheat fixes. You still need this project's Wine-module swap. Apply **both** to the same CrossOver copy (e.g., run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

## Verifying the install

After applying GPTK4, confirm it's active:

1. **Launch the game** through `CrossOver_Endfield_Patch.app` with the DirectX 11 renderer (via the launcher's **Launch with DirectX 11** dropdown, or `-force-d3d11`).
2. Check the CrossOver log for the D3DMetal version:
   ```bash
   grep -i "d3dmetal\|D3DMetal" ~/endfield-debug/.../cxlog.txt
```bash
   You should see references to **D3DMetal 4.x** (e.g., `4.0b1` or `4.0b2`).
3. Confirm the backend is applied:
   ```bash
   grep "set_graphics_backend" ~/endfield-debug/.../cxlog.txt
```bash
   Should log `set_graphics_backend using d3dmetal as the graphics backend`.

> **Note:** The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed during the working period, and is now back to stock 3.0. The rebuilt patch app therefore had 3.0 until GPTK4 was reinstalled. The proven-good configuration is **4.0b1** (verified 2026-09-23).

## Reverting to D3DMetal 3.0

If GPTK4 causes issues or you want to go back to the stock bundled version:

**Scripted:**
```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash
This rebuilds with the stock D3DMetal 3.0, keeping the anti-cheat patches intact.

**Manual:**
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Restore the stock versions

mv D3DMetal.framework-old D3DMetal.framework
mv libd3dshared.dylib-old libd3dshared.dylib

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "reverted and verified"
```bash

Keep the `-old` / `external.cxorig` backups until you're sure GPTK4 works for you.

## Known issues and caveats

### GPTK4 wants macOS 27

GPTK4 targets **macOS 27 (Sequoia)** and the Metal 4 API. On **macOS 26**, CrossOver's bundled **D3DMetal 3.0** is the matched version — installing GPTK4 on macOS 26 is unsupported and may not work. Stay on D3DMetal 3.0 on macOS 26.

### D3DMetal reports a spoofed NVIDIA adapter

D3DMetal reports `vendorID=10de` (NVIDIA) so the DLSS/MetalFX path can bind to MetalFX. This is **expected** and not a bug — it's how CrossOver's D3DMetal integration works. The game's "Device Load: Hardware overloaded" warning can be ignored for the same reason.

### GPTK4 version compatibility

- **D3DMetal 4.0b1** and **4.0b2** have both been tested and work with Endfield in DX11 mode on an M4 / macOS 27.0.
- If a future GPTK4 release changes the library layout, the manual paths above may need adjustment. The scripted path (`swap-into-crossover.sh`) is more resilient to layout changes.

### Only the `redist/lib/external/` libraries are needed

The GPTK DMG contains more than just D3DMetal. Only the `redist/lib/external/` folder is needed for CrossOver integration. Ignore the DMG's Homebrew/Wine path (for standalone GPTK) and do **not** copy `redist/lib/wine/` DLLs — CrossOver has its own D3DMetal glue in `apple_gptk/wine/`.

### App Management protection

If you've already launched the patched CrossOver app, macOS's App Management may protect it from modification. You'll see "Operation not permitted" when trying to edit files inside it. In that case, use the scripted path (`swap-into-crossover.sh`) which builds a fresh copy rather than editing in place.

### GPTK4 does not fix the DirectX 11 requirement

GPTK4 does **not** eliminate the need to run Endfield in **DirectX 11** mode. Endfield defaults to Vulkan/DX12, and under CrossOver 26.3 those fail → white screen. You still need to set the renderer to DirectX 11 via the launcher's **Launch with DirectX 11** dropdown or `-force-d3d11`. GPTK4's D3DMetal 4 advantage is for DirectX 12 titles — it doesn't change Endfield's renderer requirements.

## See also

- **[graphics-performance.md](graphics-performance.md)** — The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and performance notes.
- **[installation.md](installation.md)** — Full build, deploy, bottle, and launch instructions.
- **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** — Engineering background on GPTK4 / D3DMetal / DXMT / DXVK and Endfield's renderers.
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Measured performance on 16 GB Macs, including GPTK 4.0b2 testing.
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes.
- **[scripts/swap-into-crossover.sh](../scripts/swap-into-crossover.sh)** — The swap script with
