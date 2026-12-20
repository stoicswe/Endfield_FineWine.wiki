# Swapping into CrossOver

## Overview

This page documents the process of swapping patched Wine modules into a copy of CrossOver to enable Arknights: Endfield to run on Apple Silicon Macs. The process involves building custom Wine modules, deploying them into a CrossOver copy, and configuring the bottle for optimal performance.

> **⚠️ Important**: This documentation is for the FineWine Patcher path. The standalone FineWine app uses its own Wine runtime and doesn't require these steps.

## Requirements

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license`. The patched Wine is x86_64. |
| **CrossOver** | **26.3** specifically: the swapped modules must match its Wine ABI. A licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed through the Gryphline launcher into a CrossOver bottle. |
| **Disk / time** | About 5 GB for the build tree. The script quotes about 10 minutes on an M4 with 10 cores; smaller machines take longer. |

## Build the Patched Wine

### One-Shot Build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all
```bash

### Step-by-Step Build

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # download the CrossOver 26.3.0 source (~150 MB), check its SHA-256, git-init it
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure (clang -arch x86_64; probes run under Rosetta)
./scripts/build-wine.sh build      # make -j, only the modules that get swapped (FULL=1 builds the whole tree)
```yaml

**Patch application order**: `stage2-dwproton/em-backports` (17) → `misc` (4) → `ace-core` (20) → `stage1-macos` (12). Each step's full output goes to `build/<step>.log`.

### Build Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain and sidesteps the (now-unavailable) patched CrossOver clang.
- **The build is deliberately minimal** (no bundled fonts, TLS or graphics libraries). Only the swapped modules are used; CrossOver already provides everything else.
- **Environment overrides**: `CX_VER` (default `26.3.0`), `BUILD_DIR` (default `./build`), `JOBS` (default: all cores), `CX_SHA256` (checksum for a `CX_VER` with no pinned checksum).
- **The patch set and what each patch does**: [patches/README.md](../patches/README.md).

## Deploy into CrossOver (Scripted, Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

The script performs these steps:

1. Copies `/Applications/CrossOver.app` into a staging folder (the original is never touched).
2. Swaps in the patched Wine modules, keeping the originals as `.cxorig`.
3. Adds the `lib64` rpath to `ntdll.so` (needed for D3DMetal).
4. Installs GPTK4's D3DMetal if `GPTK_DIR` points at it (see [graphics-performance.md](graphics-performance.md#installing-gptk4-optional)).
5. Installs MoltenVK 1.4.2 from KhronosGroup's release (`MVK_VER` pins another version, `SKIP_MVK=1` skips it).
6. Changes the bundle identifier to `com.codeweavers.CrossOvEF` and patches the launcher helper templates, so launchers open the patched copy.
7. Re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

Run `./scripts/swap-into-crossover.sh --help` for every option.

### Script Options

| Option | Description |
|---|---|
| `--help` | Display all available options |
| `--app PATH` | Specify a custom patched app path |
| `--bottle NAME` | Specify bottle name (default: `Arknights Endfield`) |
| `--mod-chain` | Optional mod-chain support (see [08-patcher-integration-plan.md](../mod-injection/08-patcher-integration-plan.md)) |
| `--skip-app-patch` | Run only the mod chain phase, skip full app patching |

## Deploy into CrossOver (Manual)

Use this if you want to do it by hand, for example to understand or audit it.

> **⚠️ WARNING**: The manual recipe skips steps 4–6 of the script. In particular the copy keeps CrossOver's own bundle identifier, so launchers it creates open the stock CrossOver. Use the script or the Patcher for a copy you play on.

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the patched modules, moving the originals aside as backups

swap() { mv "$CXR/$2" "$CXR/$2.cxorig" 2>/dev/null; cp "$B/$1" "$CXR/$2"; }
swap dlls/ntdll/ntdll.so                            lib/wine/x86_64-unix/ntdll.so
swap dlls/winemac.drv/winemac.so                    lib/wine/x86_64-unix/winemac.so
swap dlls/winemac.drv/x86_64-windows/winemac.drv    lib/wine/x86_64-windows/winemac.drv
swap dlls/dwmapi/x86_64-windows/dwmapi.dll          lib/wine/x86_64-windows/dwmapi.dll
swap dlls/kernel32/x86_64-windows/kernel32.dll      lib/wine/x86_64-windows/kernel32.dll
swap dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe  lib/wine/x86_64-windows/ntoskrnl.exe
swap programs/lsass/x86_64-windows/lsass.exe        lib/wine/x86_64-windows/lsass.exe
swap programs/wineboot/x86_64-windows/wineboot.exe  lib/wine/x86_64-windows/wineboot.exe
swap programs/rundll32/x86_64-windows/rundll32.exe  lib/wine/x86_64-windows/rundll32.exe
swap server/wineserver                              bin/wineserver
swap server/wineserver                              "CrossOver-Hosted Application/wineserver"

# Executables that are exec'd need their own ad-hoc signature

codesign --force --sign - "$CXR/lib/wine/x86_64-windows/rundll32.exe"
codesign --force --sign - "$CXR/bin/wineserver" "$CXR/CrossOver-Hosted Application/wineserver"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept) and verify it BEFORE the first launch: a bundle with a broken seal gets flagged as "damaged" and every binary in it is killed. Don't just delete the seal.

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why Re-Seal Instead of Stripping the Seal

Re-sealing preserves CodeWeavers' nested signatures and the app's entitlements. The verified recipe is documented in [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4).

### Patched Module Contents

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes and `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `em-backports` patches and the ACE-CORE (`ace-core`) support |
| `lib/wine/x86_64-windows/lsass.exe` | A stub `lsass.exe`: stock CrossOver has none and ACE-CORE requires one |
| `lib/wine/x86_64-windows/wineboot.exe` | Starts the `lsass.exe` stub at boot |
| `lib/wine/x86_64-windows/rundll32.exe` | No visible helper window (it made bottle creation fail on macOS 26, WineHQ bug 59595) |
| `bin/wineserver` (and the copy under `CrossOver-Hosted Application/`) | Allows the token and directory kernel objects ACE-CORE opens; its protocol must match the patched `ntdll.so` |
| `lib/wine/x86_64-unix/winemac.so`, `lib/wine/x86_64-windows/winemac.drv`, `lib/wine/x86_64-windows/dwmapi.dll` | Launcher window transparency (no black margin) and full-size Dock icons |

