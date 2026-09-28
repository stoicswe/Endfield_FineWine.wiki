# Building CrossOver's Wine from Source on Apple Silicon

**Engineering Reference** | **Endfield_FineWiki**

*This documentation covers the complete process of building CrossOver's Wine from source on Apple Silicon macOS, including dependency management, configuration, compilation, and deployment into a patched CrossOver bundle.*

---

## Overview

Building CrossOver's Wine from source on Apple Silicon involves compiling a 64-bit-only Wine binary that runs under Rosetta 2. This is necessary because the patched Wine modules required for Arknights: Endfield (Rosetta 2 signal fixes, ACE anti-cheat backports, and module swaps) must match the CrossOver 26.3 Wine ABI.

**Key facts:**
- The DIY FOSS build produces **x86_64 (Intel) Wine binaries** that run under **Rosetta 2** — it is **not** a native arm64 Wine
- CrossOver 26.3 is the build target (Wine 11.0)
- The build is **64-bit only** — `Endfield.exe` is 64-bit only, so `win32on64` compiler is unnecessary
- Build time: ~20–60 minutes on a 10-core M4, longer on fewer cores

> ⚠️ **Still to verify:** that CrossOver 26.3's `sources/wine` configures and builds **64-bit-only with stock clang** (i.e. CrossOver has moved to new-WoW64 / no longer needs the custom compiler for a 64-bit build). This is the first thing the build script must prove.

---

## Prerequisites

### Hardware & OS

| Requirement | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |

### Software Dependencies

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config git make

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Build tools (verify versions)

# bison ≥ 3.0 (macOS system bison is 2.3 — must be upgraded)

# Check: which bison  (must NOT be /usr/bin/bison)

```bash

### Verification

```bash

# Confirm Rosetta 2 is installed

softwareupdate --install-rosetta --agree-to-license

# Confirm Homebrew is on Apple Silicon path

ls /opt/homebrew/bin/brew

# Verify bison version

bison --version  # must report ≥ 3.0
```text

---

## Build Workflow

### Single-Shot Build

The recommended approach uses the project's build script:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Deps → fetch → patch → configure → build
```bash

**Expected time:** ~20–60 minutes on a 10-core M4

### Step-by-Step (for troubleshooting)

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...

# 2. Fetch CrossOver 26.3 Wine source

./scripts/build-wine.sh fetch      # downloads ~142 MB source, git-init it

# 3. Apply all 24 patches

./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)

# 4. Configure (64-bit only, under Rosetta host)

./scripts/build-wine.sh configure  # --enable-win64, under `arch -x86_64`

# 5. Build

./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

### Configuration Flags

The `configure` step uses these key flags (recommended defaults):

```bash
./configure --enable-win64 \
            --with-vulkan \
            --disable-tests \
            --without-alsa \
            --without-capi \
            --without-dbus \
            --without-inotify \
            --without-oss \
            --without-pulse \
            --without-udev \
            --without-usb \
            --without-v4l2 \
            --without-gsm \
            --without-quicktime \
            --without-x
```python

**Important CFLAGS to avoid configure errors:**

```bash
CFLAGS="-g -O2 -Wno-implicit-function-declaration \
        -Wno-deprecated-declarations \
        -Wno-format"
LDFLAGS="-Wl,-headerpad_max_install_names"
```javascript

---

## Build Output & Verification

### Where binaries land

```bash

# After build completes

ls -la build/wine-build64/usr/local/bin/

# Expected: wine64, wine32on64 (if --enable-win32on64 was used)

```bash

### Strip quarantine (if needed)

```bash
sudo xattr -r -d com.apple.quarantine <folder>
```bash

### Build time expectations

| Machine | Build Time |
|---|---|
| 10-core M4 | ~20–60 min |
| 8-core M3 | ~45–90 min |
| Fewer cores | 1.5–2.5 hours (CI runner baseline) |

---

## Critical Build Notes

### 1. `win32on64` is NOT needed

Arknights: Endfield is **64-bit only**. The `win32on64` compiler (which requires CodeWeavers' patched clang/LLVM) exists only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the unavailable `cx-llvm` bottle.

> ✅ **This is the recommended path** and it sidesteps the `cx-llvm` blocker entirely.

### 2. `bison` version is #1 documented failure

Homebrew's `bison` must be **≥ 3.0 and ahead of macOS' system bison (2.3) on PATH**, or configure dies with "Your bison version is too old" — often *after* a multi-hour build.

```bash

# Verify correct bison is on PATH

which bison  # should output /opt/homebrew/bin/bison (not /usr/bin/bison)

# If system bison interferes:

export PATH="/opt/homebrew/bin:$PATH"
```bash

### 3. Toolchain gaps on target Mac

```bash

# Install missing dependencies

brew install bison        # version ≥ 3.0
brew install mingw-w64    # for 64-bit Windows headers
brew install meson        # build system
```yaml

### 4. Source download

- Page: <https://www.codeweavers.com/crossover/source> (⚠️ 403s to automated fetchers; use a browser)
- Tarball pattern: `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
- Current line: **CrossOver 26.3** (Feb 2026) atop **Wine 11.0 + NTSync**

### 5. Exact CrossOver 26.3 configure flags

All captured flags are from the 19–22 era and may have been renamed/added (DXMT, vkd3d, MoltenVK). **Verify against the actual tarball** before running.

### 6. `distversion.h` contents

If configure/make complains about a missing `wine/include/distversion.h`, **create it by hand** (exact macro body not captured — check the gist comments). `[confidence: medium]`

### 7. Output & de-quarantine

```bash

# Strip quarantine from installed binaries

sudo xattr -r -d com.apple.quarantine <folder>
```bash

### 8. Build time

**Multi-hour** — the bundled-LLVM compile is the long pole; the `cx-llvm` bottle is what makes GabLeRoux fast. The DIY FOSS build without `cx-llvm` takes 20 min–2.5 h depending on core count.

---

## Post-Build: Deploy into CrossOver

### Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Manual deployment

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal),

# then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's

# entitlements are kept) and verify it BEFORE the first launch — a bundle with

# a broken seal gets flagged as "damaged" and every binary in it is killed.

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why re-seal instead of stripping the seal?

See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

### Prefer a GUI?

The [FineWine Patcher.app](../patcher-app/README.md) does the same module swap + re-seal without any developer tools.

---

## Troubleshooting

### Common failures

| Symptom | Cause | Fix |
|---|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Swap needs a matching Wine ABI | Install CrossOver 26.3 |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | The patched bundle's signature seal is missing or broken | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| **"binaries killed with exit 137"** | The patched bundle's signature seal is broken | Re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13" comes back** | Patched `ntdll.so`/`ntoskrnl.exe` aren't loading | Verify the swap paths and that you launched the *patched* app |
| **Start programs from the CrossOver window, not from per-program app stubs** | Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present") | Use `/Applications/CrossOver_Endfield_Patch.app` directly |
| **GRYPHLINK isn't listed in the bottle** | Launcher's shortcuts weren't registered with CrossOver's menus | Re-register: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **White / blank screen (very common after a game update)** | Game shipped an update that reset its renderer to Vulkan or DirectX 12 | **Fix:** run the game in DirectX 11 — start it with the launcher's **Launch with DirectX 11** (dropdown next to Start button), or launch Unity with `-force-d3d11` |
| **Vulkan mode: the screen goes black after you change FPS or V-Sync** | CrossOver's MoltenVK doesn't survive the game recreating its swapchain | Stop it: `CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"`<br>`CX_ROOT="$CXR" "$CXR/bin/wineserver" -k`<br>Then install MoltenVK 1.4.2 or the patched one, or play in DirectX 11 |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher |
| **High
