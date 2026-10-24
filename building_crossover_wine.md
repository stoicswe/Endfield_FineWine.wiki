# Building CrossOver Wine for Endfield

## Overview

This page covers the complete process of building a custom-patched Wine from CrossOver's source on Apple Silicon, deploying it into a copy of CrossOver, and verifying the result. The build produces an x86_64 Wine that runs under Rosetta 2 — this is essential because the anti-cheat patches (the `int3` dispatcher spoof) are guarded by `#ifdef __x86_64__` and only compile into an x86_64 build.

The build is intentionally **minimal**: we compile only the 64-bit Wine (no `win32on64`/32-bit support needed, since Arknights: Endfield is 64-bit only), and we swap only the patched modules into a copy of CrossOver rather than rebuilding the entire application. CrossOver already provides the graphics stack (D3DMetal/DXMT), fonts, TLS, and all other dependencies.

> **What this page covers:** the build pipeline, dependencies, step-by-step instructions, module swap, code-signing, and verification.
>
> **What it assumes:** you have a licensed copy of CrossOver 26.3 and are running on Apple Silicon (M-series) with macOS 15 (Sequoia) or newer.

---

## Architecture of the Build

```mermaid
flowchart LR
    A["CrossOver 26.3 Source<br/>(~142 MB tarball)"] --> B["Fetch & git-init<br/>build/wine-src"]
    B --> C["Apply Patches<br/>24 patches, 3 families"]
    C --> D["Configure<br/>64-bit-only, x86_64"]
    D --> E["Build<br/>make -j"]
    E --> F["Swap 3 modules<br/>into CrossOver copy"]
    F --> G["Re-seal bundle<br/>ad-hoc codesign"]
    G --> H["CrossOver_Endfield_Patch.app<br/>ready to run"]
```javascript

### What gets built and what doesn't

| Component | Built? | Why |
|---|---|---|
| `wine64` (x86_64 Wine) | ✅ Yes | The core Wine runtime; patched with ACE anti-cheat fixes |
| `ntdll.so` | ✅ Yes | Rosetta 2 signal fixes + QPC timing |
| `kernel32.dll` | ✅ Yes | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | ✅ Yes | 17+ em-backported NT kernel functions |
| `win32on64` (32-bit) | ❌ No | Endfield is 64-bit only; sidesteps the unavailable patched clang |
| D3DMetal / DXMT / MoltenVK | ❌ No | Provided by CrossOver's bundled graphics stack |
| Fonts, TLS, audio | ❌ No | Provided by CrossOver |

---

## Prerequisites

### Hardware & OS

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel Macs are **not** supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required. Install with: `softwareupdate --install-rosetta --agree-to-license` |

### Software

| Requirement | How to get it |
|---|---|
| **CrossOver 26.3** | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield, installed via the Gryphline launcher |

### Disk & Time

- **~5 GB** for the build tree
- **~20–60 min** build on a 10-core M4; **1.5–2.5 hours** cold on a 3-vCPU CI runner

---

## Step 1: Install Dependencies

```bash

# Toolchain

brew install bison meson pkg-config mingw-w64 flex

# Runtime libraries (needed for a minimal build)

brew install freetype gnutls molten-vk sdl2

# Verify bison is new enough (Homebrew's bison must be ≥ 3.0 and ahead

# of macOS's system bison 2.3, or configure dies with "bison too old")

which bison

# Must NOT be /usr/bin/bison

```bash

> ⚠️ **The #1 documented failure is `bison`.** If `which bison` returns `/usr/bin/bison`, the Homebrew bison isn't first on PATH. Fix: `export PATH="$(brew --prefix bison)/bin:$PATH"` before building.

---

## Step 2: Clone and Build

### One-shot build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Does everything: deps → fetch → patch → configure → build

./scripts/build-wine.sh all
```bash

### Step-by-step (recommended for first-time debugging)

```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure: 64-bit-only, under `arch -x86_64` (Rosetta host)

./scripts/build-wine.sh configure

# 5. Build with make

./scripts/build-wine.sh build
```yaml

### What each step does

**`deps`** — Installs Homebrew packages: `bison`, `mingw-w64`, `meson`, `pkg-config`, `flex`, `freetype`, `gnutls`, `molten-vk`, `sdl2`.

**`fetch`** — Downloads `crossover-sources-26.3.0.tar.gz` from CodeWeavers, extracts the `wine` source into `build/wine-src`, and runs `git init` + initial commit so patches can be applied with `git apply`.

**`apply`** — Applies three patch families in order:

| Order | Patch family | What it does |
|---|---|---|
| 1 | `stage2-dwproton/` | dw-proton ACE anti-cheat ports (17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing) |
| 2 | `stage2-dwproton/ace-core/` | ACE-CORE driver fixes (new `ntoskrnl.exe` imports, `DriverInit` return-address kernel bits, `lsass.exe` stub) |
| 3 | `stage1-macos/` | Our two Rosetta 2 signal fixes (`0F 1F` NOP skip + privileged-instruction classification) |

**`configure`** — Configures a 64-bit-only Wine:

```bash

