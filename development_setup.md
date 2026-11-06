# Endfield_FineWine Development Documentation

> **Status:** ✅ Working (2026‑09‑23)  
> **Target Platform:** Apple Silicon macOS (M‑series) with CrossOver 26.x (x86_64 under Rosetta 2)  
> **Primary Goal:** Enable **Arknights: Endfield** to launch, pass the ACE anti‑cheat, and render via Apple’s **D3DMetal** stack.  

---

## 1. Development Environment Setup

### 1.1 OS & Hardware Requirements

| Requirement | Details |
|-------------|---------|
| **OS** | macOS 15 (Sequoia) or newer. Tested on macOS 27.0 (Apple M4 Pro). |
| **CPU** | Apple Silicon (M1/M2/M3/M4). Intel CPUs are **not supported** – the project relies on Rosetta 2 for x86_64 Wine. |
| **Memory** | Minimum **16 GB** unified memory. 24 GB is the reference machine (M4 Pro). |
| **Storage** | ~5 GB free for the build tree; build time ~20‑60 min on an M4. |
| **Rosetta 2** | Must be installed and active: `softwareupdate --install-rosetta --agree-to-license`. The patched Wine is **x86_64** and runs under Rosetta 2. |
| **CrossOver** | Licensed CrossOver 26.3 (or newer) installed from <https://www.codeweavers.com/crossover>. |
| **Homebrew** | Required for system packages: `brew.sh`. Install on Apple Silicon (`/opt/homebrew`). |
| **Xcode Command Line Tools** | `xcode-select --install` (provides clang, make, etc.). |
| **Additional Homebrew Packages** (see `scripts/build-wine.sh` for full list): `bison`, `flex`, `mingw-w64`, `pkg-config`, `freetype`, `gnutls`, `molten-vk`, `sdl2`, `gphoto2`, `gst-plugins-base`, `krb5`, `sane-backends`, `glslang`, `meson`. |

### 1.2 Getting the Source

```bash

# Clone the repository (replace <your-fork-url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 1.3 Installing the Toolchain

```bash

# Homebrew packages required for building the patched Wine

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config freetype gnutls molten-vk sdl2 gphoto2 gst-plugins-base krb5 sane-backends glslang meson

# Verify bison version (must be ≥ 3.0)

bison --version
```bash

### 1.4 Building the Patched Wine

The build script is **self‑contained** and uses the Apple‑Silicon clang from `gcenx/wine/cx-llvm`.  

```bash

# From the repository root

./scripts/build-wine.sh all
```python

*What the script does*  

1. **Deps** – installs missing Homebrew packages.  
2. **Fetch** – downloads the CrossOver 26.3 source tarball (`crossover-sources-26.3.0.tar.gz`).  
3. **Configure** – runs `./configure` with the appropriate flags (see `scripts/build-wine.sh` for the exact command).  
4. **Build** – `make -j$(sysctl -n hw.ncpu)` producing `wine64` and `wine32on64`.  

> **Important:** The script forces the build to run under `arch -x86_64` so the resulting binaries are **x86_64** (the only architecture that satisfies the `#ifdef __x86_64__` guard in the int3 hack).  

### 1.5 CrossOver Bundle Preparation

1. **Copy the patched binaries** into a copy of the CrossOver app:  

```bash

# 1) Create a staging folder

ditto --noextattr --noqtn /Applications/CrossOver.app build/CrossOver_patched.app

# 2) Replace the Wine binaries (adjust paths as needed)

cp build/wine64/build/wine64 /Applications/CrossOver_patched.app/Contents/SharedSupport/CrossOver/bin/
cp build/wine64/build/wine32on64/build/wine32on64 /Applications/CrossOver_patched.app/Contents/SharedSupport/CrossOver/bin/

# (If you have a custom `wine32on64-preloader`, copy that as well.)

```bash

2. **Patch the bundle identifier** (so launchers target the patched app):  

```bash

# Edit Info.plist → CFBundleIdentifier = com.codeweavers.CrossOvEF

# (or use the provided script `scripts/01-patch-bundle-id.sh`)

```text

3. **Code‑sign and quarantine removal** (see §8 for details).  

---

## 2. Coding Standards and Guidelines

| Area | Guideline |
|------|-----------|
| **Naming** | Use `snake_case` for Python scripts, `camelCase` for Swift, `SCREAMING_SNAKE_CASE` for constants. Prefix private symbols with `_`. |
| **Formatting** | Run `clang-format -style=llvm -i *.c *.h *.swift *.py` before committing. |
| **Commit messages** | Follow the conventional format: `type(scope): short description`. Example: `fix(bottle): correct cxcompatdb rpath`. |
| **PR workflow** | 1. Fork the repo → create a feature branch (`feat/xxmi-mod-load`). 2. Open a PR → CI runs automatically. 3. At least **2** reviewers must approve. 4. Squash‑merge after CI passes. |
| **Documentation** | All public functions must have a docstring/comment block. Update `README.md` and the wiki when architecture changes. |
| **License compliance** | All source files must retain their original license header. The project is **LGPL‑2.1-or-later** for Wine patches; the rest of the repo is **MIT**. |
| **Testing** | Every new feature must have at least one integration test (see §4). |
| **Static analysis** | Run `clang-tidy` and `cppcheck` locally; CI enforces the same checks. |

---

