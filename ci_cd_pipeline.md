# Endfield_FineWine Development Documentation

> **Arknights: Endfield on Apple Silicon** — A compatibility project that patches CrossOver Wine to run Arknights: Endfield on Apple Silicon macOS, bypassing the VMProtect/TenProtect protector and ACE anti-cheat barriers that previously made the game impossible under CrossOver.

---

## 1. Overview

### 1.1 What This Project Is

Endfield_FineWine is a set of **patches to CrossOver's LGPL Wine**, plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — developers bring their own licensed copies of each.

### 1.2 Scope & Ethics

- **Compatibility work only** — same category as Valve's Proton on Linux
- **No in-game advantage**, no modified game logic, no DRM circumvention
- **Does not bypass anti-cheat** — adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted
- Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE))
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

### 1.3 License Summary

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | MIT | |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; cannot be relicensed as MIT |
| `stage2-dwproton/` patches | Upstream authors' rights | Originate from dw-proton (Dawn Winery) |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later + Apache-2.0 | Bundles patched Wine modules and MoltenVK |

---

## 2. Development Environment Setup

### 2.1 System Requirements

| Requirement | Specification | Notes |
|-------------|---------------|-------|
| **Mac** | Apple Silicon (M-series) | **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Required for build toolchain |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon path: `/opt/homebrew` |
| **Disk / time** | ~5 GB build tree | Build ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI runner |

### 2.2 Initial Setup

```bash

# 1. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Install Xcode Command Line Tools

xcode-select --install

# 3. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 5. Install build dependencies

brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH. Verify with `which bison` — it must NOT be `/usr/bin/bison`.

### 2.3 Environment Verification

```bash

# Verify CrossOver Wine architecture (must be x86_64 for Rosetta 2)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify macOS version

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```text

---

## 3. Project Structure & Architecture

### 3.1 Directory Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # GitHub Actions helper scripts (Python)
│   └── workflows/            # CI/CD workflow definitions
├── docs/                     # Engineering and user documentation
├── patches/                  # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/         # Novel Rosetta 2 signal-handling fixes
│   ├── stage2-dwproton/      # dw-proton anti-cheat port
│   │   └── ace-core/         # ACE-CORE driver regression fixes
│   └── moltenvk/             # Patched MoltenVK
├── scripts/                  # Build, deploy, bottle, and launch scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   └── 01-capture-failure.sh
├── tests/                    # Test suite
│   └── test-msync-waitall.py
├── patcher-app/              # FineWine Patcher.app (Swift GUI)
│   ├── Sources/
│   └── Tests/
└── README.md
```python

### 3.2 Code Structure (Python Scripts)

| File | Purpose |
|------|---------|
| `patcher-app/scripts/check-telemetry-privacy.py` | Telemetry privacy validation |
| `.github/scripts/update-issue-version-dropdowns.py` | Issue template version dropdown updates |
| `.github/scripts/generate-wiki.py` | Wiki documentation generation |
| `.github/scripts/generate-release-notes.py` | Release notes generation |
| `.github/scripts/validate-issue-version.py` | Issue version validation |
| `.github/scripts/announce-discord-release.py` | Discord release announcements |
| `tests/test-msync-waitall.py` | MSync wait-all behavior test |

### 3.3 Technical Architecture

#### Core Fixes

The project combines **two novel Rosetta 2 signal-handling fixes** with a port of the Linux **dw-proton** anti-cheat patches:

1. **`0F 1F` NOP-skip** — VMProtect emits multi-byte NOPs that Rosetta 2 incorrectly faults on. The fix decodes the instruction length and advances `RIP` past it.
2. **Privileged instruction classification** — `mov rbx, cr3` generates an invalid-opcode fault under Rosetta instead of `#GP`. The fix delivers `EXCEPTION_PRIV_INSTRUCTION` to match Linux behavior.

#### Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### `LC_RPATH` Injection

CrossOver's `ntdll.so` loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib`. The minimal Wine build lacks the custom rpath, so `install_name_tool` injects `@loader_path/../../../lib64` into `ntdll.so` to ensure D3DMetal initializes correctly.

---

## 4. Build Process

### 4.1 Build the Patched Wine

```bash

# One-shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# Or step-by-step

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

**Key characteristics:**
- **64-bit-only Wine** — Endfield is 64-bit only, so no `cx-llvm` / `win32on64` needed
- **Standard toolchain** — Apple/Homebrew clang + `mingw-w64`
- **Minimal build** — No bundled fonts/TLS/graphics libs; CrossOver provides everything else

### 4.2 Deploy into CrossOver

#### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
3. Re-seals the bundle with an ad-hoc signature
4. Verifies the bundle
5. Moves it to `/Applications/CrossOver_Endfield_Patch.app`
6. Creates a double-clickable `Arknights Endfield.app` launcher

#### Manual Deployment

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
cp "$B/dlls/ntos
