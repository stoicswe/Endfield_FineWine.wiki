# Endfield_FineWine — Engineering Reference: Building CrossOver Wine

## Page: `building_crossover_wine`

**Section:** Engineering Reference

**Last Updated:** 2026-09

---

## Overview

This page documents the complete process for building a patched CrossOver Wine build from source, deploying it into a CrossOver application bundle, and configuring it for running **Arknights: Endfield** on Apple Silicon macOS. The build produces an x86_64 Wine under Rosetta 2, which is the required architecture for the anti-cheat and compatibility patches used by this project.

**Prerequisites:** Apple Silicon Mac (M-series), macOS 15 (Sequoia) or newer, Rosetta 2 installed, CrossOver 26.3 licensed, Xcode Command Line Tools, Homebrew.

> **⚠️ Important:** This project builds a **64-bit-only Wine** using the standard Apple/Homebrew clang toolchain. The `win32on64` compiler is **not needed** since Endfield is 64-bit only. This sidesteps the `cx-llvm` unavailability issue (GabLeRoux issue #51).

---

## 1. Requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 | |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | The patched Wine is x86_64 |
| **CrossOver** | **26.3** specifically (licensed, from codeweavers.com) | Swapped modules must match the build's Wine 11.0 ABI |
| **Xcode CLT** | `xcode-select --install` | |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) | |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, 1.5–2.5 h cold on 3-vCPU CI runner | |
| **Dependencies** | `bison ≥ 3.0`, `mingw-w64`, `meson`, `pkg-config`, `flex`, `git`, `make`, `pkg-config` | Verify `which bison` is not `/usr/bin/bison` |

### Installing Dependencies via Homebrew

```bash

# Core toolchain

brew install bison flex mingw-w64 pkg-config git make

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional: DXVK support (v21+)

brew install meson glslang
```yaml

> **⚠️ Critical:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or `configure` will die with "Your bison version is too old" — often *after* a multi-hour build (issue #4). Verify with `which bison` (must NOT be `/usr/bin/bison`).

---

## 2. Cloning and Building Locally

### 2.1 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### 2.2 Build the Patched Wine (One-Shot)

```bash
./scripts/build-wine.sh all
```bash

This performs deps → fetch → patch → configure → build in one step (~20–60 min).

### 2.3 Build Step-by-Step (Useful for Debugging)

```bash

# Step 1: Install dependencies

./scripts/build-wine.sh deps

# Step 2: Download CrossOver 26.3 Wine source (~142 MB)

./scripts/build-wine.sh fetch

# Step 3: Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# Step 4: Configure (64-bit-only, under `arch -x86_64` Rosetta host)

./scripts/build-wine.sh configure

# Step 5: Build (make -j)

./scripts/build-wine.sh build
```yaml

### Build Configuration Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

---

## 3. Deploy into CrossOver

### 3.1 Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### 3.2 Manual Deployment

If you prefer to do it by hand (e.g. to understand or audit it):

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

Prefer a GUI? The [FineWine Patcher.app](../patcher-app/README.md) does the same module swap + re-seal without any developer tools.

---

## 4. Create the Bottle and Install the Game

### 4.1 Create the Bottle

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

### 4.2 Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or run via Terminal):
   ```bash
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
3. Keep the default install location, log in, and let the launcher download the game.

> **Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install from the CrossOver you selected on its main page: it creates the patched copy, offers an optional **GPTK4 / D3DMetal 4** replacement (link to Apple's download page + mounted-DMG detection), then creates the bottle (name, backend, MSync and upscaler are editable) and starts the installer you downloaded.

### 4.3 Bottle Configuration Options

| Setting | Value | Notes |
|---|---|---|
| **Graphics backend** | `d3dmetal` / `dxmt` / `dxvk` | See [graphics-performance.md](graphics-performance.md) |
| **DLSS** | TAAU / FSR3 on stock DXMT; DLSS via MetalFX with NGX fix | Stock CrossOver 26.3's DXMT 0.80 has an NGX resource-parameter bug |
| **MSync** | On (default) | Can disable with `MSYNC=0` if needed |
| **High Resolution Mode** | Off | Leaves it off (white screen, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

> To re-apply settings to an existing bottle: `UPDATE=1 ./scripts/create-bottle.sh`
> To enable Metal Performance HUD: `METAL_HUD=1 ./scripts/create-bottle.sh`

### 4.4 Launch the Game

Start the game from the Gryphline launcher, which also installs and updates it. Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

> **Direct game launch (unsupported):** Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is not a supported way to use FineWine; it stays available for reference and can stop at a black window on recent game builds.

> **Debug logging:** To capture a debug log, add `--debugmsg` to the `wine` command (e.g. `--debugmsg err+all`).

---

## 5. Troubleshooting Common Issues

### 5.1 "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3.

### 5.2 "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it (it moves an old copy macOS won't let it delete to the Trash). If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

### 5.3 ACE "driver error 13" comes back

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.

### 5.4 Clicking a bottle's program opens the *stock* CrossOver

CrossOver bakes the creating app's bundle identifier into every program stub it generates, so anything created before patching stays bound to the stock app. Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

### 5.5 Game stopped launching after a late-2026 update

The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry`. **Fixed** by the `ace-core/0001–0014` patches; the game now launches and is playable. See [14-ace-core-regression.md](14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43). Capture a failure log with `scripts/01-capture-failure.sh` (use `WINEDEBUG=+ntoskrnl,+module,+loaddll`).

### 5.6 Black screen or game crashes on start

1. Verify launch options contain `-force-d3d11` (DirectX 12 is not supported).
2. Check `~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/finewine-run.log` for error messages.
3. If leftover `wineserver` processes exist from a previous crashed run, kill them:
   ```bash
   pkill -9 wineserver || true
   pkill -9 Endfield.exe || true
```bash
4. Verify your patched CrossOver app still has all 3 patched modules:
   ```bash
   ./scripts/notproton-register.sh
```bash

### 5.7 Game runs, but log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0`

Harmless for gameplay. `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks (all stubs in Wine) and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host. The user-mode ACE process is separate and stays connected, so the game plays normally — but the kernel component is *not* actually running.

### 5.8 Launcher opens and then immediately closes

The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on the GUI path. It's unrelated to the ACE fixes. **Workaround:** launch through the direct `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver
