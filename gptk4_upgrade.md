# GPTK4 / D3DMetal 4 Upgrade

This guide covers the optional upgrade of Apple's **Game Porting Toolkit 4 (GPTK4)** — the
`D3DMetal 4` graphics payload used by the **FineWine Patcher** (patched CrossOver). GPTK4 is an
advanced, opt-in step that replaces CrossOver 26.3's bundled **D3DMetal 3.0** with **D3DMetal 4**
(DirectX 12 → **Metal 4**, MetalFX frame generation, HDR).

> [!IMPORTANT]
> **You may not need GPTK4 at all.** CrossOver 26.3 already ships **D3DMetal 3.0**, and
> **Arknights: Endfield** runs well on it in **DirectX 11** mode on the reference Apple M4 Pro /
> macOS 27 setup. GPTK4 is **macOS 27-era software** — treat it as an optional, experimental upgrade,
> not a requirement. On **macOS 26**, stay on the bundled D3DMetal 3.0.

For the full graphics picture (backends, renderers, and when to force DirectX 11), see
[graphics-performance.md](graphics-performance.md). For how the CrossOver patches work, see
[technical.md](technical.md).

---

## What GPTK4 is — and what it is not

| | Detail |
|---|---|
| **What it is** | Apple's "Evaluation environment for Windows games 4.x" DMG, holding **D3DMetal 4** and its Wine glue DLLs |
| **What it upgrades** | The **D3DMetal** backend only (DirectX 11/12 → Metal) |
| **What it does *not* touch** | **DXMT** — DXMT has its own D3D11 → Metal implementation and never loads D3DMetal |
| **Licensing** | Evaluation-only. **Download it yourself; it may not be redistributed.** This repo never bundles it |
| **Requirements** | Apple Silicon, **macOS 27 (beta)** + Metal 4, Rosetta 2, a licensed CrossOver 26.3 |

