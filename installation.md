# Endfield_FineWine Installation Documentation

## Project Overview

**Endfield_FineWine** enables running **Arknights: Endfield** and other Windows games on Apple Silicon macOS through a custom-patched CrossOver Wine build. This documentation covers the complete installation and setup process.

> **⚠️ Important:** This is compatibility work in the same category as Valve's Proton on Linux. Using this software involves running Windows games in an unsupported configuration, which may violate Terms of Service. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## 📋 Prerequisites & System Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, M4 series)
- **macOS 15 (Sequoia) or newer** recommended; tested on macOS 27.0 and macOS 26.5

### Software

- **CrossOver 26.3** specifically (licensed install from CodeWeavers)
  - *Note: The swapped modules must match the build's Wine 11.0 ABI*
- **Rosetta 2** must be installed:
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Xcode Command Line Tools**:
  ```bash
  xcode-select --install
```bash
- **Homebrew** (Apple Silicon, `/opt/homebrew`)

### The Game

- A licensed copy of **Arknights: Endfield**
- Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)

### Disk & Time

- **~5 GB** for the build tree
- **Build time**: ~20–60 minutes

---

## 🛠️ Building the Patched Wine

The core installation step involves building a custom Wine binary with anti-cheat patches.

### Option 1: One-Shot Build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build deps, fetch source, apply patches, configure, and build

./scripts/build-wine.sh all
```bash

### Option 2: Step-by-Step Build

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch      # Downloads ~142 MB Wine source

# 3. Apply all 24 patches

./scripts/build-wine.sh apply      # git apply all patches

# 4. Configure (64-bit-only, under Rosetta host)

./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`

# 5. Build

./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). Only 3 core modules will be swapped into CrossOver.
- Patch set details: [patches/README.md](../patches/README.md)

---

## 📦 Deploying into CrossOver

### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash
This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

### Manual Deployment

If you prefer to do it by hand:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### Patched Module Contents

| Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports |

---

## 🎮 Creating the Bottle & Installing the Game

### Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

**GUI Alternative:** The FineWine Patcher app's **Automated Setup…** does the whole fresh install:
1. Creates the patched CrossOver copy
2. Offers optional **GPTK4 / D3DMetal 4** replacement (link to Apple's download page)
3. Creates the bottle (name, backend, MSync and upscaler are editable)
4. Starts the installer

### Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
  - Or via Terminal:
     ```bash
     /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
3. Keep the default install location
4. Log in and let the launcher download the game

**⚠️ Critical:** Create the bottle with the **patched app**, after patching. CrossOver writes the creating app's bundle identifier into launchers, so a bottle created in stock CrossOver keeps opening the stock app. Remove stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

### Bottle Settings (GUI)

- Graphics → **D3DMetal**
- DLSS → **on** (or TAAU/AMD FSR3 on stock DXMT 0.80)
- MSync → **on**

---

## ▶️ Running the Game

### Primary Method: Through the Gryphline Launcher

1. Open the launcher from the patched CrossOver's bottle page (**Start**)
2. Choose **Launch with DirectX 11** from the dropdown next to Start

### Direct Launch (Unsupported, for reference only)

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug Logging

```bash

# Full log (wrapper's own log + CrossOver's default channels + your channels)

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

---

## 🔧 Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

- Install **CrossOver 26.3** specifically. The swapped modules must match the build's Wine 11.0 ABI.

### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeated)

- Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.
- If you edited files inside the patched app by hand, re-seal it:
  ```bash
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" comes back

- Verify the swap paths and that you launched the **patched** app.

### Clicking a bottle's program opens the *stock* CrossOver

- CrossOver bakes the creating app's bundle identifier into every program stub it generates.
- **Quit both apps**, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

### Status 11 error with only two `msync:` lines

- Run the program through the patched app's wine from Terminal to see the real error.
- Status `11` is what macOS reports for a process killed by `SIGSEGV`, so this is a Wine-side crash.

### Game stopped launching after a late-2026 update

- Fixed by the `ace-core/0001–0014` patches. Capture a failure log with `scripts/01-capture-failure.sh`.

### Launcher opens and then immediately closes

- The launcher's **Chromium/QtWebEngine renderer** crashes on the GUI path. It's unrelated to ACE fixes.
- **Workaround:** Start the launcher through the `wine` command instead:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Black screen when starting `Endfield.exe` directly

- Direct launches are **not supported** and can stop at a black window on recent game builds.
- **Start the game from the Gryphline launcher** instead.

### Memory-pressure freeze on 16 GB Macs

- Quit background applications (browsers, Discord, heavy apps) before launching.
- See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed guidance.

---

## 📊 Performance Considerations

### Recommended Graphics Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |

### Performance Notes

- **Patched CrossOver** on M4 Pro: **120 FPS on Max settings** with DXMT + `-force-d3d11`, about 8–12 GB RAM
- **Base M1–M4 with 16 GB**: about 45–60 FPS on Medium/Low
- **MacBook Air**: Not recommended — no active cooling, severe thermal throttling

### DLSS Compatibility

- **CrossOver 26.3's bundled DXMT 0.80** has an NGX bug that gives a black screen in Endfield
- **Use TAAU or AMD FSR3** with stock DXMT 0.80
- **DLSS works** through MetalFX when DXMT includes the NGX resource-parameter fix (proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235))

### GPTK4 Installation (Optional but Recommended)

1. Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
2. Mount the **"Evaluation environment for Windows games …"** DMG
3. Apply via patcher or `swap-into-crossover.sh` with `GPTK_DIR` pointing at the DMG's `redist/lib/external`

---

## 📚 Related Documentation

| Document | What It Covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building patched Wine, deploying into CrossOver, creating bottle, running game, debug logging |
| [
