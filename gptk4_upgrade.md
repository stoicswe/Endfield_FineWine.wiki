# GPTK4 Upgrade Guide

> **Section:** User Guide  
> **Project:** Endfield_FineWine  
> **Applies to:** CrossOver 26.3 on Apple Silicon macOS  
> **Status:** Optional, advanced upgrade

---

## Overview

Apple's **Game Porting Toolkit 4 (GPTK4)** upgrades the D3DMetal graphics backend bundled with CrossOver from **D3DMetal 3.0 → D3DMetal 4**. This translates DirectX 12 directly to **Metal 4** (with MetalFX frame generation and HDR support), while DirectX 11 titles fall back to Metal 3.

For **Arknights: Endfield**, GPTK4 is **highly recommended** for the best experience. The documented performance gains (120 FPS on Max settings on an M4 Pro, ~50% RAM reduction versus the stock path) were achieved with GPTK4 installed.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!WARNING]
> **Apple's GPTK is evaluation-only software.** You must download it yourself from Apple; this project cannot bundle or redistribute it. Mount the DMG you supply — the tools only read from it.

---

## What GPTK4 Changes

| Component | CrossOver 26.3 Stock | With GPTK4 |
|---|---|---|
| **D3DMetal version** | 3.0 (= GPTK 3.0) | 4.0b2 (= GPTK 4) |
| **DirectX translation** | DX11/12 → Metal 3 | DX12 → Metal 4, DX11 → Metal 3 |
| **MetalFX** | Limited | Frame generation, HDR, upscaling |
| **DLSS (D3DMetal)** | Via MetalFX (NGX path) | Via MetalFX (improved NGX handling) |
| **macOS requirement** | 15 (Sequoia)+ | 27 (beta) era software |

> [!NOTE]
> GPTK4 upgrades the **D3DMetal backend only**. It does **not** affect DXMT (`-force-d3d11`), DXVK, or Vulkan rendering. If you play Endfield via DXMT (the recommended path), GPTK4 will not change your FPS or shader translation behavior.

---

## Prerequisites

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel is not supported |
| **macOS** | 15 (Sequoia) or newer; GPTK4 targets macOS 27 (beta) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Patched CrossOver** | `CrossOver_Endfield_Patch.app` already created via `scripts/swap-into-crossover.sh` or the FineWine Patcher.app |
| **Apple Developer account** | Free account historically sufficient to download GPTK |
| **Disk space** | ~2–4 GB for the DMG and extracted libraries |

---

## Step 1 — Download GPTK4 from Apple

1. Go to **[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)**.
2. Sign in with your Apple ID (a free Apple Developer account has historically been enough).
3. Navigate to the **Downloads** list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)).
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
5. Mount the `.dmg`. It appears under `/Volumes/`. Run `ls /Volumes/` to get its exact name.

> [!TIP]
> The DMG holds the D3DMetal redistributable in `redist/lib/external/`. You only need that folder — ignore the DMG's Homebrew/Wine path, which is for standalone GPTK.

---

## Step 2 — Apply GPTK4 to Your Patched CrossOver

Apply GPTK4 to the **patched copy** so you keep both the anti-cheat fixes **and** the newer D3DMetal payload.

### Method A — Scripted (Recommended)

The `swap-into-crossover.sh` script rebuilds the patched app with D3DMetal replaced, preserves Apple's signatures, and re-seals the bundle.

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

**Example:**

```bash
GPTK_DIR="/Volumes/Game Porting Toolkit 4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

You can copy the folder to your home directory so later rebuilds pick it up without the DMG:

```bash
mkdir -p ~/Downloads/GPTK_4/redist/lib/external
cp -r "/Volumes/<mounted volume>/redist/lib/external/"* \
  ~/Downloads/GPTK_4/redist/lib/external/
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

The script:
1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Swaps in the patched Wine modules (anti-cheat fixes).
3. Replaces `D3DMetal.framework` and `libd3dshared.dylib` in `lib64/apple_gpt/external/` with the GPTK4 versions.
4. Re-seals the bundle with an ad-hoc signature (`--preserve-metadata=entitlements`).
5. Verifies the bundle and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

### Method B — Manual

If you prefer to do it by hand (e.g. to audit each step):

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"

# Keep backups of the stock libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4 libraries in

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null

# Re-seal the bundle (editing broke its signature seal)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the **scripted path** (Method A), which builds a fresh copy.

> [!CAUTION]
> Do **not** copy the DMG's `redist/lib/wine/` DLLs. CrossOver has its own D3DMetal glue in `apple_gpt/wine/` (with native `.so` halves), and Apple's standalone-Wine DLLs are not interchangeable with it.

### Method C — FineWine Patcher.app GUI

The [FineWine Patcher.app](../patcher-app/README.md) can do this for you:

1. Mount the *"Evaluation environment for Windows games …"* DMG.
2. Open the Patcher app.
3. Select the optional **GPTK4 / D3DMetal** step.
4. The app detects the mounted DMG and installs it into the copy it creates (only `lib64/apple_gpt/external/` is replaced).
5. It is never bundled or redistributed — the app reads the DMG you supplied.

### Method D — CXPatcher / Procyon (Alternative)

[CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK DMG's D3DMetal into a CrossOver copy automatically (drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK DMG). Its author has moved **GPTK4** support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4.

These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat. Apply **both** to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

---

## Step 3 — Verify the Installation

After applying GPTK4, confirm the patched app verifies and the new backend is active:

```bash

# 1. Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Check the D3DMetal version in the patched app

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external/

# 3. Launch the game and check the backend

# In CrossOver: Bottle → Advanced Settings → Graphics → should show D3DMetal

# Or check cxbottle.conf:

grep CX_GRAPHICS_BACKEND \
  ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf
```yaml

Expected output in the bottle config:

```yaml
"CX_GRAPHICS_BACKEND" = "d3dmetal"
```yaml

---

## Performance Expectations

| Configuration | Expected FPS (M4 Pro, 24 GB) | Notes |
|---|---|---|
| D3DMetal 3.0 (stock) + DX11 | Playable | Baseline, works out of the box |
| D3DMetal 4 (GPTK4) + DX11 | **~120 FPS Max settings** | Best tested result, ~50% less RAM |
| DXMT + `-force-d3d11` | ~120 FPS | Independent of GPTK4; recommended for 16 GB Macs |

> [!IMPORTANT]
> **16 GB Macs:** Endfield fits, but only just — the game's GPU allocations share unified memory with everything else. GPTK4/D3DMetal uses more RAM than DXMT. On 16 GB machines, prefer **DXMT** (`-force-d3d11`) for memory headroom, and use **TAAU** or **AMD FSR3** for upscaling. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## Important Caveats & Compatibility

### macOS Version

GPTK4 is **macOS 27-era software**. On **macOS 26**, stay on CrossOver's bundled **D3DMetal 3.0** — no action needed. GPTK4 in CrossOver 26.3 (D3DMetal 4.0b2) runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified 2026-09-23).

### Backups

Keep the `-old` / `external.cxorig` backups and be ready to revert. `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with the stock 3.0.

### DLSS

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

### Licensing

- GPTK4 is Apple's evaluation software — download it yourself; do not redistribute.
- This project's source does not include GPTK4.
- Built artifacts bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0).

---

## Troubleshooting

| Issue | Solution |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | The bundle's signature seal is broken. Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **"Operation not permitted" when modifying the app** | App Management protects apps that have been launched. Use the scripted path, which builds a fresh copy. |
| **Game still shows stock D3DMetal 3.0** | Verify you applied GPTK4 to the **patched** app, not the stock `CrossOver.app`. Check `codesign --verify` and the `external/` folder contents. |
| **White/blank screen after GPTK4 install** | The game may have reset its renderer to DirectX 12. Launch with `-force-d3d11` (DirectX 11) or use Vulkan. See [troubleshooting.md](troubleshooting.md). |
| **macOS refuses to run swapped binaries** | Every Mach-O must carry at least an ad-hoc signature on Apple Silicon. Ensure you ran `codesign --force --sign -` on the bundle. |

---

## Related Documentation

- [Installation & Setup](installation.md) — Full requirements, building patched Wine, deploying into CrossOver, creating the bottle, and launching the game.
- [Graphics & Performance](graphics-performance.md) — Graphics backends (D3DMetal, DXMT, DXVK), the optional GPTK4 upgrade, and measured performance numbers.
- [Hardware Specs & Real-World Performance](performance.md) — Per-chip FPS targets, thermal behavior, swap pressure, and optimization tips.
- [Troubleshooting](troubleshooting.md) — Common failures and fixes (damaged bundle, white screen, error 1114, etc.).
- [Technical Architecture](technical.md) — Deep dive into Rosetta 2 fixes, anti-cheat ports, and graphics translation.
- [FineWine Patcher.app](../patcher-app/README.md) —
