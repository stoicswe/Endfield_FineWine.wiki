# Endfield_FineWine Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
  - 1.1 Prerequisites  
  - 1.2 Installing Dependencies  
  - 1.3 Building the Patched CrossOver Wine  
  - 1.4 Optional Graphics Integration (CXPatcher)  
3. [Coding Standards and Guidelines](#coding-standards-and-guidelines)  
4. [Project Structure and Architecture](#project-structure-and-architecture)  
5. [Testing Procedures](#testing-procedures)  
6. [CI/CD Pipeline](#ci-cd-pipeline)  
7. [Contribution Guidelines](#contribution-guidelines)  
7.1 [PR Checklist](#pr-checklist)  
7.2 [Review Process](#review-process)  
7.3 [Commit Message Conventions](#commit-message-conventions)  
8. [Debugging and Troubleshooting](#debugging-and-troubleshooting)  
9. [Build and Release Process](#build-and-release-process)  
10. [Code Review Procedures](#code-review-procedures)  
11. [Links to Development Tools](#links-to-development-tools)  
12. [Appendix: Quick Reference Commands](#quick-reference-commands)  

---  

## 1. Overview

Endfield_FineWine is a community‑maintained project that patches **CrossOver** (a commercial Wine distribution) to enable **Arknights: Endfield** to run on Apple Silicon macOS.  

Key points:  

- The game uses **ACE (Anti‑Cheat Expert)**, a kernel‑driver‑based anti‑cheat that cannot be loaded directly into Wine.  
- The solution consists of **two major layers**:  
  1. **Stage 1** – Rosetta 2‑specific fixes to the VMProtect/TenProtect “tpshell” protector (`EndfieldBase.dll`).  
  2. **Stage 2** – dw‑proton’s anti‑cheat patches (int3‑stub, ntoskrnl em‑backports, QPC timing, etc.) that make the user‑mode ACE path work.  

All patches are applied to a **custom‑built 64‑bit CrossOver Wine** (x86_64 under Rosetta 2). The project does **not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself.  

---  

## 2. Development Environment Setup

### 2.1 Prerequisites

| Item | Minimum Version | Installation Command |
|------|----------------|----------------------|
| macOS | 15 (Sequoia) or newer (tested on 27.0) | `softwareupdate --install-rosetta --agree-to-license` |
| Xcode Command Line Tools | 15.x | `xcode-select --install` |
| Homebrew | latest | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| Python 3 | 3.11+ | `brew install python` |
| Git | latest | `brew install git` |
| `make` | GNU Make 4.0+ | `brew install make` |
| `bison` | ≥ 3.0 | `brew install bison` |
| `mingw-w64` | latest | `brew install mingw-w64` |
| `meson` | latest | `brew install meson` |
| `pkg-config` | latest | `brew install pkg-config` |
| `clang` / `llvm` | 15.x+ (Clang 15) | `brew install llvm` (or use the bundled `cx-llvm` bottle, see §2.4) |
| `git` | latest | `brew install git` |
| `cmake` (optional) | 3.25+ | `brew install cmake` |

> **Note:** The project **does not require** the `cx-llvm` bottle (the pre‑built patched clang). A **64‑bit‑only** Wine build is sufficient because Endfield is 64‑bit only.  

### 2.2 Installing Dependencies

```bash

# Core development tools

brew install bison mingw-w64 meson pkg-config clang llvm git cmake make

# Runtime libraries needed by the game and by DXVK/MoltenVK

brew install freetype gnutls molten-vk sdl2

# Optional: if you want to use CXPatcher for graphics only

brew install gstreamer
```bash

> **Verification** – after installation, run `bison --version` and `clang --version` to confirm they are ≥ 3.0 and 15.x respectively.

### 2.3 Building the Patched CrossOver Wine

The official CrossOver source tarball does **not** contain a patched clang/LLVM, so we build a **64‑bit‑only** Wine from the CrossOver source tree.

```bash

# 1️⃣ Clone the CrossOver source (replace <VERSION> with the release you target)

git clone https://github.com/tbodt/crossover-wine.git
cd crossover-wine
git checkout <VERSION>   # e.g. 26.3.0

# 2️⃣ Ensure the correct compiler is first on PATH

export CC="$(brew --prefix gcenx/wine/cx-llvm)/bin/clang"   # if cx-llvm is available

# otherwise use the system clang:

export CC=clang
export CXX=clang++

# 3️⃣ Build the 64‑bit tree (no win32on64 needed)

mkdir -p build/wine64 && cd build/wine64
CC=clang CXX=clang++ CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
../configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify \
  --without-oss --without-pulse --without-udev --without-usb \
  --without-v4l2 --without-gsm --disable-tests

make -j$(sysctl -n hw.ncpu)   # parallel build using all CPU cores
```bash

**Key points**  

- The `--enable-win64` flag forces a 64‑bit Wine build (the only one needed for Endfield).  
- The build produces `wine64` and `wine32on64` binaries in `usr/local/bin/`.  
- The build script (`scripts/build-wine.sh`) automates the steps above; you can invoke it directly:  

```bash
./scripts/build-wine.sh all   # deps → fetch → configure → build
```bash

### 2.4 Optional Graphics Integration (CXPatcher)

CXPatcher (`italomandara/CXPatcher`) can replace the **graphics payload** (D3DMetal/GPTK, MoltenVK, DXMT) without rebuilding the entire Wine tree.  

- **When to use it:** after the ACE anti‑cheat is verified (Stage 1 complete) and you want to experiment with newer Metal back‑ends.  
- **What it does not do:** it cannot inject the low‑level ntoskrnl em‑backports or the int3‑stub; those must be built into the Wine binary via the scripts in §2.3.  

**Typical workflow**  

```bash

# 1️⃣ Build the patched Wine (as in §2.3)

./scripts/build-wine.sh all

# 2️⃣ Swap the Wine binaries into a copy of CrossOver

./scripts/swap-into-crossover.sh   # see §5 for details

# 3️⃣ (Optional) Use CXPatcher to replace graphics resources

# – mount the Apple “Game Porting Toolkit 4” DMG

# – run CXPatcher → select “Integrate D3DMetal (GPTK)”

# – the patched app will now use D3DMetal 4 (GPTK4) instead of 3.0

```python

---  

## 3. Coding Standards and Guidelines

| Area | Guideline |
|------|-----------|
| **Language** | C and C++ for core patches; Python for helper scripts. |
| **Formatting** | `clang-format -style=file` (`.clang-format` in repo root). Enforce with pre‑commit hook. |
| **Naming** | `snake_case` for variables/functions, `PascalCase` for classes, `UPPER_SNAKE_CASE` for macros/constants. |
| **Comments** | Doxygen‑compatible `/** … */` for public APIs; inline `//` for implementation details. |
| **Error handling** | Use `assert` for internal invariants; return error codes (`int`) for public functions; wrap Wine calls with `WINE_CHECK` macro that logs and aborts on failure. |
| **Memory** | Prefer stack allocation; if heap allocation is required, wrap in RAII (`std::unique_ptr`, `std::vector`). |
| **Concurrency** | Use Wine’s `WINEMSYNC` and `pthread` primitives; avoid global mutable state. |
| **Logging** | Use `WINEDEBUG` for runtime tracing; for permanent logs use `CX_LOG` (writes to `~/endfield-debug/<timestamp>/cxlog.txt`). |
| **Testing** | Write unit tests for any new functions; integration tests must launch the game via `scripts/launch-endfield.sh` and verify the login screen appears. |
| **Security** | Never modify the bundle’s code signature without re‑signing. Use ad‑hoc signing (`codesign --force --sign -`) for swapped binaries. |
| **Documentation** | All public functions must have Doxygen comments; the `README.md` must contain a “Quick Start” section. |

---  

## 4. Project Structure and Architecture

```text
Endfield_FineWine/
├─ .github/                     # GitHub Actions workflows
├─ docs/                         # Markdown documentation (this file)
├─ patches/                      # Wine patch series (stage1‑macos, stage2‑dwproton, etc.)
│   ├─ stage1-macos/           # Rosetta 2 NOP & privileged‑instruction fixes
│   └─ stage2-dwproton/          # dw‑proton anti‑cheat patches
├─ scripts/                      # Build, swap, bottle, launch, capture helpers
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   └─ 01-capture-failure.sh
├─ mod-injection/                # Research‑only sub‑package (XXMI/3DMigoto)
│   ├─ README.md
│   └─ ... (experiment plans, load‑order analysis)
├─ patches/                      # Legacy patch files (if any)
├─ src/                          # Source code for custom Wine modules (if any)
│   └─ ... (ntoskrnl, kernel32, etc.)
├─ resources/                    # Non‑code assets (icons, sample configs)
├─ .gitignore
├─ .clang-format
├─ .gitignore
└─ README.md
```yaml

### 4.1 Architecture Overview

```html
+-------------------+      +----------------------+      +-------------------+
|  Endfield.exe    | ---> |  EndfieldBase.dll    | ---> |  ACE (user‑mode) |
|  (Unity IL2CPP)  |      |  (VMProtect/TenProtect) |    |  ACE‑Base64.dll   |
+-------------------+      +----------------------+      +-------------------+
          |                         |                         |
          v                         v                         v
+-------------------+      +----------------------+      +-------------------+
|  ntoskrnl.exe    | ---> |  Kernel driver (ACE‑BASE.sys) |   |  Kernel driver (ACE‑BASE.sys) |
+-------------------+      +----------------------+      +-------------------+
          |                         |                         |
          v                         v                         v
+-------------------+      +----------------------+      +-------------------+
|  D3DMetal / DXMT |      |  Graphics Backend    |      |  Kernel driver    |
|  (Metal)         |      |  (CrossOver)         |      |  (ACE‑BASE.sys)   |
+-------------------+      +----------------------+      +-------------------+
          |                         |
          v                         v
+-------------------+      +----------------------+
|  Game Rendering  | <--- |  D3DMetal / DXMT /   |
|  (GPU)          |      |  DXVK + MoltenVK     |      |
+-------------------+      +----------------------+
```html

- **Stage 1** (protector) – fixed in `dlls/ntdll/unix/signal_x86_64.c` (NOP‑skip + privileged‑instruction handling).  
- **Stage 2** (ACE) – dw‑proton patches in `patches/stage2-dwproton/`.  
- **Graphics** – the game defaults to Vulkan; the recommended path is **DirectX 11 → DXMT → Metal** (see §6).  

---  

## 5. Testing Procedures

### 5.1 Unit & Integration Tests

| Test Type | Scope | How to Run |
|-----------|-------|------------|
| **Unit tests** | Individual C/C++ functions (e.g., `handle_cet_nop`, `is_privileged_instr`). | `cmake --build . --target unit_tests && ctest` |
| **Integration tests** | Full game launch, login screen, ACE driver loading, graphics backend selection. | `./scripts/launch-endfield.sh` with `WINEDEBUG=+loaddll,+seh,+process` and verify `cxlog.txt` contains expected messages. |
| **Regression suite** | Run the full capture script after each patch set to ensure no new aborts appear. | `./scripts/01-capture-failure.sh` (captures logs for 5 min, then exits). |

### 5.2 Capturing Failure Logs

The **canonical** way to capture a failure is the provided helper script:

```bash

# Run the game (launcher or direct) with full debug logging

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)" \
  ./scripts/01-capture-failure.sh \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe"
```text

- The script creates a timestamped directory under `~/endfield-debug/`.  
- It launches the game via the **direct wine path** (`--cx-app`) to avoid the GUI‑launcher crash (see §7).  
- All Wine debug channels are captured; the log is human‑readable and searchable.  

### 5.3 Test Matrix

| Platform | CrossOver Version | macOS | Expected Outcome |
|----------|-------------------|-------|------------------|
| M4 Pro (24 GB) | 26.3.0 | 27.0 | 120 FPS, no crashes |
| M3 (8 GB) | 26.3.0 | 26.5 | 45–60 FPS, memory‑limited |
| M1 (16 GB) | 26.3.0 | 26.5 | Playable with Low/Medium settings; memory‑pressure freeze possible |
| Intel i7 (macOS 13) | 26.3.0 | 26.5 | Not supported – Intel not in scope |

---  

## 6. CI/CD Pipeline

The project uses **GitHub Actions** (`.github/workflows/`) with the following stages:

| Stage | Description | Artifacts |
|--------|-------------|-----------|
| **Lint** | `clang-format`, `clang-tidy`, `cppcheck` | `lint-report.txt` |
| **Build** | Run `scripts/build-wine.sh` on a macOS‑latest runner (Apple Silicon) | `wine64` binary, patched `lib/` directories |
| **Test** | Execute `scripts/01-capture-failure.sh` on a headless VM; verify that the game launches and the login screen appears. | `capture-logs/` directory |
| **Package** | Create a signed `.app` bundle, generate a SHA‑256 checksum, and upload to the GitHub Release. | `Endfield_FineWine_<version>.zip` |
| **Release** | Tag the commit, generate release notes, publish to GitHub Releases. | Release page with download assets |

All workflows run on the `macos-14` runner (Apple Silicon) and cache the Homebrew dependencies to keep build times < 30 min.

---  

## 7. Contribution Guidelines

### 7.1 PR Checklist

- [ ] **Branch** created from `main` (or the latest stable release branch).  
- [ ] **Commit messages** follow the convention described in §7.3.  
- [ ] **Code style** passes `clang-format` and `clang-tidy`.  
- [ ] **All unit tests** pass (`ctest`).  
- [ ] **Integration test** (`launch-endfield.sh`) succeeds and produces a valid log.  
- [ ] **Documentation** updated (README, relevant doc pages).  
- [ ] **Changelog** entry added (follow the `CHANGELOG.md` format).  

### 7.2 Review Process

1. **Automated checks** run first (lint, build, test).  
2. A **code reviewer** verifies:  
  - Correctness of the patch (does it solve the intended problem?).  
  - No regression in existing functionality.  
  - Proper use of the **patch series** (e.g., `stage1-macos` + `stage2-dwproton`).  
  - Proper signing of the bundle after the swap (ad‑hoc codesign).  
3. After approval, the PR is merged via **squash‑merge** to keep a clean history.  

### 7.3 Commit Message Conventions

```html
<type>(<scope>): <short summary>

<body> (optional, wrapped at 72 chars)

<footer> (optional)
```html

- **type**: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `style`  
- **scope**: the subsystem or file being changed (e.g., `protector`, `ntoskrnl`, `scripts`).  

**Examples**  

```css
feat(protector): add 0F 1F NOP‑skip handling in signal_x86_64.c
fix(ntoskrnl): implement PsGetProcessImageFileName em‑backport
docs(readme): update quick‑start instructions for new bottle name
test(integration): add integration test for DXMT backend
```html

---  

## 8. Debugging and Troubleshooting

| Symptom | Likely Cause | Debug Steps |
|---------|--------------|-------------|
| **“CrossOver.app is damaged and can’t be opened”** | Bundle signature broken or quarantine xattr present. | 1. `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app`  <br>2. `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` |
| **Game launches but shows a white/blank screen** | Wrong graphics backend or missing DX11 flag. | 1. Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf` (`dxmt` or `d3dmetal`). <br>2. Ensure the game is started with `-force-d3d11` (or via the launcher’s “Launch with DirectX 11”). |
| **ACE “driver error 13”** | Missing `KiUser*Dispatcher` int3 stub or mismatched `Endfield.exe` name. | 1. Run with `WINEDEBUG=+loaddll,+seh` and look for `GetProcAddress("KiUserApcDispatcher")`. <br>3. If missing, verify the int3 hack is compiled (`#ifdef __x86_64__`). |
| **Game crashes immediately after launch** | Launcher crash (QtWebEngine) or missing `EndfieldBase.dll` due to protector loop. | 1. Use `scripts/01-capture-failure.sh` to get a full log. <br>2. Look for `c0000005` execute‑fault at `0x6CD268` → indicates the protector loop. |
| **High RAM usage / memory‑pressure freeze** | Unified memory pressure on 16 GB machines. | 1. `sysctl vm.swapusage` to see swap usage. <br>2. `memory_pressure` to see free memory. <br>3. Reduce background apps, lower texture quality, or cap FPS. |

**General debugging tips**  

- Always start with `WINEDEBUG=+loaddll,+seh,+process` – it prints every module load and SEH transition.  
- Use `ps -M -p $(pgrep -f Endfield.exe)` to see per‑thread CPU usage.  
- `ioreg -r -d 1 -c IOAccelerator` shows GPU utilization; a sudden drop to 0 % while the game freezes indicates a memory‑pressure stall.  
- For graphics‑related stalls, enable `DXMT_ENABLE_NVEXT=1` (if you have a patched DXMT build) and verify that the `NVEXT` flag is present in `cxbottle.conf`.  

---  

## 9. Build and Release Process

### 9.1 Build Pipeline

1. **Build Wine** – `./scripts/build-wine.sh all`.  
2. **Swap into CrossOver** – `./scripts/swap-into-crossover.sh` (creates `CrossOver_Endfield_Patch.app`).  
3. **Create the bottle** – `./scripts/create-bottle.sh` (configurable via env vars).  
4. **Install the game** – use the Gryphline launcher from the patched CrossOver bottle, or run `./scripts/launch-endfield.sh` for a direct launch.  

All steps are **idempotent**; re‑running a step does not corrupt the previous state unless explicitly noted (e.g., `swap-into-crossover.sh` moves the old bundle to Trash if a provenance xattr exists).  

### 9.2 Signing and Gatekeeper

```bash

# After swapping the Wine binaries:

codesign --force --deep --sign - CrossOver_Endfield_Patch.app   # ad‑hoc signature
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app   # remove quarantine
codesign --verify --deep --strict CrossOver_Endfield_Patch.app   # verify
```python

- The **ad‑hoc signature** (`-`) is required on Apple Silicon; the bundle will not launch without it.  
- The **bundle identifier** must be unique (`com.codeweavers.CrossOvEF`) to avoid Launch Services confusion.  

### 9.3 Release Procedure

1. **Version bump** – update `VERSION` in `docs/README.md` and `CHANGELOG.md`.  
2. **Run the full CI pipeline** – ensure all stages pass on a clean macOS runner.  
3. **Create a GitHub Release** – attach the signed bundle (`Endfield_FineWine_<ver>.zip`) and the source tarball.  
4. **Announce** on the project’s Discord/Reddit/GitHub Discussions and update the project wiki.  

---  

## 9. Code Review Procedures

1. **Open a Pull Request** against the `main` branch (or the release candidate branch).  
2. **Automated checks** run first (lint, build, test). If any check fails, the PR cannot be merged.  
3. **Human review** – at least one senior maintainer must approve:  
  - Verify that the patch applies cleanly to the current CrossOver source.  
  - Confirm that the patch does **not** introduce new build‑time errors.  
  - Ensure that the **bottle configuration** (`cxbottle.conf`) is unchanged unless the change is intentional.  
4. **After merge** – the CI pipeline automatically rebuilds the patched Wine, signs the bundle, and publishes a new release if the PR is tagged as a release candidate.  

---  

## 10. Links to Development Tools

| Tool | Purpose | Link |
|------|---------|--------|
| **GitHub** | Source control, issue tracking, PR workflow | <https://github.com/stoicswe/Endfield_FineWine> |
| **GitHub Actions** | CI/CD pipelines (build, test, package) | <https://github.com/stoicswe/Endfield_FineWine/actions> |
| **WINEDEBUG** | Runtime tracing of Wine calls | <https://wiki.winehq.org/Debugging> |
| **CX_LOG** | Persistent log files for failure capture | <https://github.com/stoicswe/Endfield_FineWine/blob/main/scripts/01-capture-failure.sh> |
| **CXPatcher** | GUI for graphics payload swaps (optional) | <https://github.com/italomandara/CXPatcher> |
| **Homebrew** | Package manager for macOS dependencies | <https://brew.sh> |
| **Xcode CLI Tools** | Required for building the patched Wine | <https://developer.apple.com/xcode/> |
| **Clang‑Format / Clang‑Tidy** | Enforce coding style | <https://clang.llvm.org/docs/ClangFormat.html> |

---  

## 11. Quick Reference Commands

```bash

# 1️⃣ Build patched Wine

./scripts/build-wine.sh all

# 2️⃣ Deploy patched Wine into CrossOver

./scripts/swap-into-crossover.sh

# 3️⃣ Create a new bottle (custom name, DXMT backend, DLSS enabled)

MOD_BOTTLE="Arknights Endfield" \
MOD_CHAIN_MODE="copy" \
MOD_CHAIN="d3d11_cxdxmt.dll" \
./scripts/create-bottle.sh

# 4️⃣ Launch the game (direct, no launcher crash)

./scripts/launch-endfield.sh

# 5️⃣ Capture a failure log (use after any crash)

./scripts/01-capture-failure.sh --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children
```text

---  

*End of Documentation*
