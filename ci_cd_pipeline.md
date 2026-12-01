# Endfield_FineWine Development Documentation

> **Status:** ✅ Working (2026‑09‑23)  
> **Target Platform:** Apple Silicon macOS (M‑series) with CrossOver Wine (x86_64 under Rosetta 2)  
> **Game:** Arknights: Endfield (Unity IL2CPP, DirectX 11/12, Vulkan)  

---  

## 1. Overview

Endfield_FineWine is a **custom‑patched CrossOver Wine** that enables **Arknights: Endfield** to run on Apple Silicon macOS.  
The stack consists of:

| Layer | Component | Notes |
|------|-----------|-------|
| **Game** | Unity IL2CPP (Arknights: Endfield) | Defaults to Vulkan; DX11 via `-force-d3d11` or DXMT. |
| **Wine** | Custom‑patched **x86_64** Wine (64‑bit only) | Built with Apple Homebrew clang, **no** `win32on64`/`cx-llvm`. |
| **Graphics** | **DXMT** (Direct3D 11 → Metal) **or** **MoltenVK** (Vulkan → Metal) | DXMT is the default; MoltenVK is used for Vulkan. |
| **Anti‑Cheat** | **ACE** (Anti‑Cheat Expert) | Patched via dw‑proton `ntoskrnl` back‑ports, int3‑stub, QPC timing, and the **Rosetta 2** NOP‑skip & privileged‑instruction fixes. |
| **Anti‑Cheat Kernel** | `ACE‑BASE.sys` (kernel driver) + `ACE‑CORE*.sys` (kernel driver) | `ACE‑CORE` bugcheck (`0x65636157`) is a deliberate kernel‑level check; the fix is **stage‑1** (protector) + **stage‑2** (ntoskrnl) patches. |
| **Runtime** | `runtime.json` (runtime format), `runtime.swift` (SwiftCore), `runtime.json` version 2 | Runtime describes prefix, loader, graphics backend, and per‑prefix settings. |
| **Packaging** | `scripts/swap-into-crossover.sh`, `scripts/build-wine.sh`, `scripts/build-finewine-runtime.sh` | Automates Wine build, module swap, code‑signing, quarantine removal, and bottle creation. |

The **critical path** is:

1. **Capture the real failure** (Milestone 1) → confirm it is a **protector‑exception handling loop** (not a kernel‑driver wall).  
2. **Stage 1** (protector) → implement the **Rosetta 2 NOP‑skip** and **privileged‑instruction** fixes (Milestone 3).  
3. **Stage 2** (dw‑proton) → port the minimal load‑bearing patch set (Milestone 6).  
4. **Graphics & timing tuning** (Milestone 7) → enable playable experience.  

---  

## 2. Prerequisites

| Item | Minimum Version | Notes |
|------|---------------|-------|
| **macOS** | 26.5 (Sequoia) or newer | Apple Silicon (M1/M2/M3/M4) required. |
| **CrossOver** | 26.3.0 (or 27‑Preview) | Must be **x86_64** (Rosetta 2). |
| **Wine** | 11.0 (bundled with CrossOver) | Must be built **64‑bit only** (no `win32on64`). |
| **Homebrew** | 4.0+ | `brew install bison mingw-w64 meson pkg-config clang clang++ flex git`. |
| **Xcode Command Line Tools** | 15.0+ | `xcode-select --install`. |
| **Git** | 2.45+ | For version control. |
| **Homebrew LLVM** | `brew install gcenx/wine/cx-llvm` **or** compile bundled clang/llvm from CrossOver source (recommended). |
| **Additional tools** | `make`, `bison` (≥ 3.0), `flex`, `meson`, `ninja`, `cmake`, `python3`, `pip`, `pipenv` (optional). |
| **Hardware** | Apple Silicon (M‑series) with at least **16 GB RAM** (32 GB recommended). |
| **Disk space** | ~10 GB free (build artefacts, CrossOver app, bottles). |

> **NOTE:** The `win32on64`/`cx-llvm` toolchain is **not required** for Endfield (64‑bit only). Use the **standard clang** from Homebrew or the bundled clang from CrossOver source.

---  

## 3. Environment Setup

### 3.1 System Configuration

```bash

# Verify macOS version and architecture

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string

# Verify Rosetta 2 is available (required for x86_64 Wine)

softwareupdate --install-rosetta --agree-to-license
```bash

### 3.2 Install Homebrew & Core Packages

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew update

# Core development tools

brew install bison mingw-w64 meson pkg-config clang clang++ flex git

# Optional: LLVM/Clang from Homebrew (if you prefer not to use bundled clang)

brew install gcenx/wine/cx-llvm   # optional, see §3.4
```bash

### 3.3 Install CrossOver

```bash
brew install --cask crossover   # installs CrossOver 26.3.0 (or newer)
```bash

### 3.3.1 Verify CrossOver Wine Architecture

```bash
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected output (x86_64):

