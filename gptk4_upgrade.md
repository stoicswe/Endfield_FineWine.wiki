# GPTK4 / D3DMetal 4 Upgrade

> **Section:** User Guide · **Project:** Endfield_FineWine · **Applies to:** CrossOver 26.3 on Apple Silicon macOS

Upgrading to Apple's **Game Porting Toolkit 4 (GPTK4)** replaces CrossOver's bundled **D3DMetal 3.0** with **D3DMetal 4**, the DirectX-to-Metal translation layer that powers the D3DMetal graphics backend. This page covers what GPTK4 is, when to use it, how to install it safely into your patched CrossOver copy, and the caveats that come with it.

---

## 1. What GPTK4 Does

| Component | CrossOver 26.3 (stock) | With GPTK4 |
|---|---|---|
| **D3DMetal version** | 3.0 (= GPTK 3.0) | 4.0b2 / 4.0b3 (= GPTK 4) |
| **DirectX target** | DirectX 11/12 → Metal 3 | DirectX 12 → Metal 4 (DX11 falls back to Metal 3) |
| **MetalFX** | Basic upscaling | Frame generation, HDR, improved temporal scaling |
| **Recommended macOS** | 15 (Sequoia) or newer | 27 (beta) era software |

> [!IMPORTANT]
> **GPTK4 is optional.** Endfield runs well on the stock D3DMetal 3.0 that CrossOver 26.3 already bundles. The documented 120 FPS results on M4 Pro were achieved with GPTK4, but the game is playable without it. Treat GPTK4 as an **advanced, optional upgrade** — not a requirement.

> [!IMPORTANT]
> **GPTK4 does not affect DXMT.** DXMT (`-force-d3d11`) is its own independent D3D11→Metal path and does not load D3DMetal. If you use DXMT, installing GPTK4 will not change DXMT FPS or shader translation behaviour.

---

## 2. Prerequisites

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer. **GPTK4 targets macOS 27 (beta).** On macOS 26, stay on the bundled D3DMetal 3.0. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Patched CrossOver** | `/Applications/CrossOver_Endfield_Patch.app` created by `scripts/swap-into-crossover.sh` or the FineWine Patcher app |
| **GPTK DMG** | Apple's *"Evaluation environment for Windows games …"* DMG, downloaded yourself from Apple |
| **Disk space** | ~1–2 GB additional for the GPTK payload inside the app bundle |

> [!WARNING]
> **Apple's GPTK is evaluation-only software.** You must download it yourself; this project **cannot** bundle or redistribute it. The patcher and scripts only *read* the DMG you supply.

---

## 3. Download GPTK4 from Apple

1. Go to **[developer.apple.com/games/game-porting-toolkit/](https://developer.apple.com/games/game-porting-toolkit/)**.
2. Sign in with an Apple ID (a free Apple Developer account has historically been enough).
3. Open the **Downloads** list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)).
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
5. Mount the `.dmg`. It appears under `/Volumes/…` — run `ls /Volumes/` to get its exact name.

The DMG contains the D3DMetal redistributable in `redist/lib/external/` and the matching Windows-side DLLs in `redist/lib/wine/`.

---

## 4. Installation Methods

### Method A: FineWine Patcher.app (Recommended)

The [FineWine Patcher.app](../patcher-app/README.md) can install GPTK4 for you:

1. Launch **FineWine Patcher.app**.
2. Select your CrossOver 26.3 app on the main page.
3. Choose **Automated Setup…** or the optional **GPTK4 / D3DMetal** step.
4. When prompted, mount the GPTK DMG. The patcher detects it and installs D3DMetal 4 into the copy it creates.
5. The patcher never bundles the DMG contents — it reads from your mounted volume only.

### Method B: `swap-into-crossover.sh` (Scripted)

Point the swap script at the mounted DMG's `external` folder:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script:
- Copies `/Applications/CrossOver.app` into a staging folder
- Swaps in the patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- Replaces `D3DMetal.framework` and `libd3dshared.dylib` with the GPTK 4 versions
- Copies the matching Windows-side DLLs from `redist/lib/wine/`
- Re-seals the bundle with an ad-hoc signature and verifies it
- Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

> **Tip:** Copy the DMG's whole `redist/lib` to `~/Downloads/GPTK_4/redist/lib` so later rebuilds pick it up without needing the DMG mounted.

### Method C: CXPatcher / Procyon (Third-Party GUI)

[CXPatcher](https://github.com/italomandara/CXPatcher) and its successor [Procyon](https://github.com/italomandara/Procyon) can drop a GPTK DMG's D3DMetal into a CrossOver copy automatically. These tools patch **graphics only** — you still need this project's Wine-module swap for the anti-cheat fixes. Apply **both** to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

---

## 5. Manual Installation (Step-by-Step)

If you prefer to do it by hand to understand or audit the process:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Back up the stock D3DMetal 3.0 framework and shared library

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Install GPTK 4 framework and shared library (Apple's signatures intact)

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Replace the Windows-side D3DMetal DLLs with the matching GPTK 4 set

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Each x86_64-unix/*.so is just a link to external/libd3dshared.dylib

for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

cd - >/dev/null

# Re-seal the bundle (editing broke its code signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify before launching — a broken seal gets the app flagged as "damaged"

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path instead, which builds a fresh copy.

---

## 6. Version Compatibility & DLL Matching (Critical)

D3DMetal 4.0b3 and later **must** be installed with their own matching DLLs. Their DLLs call into the framework through a jump table, and CrossOver 26.3's D3DMetal 3.0 DLLs pass it garbage — every DirectX 11 program crashes inside `d3d11.dll` as it loads.

| GPTK Version | Framework | DLLs Required | Works with CrossOver 26.3 DLLs? |
|---|---|---|---|
| 4.0b1 | ✅ | 3.0 DLLs OK | ✅ Yes |
| 4.0b2 | ✅ | 3.0 DLLs OK | ✅ Yes (original tested config) |
| 4.0b3+ | ✅ | **4.0b3+ DLLs required** | ❌ No — will crash |
| CrossOver 27 | 4.0b3 | Matching 4.0b3 DLLs | ✅ Yes (matched set) |

The patcher and `swap-into-crossover.sh` install the DMG's DLLs automatically and **refuse** a 4.0b3+ framework without them.

---

## 7. Configuring the Bottle

After installing GPTK4, configure your bottle to use the D3DMetal backend:

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Or update an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

The `cxbottle.conf` keys that matter:

| Key | Value | Purpose |
|---|---|---|
| `CX_GRAPHICS_BACKEND` | `d3dmetal` | Select the D3DMetal backend |
| `D3DM_ENABLE_METALFX` | `1` | Enable DLSS upscaling via MetalFX |
| `WINEMSYNC` | `1` | Enable MSync |

Then launch the game from the Gryphline launcher and choose **Launch with DirectX 11** from the dropdown next to Start.

> [!NOTE]
> GPTK4 upgrades the **D3DMetal** backend. If you are using **DXMT** (`-force-d3d11`), GPTK4 is not loaded by DXMT and will not affect DXMT rendering. Keep GPTK4 optional when using DXMT.

---

## 8. Performance Impact

Measured on the reference **M4 Pro** (MacBook Pro, 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

| Metric | D3DMetal 3.0 (stock) | D3DMetal 4 (GPTK4) |
|---|---|---|
| **Max Settings FPS** | Playable | **~120 FPS** (with `-force-d3d11` + DXMT/D3DMetal) |
| **RAM Usage** | ~16 GB | ~8–12 GB (~50% reduction) |
| **Thermals** | ~90 °C | Similar (CPU/RAM bound, not GPU) |

> [!TIP]
> The performance gains documented here were achieved with GPTK4 installed. Without it, you may see significantly worse performance and shader translation issues, particularly on memory-constrained Macs.

See **[docs/performance.md](performance.md)** and **[docs/14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** for full breakdowns.

---

## 9. Caveats & Known Issues

### macOS Version Requirements

- **macOS 27 (beta):** GPTK4 is designed for this. D3DMetal 4.0b2 ("Evaluation environment for Windows games 4.0 beta 2") installed with `swap-into-crossover.sh` runs Endfield in DX11 mode on an M4 / macOS 27.0 (verified 2026-09-23).
- **macOS 26:** Stay on the bundled **D3DMetal 3.0**. GPTK4 is macOS 27-era software.

### CrossOver Version

- **CrossOver 26.3:** GPTK4 4.0b1 and 4.0b2 run with CrossOver's 3.0 DLLs. 4.0b3+ requires matching DLLs.
- **CrossOver 27 / Procyon:** May be a smoother route for GPTK4, as CrossOver 27 ships D3DMetal 4.0b3 with matching DLLs in `lib/apple_gptk/`.

### The "Damaged App" Dialog

If you see *"CrossOver_Endfield_Patch is damaged and can't be opened"* repeatedly, or binaries are killed with exit 137, the patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.

If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Reverting to Stock D3DMetal 3.0

Keep the `-old` / `external.cxorig` backups and be ready to revert:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

This rebuilds with the stock 3.0 payload.

---

## 10. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Every DirectX 11 program crashes in `d3d11.dll` | D3DMetal 4.0b3+ framework paired with Cross
