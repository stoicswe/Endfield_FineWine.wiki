# 05 — Swapping into CrossOver

> **Source area:** `swapping-wine` (research + adversarial verify). Overall reliability: **high**.

## Overview

CrossOver is a commercial Wine distribution for macOS, built on top of the open-source Wine project. While CrossOver includes a pre‑patched Wine binary, the **Endfield_FineWine** project requires a custom‑patched Wine that includes the **dw‑proton ACE patches** and the **Rosetta‑specific fixes** needed to run Arknights: Endfield on Apple Silicon.

The process of **“swapping into CrossOver”** replaces the default Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) inside a **copy** of `CrossOver.app` with the newly‑built, patched modules. This keeps the rest of CrossOver’s infrastructure (GPTK graphics, fonts, TLS, etc.) intact, while giving the game the exact Wine ABI it needs to pass the VMProtect/TenProtect protector and the ACE anti‑cheat.

> **Key point:** You **do not** need to disable SIP (`csrutil disable`). SIP only protects Apple‑installed system apps; a user‑installed `CrossOver.app` is freely editable. The real barriers are **code‑signing integrity** and **Gatekeeper/quarantine**.

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Apple Silicon** | M‑series only; Intel is not supported |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.2** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The swapped modules must match the build’s Wine 11.0 ABI. |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~20–60 min |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle. |

## 1. Build the Patched Wine

The patched Wine is built from CrossOver 26.2’s source, applying the **dw‑proton** patches and the **Rosetta‑specific fixes** (`signal_x86_64.c`). The build is **x86_64‑only** (runs under Rosetta 2) and uses the standard Homebrew toolchain (clang, mingw‑w64, meson, etc.) — no custom `cx‑llvm` is required.

```bash

# Clone the repo (or use your fork)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One‑shot: deps → fetch source → apply patches → configure → build (~20–60 min)

./scripts/build-wine.sh all
```bash

Or step‑by‑step (useful for debugging):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.2 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64‑bit‑only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```yaml

**Notes**

- The build is **minimal** (no bundled fonts/TLS/graphics libs). That’s fine because we only swap the three core modules; CrossOver already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).
- The resulting Wine binaries land in `build/wine-build64/`:
  - `dlls/ntdll/ntdll.so` (x86_64‑unix)
  - `dlls/kernel32/x86_64-windows/kernel32.dll`
  - `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe`

## 2. Deploy into CrossOver — Scripted (Recommended)

The `scripts/swap-into-crossover.sh` script automates the entire swap, re‑signing, and verification process.

```bash

# Run from the repository root (after building Wine)

./scripts/swap-into-crossover.sh
```bash

**What it does**

1. **Copies** `/Applications/CrossOver.app` into a staging folder (`build/CrossOver_Endfield_Patch.app`).
2. **Swaps** the three patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so`
  - `x86_64-windows/kernel32.dll`
  - `x86_64-windows/ntoskrnl.exe`
3. **Adds the required rpath** to `ntdll.so` (`@loader_path/../../../lib64`) so CrossOver’s `cxcompatdb.so` can load `libgnutls.30.dylib`.
4. **Re‑signs** the outer bundle ad‑hoc (`codesign --force --sign - --preserve-metadata=entitlements`).
5. **Removes quarantine** and `com.apple.FinderInfo` extended attributes.
6. **Verifies** the bundle (`codesign --verify --deep --strict`).
7. **Moves** the patched app to `/Applications/CrossOver_Endfield_Patch.app`.

> **Why re‑seal?** A bundle with a broken seal is flagged as “damaged” and every binary inside is killed on launch. Stripping the seal (as CXPatcher does) works only while the copy has no `com.apple.provenance` xattr; re‑sealing the outer bundle preserves the nested CodeWeavers signatures and entitlements.

### 2.1 Optional GPTK4 Integration

If you have Apple’s **Game Porting Toolkit 4** (GPTK4) installed, you can point the script at its `redist/lib/external` folder:

```bash
GPTK_DIR="/Volumes/<GPTK DMG>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script will replace the bundled D3DMetal 3.0 with GPTK4’s D3DMetal 4.0b2, then re‑seal the bundle. On macOS 26, stay on the bundled D3DMetal 3.0; GPTK4 requires macOS 27 (beta).

## 3. Deploy into CrossOver — Manual (Audit‑Ready)

If you prefer to understand or audit each step:

```bash

# 1. Copy CrossOver (must be 26.2) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the three patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re‑seal the outer bundle ad‑hoc (nested CodeWeavers signatures and the app\'s entitlements are kept)

# and verify it BEFORE the first launch — a bundle with a broken seal gets flagged as

# "damaged" and every binary in it is killed. Don\'t just delete the seal.

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 3.1 Manual GPTK4 Integration

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null

# Re‑seal the bundle (editing the app broke its seal)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Caveat:** macOS may refuse to modify the app (“Operation not permitted”) if it has been launched. The scripted path builds a fresh copy, avoiding this issue.

## 4. Bottle Structure & Configuration

The **bottle** (`Arknights Endfield`) holds the game’s registry, drive‑C, and per‑bottle settings. The swap does **not** touch the bottle; you still need to create it and install the Gryphline launcher.

### 4.1 Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

This writes the bottle’s `cxbottle.conf` with the required graphics backend and toggles:

```ini
[EnvironmentVariables]
CX_GRAPHICS_BACKEND=d3dmetal
D3DM_ENABLE_METALFX=1
WINEMSYNC=1
```bash

### 4.2 Install the Game

Use CrossOver’s GUI or the command line:

```bash

# GUI: CrossOver_Endfield_Patch → Arknights Endfield → Install Application into Bottle

# CLI:

$CXR/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Keep the default install location, log in, and let the launcher download the game.

## 5. Run the Game

**From the Gryphline launcher (recommended):**

1. Open **`CrossOver_Endfield_Patch`** — **not** the stock `CrossOver`.
2. Select the **Arknights Endfield** bottle.
3. Double‑click **GRYPHLINK**.
4. In the launcher, use the **dropdown next to Start → “Launch with DirectX 11”**.  
  - The plain **Start** button uses the game’s default Vulkan renderer, which white‑screens under CrossOver 26.2.
  - The DX11 path passes `-force-d3d11` to Unity, which uses the mature D3DMetal/DXMT path and renders correctly.

**Or start `Endfield.exe` directly** (adds `-force-d3d11` automatically):

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## 6. Debug Logging

To capture a debug log:

```bash

# Lightweight: only the channels you ask for, on stderr

./scripts/launch-endfield.sh DEBUG=light   # Wine errors only

# Full log: the wrapper\'s own log + CrossOver\'s default channels + yours

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "+seh,+module,+ntoskrnl,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```bash

> **Tip:** CrossOver’s `bin/wine` is a Perl wrapper that overwrites an exported `WINEDEBUG`. Pass channels with `--debugmsg`, **not** `WINEDEBUG`. With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` list to that.

## 7. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is version X, expected 26.2”** | The swap needs a matching Wine ABI. | Install CrossOver 26.2. |
| **“CrossOver_Endfield_Patch is damaged and can\'t be opened” (over and over) / binaries killed with exit 137** | The patched bundle\'s signature seal is missing or broken. | Click **Cancel** (not *Move to Trash*), then re‑run `./scripts/swap-into-crossover.sh`, which re‑seals it. If you edited files inside the patched app by hand, re‑seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13” comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren\'t loading; verify the swap paths and that you launched the *patched* app. | Ensure you launched `/Applications/CrossOver_Endfield_Patch.app`, not the stock `CrossOver`. |
| **GRYPHLINK isn\'t listed in the bottle** (CrossOver shows only “Uninstall GRYPHLINK”) | The launcher\'s shortcuts weren\'t registered with CrossOver\'s menus (seen after installing the launcher from the command line). | Re‑register them, then reopen the bottle\'s page: `$CXR/bin/cxmenu --bottle "Arknights Endfield" --install`. |
| **White / blank screen** | The game shipped an update that reset its renderer to Vulkan/DX12, and neither works well under CrossOver 26.2. | **Fix:** run the game in DirectX 11 — start it with the launcher\'s **Launch with DirectX 11** (dropdown next to the Start button) or launch Unity with `-force-d3d11`. Do **not** try to fix this by overwriting CrossOver\'s `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | A DLL‑init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher\'s working directory. | Restore CrossOver\'s default `d3d11/d3d12/dxgi.dll` (from a stock `CrossOver.app`), and launch via the Gryphline launcher. |
| **High Resolution Mode** (the bottle\'s Advanced Settings) renders a white screen | Leave it **off** (issue #2). |
| **Black screen on later launches** | Delete the game\'s registry data (`HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. |

## 8. Future Directions

- **Upstream the two Rosetta signal fixes** to CodeWeavers (with WineHQ Bug 45083 as reference). They fix a whole class of VMProtect/TenProtect games on Apple Silicon.
-
