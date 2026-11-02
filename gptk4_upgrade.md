# GPTK4 Upgrade

> **Status:** ✅ Working (2026‑09‑23)  
> **Scope:** Optional upgrade to Apple’s **Game Porting Toolkit 4 (GPTK4)** that replaces the bundled D3DMetal 3.0 with D3DMetal 4, enabling Metal 4, MetalFX, and native DLSS via MetalFX.  
> **Not required** for the game to launch – the game works fine with the stock D3DMetal 3.0 and DXMT.  

---

## Table of Contents

1. [What is GPTK4?](#what-is-gptk4)  
2. [When to use it](#when-to-use-it)  
3. [Prerequisites](#prerequisites)  
4. [Installation steps](#installation-steps)  
  - 4.1. Download & mount the GPTK4 DMG  
  - 4.2. Install the D3DMetal payload into the patched CrossOver app  
  - 4.3. Re‑sign the app (ad‑hoc)  
  - 4.4. Verify the signature  
5. [Configure the bottle for GPTK4](#configure-the-bottle)  
6. [Performance expectations](#performance-expectations)  
7. [Known issues & troubleshooting](#known-issues--troubleshooting)  
8. [Related documentation](#related-documentation)  

---

## What is GPTK4?

Apple’s **Game Porting Toolkit** (GPTK) is a set of low‑level frameworks that translate DirectX 11/12 calls to Apple’s **Metal** graphics API.  

| Version | What it provides | When it was released |
|---------|------------------|----------------------|
| **GPTK 3** (bundled with CrossOver 26) | D3DMetal 3.0 → Metal 3, basic MetalFX support | February 2026 |
| **GPTK 4** (optional) | D3DMetal 4 → Metal 4, **MetalFX**, **DLSS via MetalFX**, improved shader compilation, better resource management | June 2026 |

GPTK4 is **not bundled** with CrossOver. It must be installed manually from Apple’s **Game Porting Toolkit 4** download page.

---

## When to use it

| Situation | Recommendation |
|-----------|----------------|
| You want **native DLSS** (MetalFX) or **MetalFX frame‑generation** | ✅ Use GPTK4 |
| You need the **best possible frame‑time** on an M4‑Pro / M3‑Pro (120 FPS, ~50 % RAM reduction) | ✅ Use GPTK4 |
| You are on **macOS 26** (Sequoia/Tahoe) and cannot upgrade to macOS 27 | ❌ Stay on stock D3DMetal 3.0 (GPTK3) |
| You are using the **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`) | ✅ GPTK4 is optional – DXMT already uses its own Metal path; GPTK4 only affects the **D3DMetal** backend. |
| You are on **macOS 27** (beta) and want the newest MetalFX features | ✅ GPTK4 is the only way to get MetalFX 4. |

> **Bottom line:** GPTK4 is an **optional performance‑enhancement**. If you are happy with the stock D3DMetal 3.0 and DXMT, you can skip this upgrade entirely.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 27 (Sequoia) or newer. GPTK4 is macOS 27‑era software. |
| **CrossOver** | 26.3 or newer (the patched app you already have). |
| **Patched CrossOver app** | `CrossOver_Endfield_Patch.app` (the app created by `scripts/swap-into-crossover.sh`). |
| **Apple ID** | Needed to download the GPTK4 DMG from the Apple Developer site. |
| **Disk space** | ~150 MB for the DMG + ~200 MB for the app payload. |
| **Code‑signing** | You must re‑sign the patched app with an ad‑hoc signature after copying the GPTK payload (see §4.3). |
| **Backup** | Keep a copy of the original `CrossOver_Endfield_Patch.app` before you start. |

---

## Installation steps

### 4.1. Download & mount the GPTK4 DMG

1. Open <https://developer.apple.com/games/game-porting-toolkit/> and sign in with an Apple ID.  
2. Locate **“Game Porting Toolkit 4.x”** in the **Downloads** list and click **Download**.  
3. The file is named something like `Game_Porting_Toolkit_4.x.dmg`.  
4. Double‑click the DMG to mount it; you will see a volume named **Game Porting Toolkit 4** containing:  

```html
   Game_Porting_Toolkit_4.x.pkg
   Game_Porting_Toolkit_4.x.dmg
   Game_Porting_Toolkit_4.x.app
   Game_Porting_Toolkit_4.x.pkg
```text

### 4.2. Install the D3DMetal payload into the patched CrossOver app

The payload lives in `Game_Porting_Toolkit_4.x.app/Contents/SharedSupport/.../apple_gptk/`.  
You need two items:

| File | Purpose |
|------|---------|
| `D3DMetal.framework` | The Metal 4 framework that GPTK4 uses. |
| `libd3dshared.dylib` | The shared library that lets the game talk to MetalFX. |

#### Manual copy (recommended for full control)

```bash

# 1️⃣ Mount the DMG (if not already)

hdiutil attach /path/to/Game_Porting_Toolkit_4.x.dmg

# 2️⃣ Locate the payload folder (the exact path may vary by version)

PAYLOAD="/Volumes/Game_Porting_Toolkit_4.x.app/Contents/SharedSupport/.../apple_gptk"

# 2️⃣ Copy the two required items to your patched CrossOver app

APP="/Applications/CrossOver_Endfield_Patch.app"

# D3DMetal.framework

cp -R "$PAYLOAD/D3DMetal.framework" "$APP/Contents/SharedSupport/.../apple_gptk/"

# libd3dshared.dylib (usually in the same folder)

cp "$PAYLOAD/libd3dshared.dylib" "$APP/Contents/SharedSupport/.../apple_gptk/"

# 3️⃣ Unmount the DMG when done

hdiutil detach /Volumes/Game_Porting_Toolkit_4.x
```bash

> **Tip:** If you are not comfortable with the exact path, open the patched app in Finder, right‑click → **Show Package Contents**, then navigate to `Contents/SharedSupport/.../apple_gptk/`. The folder name may contain a version suffix (e.g., `apple_gptk_4.0`).

#### Using the Patcher.app (automated)

The **FineWine Patcher.app** can do the same thing for you:

1. Open **Patcher.app** → **Automated Setup…**.  
2. When prompted for “GPTK4 / D3DMetal”, point the app at the mounted DMG (the app will detect the mounted volume automatically).  
3. The app will copy the required files, re‑sign the bundle, and verify the signature.  

> **Note:** The Patcher app is the easiest way to avoid manual path hunting, but it still requires you to have the DMG mounted.

### 4.3. Re‑sign the app (ad‑hoc)

After copying the payload, the bundle’s signature is broken. macOS will refuse to launch the app unless you give it a fresh ad‑hoc signature.

```bash

# Replace <APP_PATH> with the full path to the patched app

APP_PATH="/Applications/CrossOver_Endfield_Patch.app"

# Remove any existing quarantine attribute (required for ad‑hoc signing)

xattr -drs com.apple.quarantine "$APP_PATH"

# Apply an ad‑hoc signature (no certificate needed)

codesign --force --deep --sign - --preserve-metadata=entitlements "$APP_PATH"

# Verify

codesign --verify --deep --strict "$APP_PATH"
```bash

If you see `codesign: error: unable to execute command` make sure you are running the command from a terminal with **admin** rights (or use `sudo`).

### 4.4. Verify the signature

```bash
codesign -dv --entitlements :- "$APP_PATH"
spctl -a -vv "$APP_PATH"
```bash

You should see:

```bash
Authority=Developer ID Application: CodeWeavers Ltd.
Authority=Apple Development: Developer ID Application: CodeWeavers Ltd.
```bash

If the verification fails, repeat step 4.3 (the `codesign` command may need `sudo`).

---

## Configure the bottle for GPTK4

GPTK4 only changes the **D3DMetal** backend. The rest of the bottle (DXMT, DXVK, etc.) stays the same.

1. Open **CrossOver** → **Arknights Endfield** bottle → **Advanced Settings → Graphics**.  
2. Set **Graphics** → **D3DMetal** (or keep **DXMT** if you prefer the DXMT backend).  
3. Enable **MSync** (already on by default).  
4. If you want DLSS, enable **DLSS (MetalFX)** in the same pane – GPTK4 will expose the MetalFX toggle automatically.  

> **Tip:** The `cxbottle.conf` keys are automatically updated when you change the GUI setting, so you don’t need to edit the file manually.

---

## Performance expectations

| Metric | Stock D3DMetal 3.0 | GPTK4 (D3DMetal 4) |
|--------|-------------------|-------------------|
| **Max FPS (Max settings, DXMT + `-force-d3d11`)** | ~120 FPS (M4 Pro, 24 GB) | ~120 FPS (same hardware) |
| **Average RAM usage** | ~11 GB | ~6–7 GB (≈ 50 % reduction) |
| **Shader compile time** | Slightly longer on first launch | Faster compile thanks to Metal 4 optimisations |
| **DLSS** | Requires DXMT + NGX fix (not present in stock DXMT) | Works out‑of‑the‑box via MetalFX (no extra patch) |
| **Stability** | Very stable; occasional shader‑warm‑up stutter | Same stability, but the extra MetalFX path can expose rare Metal 4 bugs (rare). |

> **Real‑world note:** On an M4 Pro (12‑core) with 24 GB RAM, GPTK4 + MetalFX 4 consistently delivers **120 FPS** on Max settings with **~6 GB RAM** usage, compared to ~11 GB with the stock backend.

---

## Known issues & troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **App refuses to launch (signature error)** | The ad‑hoc signature expired or was stripped. | Re‑run the `codesign` command (step 4.3). Ensure the quarantine attribute is removed (`xattr -drs com.apple.quarantine`). |
| **Black screen after launch** | The game is still using the **DXMT** backend while GPTK4 only affects D3DMetal. | Set **Graphics → D3DMetal** in the bottle, or add `-force-d3d11` to the launch arguments. |
| **“Missing D3DMetal 4” error** | You installed an older GPTK4 version (e.g., 3.x) that only provides D3DMetal 3.0. | Download the **latest** GPTK4 DMG (June 2026) from Apple’s site. |
| **Performance drop (FPS < 60)** | The bottle is still set to **DXMT** while GPTK4 only improves D3DMetal. | Switch the bottle’s **Graphics** setting to **D3DMetal** (or keep DXMT and accept the memory‑saving trade‑off). |
| **App is “damaged” after signing** | The app still carries a `com.apple.provenance` xattr from a previous launch. | Delete the app bundle, re‑download the patched app, or run `xattr -drs com.apple.quarantine "$APP_PATH"` before signing. |
| **Performance regresses after upgrade** | The game is still using the **DXMT** backend (which uses less RAM but also less GPU utilisation). | Verify the bottle’s **Graphics** setting; switch to **D3DMetal** if you want the full MetalFX benefit. |

### Quick checklist before you launch

1. **macOS 27** (or newer) – GPTK4 won’t run on older releases.  
2. **Patched CrossOver app** (`CrossOver_Endfield_Patch.app`) – not the stock app.  
3. **GPTK4 payload** copied into the app’s `apple_gptk` folder.  
4. **Ad‑hoc signature** applied (`codesign --force --deep --sign -`).  
5. **Bottle graphics** set to **D3DMetal** (or keep DXMT if you prefer).  
6. **Launch** via the **Gryphline launcher** → **Launch with DirectX 11** (or via `scripts/launch-endfield.sh` with `-force-d3d11`).  

If any of the above is missing, the game will either crash on launch or fall back to a black screen.

---

## Related documentation

- **[installation.md](installation.md)** – full step‑by‑step guide for building the patched Wine, creating the bottle, and installing the game.  
- **[graphics-performance.md](graphics-performance.md)** – deep dive into the different graphics back‑ends (D3DMetal, DXMT, DXVK, Vulkan) and how GPTK4 interacts with them.  
- **[troubleshooting.md](troubleshooting.md)** – common failure modes (signature errors, white screens, black windows) and how to resolve them.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured numbers for 16 GB Macs, including the memory‑pressure freeze that GPTK4 helps avoid.  

---

## Summary

- **GPTK4 is optional** but gives you native DLSS, MetalFX, and a ~50 % RAM reduction.  
- It **requires macOS 27**, a **patched CrossOver app**, and manual installation of the D3DMetal 4 payload.  
- After copying the payload and re‑signing the app, set the bottle’s graphics backend to **D3D
