# gptk4_upgrade

> **Purpose:** Upgrade the CrossOver Wine environment to **Game Porting Toolkit 4 (GPTK4)** so that *Arknights: Endfield* can run with the fastest graphics path (D3DMetal 4) and lower memory usage.  
> This page is part of the **User Guide** → **Installation & setup** → **gptk4_upgrade**.

---

## Table of Contents

1. [What is GPTK4?](#what-is-gptk4)  
2. [Prerequisites](#prerequisites)  
3. [Step‑by‑step upgrade guide](#step‑by‑step-upgrade-guide)  
  - 2.1 [Mount the GPTK4 DMG](#mount-the-gptk4-dmg)  
  - 2.2 [Apply GPTK4 to the patched CrossOver bundle](#apply-gptk4-to-the-patched-crossover-bundle)  
  - 2.3 [Verify the upgrade](#verify-the-upgrade)  
4. [Running Endfield with GPTK4](#running-endfield-with-gptk4)  
5. [Performance expectations](#performance-expectations)  
6. [Troubleshooting](#troubleshooting)  
7. [Related documentation](#related-documentation)  

---

## What is GPTK4?

GPTK4 (Game Porting Toolkit 4) is Apple’s official **D3DMetal 4** translation layer.  
It converts **DirectX 12** (and also DirectX 11) calls directly to **Metal 4**, enabling:

- **Higher frame rates** – up to ~120 FPS on an M4 Pro with Max settings.  
- **Lower RAM usage** – ~50 % less unified‑memory pressure on 16 GB Macs.  
- **Better shader compilation** and **MetalFX frame‑generation** support.  

> **Important:** GPTK4 is **macOS 27‑era software** (beta). It is **not bundled** with CrossOver; you must download it yourself and apply it to the patched CrossOver bundle.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 27 (Sequoia) or newer. GPTK4 is not supported on macOS 26. |
| **CrossOver** | **26.3** or later (the patched bundle you built with `scripts/swap-into-crossover.sh`). |
| **Apple Silicon** | M‑series (M1, M2, M3, M4, …). Rosetta 2 is required for the x86_64 Wine build. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`). |
| **GPTK4 DMG** | Download from <https://developer.apple.com/games/game-porting-toolkit/> (search “Game Porting Toolkit 4”). |
| **Patched CrossOver bundle** | The bundle created by `scripts/swap-into-crossover.sh` (named `CrossOver_Endfield_Patch.app`). |
| **Code‑signing tools** | `codesign` (comes with Xcode CLT) – needed for the ad‑hoc signature. |
| **Disk space** | ~5 GB for the build tree + ~2 GB for the GPTK4 DMG. |

> **Tip:** If you already have a working `CrossOver_Endfield_Patch.app`, you can skip the “build the patched Wine” steps and go straight to **2.2**.

---

## Step‑by‑step upgrade guide

### 2.1 Mount the GPTK4 DMG

1. Download the **“Evaluation environment for Windows games 4.x”** DMG from Apple’s site.  
2. Double‑click the DMG – it will mount under `/Volumes/…` (the exact name contains “Game Porting Toolkit 4”).  
3. Verify the contents:

   ```bash
   ls /Volumes/Game\ Porting\ Toolkit\ 4\ Evaluation\ environment\ for\ Windows\ games\ 4\.x
```bash

   You should see a folder `redist/lib/external/` that contains `D3DMetal.framework` and other libraries.

---

### 2.2 Apply GPTK4 to the patched CrossOver bundle

There are two ways to apply GPTK4:

#### A. Using the **FineWine Patcher.app** (recommended)

1. Open **FineWine Patcher.app** (the GUI that ships with the repo).  
2. Drag **`CrossOver_Endfield_Patch.app`** into the Patcher window.  
3. In the Patcher’s **“GPTK4 / D3DMetal”** step, select the mounted DMG (`/Volumes/...`) and enable the **“Apply GPTK4”** option.  
4. Click **“Patch”**. The app will:
  - Copy `D3DMetal.framework` and `libd3dshared.dylib` into `…/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/`.  
  - Re‑sign the bundle with an ad‑hoc signature (`codesign --force --sign -`).  
  - Remove the quarantine attribute (`xattr -drs com.apple.quarantine`).  

#### B. Manual command‑line method (if you prefer the terminal)

```bash

# 1️⃣  Define variables

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/Game\ Porting\ Toolkit\ 4\ Evaluation\ environment\ for\ Windows\ games\ 4\.x"
GPTK_PATH="${GPTK_VOL}/redist/lib/external"

# 2️⃣  Copy the GPTK4 D3DMetal files into the patched bundle

cp -R "${GPTK_PATH}/D3DMetal.framework" "${APP}/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# 3️⃣  (Optional) copy the D3DMetal shared library

cp "${GPTK_PATH}/redist/lib/external/libd3dshared.dylib" \
   "${APP}/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/"

# 4️⃣  Re‑sign the whole bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements "${APP}"

# 5️⃣  Remove quarantine attribute so macOS will allow execution

xattr -drs com.apple.quarantine "${APP}"
```bash

> **Note:** The manual method does **not** re‑sign the inner binaries (`bin/wine64`, `bin/wineserver`, etc.). Those remain signed by CodeWeavers, so they load without issue.

---

### 2.3 Verify the upgrade

1. **Check the version string** inside the bundle:

   ```bash
   defaults read "${APP}/Contents/Info" CFBundleShortVersionString
```bash

   It should now show something like `26.3.0 (GPTK4 4.0b2)`.

2. **Inspect the D3DMetal framework** that the bundle now contains:

   ```bash
   lipo -info "${APP}/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/D3DMetal"
```bash

   It should report `arm64` (or `x86_64` if you are on an Intel‑based Mac with Rosetta).

3. **Run a quick test** (the game will launch later, but you can verify the backend first):

   ```bash

# Launch CrossOver with the patched bundle and set the graphics backend to D3DMetal

   CX_GRAPHICS_BACKEND=d3dmetal open -a "${APP}"
```bash

   In the CrossOver UI, open the **Arknights Endfield** bottle and look at the **Graphics** tab – it should list **D3DMetal 4** as the active backend.

---

## Running Endfield with GPTK4

1. **Force DirectX 11** (the only renderer that works reliably with GPTK4 on macOS):

  - In the **Gryphline launcher**, select **“Launch with DirectX 11”** from the dropdown next to the **Start** button.  
  - Or start the game manually with the flag:

   ```bash
   "${APP}/Contents/SharedSupport/CrossOver/bin/wine" \
       --bottle "Arknights Endfield" \
       "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

2. **Set the CrossOver backend** (if not already set to D3DMetal):

  - In CrossOver → **Bottles → Arknights Endfield → Advanced Settings → Graphics** → choose **D3DMetal**.  
  - Or set the environment variable:

   ```bash
   export CX_GRAPHICS_BACKEND=d3dmetal
```bash

3. **Optional – enable MetalFX frame generation** (requires GPTK4 4.0b2+):

  - In the game’s **Graphics** settings, enable **“DLSS‑style frame generation”** (the UI calls it “Frame Generation”).  
  - This uses MetalFX to generate extra frames, giving a smoother 120 FPS experience on supported hardware.

---

## Performance expectations

| Mac model | RAM | Settings (Max) | Expected FPS (GPTK4 + DX11) |
|-----------|-----|----------------|----------------------------|
| M4 Pro (24 GB) | 24 GB | Max, DX11, TAAU | **≈ 120 FPS** (stable) |
| M3 Pro (16 GB) | 16 GB | Medium‑High, DX11, TAAU | **≈ 80 FPS** |
| M4 (16 GB) | 16 GB | Low‑Medium, DX11, TAAU | **≈ 55 FPS** (still playable) |
| M1 / M2 (8 GB) | 8 GB | Low, DX11, TAAU | **≈ 30 FPS** (may need to lower texture quality) |

*The RAM reduction is most noticeable on 16 GB machines – the game’s GPU allocation (≈ 5 GB) now shares the same pool with the OS, so you’ll see far less swap pressure.*

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|-----------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature is broken (quarantine or missing ad‑hoc signature). | Run `xattr -drs com.apple.quarantine "${APP}"` then `codesign --force --sign - --preserve-metadata=entitlements "${APP}"`. |
| **Game shows a white/blank screen** | Wrong graphics backend (still using Vulkan/DX12) or missing `-force-d3d11`. | Ensure the launcher’s **“Launch with DirectX 11”** option is selected, or start with `-force-d3d11`. |
| **“Failed to load D3DMetal”** | GPTK4 files not copied correctly or the bundle was not re‑signed. | Verify that `D3DMetal.framework` and `libd3dshared.dylib` exist in `…/apple_gptk/external/`. Re‑run the patch or re‑sign the bundle. |
| **Performance is lower than expected** | GPTK4 not applied, or the game is still using Vulkan. | Confirm the backend is **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) and that the game is in **DirectX 11** mode. |
| **Crash after a few minutes** | Incompatible GPTK version (e.g., 4.0b1 on macOS 26). | Use **GPTK 4.0b2** (the “Evaluation environment for Windows games 4.0 beta 2” DMG). |
| **“Operation not permitted” when signing** | The bundle has a `com.apple.provenance` xattr (created by a previous launch). | Delete the quarantine attribute (`xattr -drs com.apple.quarantine "${APP}"`) **before** re‑signing. |

### Quick checklist before launching

1. ✅ GPTK4 files are in `…/apple_gptk/external/`.  
2. ✅ Bundle is signed (`codesign -dv --entitlements :- "${APP}"`).  
3. ✅ Quarantine attribute removed (`xattr -drs com.apple.quarantine "${APP}"`).  
4. ✅ CrossOver version ≥ 26.3.  
5. ✅ macOS version ≥ 27 (or you are on a supported beta).  

If any step fails, revisit the relevant section above.

---

## Related documentation

- **[installation.md](installation.md)** – full build & deployment guide (includes the `swap-into-crossover.sh` script).  
- **[graphics-performance.md](graphics-performance.md)** – details on back‑ends (D3DMetal, DXMT, DXVK) and the optional GPTK4 upgrade.  
- **[troubleshooting.md](troubleshooting.md)** – common failures and their fixes.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured performance on memory‑constrained Macs.  

---

*End of gptk4_upgrade page*
