# Building CrossOver Wine

> **Engineering Reference** · Endfield_FineWiki
>
> This page documents how to build the patched CrossOver Wine used by Endfield_FineWine, deploy it into a copy of CrossOver, and create the game bottle. It is the engineering counterpart to the [installation guide](../installation.md) and the [technical architecture overview](../technical.md).

---

## Overview

Endfield_FineWine does not redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield. Instead, it provides:

1. **Patches** to CrossOver's (LGPL) Wine source
2. **Scripts** to build, deploy, and configure the patched Wine
3. **Documentation** for the entire pipeline

The build produces a **minimal, 64-bit-only Wine** targeting CrossOver 26.3. Only three core modules are swapped into a copy of CrossOver; everything else (graphics, audio, fonts, TLS) comes from the stock CrossOver installation.

> [!IMPORTANT]
> You must bring your own licensed copy of CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The build scripts do not download or redistribute CrossOver binaries.

---

## Prerequisites

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required. The patched Wine is x86_64 and runs under Rosetta 2. |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this build's Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```

### Install Xcode Command Line Tools and Homebrew

```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

> On Apple Silicon, Homebrew installs to `/opt/homebrew`. Ensure `/opt/homebrew/bin` is on your `PATH`.

---

## Build Scripts Overview

All build operations are driven by `scripts/build-wine.sh`. The script renders a live terminal dashboard (step checklist, progress bars, scrolling log tail) when run interactively. Piped output or CI receives plain log output; set `NO_UI=1` to force plain logs. Full output of every step is always written to `build/<step>.log`.

| Command | Purpose |
|---------|---------|
| `./scripts/build-wine.sh deps` | Install Homebrew dependencies (bison, mingw-w64, meson, pkg-config, …) |
| `./scripts/build-wine.sh fetch` | Download CrossOver 26.3 Wine source (~142 MB) and git-init it |
| `./scripts/build-wine.sh apply` | `git apply` all 24 patches (verified to apply cleanly) |
| `./scripts/build-wine.sh configure` | Configure 64-bit-only Wine under `arch -x86_64` (Rosetta host) |
| `./scripts/build-wine.sh build` | Compile with `make -j` |
| `./scripts/build-wine.sh all` | Run the entire pipeline in one shot (deps → fetch → patch → configure → build) |

---

## Step-by-Step Build

### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```

### 2. Install Dependencies

```bash
./scripts/build-wine.sh deps
```

This installs the Homebrew packages required to build Wine. If you already have them installed, this step is a no-op.

> [!NOTE]
> macOS ships `bison` 2.3, but Wine requires **bison ≥ 3.0**. The `deps` step installs a modern `bison` via Homebrew and ensures it takes precedence on `PATH`.

### 3. Fetch the Wine Source

```bash
./scripts/build-wine.sh fetch
```

This downloads the CrossOver 26.3 Wine source tarball (~142 MB) from CodeWeavers and initializes a local git repository in `build/wine-src`.

### 4. Apply the Patches

```bash
./scripts/build-wine.sh apply
```

This applies all 24 patches from `patches/` to the Wine source tree. The patch set includes:

- Two novel Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`
- The dw-proton anti-cheat port (`ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC timing)
- Minor build fixes (e.g. `SONAME_LIBVULKAN` fallback)

See [patches/README.md](../patches/README.md) for the complete inventory and licensing notes.

### 5. Configure the Build

```bash
./scripts/build-wine.sh configure
```

This configures a **64-bit-only** Wine tree under `arch -x86_64` (the Rosetta host). Output lands in `build/wine-build64`.

> [!IMPORTANT]
> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this build uses the standard toolchain (Apple/Homebrew clang + mingw-w64). This sidesteps the now-unavailable patched CrossOver clang (`cx-llvm`), which was previously required for `win32on64` (32-bit Windows code inside a 64-bit macOS process).

### 6. Build Wine

```bash
./scripts/build-wine.sh build
```

This runs `make -j` inside `build/wine-build64`. On a 10-core M4 this takes roughly 10 minutes.

### 7. One-Shot Build (Alternative)

To run the entire pipeline without stepping through each phase:

```bash
./scripts/build-wine.sh all
```

---

## Build Architecture

### Why 64-Bit Only

CrossOver's `win32on64` feature (running 32-bit Windows code inside a 64-bit macOS process) requires CodeWeavers' patched clang/LLVM (`cx-llvm`), which is no longer distributed via Homebrew and is not bundled in the CrossOver 26.3 source tarball. Because Arknights: Endfield is a **64-bit-only** game (`Endfield.exe` loads at `0x140000000`, all game DLLs at 64-bit addresses), the project builds a **64-bit-only Wine** with the standard toolchain.

The DIY build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — it is **not** a native arm64 Wine. This is important because the dw-proton int3 dispatcher spoof is guarded by `#ifdef __x86_64__` and only compiles into an x86_64 build.

### Minimal Build

The build is intentionally minimal: no bundled fonts, TLS, or graphics libraries. This is fine because the pipeline surgically swaps only three core modules into CrossOver, which already provides everything else:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

---

## Deploying into CrossOver

After building, deploy the patched modules into a copy of CrossOver:

```bash
./scripts/swap-into-crossover.sh
```

This script:

1. Copies `/Applications/CrossOver.app` to a staging folder
2. Swaps in the three patched modules (moving originals aside as `.cxorig` backups)
3. Optionally installs Apple's GPTK4 / D3DMetal if `GPTK_DIR` points at a mounted GPTK DMG
4. Injects the `@loader_path/../../../lib64` rpath into `ntdll.so` so `cxcompatdb.so` (and thus D3DMetal) can load
5. Re-seals the bundle with an ad-hoc signature (`--preserve-metadata=entitlements`)
6. Verifies the bundle and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### The `LC_RPATH` Fix

CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at process startup to apply the bottle's graphics backend. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling image (`ntdll.so`). The minimal Wine build's `ntdll.so` only carried `@loader_path/`, so `cxcompatdb.so` silently failed to load, causing DirectX device creation failure (`80004005`).

The fix, automated in `swap-into-crossover.sh`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver