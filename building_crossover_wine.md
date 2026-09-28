# Building CrossOver Wine from Source

> **Engineering Reference** — This page explains how to build a custom‑patched Wine from the CrossOver source tree on an Apple Silicon Mac. The build produces an x86_64 binary that runs under Rosetta 2 and is the foundation for the anti‑cheat and graphics fixes used by Endfield FineWine.

---

## 1. Why build from source?

CrossOver ships a pre‑compiled Wine, but the patches required to run *Arknights: Endfield* (the two Rosetta 2 signal fixes, the dw‑proton ACE backports, and the `KiUser*Dispatcher` int3 spoof) must be applied to the Wine source and then compiled. The result is a **minimal 64‑bit‑only** Wine that we later swap into a copy of `CrossOver.app`.

If you only need to **run** the game, use the pre‑built patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). This document is for developers who want to understand, modify, or rebuild the Wine.

---

## 2. Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel Macs are **not** supported. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required – the patched Wine is x86_64. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (licensed) from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build’s Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon default `/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree. |
| **Build time** | ~20 min on a 10‑core M4; 1.5–2.5 h on a slower machine. |

---

## 3. Dependencies

Install the following with Homebrew (the script `./scripts/build-wine.sh deps` does this automatically):

```bash

# Toolchain

brew install bison flex mingw-w64 meson pkg-config

# Runtime libraries (needed for a minimal build)

brew install freetype gnutls molten-vk sdl2
```yaml

> ⚠ **The #1 documented failure is `bison`.** Homebrew’s `bison` must be **≥ 3.0** and ahead of macOS’s system `bison` (2.3) on `PATH`, or `configure` dies with “Your bison version is too old”. Verify with `which bison` – it must **not** be `/usr/bin/bison`.

---

## 4. Source code

### 4.1 Download the CrossOver source

The source tarball is published at `https://media.codeweavers.com/pub/crossover/source/`.  
The current line is **CrossOver 26.3** (Wine 11.0).  
⚠ The directory listing returns HTTP 403 to automated fetchers – use a browser to obtain the exact filename, e.g.:

```bash
curl -L -o crossover-sources-26.3.0.tar.gz \
  https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz
```bash

The tarball is ~142 MB. It contains a `sources/wine` directory with the Wine base, but **no `clang`/`llvm`** – you must supply your own compiler (see §5).

### 4.2 Initialise a git repository

The build script expects a git repository so that patches can be applied with `git apply`:

```bash
cd /path/to/Endfield_FineWine
./scripts/build-wine.sh fetch
```bash

This extracts the tarball, creates a `build/wine-src` directory, and runs `git init` + initial commit.

---

## 5. Toolchain

### 5.1 The `cx-llvm` situation

Building `win32on64` requires CodeWeavers’ patched Clang/LLVM. The Homebrew formula `gcenx/wine/cx-llvm` was **removed** (GabLeRoux issue #51, May 2025). Two options remain:

1. **Compile the bundled `clang/llvm` from the CrossOver tarball** – slow but self‑contained and version‑matched.
2. **Use a community‑maintained bottle** – check `brew tap gcenx/wine` for any available `cx-llvm` cask.

For **Endfield FineWine** we **do not need `win32on64`** – the game is 64‑bit only. A 64‑bit‑only Wine builds with the **standard toolchain** (Apple’s `clang` + `mingw-w64`), sidestepping the entire `cx-llvm` problem.

### 5.2 Recommended toolchain

```bash

# Apple's clang (already installed with Xcode CLT)

export CC=clang
export CXX=clang++

# Homebrew's bison (must be first on PATH)

export BISON="$(brew --prefix bison)/bin/bison"

# mingw-w64 for Windows PE targets

export PATH="$(brew --prefix mingw-w64)/libexec/mingw-w64/bin:$PATH"
```python

---

## 6. Build steps

The repository provides a wrapper script `./scripts/build-wine.sh` that runs the whole pipeline. For auditing or debugging you can run each stage manually.

### 6.1 One‑shot build

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all
```bash

### 6.2 Step‑by‑step

```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Download and initialise the Wine source git repo

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure (64-bit-only, under arch -x86_64)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```javascript

### 6.3 Configure flags

The script configures a **minimal 64‑bit‑only** Wine with the following flags (extracted from `scripts/build-wine.sh`):

```bash
CROSSCFLAGS="-g -O2"
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format"
LDFLAGS="-Wl,-headerpad_max_install_names"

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
```html

> **Why no `win32on64`?** Arknights: Endfield is 64‑bit only (`Endfield.exe` loads at `0x140000000`). The `win32on64` machinery exists only for 32‑bit guest code. A 64‑bit‑only build compiles with the standard toolchain and **does not require the patched Clang**.

### 6.4 Build output

The compiled modules land in `build/wine-build64/dlls/`:

| Module | Path |
|--------|------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` |

These three files are the ones we later swap into `CrossOver.app`.

---

## 7. Verifying the build

After `./scripts/build-wine.sh build` completes, verify that the three modules exist and are Mach‑O x86_64 binaries:

```bash
file build/wine-build64/dlls/ntdll/ntdll.so
file build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
file build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

Expected output (example):

```text
build/wine-build64/dlls/ntdll/ntdll.so: Mach-O 64-bit x86_64 dynamically linked shared library
```text

If any of these are missing or have the wrong architecture, the build failed – see §9 (Troubleshooting).

---

## 8. Next step: swapping into CrossOver

The built modules are **not** a standalone Wine – they are designed to be swapped into a copy of `CrossOver.app`. The swap script handles code‑signing, rpath injection, and GPTK4 integration:

```bash
./scripts/swap-into-crossover.sh
```bash

See [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md) for the manual procedure and the reasoning behind the ad‑hoc re‑signing.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `configure: error: Your bison version is too old` | System `bison` (2.3) is on PATH before Homebrew’s. | `brew install bison` and ensure `$(brew --prefix bison)/bin` is first in `PATH`. |
| `configure: error: Cannot find C compiler` | `clang` not installed or not on PATH. | `xcode-select --install` and verify `which clang`. |
| `make: *** No rule to make target …` | Patches failed to apply or source tree is dirty. | Re‑run `./scripts/build-wine.sh fetch` to get a clean tree, then `./scripts/build-wine.sh apply`. |
| Build succeeds but `ntdll.so` is missing the `@loader_path/../../../lib64` rpath. | The minimal build does not include CrossOver’s rpath. | The swap script adds it automatically with `install_name_tool`. See [13‑working‑solution.md](13-working-solution.md §2026‑07‑16 regression). |
| Build hangs or takes hours | `make -j` not parallelised, or the machine is thermally throttling. | Use `make -j$(sysctl -n hw.ncpu)` and ensure adequate cooling. |
| `cx-llvm` missing when building `win32on64` | The Homebrew bottle is gone. | You do **not** need `win32on64` for Endfield. Build 64‑bit‑only. |

---

## 10. See also

- **[installation.md](installation.md)** – end‑to‑end guide for running the game after the build.
- **[05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)** – deploying the patched modules into `CrossOver.app`.
- **[06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md)** – graphics backends and the optional GPTK4 upgrade.
- **[13‑working‑solution.md](13-working-solution.md)** – the full engineering story, including the two Rosetta 2 fixes and the rpath regression.
- **[scripts/README.md](../scripts/README.md)** – documentation for every script in the repository.
- **[patches/README.md](../patches/README.md)** – patch inventory and licensing (LGPL‑2.1, dw‑proton provenance).
