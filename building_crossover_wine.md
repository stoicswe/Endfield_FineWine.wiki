# Building CrossOver Wine for Endfield_FineWine

> **Engineering Reference** — This page covers the complete process of building CrossOver's Wine from source on Apple Silicon, applying the necessary patches, and deploying the result. For the user-facing quick start, see [installation.md](installation.md). For the technical architecture, see [technical.md](technical.md).

## Overview

Building the patched Wine involves compiling a custom x86_64 Wine tree from CrossOver's source, applying two categories of patches (Rosetta 2 signal-handling fixes and dw-proton anti-cheat backports), and surgically swapping the resulting modules into a copy of CrossOver. This is not a native arm64 build — it is an x86_64 build that runs under Rosetta 2 translation, which is required for the dw-proton int3 hack (`#ifdef __x86_64__`).

**Key constraints:**
- **No `cx-llvm` available** — the prebuilt patched compiler bottle was removed from Homebrew (GabLeRoux issue #51)
- **No `win32on64` needed** — Endfield is 64-bit only; the standard toolchain suffices
- **CrossOver 26.3 specifically** — the swapped modules must match the build's Wine 11.0 ABI

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on the 3-vCPU CI runner) |

### Homebrew Dependencies

```bash

# toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# runtime libs

brew install freetype gnutls molten-vk sdl2
```bash

> ⚠️ **Critical:** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify with `which bison` (must NOT be `/usr/bin/bison`).

## Build Process

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Build the Patched Wine

The recommended single-shot command:

```bash
./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build
```bash

Or execute manually for debugging:

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**What happens under the hood:**
1. **Fetch** — downloads the CrossOver 26.3 source tarball from `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz`
2. **Patch** — applies the stage-1 macOS Rosetta fixes and the stage-2 dw-proton patches
3. **Configure** — runs `./configure --enable-win64` with the standard Apple/Homebrew clang toolchain under `arch -x86_64`
4. **Build** — compiles a 64-bit-only Wine (no 32-bit `win32on64` tree needed)

### Step 3: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` to `/Applications/CrossOver_Endfield_Patch.app`
2. Swaps in the 3 patched modules:
  - `x86_64-unix/ntdll.so` (Rosetta fixes + QPC timing)
  - `x86_64-windows/kernel32.dll` (int3 spoof)
  - `x86_64-windows/ntoskrnl.exe` (17 em-backports)
3. Injects the `@loader_path/../../../lib64` rpath into `ntdll.so` so `cxcompatdb.so` can find `libgnutls.30.dylib`
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the signature before the first launch

**Manual deployment** (for auditing):

```bash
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

# ntdll.so needs CrossOver's lib64 rpath, then re-seal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

## Technical Architecture

### Why x86_64 Under Rosetta 2?

The dw-proton int3 hack (`dlls/kernel32/module.c`) is guarded by `#ifdef __x86_64__`. It only compiles into an x86_64 Wine build. On Apple Silicon, CrossOver's Wine is an x86_64 build translated by Rosetta 2 to arm64 — this is exactly where the hack compiles in. A future native arm64 CrossOver would **not** include it.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```json

### The cx-llvm Blocker (Resolved)

`win32on64` (32-bit Windows code inside a 64-bit x86_64 Mach-O) requires CodeWeavers' patched clang/LLVM. Stock Homebrew `llvm` will **not** correctly build `--enable-win32on64`. However, since Endfield is 64-bit only, we build a **64-bit-only Wine** with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the `cx-llvm` blocker entirely.

### The Two Novel Rosetta Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c`:

1. **NOP skip** — VMProtect emits multi-byte `0F 1F` NOPs pervasively (100k+ per launch); Rosetta raises an illegal-instruction fault on them. The fix decodes the NOP length and skips it.
2. **Privileged instruction classification** — ACE's driver reads `mov rbx, cr3` (CR3, ring-0 only). On Linux this is a `#GP` → Wine reports `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta it arrives as an *invalid-opcode* fault. The fix calls Wine's existing `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` (matching Linux).

### The Surgical Module Swap

Instead of replacing the entire CrossOver app, we swap only 3 core modules and let CrossOver provide D3DMetal/Metal + fonts/TLS:

| Module | Contains |
|--------|----------|
| `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

## Patch Inventory

### Stage 1: macOS Rosetta Fixes (`patches/stage1-macos/`)

- `signal_x86_64.c` — NOP skip + privileged-instruction fix

### Stage 2: dw-proton Port (`patches/stage2-dwproton/`)

Originates from the [dw-proton (Dawn Winery)](https://dawn.wine/) project:

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

> **Note:** dw-proton moved all Wine patches out of `patches/wine/` into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`) as of release `11.0-2`. The patches in this repo are already extracted and verified to apply cleanly.

## Troubleshooting Build Failures

### "Your bison version is too old"

```bash
which bison  # Should be /opt/homebrew/bin/bison, NOT /usr/bin/bison
brew install bison
export PATH="/opt/homebrew/bin:$PATH"
```bash

### "cx-llvm not found"

The `gcenx/wine/cx-llvm` bottle is no longer available (GabLeRoux issue #51). Since we build 64-bit-only, we don't need it. Ensure you're not passing `--enable-win32on64` to configure.

### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3 specifically.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand
