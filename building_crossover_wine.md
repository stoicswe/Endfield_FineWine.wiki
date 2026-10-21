# Building CrossOver Wine — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable (verified on CrossOver 26.3 / Wine 11.0)
>
> This page documents how to build a custom, patched CrossOver Wine from source on Apple Silicon for use with Arknights: Endfield. It covers the full toolchain, source acquisition, configuration, build steps, and deployment into a patched CrossOver bundle.

---

## 1. Overview

Endfield_FineWine patches CrossOver's Wine to allow Arknights: Endfield to run on Apple Silicon macOS. Rather than replacing the entire CrossOver application, the project builds a **minimal 64-bit-only Wine** and surgically swaps three core modules into a copy of CrossOver:

| Module | CrossOver location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

> [!IMPORTANT]
> The DIY FOSS build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — it is **not** a native arm64 Wine. This is intentional: the dw-proton int3 dispatcher spoof is `#ifdef __x86_64__`-guarded and only compiles into an x86_64 build.

---

## 2. Prerequisites

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; ~10–60 min build time depending on hardware |

### Verify your environment

```bash

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Xcode Command Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# CrossOver version check

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Expected: 26.3

# Wine architecture (must be x86_64 for the int3 hack)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```text

---

## 3. Source Acquisition

Download the CrossOver 26.3 source tarball from CodeWeavers:

```html
https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz
```bash

> [!NOTE]
> The CrossOver source page ([codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source)) may return HTTP 403 to automated fetchers. Use a browser to download the tarball.

The tarball (~142 MB) contains `sources/` with `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang` or `llvm`**. This means the `win32on64` custom compiler path is unavailable; fortunately, Endfield is 64-bit only, so `win32on64` is not required.

Clone the project repository:

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

---

## 4. Build Dependencies

Install via Homebrew:

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Runtime libraries (optional but recommended)

brew install freetype gnutls molten-vk sdl2
```bash

### Critical: Bison version

macOS ships `bison 2.3`, but Wine's configure requires **bison ≥ 3.0**. Homebrew's `bison` must be first on `PATH`:

```bash
which bison

# Must NOT be /usr/bin/bison

brew --prefix bison

# Typically /opt/homebrew/opt/bison

export PATH="$(brew --prefix bison)/bin:$PATH"
bison --version

# Expected: bison (GNU Bison) 3.x

```bash

> [!WARNING]
> If the system `bison` (2.3) is used, configure will fail with *"Your bison version is too old"* — often only after a long build.

---

## 5. Build Environment Setup

The build must run under `arch -x86_64` (Rosetta 2 host) to produce x86_64 Wine binaries:

```bash
export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

> [!TIP]
> The project's `scripts/build-wine.sh` handles `arch -x86_64` wrapping internally. You only need to set these variables if running the manual steps below.

---

## 6. Build Process (Step-by-Step)

The project provides a one-shot script and individual steps for granular control.

### Option A: One-shot build

```bash
./scripts/build-wine.sh all
```bash

This runs: deps → fetch → apply → configure → build (~20–60 min on Apple Silicon).

### Option B: Manual steps

#### Step 1: Install dependencies

```bash
./scripts/build-wine.sh deps
```bash

#### Step 2: Fetch CrossOver Wine source

```bash
./scripts/build-wine.sh fetch
```bash

Downloads CrossOver 26.3 Wine source (~142 MB) and git-inits it.

#### Step 3: Apply patches

```bash
./scripts/build-wine.sh apply
```bash

Applies all 24 patches (verified to apply cleanly). The patch set includes:

- **Stage 1 (macOS):** Rosetta 2 signal fixes in `signal_x86_64.c` (NOP skip + privileged instruction classification)
- **Stage 2 (dw-proton):** `ntoskrnl.exe` em-backports, `kernel32.dll` int3 spoof, `ntdll.so` QPC timing

See [patches/README.md](../patches/README.md) for the full inventory.

#### Step 4: Configure

```bash
./scripts/build-wine.sh configure
```bash

Configures a **64-bit-only** Wine under `arch -x86_64` (Rosetta host). No `cx-llvm` / `win32on64` is needed because Endfield is 64-bit only.