## 3. Project Structure and Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions, issue templates
├─ docs/                         # Full engineering write‑up (10‑17)
├─ patches/                      # Wine patches (stage1, stage2, ace-core)
│   ├─ x64/
│   │   ├─ stage1-macos/        # Rosetta 2 NOP & privileged‑instruction fixes
│   │   └─ stage2-dwproton/     # dw‑proton ACE patches
│   └─ README.md
├─ scripts/                      # Build, swap, bottle creation, capture
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   └─ 01-capture-failure.sh
├─ patcher-app/                  # GUI (SwiftPM) – FineWine Patcher.app
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   └─ ContentView.swift
│   │   └─ Tests/
│   └─ README.md
├─ build-from-source/            # (optional) detailed build instructions
├─ mod-injection/                # Research notes on XXMI/EFMI loading
│   └─ README.md
├─ project-information/          # Milestones, risk register, architecture diagrams
├─ references.md                 # Consolidated source list
└─ README.md                     # Quick‑start guide
```text

### 3.1 Patch Organization

| Directory | Purpose |
|-----------|---------|
| `patches/x64/stage1-macos/` | Rosetta 2 fixes (`0F 1F` NOP‑skip, privileged‑instruction handling). |
| `patches/x64/stage2-dwproton/` | Full dw‑proton ACE patch set (int3 spoof, ntoskrnl em‑backports, QPC reimplementation). |
| `patches/x64/stage2-dwproton/ace-core/` | Additional ACE‑CORE patches (lsass stub, token handling, MDL/section‑view). |
| `patches/x64/stage1-macos/0009-0010/` | Int3‑stub and gate for `KiUser*Dispatcher`. |

### 3.2 Build System

*Primary script*: `scripts/build-wine.sh` – orchestrates deps → fetch → configure → build.  
*Secondary scripts*:  

| Script | Function |
|--------|----------|
| `swap-into-crossover.sh` | Copies patched binaries into a CrossOver copy, re‑signs, removes quarantine. |
| `create-bottle.sh` | Generates a new bottle (`Arknights Endfield`) with the desired backend (`d3dmetal`, `dxmt`, `dxvk`). |
| `01-capture-failure.sh` | Captures full CrossOver logs (`CX_LOG`) with targeted `WINEDEBUG` channels. |

### 3.3 Deployment Pipeline

1. **Build** → `./scripts/build-wine.sh all` → produces `wine64`/`wine32on64`.  
2. **Swap** → `./scripts/swap-into-crossover.sh` (runs after the app is built).  
3. **Sign & quarantine** → `codesign --force --sign - CrossOver_Endfield_Patch.app` + `xattr -drs com.apple.quarantine …`.  
4. **Launch** → open `CrossOver_Endfield_Patch.app` → create bottle → install game → launch.  

All steps are **idempotent**; re‑running the swap script will re‑apply the same patches without breaking existing state.

---

## 4. Testing Procedures

### 4.1 Unit & Integration Tests

*Unit tests* are limited (mostly C/C++). Use `make check` (wrapped by the CI) to run the existing suite.  

*Integration tests* are exercised via the **bottle creation** and **launch** scripts:  

```bash

# Create a fresh bottle (DXMT backend)

./scripts/create-bottle.sh --backend dxmt --name test-bottle

# Install the Gryphline launcher into the bottle

./scripts/create-bottle.sh --install-launcher ~/Downloads/GRYPHLINK_1.6.0.exe

# Launch the game (direct launch, unsupported but useful for debugging)

./scripts/launch-endfield.sh --debugmsg "+process,+module,+ntoskrnl"
```python

### 4.2 CI Pipeline

GitHub Actions runs on **macOS‑13** (Apple Silicon) and **ubuntu‑22.04** (x86_64). Workflows:

| Workflow | Trigger | Main steps |
|----------|---------|------------|
| `ci/build.yml` | PR / push | `brew install` deps → `./scripts/build-wine.sh all` → run unit tests → run integration tests (`scripts/01-capture-failure.sh`) → upload artifacts (`build/*.log`, `cxbottle.conf`). |
| `ci/release.yml` | Tag push (`vX.Y.Z`) | Build → sign → create GitHub Release → upload `CrossOver_Endfield_Patch.app` and source tarball. |

All CI jobs enforce **code‑coverage ≥ 80 %** and **linting** (clang‑tidy, cppcheck).  

### 4.3 Running Tests Locally

```bash

# Run the full test suite (includes bottle creation & launch)

./scripts/01-capture-failure.sh --backend dxmt --name test-bottle --debugmsg "+process,+module,+ntoskrnl"

# Run only the bottle‑creation tests

./scripts/create-bottle.sh --backend d3dmetal --name test-bottle && \
  ./scripts/create-bottle.sh --install-launcher ~/Downloads/GRYPHLINK_1.6.0.exe
```python

---

## 5. CI/CD Pipeline

### 5.1 GitHub Actions Overview

**Repository secrets** (set in *Settings → Secrets*):  

| Secret | Purpose |
|--------|---------|
| `CI_TOKEN` | Auth token for GitHub API (used by release workflow). |
| `CODESIGN_CERT` | Ad‑hoc signing certificate (base64‑encoded). |
| `CODESIGN_KEY` | Private key for ad‑hoc signing. |
| `CI_ARTIFACTS` | Path to upload artifacts (optional). |

**Key workflow files** (located in `.github/workflows/`):  

- `ci/build.yml` – builds the patched Wine, runs unit & integration tests, produces `build/` artifacts.  
- `ci/release.yml` – on tag push, signs the patched CrossOver app, creates a GitHub Release, uploads the signed app and source tarball.  

### 5.2 Release Process

1. **Tag** the commit: `git tag -a v1.2.3 -m "Release 1.2.3"`  
2. Push: `git push origin v1.2.3`  
3. GitHub Actions automatically:  

  - builds the patched Wine,  
   *