# Under the hood (simplified):

cd build/wine-src
arch -x86_64 ./configure \
  --enable-win64 \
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
```bash

Key points:
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so we build a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

**`build`** — Compiles with `make -j$(sysctl -n hw.ncpu)`.

---

## Step 3: The Module Swap

Once the build completes, the patched Wine modules live in:

```bash
build/wine-build64/
├── dlls/ntdll/ntdll.so              ← Rosetta fixes + QPC timing
├── dlls/kernel32/x86_64-windows/kernel32.dll    ← int3 spoof
└── dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe ← em-backports
```bash

### Scripted swap (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (moving originals aside as `.cxorig` backups)
3. Optionally replaces D3DMetal with GPTK4 if `GPTK_DIR` is set
4. Injects `@loader_path/../../../lib64` rpath into `ntdll.so` (critical for `cxcompatdb.so` → D3DMetal)
5. Re-seals the bundle with an ad-hoc signature
6. Verifies the bundle before moving it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Manual swap

If you prefer to audit or understand every step:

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then ad-hoc sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify BEFORE first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why re-seal instead of strip?

Stripping the signature (`Contents/CodeResources` + `Contents/_CodeSignature`) only works while the copy has no `com.apple.provenance` xattr. On macOS, a provenance-tagged bundle has its signature checked at first exec — and with the seal stripped, **every binary inside is SIGKILLed** (`exit 137`). Re-sealing the outer bundle ad-hoc works either way.

The nested binaries keep CodeWeavers' Developer ID signatures. `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`. The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.

---

## Step 4: Create the Bottle

> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app.

```bash
./scripts/create-bottle.sh

# Creates "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync

```bash

Then install the Gryphline launcher into it via CrossOver's GUI (or see [installation.md](installation.md) for command-line install).

---

## Step 5: Verify the Build

### Check the patched modules are in place

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Verify the 3 patched modules exist and the originals are backed up

ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so.cxorig"
ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll.cxorig"
ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe.cxorig"

# Verify the rpath was injected into ntdll.so

otool -l "$CXR/lib/wine/x86_64-unix/ntdll.so" | grep -A2 LC_RPATH

# Should show: @loader_path/../../../lib64

# Verify the bundle seal

codesign --verify --deep --strict "$APP" && echo "OK"
```python

### Run a trivial app to prove the pipeline

```bash

# Launch notepad (or winecfg) from the patched app

open /Applications/CrossOver_Endfield_Patch.app

# Create a trivial bottle, install notepad, run it

```python

If a trivial app runs, the build/swap/sign/load pipeline works and any later failure is attributable to your patches, not the plumbing.

---

## The Build Dashboard

The build scripts render a live dashboard in the terminal showing:
- A step checklist (deps → fetch → apply → configure → build)
- Progress bars for each step
- A scrolling tail of each step's log

Full logs land in `build/<step>.log`. Piped output or CI gets the plain log instead — set `NO_UI=1` to force it.

---

## Troubleshooting

### "Your bison version is too old"

```bash
which bison

# If /usr/bin/bison → Homebrew bison isn't first on PATH

export PATH="$(brew --prefix bison)/bin:$PATH"
```bash

### "cx-llvm is no longer available"

The `gcenx/wine/cx-llvm` Homebrew bottle was removed (GabLeRoux issue #51, May 2025). Since Endfield is 64-bit only, you don't need `win32on64` or the patched clang at all — the standard toolchain builds a 64-bit-only Wine fine. If you ever need 32-bit support, you'd have to compile the bundled `clang/llvm` from the CrossOver source tarball.

### Build fails with "Cannot load DXIL conversion library"

This is a game-side issue, not a build issue. The game reset its renderer to DirectX 12. Fix: run in DirectX 11 mode with `-force-d3d11`. See [troubleshooting.md → In-game graphics](troubleshooting.md#in-game-graphics).

### The patched app is "damaged and can't be opened"

- **Cause:** The bundle's signature seal is missing or broken, or the copy was launched before verification.
- **Fix:** Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it.
- **If you edited files inside the patched app by hand:** `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### "wine: Call from … to unimplemented function ntoskrnl.exe.X, aborting"

This means a missing kernel export that the ACE driver needs. Check which function is named and whether it's covered by the em-backports in [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md). If it's a
