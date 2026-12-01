# GPTK4 / D3DMetal 4 Upgrade

Apple's **Game Porting Toolkit 4 (GPTK4)** upgrades the D3DMetal graphics backend that ships inside your patched CrossOver from **D3DMetal 3.0 → 4**, moving the DirectX 12 → **Metal 4** path up to date and adding MetalFX frame generation and HDR on the newest hardware.

This page covers what GPTK4 does and does not change, when you actually need it, and how to install, verify, and revert it. It is an **optional, advanced** upgrade — the game runs without it.

> [!IMPORTANT]
> **GPTK4 is evaluation-only software.** You must download it yourself from Apple, and it **cannot be redistributed**. This repository and the FineWine Patcher never bundle GPTK4 — the patcher only reads a DMG *you* supply. See [Apple's Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/).

---

## Do you need GPTK4?

Not always. The answer depends on which graphics backend your bottle uses.

| Your setup | Does GPTK4 help? |
|---|---|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` | **No.** DXMT has its own D3D11 → Metal implementation and does **not** load D3DMetal. GPTK4 changes nothing on this path. |
| **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) | **Yes.** GPTK4 replaces the D3DMetal payload this backend loads (3.0 → 4). |
| **macOS 26 (Tahoe)** | **No action needed.** CrossOver 26.3's bundled D3DMetal 3.0 is the matched version for macOS 26. |

> [!NOTE]
> **GPTK4 is not a DXMT dependency.** The headline performance figures for Endfield (about 120 FPS, roughly half the RAM of the D3DMetal path) come from the **DXMT + `-force-d3d11`** configuration, which does not touch D3DMetal at all. If you are on DXMT, GPTK4 will not change your frame rate or shader-translation behaviour. See [graphics-performance.md](graphics-performance.md) and [technical.md](technical.md#graphics-translation-pipeline).

In short: install GPTK4 only if you are deliberately running the **D3DMetal** backend on **macOS 27** and want the newest Metal 4 path.

---

## Requirements

| | |
|---|---|
| **Mac** | Apple Silicon (M-series) only. Intel is not supported. |
| **macOS** | **27 (beta) or newer** for GPTK4 (Metal 4). On macOS 26, stay on the bundled D3DMetal 3.0. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | A **licensed** install of **26.3**, already patched by FineWine. GPTK4 must be applied to the **patched** copy so you keep both the anti-cheat fixes *and* GPTK4. |
| **The GPTK DMG** | Apple's **"Evaluation environment for Windows games 4.x"**, downloaded by you. |

If you have not yet produced a patched CrossOver copy, do that first — see [installation.md](installation.md).

---

## Step 1 — Download from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit) and open the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)). Sign in with an Apple ID (a free Apple Developer account has historically been enough).
2. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x"). Its DMG holds the D3DMetal redistributable in `redist/lib/external/`.
3. Mount the `.dmg`. It appears under `/Volumes/…` — run `ls /Volumes/` to get its exact name.

```bash
ls /Volumes/

# Example output:  "Evaluation environment for Windows games 4.0 beta 2"

```bash

> [!TIP]
> To avoid re-mounting the DMG on every rebuild, copy the whole `redist/lib` folder somewhere permanent. The swap script's default `GPTK_DIR` is `~/Downloads/GPTK_4/redist/lib/external`:
> ```bash
> ditto --noextattr --noqtn "/Volumes/<GPTK volume>/redist/lib" ~/Downloads/GPTK_4/redist/lib
> ```

---

## Step 2 — Apply it to the patched CrossOver copy

Choose the method that fits how you work. All of them apply GPTK4 to the **patched** copy (`/Applications/CrossOver_Endfield_Patch.app`) so the anti-cheat module swap is preserved.

### Method A — FineWine Patcher app (recommended, no developer tools)

The [FineWine Patcher.app](../patcher-app/README.md) has a dedicated **GPTK4 / D3DMetal** step:

1. Open the patcher and mount the GPTK DMG (as in Step 1).
2. Choose **Automated Setup…**. It creates the patched copy, then offers the **GPTK4 / D3DMetal 4** replacement — it links to Apple's download page and detects a mounted DMG. It installs the framework into `lib64/apple_gptk/external/` **and** the matching D3DMetal DLLs from the DMG's `redist/lib/wine/`.
3. Continue through bottle creation and game installation as normal.

**Create Patched Copy…** does only the module swap; to add GPTK4 to an existing patched copy, use the scripted or manual method below, or the patcher's **Repair D3DMetal** action.

### Method B — Scripted (`swap-into-crossover.sh`)

Point the swap script at the DMG's `redist/lib/external`. It rebuilds the patched app with D3DMetal and its DLLs replaced (Apple's signatures intact) and the bundle re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

The script installs the DMG's DLLs automatically and **refuses a 4.0b3+ framework without them** (see [Version compatibility](#version-compatibility--the-dll-matching-rule)).

### Method C — Manual (auditable)

Replace the two D3DMetal libraries and the D3DMetal DLLs (keep the `-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework   D3DMetal.framework-old
mv libd3dshared.dylib   libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"   # editing the app broke its seal
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!NOTE]
> The folder is `apple_gptk` (with a trailing **k**). Only `redist/lib/external/` and the DLLs in `redist/lib/wine/x86_64-windows/` are needed — ignore the DMG's Homebrew/Wine path, which is for *standalone* GPTK. The DLLs go into `apple_gptk/wine/`, **never** into `lib/wine/`.

> [!WARNING]
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path (Method B), which builds a fresh copy.

### Method D — CXPatcher / Procyon (graphics only)

[CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK DMG's D3DMetal into a CrossOver copy automatically (drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK DMG). Its author has moved **GPTK4** support to the successor **[Procyon](https://github.com/italomandara/Procyon)** — use Procyon's pre-release for GPTK4.

These tools patch **graphics only**; you still need this project's Wine-module swap for the anti-cheat, so apply **both** to the same CrossOver copy (for example, run `swap-into-crossover.sh` on the CXPatcher/Procyon output).

---

## Step 3 — Verify the installation

Confirm the framework and DLLs landed and the bundle still verifies:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"

# Framework version (expect a 4.x D3DMetal)

ls -la "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework"

# DLLs present alongside the framework

ls "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/wine/x86_64-windows/"

# Bundle seal intact

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

Then launch the game from the **patched** app and, in the Gryphline launcher, use **Launch with DirectX 11** (or your D3DMetal backend). See [installation.md §5](installation.md#5-run-the-game).

---

## Version compatibility — the DLL matching rule

D3DMetal's Windows-side DLLs and its framework must come from the **same release**. From **4.0b3 onward**, Apple's DLLs reach the framework through a jump table; CrossOver 26.3's stock 3.0 DLLs pass it garbage, and every DirectX 11 program then crashes inside `d3d11.dll` as it loads and hangs on Wine's loader lock.

| Framework | Runs with CrossOver's stock 3.0 DLLs? | Notes |
|---|---|---|
| 3.0 (bundled) | ✅ Yes | The default; matched for macOS 26. |
| 4.0b1 | ✅ Yes | The original tested configuration. |
| 4.0b2 | ✅ Yes | Verified running Endfield in DX11 on M4 / macOS 27.0. |
| **4.0b3 and later** | ❌ **No** | Must be installed **with its own DLLs** (the `redist/lib/wine` set). A CrossOver 27 app also works as a source — it ships a matched 4.0b3 set in `lib/apple_gptk/`. |

The FineWine Patcher and `swap-into-crossover.sh` install the DMG's DLLs automatically and **refuse a 4.0b3+ framework without them**. If a copy already ended up with a mismatched pair, the patcher shows **Repair D3DMetal**; Automated Setup repairs it on its own. See [project-information/18-d3dmetal-glue-m
