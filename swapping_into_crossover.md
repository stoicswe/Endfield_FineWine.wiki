# Swapping into CrossOver

Engineering Reference · FineWine Wiki

> **Status:** Current for the x64 patcher. The verified recipe below is implemented by [`scripts/swap-into-crossover.sh`](../../scripts/swap-into-crossover.sh) and the FineWine Patcher app (`patcher-app/`); the default output is `/Applications/CrossOver_Endfield_Patch.app`.

Swapping into CrossOver is the technique of replacing selected Wine modules inside a copy of `CrossOver.app` with custom-built, patched modules. The FineWine Patcher uses this to deploy the Rosetta 2 signal fixes, the dw-proton anti-cheat backports, and the ACE-CORE support into CrossOver 26.3 without rebuilding the entire CrossOver application.

This page documents how the swap works, why it is necessary, how to perform it (scripted and manual), the code-signing and SIP considerations, and how to keep the patched copy isolated from the stock CrossOver.

---

## Contents

- [Overview](#overview)
- [Why swap instead of rebuild?](#why-swap-instead-of-rebuild)
- [Prerequisites](#prerequisites)
- [How the swap works](#how-the-swap-works)
- [Step 1: Build the patched Wine](#step-1-build-the-patched-wine)
- [Step 2: Deploy into CrossOver (scripted, recommended)](#step-2-deploy-into-crossover-scripted-recommended)
- [Step 3: Deploy into CrossOver (manual)](#step-3-deploy-into-crossover-manual)
- [Code-signing and SIP](#code-signing-and-sip)
- [Bundle identifier separation](#bundle-identifier-separation)
- [Launcher seed templates](#launcher-seed-templates)
- [Bottle structure reference](#bottle-structure-reference)
- [Troubleshooting](#troubleshooting)
- [Related documentation](#related-documentation)
- [References](#references)

---

## Overview

CrossOver (CodeWeavers) is a commercial Wine distribution built from a fork of upstream Wine. Its Wine portions are governed by LGPL-2.1, which is why CodeWeavers publishes source tarballs. However, the full CrossOver application bundles proprietary components, custom Clang builds, graphics runtimes (D3DMetal/GPTK), and code-signed binaries that are impractical to rebuild from source for a targeted fix.

Instead of rebuilding the whole app, the FineWine project builds a **minimal 64-bit-only Wine** and swaps **only the modules the patches change** into a copy of `CrossOver.app`. All other libraries (graphics, audio, fonts, TLS) remain the stock CodeWeavers binaries.

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes (NOP skip, privileged instructions), QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub `lsass.exe` required by ACE-CORE |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE's kernel objects; protocol must match `ntdll.so` |
| `rundll32.exe` | `lib/wine/x86_64-windows/` | No visible helper window during bottle creation (WineHQ bug 59595) |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | `lib/wine/x86_64-unix/`, `lib/wine/x86_64-windows/` | Launcher window transparency and Dock icons |

---

## Why swap instead of rebuild?

Rebuilding CrossOver's Wine from source is possible but carries significant friction:

- **Custom toolchain:** CrossOver's `win32on64` mode requires CodeWeavers' patched Clang/LLVM (`cx-llvm`), which is no longer readily available via Homebrew (see [GabLeRoux issue #51](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues)).
- **Proprietary payloads:** The full app includes D3DMetal/GPTK, custom Clang builds, and other redistributables that are not part of the open Wine source.
- **Code-signing:** A full rebuild loses CodeWeavers' signatures and entitlements, requiring re-signing of the entire bundle.

Because Endfield is **64-bit only**, a 64-bit-only Wine build with the standard toolchain (Apple/Homebrew clang + `mingw-w64`) is sufficient. This sidesteps the `cx-llvm` blocker entirely and keeps the swap surgical.

> **CXPatcher is not enough.** [CXPatcher](https://github.com/italomandara/CXPatcher) upgrades graphics dependencies (DXVK, D3DMetal/GPTK, MoltenVK) but does **not** replace the Wine binary or inject custom low-level components. Its maintainer confirmed there is no supported path for injecting components like `ntoskrnl.exe` or the int3 `kernel32` hack. The ACE fixes require building a custom Wine and swapping the actual binaries.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license`. The patched Wine is x86_64. |
| **CrossOver** | **26.3** specifically: the swapped modules must match its Wine ABI. A licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | About 5 GB for the build tree. Roughly 10 minutes on an M4 with 10 cores; smaller machines take longer. |

> **Tip:** If you don't want to use developer tools, the [FineWine Patcher.app](../patcher-app/README.md) performs steps 1–4 from a GUI with pre-built modules. Its **Automated Setup…** button covers the whole fresh install.

---

## How the swap works

The swap operates on a **staging copy** of `CrossOver.app`; the original is never touched. The process is:

1. Copy `/Applications/CrossOver.app` to a staging location.
2. Replace the patched Wine modules, moving the originals aside as `.cxorig` backups.
3. Add the `lib64` rpath to `ntdll.so` (needed for D3DMetal / `cxcompatdb.so`).
4. Optionally install GPTK4's D3DMetal and MoltenVK 1.4.2.
5. Change the bundle identifier to `com.codeweavers.CrossOvEF` and patch launcher helper templates.
6. Re-seal the bundle with an ad-hoc signature, verify it, and move it into place as `/Applications/CrossOver_Endfield_Patch.app`.

---

## Step 1: Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # download CrossOver 26.3.0 source (~150 MB), check SHA-256, git-init it
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure (clang -arch x86_64; probes run under Rosetta)
./scripts/build-wine.sh build      # make -j, only the modules that get swapped (FULL=1 builds the whole tree)
```yaml

`apply` takes the patches in this order: `stage2-dwproton/em-backports` (17) → `misc` (4) → `ace-core` (20) → `stage1-macos` (12). Each step's full output goes to `build/<step>.log`.

### Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain and sidesteps the (now-unavailable) patched CrossOver clang. See [04-building-crossover-wine.md](../project-information/04-building-crossover-wine.md).
- **The build is deliberately minimal** (no bundled fonts, TLS or graphics libraries). Only the swapped modules are used; CrossOver already provides everything else.
- **Environment overrides:** `CX_VER` (default `26.3.0`), `BUILD_DIR` (default `./build`), `JOBS` (default: all cores), `CX_SHA256` (checksum for a `CX_VER` with no pinned checksum).
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

---

## Step 2: Deploy into CrossOver (scripted, recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies `/Applications/CrossOver.app` into a staging folder (the original is never touched).
2. Swaps in the patched Wine modules, keeping the originals as `.cxorig`.
3. Adds the `lib64` rpath to `ntdll.so` (needed for D3DMetal).
4. Installs GPTK4's D3DMetal if `GPTK_DIR` points at it (see [graphics-performance.md](../graphics-performance.md#installing-gptk4-optional)).
5. Installs MoltenVK 1.4.2 from KhronosGroup's release (`MVK_VER` pins another version, `SKIP_MVK=1` skips it).
6. Changes the bundle identifier to `com.codeweavers.CrossOvEF` and patches the launcher helper templates, so launchers open the patched copy.
7. Re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

Run `./scripts/swap-into-crossover.sh --help` for every option.

---

## Step 3: Deploy into CrossOver (manual)

Use this if you want to do it by hand, for example to understand or audit it.

> **Warning:** The manual recipe skips steps 4–6 of the script. In particular the copy keeps CrossOver's own bundle identifier, so launchers it creates open the stock CrossOver. Use the script or the Patcher for a copy you play on.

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

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are

# kept) and verify it BEFORE the first launch: a bundle with a broken seal gets flagged as

# "damaged" and every binary in it is killed. Don't just delete the seal.

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why re-seal instead of stripping the seal

See [05-swapping-into-crossover.md → Verified recipe](../project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4).

---

## Code-signing and SIP

### SIP does not protect CrossOver.app

**SIP filesystem protection in `/Applications` covers only Apple's preinstalled apps** (Safari, Terminal, Console, App Store, Notes, …). User-in