> [!NOTE]
> **GPTK4 is not a DXMT dependency.** The headline performance figures for Endfield
> (**~120 FPS, ~8–12 GB RAM**) come from the **DXMT + `-force-d3d11`** path, which does **not** load
> D3DMetal. Installing GPTK4 changes only the *separate* D3DMetal path. Do not expect GPTK4 to change
> DXMT frame rates or shader behaviour. See [performance.md](performance.md) and
> [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Should you install it?

- **On macOS 26** → **No.** The bundled D3DMetal 3.0 is the matched version; nothing to do.
- **On macOS 27, playing in DirectX 11 via DXMT** → **Optional.** DXMT ignores D3DMetal entirely.
- **On macOS 27, using the D3DMetal backend** (e.g. for a DirectX 12 title, or if you prefer the
  D3DMetal path) → **Yes**, GPTK4 brings Metal 4, MetalFX frame generation and HDR to that path.

---

## Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | **27 (beta)** with Metal 4 for GPTK4. On 26, use the bundled D3DMetal 3.0. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | Licensed **26.3**, or a CrossOver 27 app as the source (it ships D3DMetal 4.0b3 with matching DLLs). |
| **GPTK DMG** | Apple's "Evaluation environment for Windows games 4.x", downloaded and mounted by you. |

---

## Cautions — read before you start

> [!WARNING]
> **D3DMetal 4.0b3 and later must be installed together with their own glue DLLs.** From 4.0b3 on,
> Apple's DLLs reach the framework through a jump table. CrossOver 26.3's D3DMetal **3.0** DLLs use
> `__wine_unix_call` instead, so a 4.0b3+ framework over 3.0 DLLs crashes **every** DirectX 11
> program inside `d3d11.dll` as it loads, then hangs on Wine's loader lock. The Patcher and
> `swap-into-crossover.sh` install the DMG's DLLs automatically and **refuse** a 4.0b3+ framework
> without them. Versions **4.0b1** and **4.0b2** still run on CrossOver's 3.0 DLLs.

- **Apply GPTK4 to the *patched* copy**, so you keep both the anti-cheat fixes **and** GPTK4.
- Keep the `-old` / `external.cxorig` backups the scripts make, and be ready to revert
  ([Revert / uninstall](#revert--uninstall)).
- The payload folder is `apple_gptk` — with a trailing **k**. Only `redist/lib/external/` and the
  DLLs in `redist/lib/wine/x86_64-windows/` are needed; ignore the DMG's Homebrew/Wine path (that is
  for *standalone* GPTK).

---

## Step 1 — Download GPTK4 from Apple

1. Go to [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
   → the Downloads list ([search "Game Porting Toolkit"](https://developer.apple.com/download/all/?q=game%20porting%20toolkit)).
2. Sign in with an Apple ID (a free Apple Developer account has historically been enough).
3. Download **"Evaluation environment for Windows games 4.x"** — its DMG holds the D3DMetal
   redistributable in `redist/lib/external/` and the glue DLLs in `redist/lib/wine/`.
4. Mount the `.dmg` (it appears under `/Volumes/…`; run `ls /Volumes/` to get its exact name).

---

## Step 2 — Install it

There are three ways. **The FineWine Patcher is recommended** — it needs no developer tools and
handles the DLL/framework matching for you.

### Method A — FineWine Patcher (recommended)

The [FineWine Patcher](https://github.com/stoicswe/Endfield_FineWine/blob/main/patcher-app/README.md)
reads the DMG you mounted and installs D3DMetal 4 into the copy it creates. It is **never** bundled
or redistributed — the app only reads the DMG you supplied.

1. Open **FineWine Patcher** with the GPTK DMG mounted.
2. Choose **Automated Setup…**. It:
  - creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`),
  - offers the optional **GPTK4 / D3DMetal 4** replacement (with a link to Apple's download page and
     mounted-DMG detection),
  - creates the bottle and starts the Gryphline installer.
3. To patch an **existing** copy instead, use **Create Patched Copy…** and let the GPTK step run, or
   use **Repair D3DMetal** if the copy was patched before the glue-DLL fix (see below).

> [!TIP]
> **Repair D3DMetal.** A copy that mixes a 4.0b3+ framework with 3.0 DLLs (or the reverse) is shown
> with a **Repair D3DMetal** button. Automated Setup repairs it automatically before creating a
> bottle. The repair prefers glue built for that exact framework (matched by hash) from a mounted DMG
> or a CrossOver 27 app in `/Applications`; otherwise it restores CrossOver's stock 3.0 framework.

### Method B — Scripted (`swap-into-crossover.sh`)

Point the swap script at the DMG's `redist/lib/external`. It rebuilds the patched app with D3DMetal
and its DLLs (from the sibling `redist/lib/wine`) replaced, Apple's signatures intact, and the bundle
re-sealed:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

To make later rebuilds pick it up without the DMG, copy the DMG's whole `redist/lib` to
`~/Downloads/GPTK_4/redist/lib` (the script's default `GPTK_DIR` is its `external`):

```bash
ditto --noextattr --noqtn "/Volumes/<mounted GPTK volume>/redist/lib" ~/Downloads/GPTK_4/redist/lib
./scripts/swap-into-crossover.sh    # now uses ~/Downloads/GPTK_4/redist/lib/external by default
```bash

### Method C — Manual (auditable)

If you prefer to do it by hand, replace the two D3DMetal libraries and the D3DMetal DLLs (keep the
`-old` backups), then re-seal the bundle:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/
for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"; done
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"   # editing the app broke its seal
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that
have been launched), use the scripted path (Method B), which builds a fresh copy.

> [!NOTE]
> The DLLs go into `apple_gptk/wine/`, **never** into `lib/wine/`. CrossOver's own
> `apple_gptk/wine/` DLLs are Apple's D3DMetal glue too, built for 3.0, and each `x86_64-unix/*.so`
> there is just a link to `external/libd3dshared.dylib`.

### Alternative — CXPatcher / Procyon

[CXPatcher](https://github.com/italomandara/CXPatcher) drops a GPTK DMG's D3DMetal into a CrossOver
copy automatically (drag CrossOver in, keep "Integrate D3DMetal (GPTK)" on, point it at your GPTK
DMG). Its author has moved **GPTK4** support to the successor
[Procyon](https://github.com/italomandara/Procyon) — use Procyon's pre-release for GPTK4.

These tools patch **graphics only**; you still need this project's Wine-module swap for the
anti-cheat, so apply **both** to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the
CXPatcher/Procyon output).

---

## Step 3 — Verify the installation

Confirm the framework and glue match, and that the bundle still verifies:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"

# Framework version (should be 4.x)

ls -la "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework"

#