# /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver: Mach-O 64-bit executable x86_64

```bash

If the output shows `arm64` (native ARM64), you are **not** using Rosetta 2 and the dw‑proton int3 hack will not compile.

### 3.3.2 Install FEX (FEX‑Emulation) – optional but recommended

FEX enables **ARM64‑only** Wine builds (no Rosetta).  

```bash

# Install FEX (requires Xcode 15+)

brew install fex-emu

# Verify FEX works

fex --version
```python

> **NOTE:** FEX is only needed if you plan to run a **native ARM64** Wine build (no Rosetta). The dw‑proton int3 hack is `#ifdef __x86_64__`, so it will not compile in a native ARM64 Wine.

### 3.4 Build the Patched Wine (Milestone 4)

```bash

# 1) Clone the CrossOver source (matching the version bundled with CrossOver)

git clone https://github.com/CodeWeaversInc/crossover-wine.git
cd crossover-wine

# 2) Checkout the exact version that ships with your CrossOver app

# (e.g., 26.3.0 – check the bundle’s Info.plist)

git checkout tags/v26.3.0

# 3) Apply the patched clang/llvm if needed (see §3.4)

# (the bundled clang may be outdated; see §3.4)

# 4) Build the 64‑bit Wine (no win32on64)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win64 --with-vulkan --disable-tests \
    --without-alsa --without-capi --without-dbus --without-inotify \
    --without-oss --without-pulse --without-udev --without-v4l2 \
    --without-gsm --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 5) Build the 32‑bit‑on‑64 Wine (only if you need 32‑bit support)

mkdir -p build/wine32on64 && cd build/wine32on64
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
    --without-cms --without-openal --without-gstreamer --without-gphoto \
    --without-krb5 --without-sane --without-vulkan --disable-vulkan_1 \
    --disable-winedbg --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```python

> **Important:** The build script `scripts/build-wine.sh` automates the above steps. Run it with `./scripts/build-wine.sh all` to perform a full build (deps → fetch → configure → build).

### 3.4 Patch Application

All patches live under `patches/`. The dw‑proton patch set (the one that makes Endfield launch) is located at:

```python
patches/x64/stage2-dwproton/
```python

Apply the patches with:

```bash
git apply patches/x64/stage2-dwproton/0001-ntoskrnl-Implement-ACE-CORE-new-imports.patch
git apply patches/x64/stage2-dwproton/0002-ntoskrnl-Implement-ACE-CORE-new-imports.patch

# … continue for all 31 patches (see patches/README.md)

```python

After applying, rebuild the Wine binaries (`make -j$(sysctl -n hw.ncpu)`) and re‑sign the bundle (see §5).

---

## 4. Project Structure

```text
Endfield_FineWine/
├─ finewine-app/                     # SwiftCore runtime (UI, settings, launcher)
│   ├─ Sources/
│   │   └─ FineWineCore/
│   │       ├─ Runtime.swift
│   │       ├─ PrefixSettings.swift
│   │       └─ GameFixes.swift
│   └─ Resources/
│       └─ Localizable.strings (i18n)
├─ runtime/                           # Runtime format & utilities
│   ├─ runtime.json                     # Runtime description (id, name, version, root, loader, etc.)
│   ├─ runtime.swift                    # SwiftCore runtime logic
│   └─ runtime-patches/                 # Runtime patches (e.g., 0001‑ntoskrnl, 0002‑em-backports)
├─ patches/                            # All Wine patches (dw-proton, Rosetta, etc.)
│   ├─ x64/
│   │   ├─ stage1-macos/                # Rosetta 2 NOP‑skip & privileged‑instruction fixes
│   │   └─ stage2-dwproton/             # dw‑proton ntoskrnl back‑ports, QPC patch, etc.
│   └─ README.md                        # Patch inventory & usage
├─ scripts/                            # Build & deployment automation
│   ├─ build-wine.sh                     # Build Wine (64‑bit) – deps → fetch → configure → build
│   ├─ build-finewine-runtime.sh         # Build runtime, apply patches, sign, package
│   ├─ swap-into-crossover.sh            # Deploy patched Wine into CrossOver.app
│   └─ test-finewine-runtime.sh          # Run the full runtime test suite
├─ tests/                              # Automated test suite
│   ├─ runtime/                         # Runtime‑specific tests (e.g., ACE, graphics, ACE‑core)
│   └─ scripts/                         # Helper scripts for test harness
└─ patches/                            # All Wine patches (dw‑proton, Rosetta, etc.)
    ├─ x64/
    │   ├─ stage1-macos/                # Rosetta 2 NOP‑skip & privileged‑instruction fixes
    │   └─ stage2-dwproton/             # dw‑proton ntoskrnl back‑ports, QPC patch, etc.
    └─ README.md                        # Patch inventory & usage
```javascript

### 4.1 Key Runtime Files

| File | Purpose |
|------|---------|
| `runtime.json` | Describes the runtime (id, name, version, root path, loader, graphics backend, etc
