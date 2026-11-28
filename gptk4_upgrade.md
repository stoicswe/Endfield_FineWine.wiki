# GPTK4 Upgrade Guide

> **Section:** User Guide · **Page:** `gptk4_upgrade` · **Project:** Endfield_FineWine  
> **Applies to:** FineWine Patcher (patched CrossOver 26.3) · **Status:** Optional, advanced upgrade

Apple's **Game Porting Toolkit 4 (GPTK4)** upgrades the D3DMetal graphics backend inside your patched CrossOver copy from D3DMetal 3.0 to D3DMetal 4. It is **not required** to run Arknights: Endfield, but it is **highly recommended** for the best performance and lowest memory usage on Apple Silicon.

This page walks you through downloading GPTK4 from Apple, applying it to your patched CrossOver build, and verifying the result.

---

## 1. Overview

### What GPTK4 is

GPTK4 is Apple's **Game Porting Toolkit 4**, released June 2026. Its D3DMetal 4 translator converts **DirectX 12 → Metal 4** (Apple's newest graphics API), with DirectX 11 titles falling back to Metal 3. When integrated into CrossOver, it replaces the bundled D3DMetal 3.0 payload.

### What it changes in Endfield_FineWine

| Component | Stock CrossOver 26.3 | With GPTK4 |
|---|---|---|
| D3DMetal backend | 3.0 | 4.0 (via GPTK4) |
| Graphics API translation | DirectX → Metal 3 | DirectX 12 → Metal 4 / DX11 → Metal 3 |
| DLSS via MetalFX | Available (D3DMetal) | Available (D3DMetal 4) |
| Typical RAM usage (M4 Pro, Max settings) | ~16 GB | ~8–12 GB |
| Typical FPS (M4 Pro, Max settings) | Playable, lower | ~120 FPS |

### What it does **not** change

- **GPTK4 is not a DXMT dependency.** DXMT (DirectX 11 → Metal) has its own implementation and does not load D3DMetal. If you use the DXMT backend, GPTK4 will not change your DXMT FPS or shader translation behaviour.
- **It does not fix the ACE anti-cheat.** The anti-cheat compatibility comes from the Wine module swap (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), which is separate from the graphics payload.
- **It is not bundled or redistributed.** Apple's GPTK is evaluation-only software. You must download it yourself from Apple; this repository and the FineWine Patcher app never ship it.

> [!IMPORTANT]  
> The performance gains documented in this project (120 FPS on Max settings, ~50% RAM reduction on the reference M4 Pro) were achieved **with GPTK4 installed**. Without it, you may see significantly worse performance and shader translation issues.

---

## 2. Prerequisites

Before starting, confirm you have:

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | **macOS 27 (beta)** or newer is required for GPTK4. On macOS 26, stay on the bundled D3DMetal 3.0 — no action needed. |
| **Patched CrossOver** | `/Applications/CrossOver_Endfield_Patch.app` must already exist (CrossOver 26.3 with the FineWine module swap applied). See [installation.md](installation.md) and [troubleshooting.md](troubleshooting.md). |
| **Apple Developer account** | A free Apple Developer account has historically been enough to download GPTK. Sign in at [developer.apple.com](https://developer.apple.com/). |
| **Disk space** | ~2–4 GB for the GPTK DMG and extracted files. |
| **Xcode Command Line Tools** | `xcode-select --install` (needed for `ditto`, `codesign`, `install_name_tool`). |

> [!NOTE]  
> The FineWine Patcher.app can perform the GPTK4 installation for you via its optional **GPTK4 / D3DMetal** step. The manual steps below are the shell-script equivalent if you prefer the command line or a CXPatcher/Procyon workflow.

---

## 3. Step 1 — Download GPTK4 from Apple

1. Go to **[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)** → the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)).
2. Sign in with your Apple ID.
3. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
4. Mount the `.dmg`. It appears under `/Volumes/`. Run `ls /Volumes/` to get its exact name.

The DMG holds the D3DMetal redistributable in `redist/lib/external/`. Only `redist/lib/external/` and the DLLs in `redist/lib/wine/x86_64-windows/` are needed — ignore the DMG's Homebrew/Wine path, which is for standalone GPTK.

> [!WARNING]  
> **Apple's GPTK is evaluation-only software — you may not redistribute it.** The FineWine Patcher app reads the DMG you supply and never bundles it.

---

## 4. Step 2 — Apply GPTK4 to your patched CrossOver

Apply GPTK4 to the **patched** copy so you keep both the anti-cheat fixes **and** GPTK4. Your original `/Applications/CrossOver.app` is never changed.

### Method A — Scripted (recommended)

From the repository root, point the swap script at the mounted DMG's `redist/lib/external`:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script:
1. Stages a fresh copy of CrossOver 26.3.
2. Swaps in the patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
3. Replaces `D3DMetal.framework`, `libd3dshared.dylib`, and the D3DMetal DLLs with the GPTK4 versions (Apple's signatures intact).
4. Re-seals the bundle with an ad-hoc signature and verifies it.
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

> [!TIP]  
> Copy the DMG's whole `redist/lib` to `~/Downloads/GPTK_4/redist/lib` once. The script's default `GPTK_DIR` is its `external` subfolder, so later rebuilds pick it up without needing the DMG mounted again.

### Method B — Manual (audit / advanced)

If you prefer to do it by hand:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# 1. Replace the D3DMetal framework and shared library

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 2. Replace the Wine-side D3DMetal DLLs

cd ../wine
mv x86_64-windows x86_64-windows-old
mv x86_64-unix x86_64-unix-old
mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done
cd - >/dev/null

# 3. Re-seal the bundle (editing broke its code signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]  
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path (Method A), which builds a fresh copy instead of editing a launched bundle.

---

## 5. Step 3 — Verify the installation

After applying GPTK4, confirm the patched app is intact and using the new backend:

```bash

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "signature OK"

# Check which D3DMetal version is active

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal | grep -i version
```text

Then launch the game through the patched app and check the CrossOver log for:

```yaml
set_graphics_backend using d3dmetal as the graphics backend
```yaml

If you see `HACK: redirecting nvngx.dll to D3DMetal original`, the D3DMetal DLSS path is active.

---

## 6. Configuration notes

### DXMT vs D3DMetal with GPTK4

| Backend | GPTK4 effect | Recommendation |
|---|---|---|
| **D3DMetal** | Directly upgraded to D3DMetal 4 (Metal 4 for DX12, Metal 3 for DX11) | Use with `-force-d3d11` for Endfield |
| **DXMT** | **None** — DXMT does not load D3DMetal | Unaffected by GPTK4; use TAAU/FSR3 or DXMT with the NGX fix for DLSS |

Endfield runs best on **DirectX 11** under CrossOver 26.3. Launch it with the Gryphline launcher's **Launch with DirectX 11** (passes `-force-d3d11`). DirectX 12 fails under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL shaders → white screen).

### DLSS under D3DMetal with GPTK4

- Enable the bottle's **DLSS (MetalFX)** toggle (`D3DM_ENABLE_METALFX=1`) and select DLSS in the game's graphics settings.
- D3DMetal presents the GPU as an NVIDIA adapter, so the game offers DLSS.
- On a 16 GB Mac, DLSS via MetalFX can reduce GPU memory pressure compared to native resolution.

> [!IMPORTANT]  
> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is not loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behaviour.

---

## 7. Version compatibility

| GPTK version | CrossOver DLLs needed | Notes |
|---|---|---|
| 4.0b1 | CrossOver 26.3's 3.0 DLLs work | Original tested config (verified 2026-09-23 on M4 / macOS 27.0) |
| 4.0b2 | CrossOver 26.3's 3.0 DLLs work | Stable; recommended if available |
| 4.0b3 and later | **Must** use the matching DLLs from the same GPTK DMG | Their DLLs call into the framework through a jump table; 3.0 DLLs pass garbage and crash `d3d11.dll` on load |
| CrossOver 27 app | Ships D3DMetal 4.0b3 with matching DLLs | Can be used as a GPTK source |

The patcher and `swap-into-crossover.sh` install the DMG's DLLs automatically and **refuse** a 4.0b3+ framework without them.

> [!WARNING]  
> Keep the `-old` / `external.cxorig` backups and be ready to revert. `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with the stock D3DMetal 3.0.

---

## 8. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `"CrossOver_Endfield_Patch is damaged and can't be opened"` | Broken bundle seal after editing | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. Do not just delete the seal. |
| Binaries killed with exit 137 | Signature seal missing or broken | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| DirectX 11 programs crash inside `d3d11.dll` (loader lock hang) | D3DMetal 4.0b3+ framework mixed with CrossOver 26.3's 3.0 DLLs | Re-patch with the GPTK DMG mounted (matching DLLs installed), or downgrade to 4.0b2. The patcher shows **Repair D3DMetal** for mixed copies. |
| Game still uses D3DMetal 3.0 | GPTK4 not applied to the patched copy | Verify `/Applications/CrossOver_Endfield_Patch.app` (not the stock app) was targeted. Check
