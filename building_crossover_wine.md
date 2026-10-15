# Building CrossOver's Wine from Source

## Overview

This page documents the process of building CrossOver's Wine from source on Apple Silicon macOS. The patched Wine is the foundation of the Endfield_FineWine project — it provides the compatibility layer that allows **Arknights: Endfield** to run on macOS through a custom-patched CrossOver Wine build.

The build produces an **x86_64 Wine binary** that runs under Rosetta 2 on Apple Silicon. This is critical because the dw-proton anti-cheat patches (including the int3 dispatcher spoof) are guarded by `#ifdef __x86_64__` and only compile into an x86_64 Wine build.

> **What this page covers:** toolchain setup, dependencies, source acquisition, configure flags, the build process, output locations, and troubleshooting.

> **Related:** [installation.md](installation.md) — the full setup guide · [05-swapping-into-crossover.md](05-swapping-into-crossover.md) — deploying the built Wine into CrossOver · [13-working-solution.md](13-working-solution.md) — the complete solution overview

---

## Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner |

---

## ⚡ Key Finding: 64-Bit-Only Build

**Arknights: Endfield is 64-bit only.** You do **not** need `win32on64` or the custom CrossOver clang (`cx-llvm`) to build the patched Wine. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the now-unavailable patched CrossOver compiler entirely.

This is the recommended build path and significantly simplifies the process.

---

## Step 1: Install Dependencies

### Toolchain

```bash

# Build tools

brew install bison meson pkg-config flex mingw-w64

# Runtime libraries

brew install freetype gnutls molten-vk sdl2
```bash

> ⚠️ **The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with *"Your bison version is too old"* — often *after* a multi-hour build. Verify:
> ```bash
> which bison        # must NOT be /usr/bin/bison
> bison --version
> ```

### Verify the toolchain

```bash
which bison         # Homebrew bison, not /usr/bin/bison
which clang         # Xcode CLT clang
which make          # GNU make
which pkg-config
which flex
```bash

---

## Step 2: Acquire the Source

The patched Wine is built from **CrossOver 26.3's Wine source** (Wine 11.0 base). The source tarball is obtained via the project's build script:

```bash
./scripts/build-wine.sh fetch
```bash

This downloads the CrossOver 26.3 Wine source (~142 MB) from `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` and initializes it as a git repository in `build/wine-src/`.

> **Manual alternative:** Download the tarball directly from [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) (⚠️ 403s to automated fetchers; use a browser). The tarball pattern is:
> ```
> https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz
> ```

---

## Step 3: Apply Patches

The project's patches are applied in stages. The full patch set is documented in [patches/README.md](../patches/README.md).

```bash
./scripts/build-wine.sh apply
```bash

This `git apply`s all patches in the correct order. The patch families are:

| Stage | Patch set | Origin | Purpose |
|---|---|---|---|
| **Stage 1** | `stage1-macos/` | **Our own** | Two Rosetta 2 signal fixes: `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION` |
| **Stage 2** | `stage2-dwproton/` | dw-proton (Dawn Winery) | 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing |
| **ACE-CORE** | `ace-core/` | mary-ext fork | `DriverInit` return-address kernel-bit fix, `lsass.exe` stub, MDL implementations, Ob callbacks |

See [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) for the full patch-level inventory and [14-ace-core-regression.md](14-ace-core-regression.md) for the ACE-CORE regression analysis.

---

## Step 4: Configure

The build is configured for **64-bit-only** under `arch -x86_64` (Rosetta host):

```bash
./scripts/build-wine.sh configure
```bash

### What the configure step does

The script runs the following (abridged) inside `arch -x86_64`:

```bash
mkdir -p "$BUILDROOT/wine-build64" && cd "$BUILDROOT/wine-build64"

arch -x86_64 ./sources/wine/configure \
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
```yaml

### Key configure decisions

| Flag | Rationale |
|---|---|
| `--enable-win64` | 64-bit-only build (no `win32on64` needed) |
| `--without-x` | No X11 server (CrossOver provides its own GUI) |
| `--without-pulse` | No PulseAudio (macOS uses CoreAudio) |
| `--without-dbus` | No D-Bus (not needed on macOS) |
| `--disable-tests` | Skip Wine's test suite |

> **Why no `win32on64`?** Endfield is 64-bit only. `win32on64`/`cx-llvm` exist only to run 32-bit guest code. A 64-bit-only Wine builds with the standard toolchain, sidestepping the (now-unavailable) patched CrossOver clang.

---

## Step 5: Build

```bash
./scripts/build-wine.sh build
```javascript

This runs `make -j` on the configured tree. The build produces the three patched Wine modules that get swapped into CrossOver:

| Module | Build path | Contains |
|---|---|---|
| `ntdll.so` | `dlls/ntdll/ntdll.so` | Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

### Build output locations

After a successful build, the patched modules are found at:

```text
build/wine-build64/dlls/ntdll/ntdll.so
build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
```bash

---

## Step 6: Deploy into CrossOver

Once the patched Wine is built, deploy it into a copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules
3. Optionally installs GPTK4's D3DMetal if `GPTK_DIR` is set
4. Re-seals the bundle with an ad-hoc signature
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher

**Full details:** [05-swapping-into-crossover.md](05-swapping-into-crossover.md)

---

## The Complete Build Pipeline (One Shot)

For a clean from-scratch build and deploy:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into CrossOver
./scripts/create-bottle.sh           # 3. create the game bottle
```yaml

---

## The `LC_RPATH` / `cxcompatdb.so` Dependency

One critical detail handled by the swap script:

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap script bakes `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures D3DMetal initializes correctly in every process.

---

## Troubleshooting

### "Your bison version is too old"

```bash
which bison        # must NOT be /usr/bin/bison
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
```bash

### "cx-llvm is no longer available"

**Resolved by the 64-bit-only build path.** You do not need `cx-llvm` for Endfield since the game is 64-bit only. The standard toolchain works.

### Configure fails with unknown options

The configure flags documented here are from the CrossOver 19–22 era and may have been renamed/added in newer versions. Clone the repos and read `build_local.sh` + the configure help byte-for-byte before running:

```bash
cd sources/wine
./configure --help
```bash

### Build fails on `distversion.h`

If configure/make complains about a missing `wine/include/distversion.h`, create it by hand. The exact macro body is not captured in the community recipes — check the gist comments for the current value.

### Build produces x86_64 binaries that run under Rosetta 2

This is **expected and desired**. The DIY FOSS build produces x86_64 (Intel) Wine binaries that run under Rosetta 2 — it is NOT a native arm64 Wine. GabLeRoux's `build_local.sh` hard-forces this with the shebang `#!/usr/bin/env arch -x86_64 bash`.

✅ This is good news for the port: the dw-proton int3 hack is `#ifdef __x86_64__`, and this build path is exactly an x86_64 build — so the hack *will* compile in.

---

## Reference: Build Architecture

```javascript
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```javascript

The patched Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS.

---

## See Also

- **[installation.md](installation.md)** — full setup guide with build, deploy, bottle creation, and launch
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** — the historical research document (superseded by this page for the build path)
- **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** — deploying the built Wine into CrossOver, code-signing, SIP, quarantine
- **[patches/README.md](../patches/README.md)** — the Wine patch inventory + licensing (LGPL, dw-proton provenance)
- **[scripts/README.md](../scripts/README.md)** — the build/swap/bottle/launch/capture scripts
- **[13-working-solution.md](13-working-solution.md)** — the complete solution overview