## Module Swap Details

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` loads `cxcompatdb.so` at process start-up to configure the graphics backend (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

`dyld` resolves that rpath through the calling binary, `ntdll.so`. A minimal build doesn't carry CrossOver's rpath, so `cxcompatdb.so` silently failed to load, the backend choice was lost, and DirectX device creation failed with `80004005`.

`swap-into-crossover.sh` and the Patcher (`PatcherEngine.swift`) add `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` with `install_name_tool`, so D3DMetal initialises correctly.

### Module Swap Table

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes (NOP skip, privileged instructions), QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub `lsass.exe`: stock CrossOver has none and ACE-CORE requires one |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `rundll32.exe` | `lib/wine/x86_64-windows/` | No visible helper window (WineHQ bug 59595) |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE's kernel objects; protocol must match `ntdll.so` |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | `lib/wine/x86_64-unix/`, `lib/wine/x86_64-windows/` | Launcher window transparency and Dock icons |

All other libraries (graphics, audio, fonts, TLS) stay stock CodeWeavers binaries.

## Create the Bottle and Install the Game

### Important Bottle Creation Note

> **⚠️ Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

### Create the Bottle

Pick one method:

**Script:**
```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS (MetalFX) + MSync
```bash

**Patcher:** **Automated Setup…** does the whole fresh install from the CrossOver selected on its main window. It creates the patched copy, offers an optional **GPTK4 / D3DMetal 4** replacement, creates the bottle, and starts the installer you downloaded.

**CrossOver by hand:** create a *Windows 11 64-bit* bottle named `Arknights Endfield`, then in its Advanced Settings set Graphics → D3DMetal, DLSS → on, MSync → on. Leave High Resolution Mode off.

### Bottle Options for `create-bottle.sh`

| Variable | Default | Effect |
|---|---|---|
| `UPDATE=1` | off | Re-apply the settings to an existing bottle. |
| `BOTTLE` | `Arknights Endfield` | Bottle name (the other scripts expect the default). |
| `BACKEND` | `d3dmetal` | `d3dmetal`, `dxmt`, `dxvk` or `wined3d`. D3DMetal also gets `D3DM_ENABLE_METALFX=1`, DXMT gets `DXMT_ENABLE_NVEXT=1`. |
| `MSYNC` | `1` | `0` turns MSync off (see the launcher-crash workaround below). |
| `METAL_HUD` | `0` | `1` turns on Apple's Metal Performance HUD for every Wine process in the bottle. |
|
