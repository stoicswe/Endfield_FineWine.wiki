# GPTK4 Upgrade — D3DMetal 4 for Arknights: Endfield

> **What this is:** An optional, advanced upgrade that replaces the bundled **D3DMetal 3.0** (GPTK 3.0) with Apple's **Game Porting Toolkit 4** D3DMetal 4.0, enabling DirectX 12 → Metal 4 translation, MetalFX frame-generation, and HDR.
>
> **⚠️ Evaluation-only software:** You must download GPTK4 yourself from Apple; it is never bundled or redistributed by this project.
>
> **macOS requirement:** GPTK4 is **macOS 27 (Sequoia) era software**. On macOS 26, stay on the bundled D3DMetal 3.0 — no action needed.

---

## Before you start

| Requirement | Detail |
|---|---|
| **macOS** | 27 (beta) — GPTK4 will not run on macOS 26 |
| **Patched CrossOver** | `CrossOver_Endfield_Patch.app` (built from this repo) |
| **GPTK4 DMG** | "Evaluation environment for Windows games 4.x" from [Apple's downloads](https://developer.apple.com/download/all/?q=game%20porting%20toolkit) |
| **Disk** | ~2 GB for the DMG and extracted `redist/lib/external/` |

> **Not needed for most users.** CrossOver 26.3's bundled D3DMetal 3.0 already runs Endfield well in DirectX 11 mode on tested hardware (M4 Pro / macOS 27.0). Upgrade only if you specifically need D3DMetal 4 features (DX12 → Metal 4, frame-generation, HDR).

---

## 1. Download GPTK4 from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → **Downloads**.
2. Search for **"Game Porting Toolkit"**.
3. Sign in with an Apple ID (a free Apple Developer account has historically been enough).
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x").
5. Mount the `.dmg` — it appears under `/Volumes/…`. Verify the contents:

```bash
ls /Volumes/

# You should see something like: "Evaluation environment for Windows games 4.0"

```bash

The DMG holds the D3DMetal redistributable in `redist/lib/external/`:

```bash
ls "/Volumes/Evaluation environment for Windows games 4.0/redist/lib/external/"

# D3DMetal.framework

# libd3dshared.dylib

```html

> **Keep the DMG mounted** for the upgrade steps below, or copy the `redist/lib/external/` folder to `~/Downloads/GPTK_4/` so later rebuilds pick it up without the DMG.

---

## 2. Apply the upgrade

Choose **one** method. The scripted method is recommended.

### Method A — Scripted (recommended)

Point `swap-into-crossover.sh` at the DMG's `redist/lib/external` and it rebuilds the patched app with D3DMetal replaced, Apple's signatures intact, and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/Evaluation environment for Windows games 4.0/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

Or, if you copied the folder locally:

```bash
GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

### Method B — Manual

Replace the two D3DMetal libraries inside the **patched** app (keep the `-old` backups), then re-seal:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Backup the stock 3.0 libraries

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy GPTK4's libraries from the mounted DMG

ditto --noextattr --noqtn "/Volumes/Evaluation environment for Windows games 4.0/redist/lib/external/" .

# Re-seal the bundle (editing the app broke its seal)

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Method C — CXPatcher / Procyon

[CXPatcher](https://github.com/italomandara/CXPatcher) (or its successor **Procyon**) can drop a GPTK `.dmg`'s D3DMetal into a CrossOver copy automatically:

1. Drag `CrossOver_Endfield_Patch.app` into CXPatcher/Procyon.
2. Enable **"Integrate D3DMetal (GPTK)"**.
3. Point it at the GPTK4 DMG.

> **Important:** These tools patch **graphics only**. You still need this project's Wine-module swap for the anti-cheat. Apply **both** to the same CrossOver copy (e.g., run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

---

## 3. Verify the upgrade

After the swap, confirm D3DMetal 4 is active:

```bash

# Check the framework version inside the patched app

mdls -name kMDItemVersion "/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework"
```bash

Launch Endfield in **DirectX 12** mode (the Gryphline launcher dropdown → "Launch with DirectX 12", or pass `-force-dx12`). With GPTK4, DX12 now routes to Metal 4 instead of failing through `vkd3d`.

> **Note:** The game must be running in DirectX 12 mode to benefit from D3DMetal 4. DirectX 11 mode still works and uses D3DMetal 3.0/4.0 depending on what's installed — the backend is selected per-process by `cxcompatdb.so`, not by the file swap.

---

## 4. Revert to D3DMetal 3.0

If GPTK4 causes issues (or you switch back to macOS 26), rebuild without GPTK:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

This restores the stock `D3DMetal.framework-old` / `libd3dshared.dylib-old` backups and re-seals the bundle.

---

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **"Operation not permitted"** when manually replacing files | macOS App Management protects launched apps | Use the scripted path (`GPTK_DIR=... ./scripts/swap-into-crossover.sh`) which builds a fresh copy |
| **Game still on D3DMetal 3.0 after upgrade** | Bottle backend is `d3dmetal` but the game is running DX11 | The swap replaced the framework; confirm with `mdls` above. If the game is on DX11, it uses whatever D3DMetal is present — upgrade to DX12 to test D3DMetal 4 |
| **White screen after upgrade** | GPTK4 + CrossOver 26.3 + DX12 may be unstable on your chip | Revert with `SKIP_GPTK=1`; stay on DX11 + D3DMetal 3.0 until CrossOver 27 or a newer point release |
| **Bundle fails to verify after manual edit** | `codesign` wasn't run or `FinderInfo` xattr remains | Re-run the manual re-seal steps: `xattr -rd com.apple.FinderInfo` then `codesign --force --sign - --preserve-metadata=entitlements` |
| **GPTK4 DMG not found** | Wrong volume name | Run `ls /Volumes/` to get the exact name, then set `GPTK_DIR` accordingly |

---

## 6. What GPTK4 actually changes

| Component | D3DMetal 3.0 (bundled) | D3DMetal 4.0 (GPTK4) |
|---|---|---|
| DirectX support | DX11 → Metal 3 | DX11 → Metal 3, **DX12 → Metal 4** |
| Frame-generation | None | **MetalFX** (spoofed as NVIDIA DLSS) |
| HDR | No | Yes |
| Shader model | SM6 via vkd3d (separate) | Native Metal 4 shader compiler |

> **Performance note:** D3DMetal's GPU-sync model adds CPU overhead, worst for modern D3D12 pipelines. On the reference M4 Pro, DX11 + D3DMetal 3.0 is the stable baseline. GPTK4's value is primarily enabling the DX12 → Metal 4 path and frame-generation — not speeding up DX11.

---

## See also

- **[graphics-performance.md](graphics-performance.md)** — Full graphics backend comparison, D3DMetal vs DXMT vs DXVK, and the Vulkan renderer experiment.
- **[installation.md](installation.md)** — Building the patched Wine and deploying into CrossOver (prerequisite for this upgrade).
- **[troubleshooting.md](troubleshooting.md)** — General failure modes, including the "damaged bundle" seal issue.
- **[13-working-solution.md](../project-information/13-working-solution.md)** — How the rpath fix and module swap work (the foundation this upgrade builds on).
- **[patcher-app/README.md](../patcher-app/README.md)** — FineWine Patcher.app GUI equivalent for the module swap.
