# Building CrossOver Wine from Source

> **Engineering Reference** · Endfield_FineWiki  
> **Page:** `building_crossover_wine`  
> **Status:** Active · **Last verified:** CrossOver 26.3 / Wine 11.0  
> **Related:** [Installation](../installation.md) · [Swapping into CrossOver](../swapping-into-crossover.md) · [Technical Architecture](../technical.md)

---

## Overview

This page documents how to build CrossOver's Wine from source on Apple Silicon macOS for use with the Endfield_FineWine patch set. The build produces **x86_64 Wine binaries that run under Rosetta 2** — not a native arm64 Wine.

For Endfield specifically, a **64-bit-only Wine build is sufficient**. The game (`Endfield.exe`) and all its DLLs are 64-bit PE32+ images, so the `win32on64` / 32-bit WoW64 compiler toolchain is **not required**. This sidesteps the unavailable `cx-llvm` patched Clang and lets you build with the standard Homebrew / Apple clang toolchain.

> [!NOTE]
> This page covers the **build** step only. After building, you must swap the resulting modules into a copy of CrossOver using [`scripts/swap-into-crossover.sh`](../swapping-into-crossover.md) before the game can use them.

---

## Architecture & Key Facts

| Fact | Detail |
|------|--------|
| **Build architecture** | x86_64 (Intel) Wine running under Rosetta 2 on Apple Silicon |
| **Native arm64?** | No. CrossOver's community source recipes do not produce native arm64 Wine. |
| **win32on64 needed?** | No for Endfield. The game is 64-bit only. |
| **Custom Clang needed?** | No. Standard Homebrew/Apple clang works for a 64-bit-only build. |
| **CrossOver version** | 26.3 (Wine 11.0 base) — matches the installed CrossOver app's ABI. |

### Why this matters

The dw-proton int3 dispatcher spoof (`KiUserApcDispatcher` / `KiUserCallbackDispatcher`) is guarded by `#ifdef __x86_64__`. An x86_64 build under Rosetta 2 satisfies this guard, so the patch compiles in. A future native arm64 CrossOver build would compile it out entirely.

---

## Prerequisites

### Hardware & OS

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 and 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |

### Developer Tools

| Tool | Install command |
|------|-----------------|
| Xcode Command Line Tools | `xcode-select --install` |
| Homebrew | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| bison (≥ 3.0) | `brew install bison` |
| mingw-w64 | `brew install mingw-w64` |
| meson | `brew install meson` |
| pkg-config | `brew install pkg-config` |
| flex | Usually present via Xcode CLT |
| git, make | Usually present |

> [!WARNING]
> **bison version is the #1 build failure.** macOS ships bison 2.3 at `/usr/bin/bison`. Wine's configure requires ≥ 3.0. Install Homebrew's bison and ensure it appears **before** `/usr/bin` on your `PATH`. Verify with `which bison` — it must **not** resolve to `/usr/bin/bison`.

---

## Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

---

## Step 2: Install Build Dependencies

```bash

# Core toolchain

brew install bison mingw-w64 meson pkg-config

# Optional runtime libs (not strictly required for the minimal 64-bit build,

# but useful if you later expand the build)

brew install freetype gnutls molten-vk sdl2
```bash

Verify bison priority:

```bash
which bison

# Expected: /opt/homebrew/bin/bison  (NOT /usr/bin/bison)

bison --version

# Expected: bison (GNU Bison) 3.x

```bash

---

## Step 3: Configure the Build Environment

The build must run under `arch -x86_64` so the produced binaries are x86_64 (for Rosetta 2). Create an environment file or export these in your shell:

```bash
export PATH="/opt/homebrew/bin:$PATH"
export CC=clang
export CXX=clang++
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"
```bash

> [!TIP]
> `MACOSX_DEPLOYMENT_TARGET=10.14` avoids "segment DLL" / linker errors on newer macOS SDKs.

---

## Step 4: Download CrossOver Source

Download the CrossOver 26.3 source tarball:

```bash

# From a browser (the directory listing returns HTTP 403 to automated fetchers):

# https://www.codeweavers.com/crossover/source

#

# Direct pattern (version-specific):

# https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz

```bash

Extract it:

```bash
tar xzf crossover-sources-26.3.0.tar.gz
cd crossover-sources-26.3.0

# or wherever the extracted `sources/` directory lives

```yaml

> [!NOTE]
> The tarball is ~142 MB and contains `sources/{android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine}`. It does **not** bundle Clang/LLVM, so you cannot build `win32on64` from this tarball alone — another reason the 64-bit-only path is recommended.

---

## Step 5: Build Wine (64-bit Only)

Create the build directory and configure:

```bash
mkdir -p "$BUILDROOT/wine64"
cd "$BUILDROOT/wine64"

CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
<path-to-source>/configure \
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

Build:

```bash
make -j$(sysctl -n hw.ncpu)
```bash

### What this produces

The build creates a minimal 64-bit Wine tree under `build/wine64/`. The key artifacts you will later swap into CrossOver are:

| Artifact | Path (relative to build tree) |
|----------|------------------------------|
| `ntdll.so` | `dlls/ntdll/ntdll.so` |
| `kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` |
| `ntoskrnl.exe` | `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` |

These three modules are the only ones replaced in the CrossOver swap step; everything else (graphics, audio, fonts, TLS) remains the stock CodeWeavers binaries.

---

## Step 6: Post-Build — De-quarantine

Binaries built locally may carry the `com.apple.quarantine` extended attribute, which can prevent execution on Apple Silicon. Strip it before swapping:

```bash
sudo xattr -r -d com.apple.quarantine "$BUILDROOT/wine64"
```bash

---

## Alternative: win32on64 (32-bit Support)

> [!CAUTION]
> **Not needed for Endfield.** Only follow this section if you need to run 32-bit Windows games in the same CrossOver bottle.

`win32on64` (32-bit Windows code inside a 64-bit Mach-O) requires **CodeWeavers' patched Clang/LLVM**. Stock Homebrew LLVM will **not** correctly build `--enable-win32on64`.

### Obtaining the patched compiler

| Method | Status |
|--------|--------|
| `brew install gcenx/wine/cx-llvm` | ⚠️ Reported unavailable (GabLeRoux issue #51, May 2025) |
| Compile bundled `clang/llvm` from the CrossOver source tarball | Slow, but self-contained and version-matched |

### Two-stage build order

If you must build `win32on64`:

1. Build `wine64` first (as shown above).
2. Build `wine32on64` against the 64-bit tree:

```bash
mkdir -p "$BUILDROOT/wine32on64"
cd "$BUILDROOT/wine32on64"

CC=clang CXX=clang++ \
<path-to-source>/configure \
  --enable-win32on64 \
  --with-wine64="$BUILDROOT/wine64" \
  --without-cms \
  --without-openal \
  --without-gstreamer \
  --without-gphoto \
  --without-krb5 \
  --without-sane \
  --without-vulkan \
  --disable-vulkan_1 \
  --disable-winedbg \
  --disable-winevulkan \
  --disable-tests

make -j$(sysctl -n hw.ncpu)
```bash

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `configure: error: Your bison version is too old` | System bison 2.3 is being used | Put Homebrew bison first on `PATH`; verify `which bison` |
| `clang: error: no such file or directory` | `cx-llvm` not installed | Not needed for 64-bit-only build; use stock `clang` |
| `make` fails with missing headers | Missing Homebrew deps | `brew install bison mingw-w64 meson pkg-config` |
| Built binaries won't execute | `com.apple.quarantine` xattr | `sudo xattr -r -d com.apple.quarantine <build-tree>` |
| `distversion.h` missing | Configure-time generation issue | Create manually (check gist comments for exact macro body) |

### Build time expectations

- **~10–20 minutes** on a 10-core M4 Pro (cold build)
- **1.5–2.5 hours** on a 3-vCPU CI runner
- Disk usage: ~5 GB for the build tree

---

## Next Steps: Swap into CrossOver

After the build completes, deploy the patched modules into a copy of CrossOver:

```bash
cd Endfield_FineWine
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app`, swaps in the three patched modules, adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`, re-seals the bundle, and produces `/Applications/CrossOver_Endfield_Patch.app`.

See the [Swapping into CrossOver](../swapping-into-crossover.md) page for the full deployment procedure, including manual steps and code-signing details.

---

## Related Documentation

| Page | Relevance |
|------|-----------|
| [Installation](../installation.md) | Full end-to-end setup: build → swap → bottle → launch |
| [Swapping into CrossOver](../swapping-into-crossover.md) | Deploying built Wine modules into CrossOver.app |
| [Technical Architecture](../technical.md) | How the patched modules work (Rosetta fixes, ACE patches, rpath) |
| [CrossOver Wine Architecture](../03-crossover-wine-architecture.md) | Bundle layout, `win32on64`, Rosetta 2 stack |
| [dw-proton ACE Patches](../02-dwproton-ace-patches.md) | The Wine patches applied during this build |

---

## References

- [CrossOver source downloads](https://www.codeweavers.com/crossover/source)
- [CrossOver source tarball directory](https://media.codeweavers.com/pub/crossover/source/) (HTTP 403 to automated fetchers — use a browser)
- [Gcenx/wine-on-mac](https://github.com/Gcenx/wine-on-mac)
- [Gcenx/winecx (crossover-wine branch)](https://github.com/Gcenx/winecx)
- [sarimarton compile gist](https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647)
- [GabLeRoux/macos-crossover-wine-cloud-builder](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder) (issue #51: `cx-llvm` unavailable)
- [MacPorts wine-crossover](https://ports.macports.org/port/wine-crossover/)
- [CodeWeavers: What's in and out for CrossOver 27](https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27)

---

> [!TIP]
> If
