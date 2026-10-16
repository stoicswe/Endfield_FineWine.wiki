# GPTK4 Upgrade Guide

> **Target audience:** users of the Endfield_FineWine patched CrossOver who want to upgrade the bundled D3DMetal backend to Apple’s Game Porting Toolkit 4 (GPTK4) for improved performance and Metal 4 support.  
> **Scope:** this page covers only the GPTK4 upgrade. For the base installation, see [installation.md](installation.md). For graphics backend selection and performance tuning, see [graphics-performance.md](graphics-performance.md).

---

## 1. What is GPTK4 and why upgrade?

Apple’s **Game Porting Toolkit 4** (GPTK4) ships **D3DMetal 4**, a major revision of the DirectX‑to‑Metal translator:

| Feature | CrossOver 26.3 bundled (D3DMetal 3.0) | With GPTK4 (D3DMetal 4) |
|---|---|---|
| Metal API | Metal 3 | Metal 4 |
| DirectX support | DX11 / DX12 → Metal 3 | DX12 → Metal 4 (DX11 falls back to Metal 3) |
| MetalFX | Partial | Full MetalFX support (frame generation, HDR) |
| Performance | Good | Measured gains on M‑series Macs |

> **Important:** GPTK4 **only** affects the **D3DMetal** graphics backend. If you run the game with DXMT (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 is not loaded and will not change rendering or performance. See [graphics-performance.md](graphics-performance.md#pick-the-graphics-backend) for backend selection.

---

## 2. Prerequisites

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M‑series). Intel Macs are not supported. |
| **macOS** | **27 (beta) or newer** for full GPTK4 support. On macOS 26, stay with the bundled D3DMetal 3.0 (GPTK4 is not compatible). |
| **CrossOver** | **26.3** (licensed) from [CodeWeavers](https://www.codeweavers.com/crossover). |
| **Patched CrossOver** | The FineWine‑patched copy (`CrossOver_Endfield_Patch.app`) must already be installed and working. See [installation.md](installation.md). |
| **Apple Developer account** | A free Apple ID is sufficient to download GPTK4. |
| **Disk space** | ~200 MB for the GPTK4 payload. |

---

## 3. Downloading GPTK4

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
2. Sign in with your Apple ID.
3. In the Downloads list, find **“Evaluation environment for Windows games 4.x”** (listed next to “Game Porting Toolkit 4.x”).
4. Download the `.dmg` file.
5. Mount the DMG (it appears under `/Volumes/…`; note the exact volume name with `ls /Volumes/`).

> **⚠️ Redistribution notice:** GPTK4 is evaluation‑only software. You must download it yourself; the FineWine project does **not** bundle or redistribute it.

---

## 4. Install GPTK4 via the FineWine Patcher (recommended)

The **FineWine Patcher.app** can apply GPTK4 automatically:

1. Open **FineWine Patcher.app**.
2. Mount the GPTK4 DMG if you haven’t already.
3. In the patcher’s optional steps, check **“Install GPTK4 / D3DMetal”**.
4. Point the patcher at the mounted DMG’s `redist/lib/external` folder.
5. Run the patcher. It will rebuild the patched CrossOver copy with GPTK4’s D3DMetal libraries and re‑seal the bundle.

The patcher performs the same steps as the scripted method below, without needing a terminal.

---

## 5. Install GPTK4 via the swap script (scripted)

The `swap-into-crossover.sh` script can apply GPTK4 when you set the `GPTK_DIR` environment variable.

### 5.1 Copy the GPTK4 payload to a persistent location

```bash

# Mount the DMG if not already mounted

hdiutil attach /path/to/GPTK4.dmg

# Copy the external libraries to a stable directory

mkdir -p ~/Downloads/GPTK_4/redist/lib/external
cp -R "/Volumes/<GPTK4 volume name>/redist/lib/external/"* ~/Downloads/GPTK_4/redist/lib/external/
```bash

### 5.2 Run the swap script with GPTK_DIR

```bash
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script will:
- Rebuild the patched CrossOver app (`CrossOver_Endfield_Patch.app`).
- Replace the D3DMetal libraries (`D3DMetal.framework`, `libd3dshared.dylib`) with the GPTK4 versions.
- Re‑seal the bundle with an ad‑hoc signature.
- Verify the new bundle.

> The script keeps the original libraries as `D3DMetal.framework-old` and `libd3dshared.dylib-old` so you can revert if needed.

---

## 6. Manual installation (advanced users)

If you prefer to apply GPTK4 by hand, follow these steps **on a copy of the patched CrossOver** (never modify the original `CrossOver.app`).

### 6.1 Replace the D3DMetal libraries

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<mounted GPTK4 volume>"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Back up the current (D3DMetal 3.0) libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's libraries in

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
```bash

### 6.2 Re‑seal the bundle

Editing files inside the app bundle breaks its code‑signature. You must re‑seal it before launching:

```bash

# Remove quarantine and Finder info xattrs

xattr -rd com.apple.FinderInfo "$APP"

# Re‑sign ad‑hoc, preserving the app's entitlements

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify the seal

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **If macOS refuses to modify the app** (“Operation not permitted”), the app is protected by App Management. Use the scripted or patcher method instead, which build a fresh copy.

### 6.3 CXPatcher / Procyon users

If you use [CXPatcher](https://github.com/italomandara/CXPatcher) or its successor [Procyon](https://github.com/italomandara/Procyon), you can apply GPTK4 through their interface:

1. Drag your patched CrossOver copy into CXPatcher/Procyon.
2. Keep **“Integrate D3DMetal (GPTK)”** enabled.
3. Point the tool at your GPTK4 DMG.
4. Apply the changes.

Afterwards, you must still apply the FineWine anti‑cheat module swap (the two patch sets are independent). Run `./scripts/swap-into-crossover.sh` on the CXPatcher/Procyon output to complete the setup.

---

## 7. Verifying the installation

### 7.1 Check the D3DMetal version

```bash

# List the D3DMetal framework version

defaults read "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Resources/Info.plist" CFBundleShortVersionString
```bash

It should report **4.0b2** (or later).

### 7.2 Launch the game

1. Open the **Arknights Endfield.app** launcher (or use `scripts/launch-endfield.sh`).
2. Start the game with **DirectX 11** (the Gryphline launcher dropdown → “Launch with DirectX 11”, or pass `-force-d3d11`).
3. The game should render using D3DMetal 4. Check the log for:

```text
set_graphics_backend using d3dmetal as the graphics backend
```text

---

## 8. Caveats & known issues

| Issue | Detail |
|---|---|
| **macOS version** | GPTK4 requires macOS 27 (beta). On macOS 26, the bundled D3DMetal 3.0 is the matched version – do **not** install GPTK4 there. |
| **DXMT path unaffected** | GPTK4 only changes the D3DMetal backend. If you use `CX_GRAPHICS_BACKEND=dxmt`, GPTK4 has no effect. |
| **DLSS on DXMT** | DLSS upscaling through MetalFX requires a DXMT build with the NGX resource‑parameter fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)). GPTK4 does **not** provide this fix. See [graphics-performance.md → DLSS under DXMT](graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds). |
| **Reverting** | To go back to D3DMetal 3.0, re‑run the swap script with `SKIP_GPTK=1`, or manually restore the `-old` backups and re‑seal. |
| **Legal** | GPTK4 is Apple’s evaluation software. You must download it under your own Apple Developer account. The FineWine project does not bundle, redistribute, or support it. |

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **“CrossOver_Endfield_Patch is damaged”** after GPTK4 install | Bundle seal broken | Re‑seal with `codesign --force --sign - --preserve-metadata=entitlements` (see §6.2). |
| **Game renders with D3DMetal 3.0 after install** | GPTK4 libraries not copied into the right path | Verify the files exist at `…/lib64/apple_gptk/external/`. Use the scripted method to ensure correct placement. |
| **White screen / error 1114** | Accidentally overwrote `d3d11.dll` / `dxgi.dll` with GPTK4 copies | **Never** replace the Wine D3D DLLs directly. GPTK4 libraries are only loaded through CrossOver’s D3DMetal backend mechanism. Restore the stock DLLs from a clean `CrossOver.app`. |
| **Performance worse than before** | You are using the DXMT backend (GPTK4 not loaded) | Switch the bottle to D3DMetal if you want GPTK4’s Metal 4 path. See [graphics-performance.md](graphics-performance.md#pick-the-graphics-backend). |
| **macOS refuses to open the patched app** | Gatekeeper / quarantine | Remove quarantine: `xattr -drs com.apple.quarantine "/Applications/CrossOver_Endfield_Patch.app"`. |

---

## 10. Related documentation

- **[installation.md](installation.md)** – full build, swap, and bottle setup instructions.
- **[graphics-performance.md](graphics-performance.md)** – backend selection, DXMT vs D3DMetal, DLSS compatibility, and the experimental Vulkan renderer.
- **[troubleshooting.md](troubleshooting.md)** – common failures and fixes (white screen, error 1114, damaged bundle, etc.).
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured memory behaviour on 16 GB Macs.
- **[technical.md](technical.md)** – deep dive into the graphics translation pipeline and backend architecture.
- **[patcher-app/README.md](patcher-app/README.md)** – FineWine Patcher.app user guide.

---

*Last updated: 2026‑09‑28. Based on the Endfield_FineWine repository and the Apple Game Porting Toolkit 4 documentation.*