#### Step 5: Build

```bash
./scripts/build-wine.sh build
```bash

Runs `make -j` using all available cores. Build time is ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on a 3-vCPU CI runner).

---

## 7. Architecture Notes

### 64-bit-only recommendation

Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`, and all game DLLs load at 64-bit addresses. The `win32on64` / `cx-llvm` custom compiler exists only to run 32-bit guest code, which Endfield does not require.

| Approach | Needed for Endfield? | Notes |
|----------|---------------------|-------|
| 64-bit-only Wine | ✅ Yes | Standard toolchain, no custom clang |
| `win32on64` | ❌ No | Requires CodeWeavers patched clang/LLVM (unavailable via Homebrew) |
| Native arm64 Wine | ❌ No | dw-proton int3 hack is `#ifdef __x86_64__` and would not compile |

### Rosetta 2 execution

```python
Windows API → Wine (x86_64) → Rosetta 2 (x86_64→arm64) → arm64 CPU
```json

The build produces x86_64 Mach-O binaries that execute under Rosetta 2 translation. This is the only configuration where the load-bearing int3 dispatcher spoof exists.

### Minimal build rationale

The build is intentionally minimal (no bundled fonts/TLS/graphics libs). Only 3 core modules are swapped into CrossOver, which already provides everything else (D3DMetal, fonts, TLS, etc.).

---

## 8. Output and Artifacts

Build artifacts land in:

```text
build/wine-build64/
├── dlls/ntdll/ntdll.so
├── dlls/kernel32/x86_64-windows/kernel32.dll
└── dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```text

These are the three modules deployed into CrossOver via `scripts/swap-into-crossover.sh`.

---

## 9. Deployment into CrossOver

### Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Adds `@loader_path/../../../lib64` rpath to `ntdll.so` (required for `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal)
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the bundle
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Manual deployment

If you prefer to audit each step:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Copy CrossOver (must be 26.3)

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add rpath so cxcompatdb.so can load libgnutls via lib64

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> [!IMPORTANT]
> Do not launch the patched bundle before it verifies. A failed first launch tags the bundle with `com.apple.macl` and blocks further edits.

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `configure` fails: "Your bison version is too old" | System `bison 2.3` used instead of Homebrew `bison 3.x` | `export PATH="$(brew --prefix bison)/bin:$PATH"` |
| `cxcompatdb.so` fails to load → D3DMetal not applied → error `80004005` | Missing `LC_RPATH` on `ntdll.so` | `install_name_tool -add_rpath "@loader_path/../../../lib64" .../ntdll.so` |
| `"CrossOver_Endfield_Patch is damaged"` / binaries killed with exit 137 | Broken bundle signature seal | Re-run `swap-into-crossover.sh`; it re-seals the bundle |
| Build fails on `clang`/`llvm` not found | `cx-llvm` bottle unavailable (gcenx issue #51) | Not needed — Endfield is 64-bit only; skip `win32on64` |
| `make` fails with missing headers | Incomplete source tarball or wrong CrossOver version | Verify you downloaded `crossover-sources-26.3.0.tar.gz` |

### Capture build logs

```bash
./scripts/build-wine.sh build 2>&1 | tee build-wine.log
```bash

---

## 11. Related Documentation

| Document | Description |
|----------|-------------|
| [Installation & setup](installation.md) | Full end-to-end guide: build, deploy, bottle, install, launch |
| [Swapping into CrossOver](05-swapping-into-crossover.md) | Detailed module swap, code-signing, SIP, and quarantine |
| [Patches inventory](../patches/README.md) | Full patch list, origins, and licensing (LGPL-2.1-or-later) |
| [Technical Architecture](technical.md) | Deep dive into Rosetta fixes, anti-cheat port, and graphics pipeline |
| [Graphics & performance](graphics-performance.md) | D3DMetal, DXMT, DXVK backends and GPTK4 integration |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes |
| [Scripts reference](../scripts/README.md) | All build, swap, bottle, launch, and capture scripts |

---

## 12. References

- CrossOver source: <https://www.codeweavers.com/crossover/source>
- CrossOver source tarballs: <https://media.codeweavers.com/pub/crossover/source/>
-
