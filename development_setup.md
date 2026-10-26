# Endfield_FineWine – Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
  - 2.1 Prerequisites  
  - 2.2 Building the patched Wine  
  - 2.3 CrossOver app preparation (CXPatcher, signing, SIP)  
  - 2.4 Bottle creation & configuration  
3. [Project Structure & Architecture](#project-structure--architecture)  
  - 3.1 Repository layout  
  - 3.2 Wine build pipeline  
  - 3.3 CrossOver bundle & bottle layout  
  - 3.4 Runtime architecture diagram  
4. [Coding Standards & Guidelines](#coding-standards--guidelines)  
  - 4.1 General style  
  - 4.2 Language‑specific rules  
  - 4.3 Documentation conventions  
  - 4.4 Commit & PR guidelines  
5. [Testing Procedures](#testing-procedures)  
  - 5.1 Unit & integration tests  
  - 5.2 Debug logging & failure capture  
  - 5.3 Automated test harness (CI)  
6. [CI/CD Pipeline](#cicd-pipeline)  
  - 5.1 GitHub Actions workflows  
  - 5.2 Artifact handling & caching  
  - 5.3 Release process  
7. [Contribution Guidelines](#contribution-guidelines)  
  - 5.1 Forking & branching  
  - 5.2 PR checklist  
  - 5.3 Commit message format  
  - 5.4 License & legal compliance  
6. [Debugging & Troubleshooting](#debugging--troubleshooting)  
  - 6.1 Common failure signatures  
  - 6.2 Log analysis workflow  
  - 6.4 Useful tools & commands  
7. [Build & Release Process](#build--release-process)  
  - 7.1 Building the patched Wine  
  - 7.2 Swapping into CrossOver  
  - 7.3 Code‑signing & notarization  
  - 7.3 Distribution  
8. [Code Review Procedures](#code-review-procedures)  
9. [Links to Development Tools & Resources](#links-to-development-tools--resources)  
10. [Appendix – Quick Reference Cheat‑Sheet](#appendix--quick-reference-cheat-sheet)  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and the ACE anti‑cheat) to run on **Apple Silicon macOS** under a **custom‑patched CrossOver Wine** build.  

The project consists of:

- **Patches** that modify Wine’s `ntdll`, `kernel32`, `ntoskrnl` and related binaries.  
- **Scripts** that automate building the patched Wine, swapping the patched modules into a copy of CrossOver, and re‑signing the bundle.  
- **Patcher‑app** (SwiftUI GUI) that lets users apply the same changes without touching the command line.  
- **Bottle configuration** that creates a dedicated Wine prefix for Endfield, sets the graphics backend, and applies runtime tweaks.  

All of this is **user‑owned** – you must provide a licensed copy of CrossOver, a licensed copy of the game, and a licensed copy of Apple’s Game Porting Toolkit (GPTK) if you want the optional D3DMetal 4 upgrade.

---  

## 2. Development Environment Setup

### 2.1 Prerequisites

| Item | Minimum version | Install command / notes |
|------|----------------|------------------------|
| macOS | 15 (Sequoia) or newer | System Settings → Software Update |
| Xcode Command Line Tools | 15.0+ | `xcode-select --install` |
| Homebrew (Apple Silicon) | latest | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` |
| Python 3.11+ | – | `brew install python` |
| Git | 2.40+ | `brew install git` |
| CrossOver | 26.3 (or 27‑preview) | Download from <https://www.codeweavers.com/crossover> |
| Apple Game Porting Toolkit (GPTK) | 4.x (optional) | <https://developer.apple.com/games/game-porting-toolkit/> – **do not redistribute** |
| Rosetta 2 | – | `softwareupdate --install-rosetta --agree-to-license` (required for x86_64 Wine) |
| Rosetta 2 + ARM64 support | – | Ensure you are on an Apple Silicon Mac (M1/M2/M3/M4) |

> **NOTE** – The DIY Wine build (see §2.2) produces an **x86_64** Wine binary that runs under Rosetta 2. A native arm64 CrossOver build is not yet available; the `#ifdef __x86_64__` guard in the int3 hack means the fix only applies to the Rosetta‑translated build.

### 2.2 Building the Patched Wine

The repository ships a **single script** that orchestrates the whole build:

```bash

# From the repository root

./scripts/build-wine.sh all
```python

The script performs the following steps (see `scripts/build-wine.sh` for details):

| Step | Description |
|------|-------------|
| **deps** | Installs Homebrew dependencies (`bison`, `mingw-w64`, `meson`, `pkg-config`, `freetype`, `gnutls`, `moltenvk`, `sdl2`, …). |
| **fetch** | Downloads the CrossOver 26.3 source tarball (`crossover-sources-26.3.0.tar.gz`). |
| **apply** | Applies all patches from `patches/` (stage 1 + stage 2). |
| **configure** | Runs `./configure` with the following flags (adjustable via env vars): <br>`CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" LDFLAGS="-Wl,-headerpad_max_install_names"` <br>**Important:** the script forces the build to be **64‑bit only** (`--enable-win64`) and disables any 32‑bit WoW64 components. |
| **build** | `make -j$(sysctl -n hw.ncpu)` – compiles the 64‑bit Wine tree. |
| **package** | Strips quarantine (`xattr -r -d com.apple.quarantine`), creates a reproducible install root (`$INSTALLROOT`). |

#### 2.2.1 Toolchain notes

- **Clang/LLVM** – The script uses the **CodeWeavers‑patched clang** (`gcenx/wine/cx-llvm` bottle). If the bottle is unavailable (GitHub issue #51), you must compile the bundled `clang/llvm` directories from the CrossOver source tarball.  
- **bison** – Must be **≥ 3.0** and **ahead of the system bison** (`which bison` must point to `/opt/homebrew/opt/bison/bin/bison`).  
- **Cross‑compilation** – The script forces the build to run under `arch -x86_64` so the resulting binaries are **x86_64** (the only architecture the int3 hack can compile into).  

#### 2.2.2 Verifying the build

After the build finishes, run:

```bash

# Verify the binary is x86_64

file "$INSTALLROOT/bin/wine64"

# Expected output: Mach-O 64-bit x86_64

```bash

If the output shows `arm64` or `i386`, the build failed – re‑run with `export ARCHFLAGS="-arch x86_64"` and ensure `bison` is the Homebrew version.

### 2.3 CrossOver app preparation

CrossOver itself is **not** patched; we only **swap** the Wine binaries inside a copy of the app.

1. **Create a staged copy** (the script does this automatically):  

   ```bash
   cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Swap the patched modules** (step 5 of `scripts/swap-into-crossover.sh`):  

   ```bash
   ./scripts/swap-into-crossover.sh
```bash

   The script:  

  - Copies the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into `Contents/SharedSupport/CrossOver/lib/wine/`.  
  - Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`.  
  - Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
  - Removes quarantine (`xattr -drs com.apple.quarantine`).  

3. **Verify the bundle**  

   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

   The bundle must verify **without** “resource fork” or “damaged” warnings.

### 2.4 Bottle creation & configuration

The **Automated Setup** wizard (or the `create-bottle.sh` script) does the following:

| Action | What it does |
|--------|--------------|
| **Create bottle** | Makes a new directory under `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` with a `cxbottle.conf`. |
| **Set graphics backend** | Writes `CX_GRAPHICS_BACKEND=dxmt` (or `d3dmetal`, `dxvk`, …) into the bottle’s config. |
| **Enable MSync** | Sets `WINEMSYNC=1` (default) – can be toggled with `MSYNC=0` in the script. |
| **Optional GPTK4** | If you have mounted the GPTK DMG, the script can install the D3DMetal 4 payload into the patched CrossOver bundle. |
| **Set launch flag** | Adds `-force-d3d11` to the bottle’s launch options (required for DX11). |
| **Metal HUD** | Enables the Metal Performance HUD (`METAL_HUD=1`) for debugging. |

You can also edit the bottle manually (`cxbottle.conf`) or use the **Patcher‑app** UI (see §4.2) to change any of these settings after the bottle exists.

---  

## 3. Project Structure & Architecture

### 3.1 Repository layout

```text
Endfield_FineWine/
│
├─ docs/                     # Markdown documentation (this file set)
│   ├─ 00-EXECUTIVE-SUMMARY.md
│   ├─ 01-ACE-ANTICHEAT-AND-ENDFIELD.md
│   ├─ 02-DWPROTON-ACE-PATCHES.md
│   ├─ 03-CROSSOVER-WINE-ARCHITECTURE.md
│   ├─ 04-BUILDING-CROSSOVER-WINE.md
│   ├─ 05-SWAPPING-INTO-CROSSOVER.md
│   ├─ 06-GRAPHICS-AND-GPTK.md
│   ├─ 07-ROSETTA-AND-WINDOWS-SPOOFING.md
│   ├─ 08-RISKS-UNKNOWN-OPEN-QUESTIONS.md
│   ├─ 09-IMPLEMENTATION-ROADMAP.md
│   ├─ 10-MILESTONE-1-RESULTS.md
│   ├─ 11-LINUX-VS-MACOS-COMPARISON.md
│   ├─ 12-STAGE1-PROTECTOR-FAULT.md
│   ├─ 13-WORKING-SOLUTION.md
│   ├─ 14-ACE-CORE-REGRESSION.md
│   ├─ 15-LAUNCHER-QTWEBENGINE-CRASH.md
│   └─ references.md
│
├─ patches/                  # Wine patch source (LGPL‑2.1)
│   ├─ stage1-macos/         # Rosetta 2 NOP‑skip & privileged‑instruction fixes
│   ├─ stage2-dwproton/        # dw‑proton anti‑cheat back‑ports
│   └─ README.md
│
├─ scripts/                  # Automation helpers
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   ├─ launch-endfield.sh
│   └─ 01-capture-failure.sh
│
├─ patcher-app/              # SwiftUI GUI (FineWine Patcher)
│   ├─ Sources/
│   │   └─ FineWinePatcher/
│   └─ Resources/
│
├─ patches/ (symlink to ../patches/)   # convenience for scripts
│
├─ .github/
│   └─ workflows/
│        ├─ ci.yml
│        └─ release.yml
│
├─ .gitignore
├─ README.md
└─ LICENSE
```python

*All scripts are **POSIX‑compatible Bash** and use only standard macOS tools plus Homebrew‑installed utilities.*  

### 3.2 Wine build pipeline

```python
+-------------------+      +-------------------+      +-------------------+
|  deps (brew)      | ---> | fetch (tarball)   | ---> | apply (patches)   |
+-------------------+      +-------------------+      +-------------------+
          |                         |                         |
          v                         v                         v
+-------------------+      +-------------------+      +-------------------+
| configure (64‑bit) | ---> | build (make)      | ---> | package (strip)   |
+-------------------+      +-------------------+      +-------------------+
          |                         |                         |
          +----------+------------+------------+------------+
                     |
                     v
          +-------------------+
          |  install root (bin) |
          +-------------------+
```python

*The pipeline is fully scripted; any failure aborts with a clear error message and writes a log to `build/*.log`.*  

### 3.3 CrossOver bundle & bottle layout

```python
CrossOver_Endfield_Patch.app/
└─ Contents/
   ├─ SharedSupport/
   │   └─ CrossOver/
   │       ├─ bin/                # wine64, wineserver, wineloader, etc.
   │       └─ lib/
   │           ├─ wine/             # 32‑bit side (dxvk, etc.)
   │           └─ 64-bit side (ntdll, kernel32, ntoskrnl, …)
   │           └─ lib64/            # apple_gptk, D3DMetal, MoltenVK, etc.
   └─ etc/
       └─ CrossOver.conf          # per‑bottle defaults (CX_GRAPHICS_BACKEND, etc.)
```text

*The **bottle** lives in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/` and contains:*

- `cxbottle.conf` – backend, MSync, DLSS toggles.  
- `user.reg` – optional registry overrides.  
- `drive_c` → virtual Windows C: drive (the Wine prefix).  

### 3.3 Runtime architecture diagram

```text
Mac (Apple Silicon)
│
├─ Rosetta 2 (x86_64 → arm64) ──► Wine (x86_64 under Rosetta)
│   │
│   ├─ ntdll.so                ← Rosetta‑2 signal fixes + QPC timing
│   ├─ kernel32.dll            ← int3‑stub for KiUser*Dispatcher
│   ├─ ntoskrnl.exe            ← em‑backports for ACE kernel calls
│   └─ lib64/apple_gptk/…        ← GPTK4 D3DMetal payload (optional)
│
└─ CrossOver_Endfield_Patch.app (patched bundle)
    │
    └─ SharedSupport/CrossOver/
        ├─ bin/ (wine64, wineserver, …)
        └─ lib/wine/ (patched modules)
```yaml

The **bottle** (`Arknights Endfield`) is a **dedicated Wine prefix** that:

- Uses the **dxmt** backend (`CX_GRAPHICS_BACKEND=dxmt`) – the only backend that ships a full native D3D11 implementation.  
- Is configured for **DirectX 11** (`-force-d3d11`).  
- Has **MSync** enabled by default (helps with memory pressure).  

---  

## 4. Coding Standards & Guidelines

### 4.1 General style

- **Indentation** – 4 spaces, no tabs.  
- **File naming** – lower‑case with underscores for scripts (`build-wine.sh`), PascalCase for Swift classes, snake_case for Python helpers.  
- **Comments** – start each logical block with a short comment; keep them concise but explanatory.  
- **Line length** – keep under 120 characters; wrap long messages in the script’s `echo` statements.  

### 4.3 Language‑specific rules

| Language | Rules |
|----------|---------|
| **Bash** | * Use `set -euo pipefail` at the top of every script. <br>* Prefer `[[ … ]]` over `[ … ]`. <br>* Use `set -x` only for temporary debugging – remove before committing. |
| **Swift** | * Follow Apple’s **Swift Style Guide**. <br>* All public APIs must be documented with `///` doc‑comments. <br>* Use `struct` for value‑type state, `class` for reference types. |
| **Python (helpers)** | * Use `black` for formatting, `flake8` for linting. <br>* Functions that perform I/O must return a tuple `(success, message)`; never raise generic exceptions. |
| **C / C++ (if any)** | * Stick to the **Wine coding style** (see Wine’s `README`). <br>* All public symbols must be exported via `EXPORT` macros. |

### 4.4 Commit & PR guidelines

- **Commit message format** – `type(scope): short summary`. Example: `fix(ntdll): skip 0F 1F NOP in segv_handler`.  
- **Scope** – one of `core`, `patches`, `scripts`, `patcher-app`, `docs`.  
- **PR checklist** (automated via GitHub Actions):  

  1. All new files have corresponding tests.  
  2. `scripts/build-wine.sh` passes on a clean macOS runner.  
  3. `patcher-app` builds and runs on a clean macOS machine.  
  4. No new `TODO` or `FIXME` comments remain.  
  5. All `TODO` items in the issue tracker are either resolved or marked as **won’t fix**.  

### 4.5 Documentation

- Every public function, class, and script must have a **docstring** (Swift `///`, Bash `#`, Python `"""…"""`, C/C++ Doxygen).  
- README files must be kept up‑to‑date; the `docs/` directory is the single source of truth for user‑facing guides.  

---  

## 5. Testing Procedures

### 5.1 Unit & integration tests

- **Unit tests** – written in **Python** (`tests/` directory) and executed with `pytest`. They cover:  

  - parsing of `cxbottle.conf`  
  - correctness of the `install_name_tool` rpath addition  
  - idempotency of the mod‑chain step  

- **Integration tests** – executed via the `scripts/` helpers:  

  - `./scripts/build-wine.sh deps` → verifies dependency installation.  
  - `./scripts/swap-into-crossover.sh` → verifies that the three patched modules are present and that the bundle still verifies.  
  - `./scripts/create-bottle.sh` → creates a bottle, sets the backend, and runs a **dry‑run** launch (`DEBUG=1`).  

All tests are run on a **clean macOS runner** (macOS 15, Xcode 15) in the CI workflow.

### 5.2 Debug logging & failure capture

- **CrossOver debug logging** – set `CX_LOG` environment variable; the script automatically adds `+timestamp,+pid,+seh,+process,+module,+loaddll,+threadname` to the Wine debug channel list.  

  ```bash
  export CX_LOG=~/endfield-debug/$(date +%s).log
  ./scripts/launch-endfield.sh
```python

- **Failure capture** – `scripts/01-capture-failure.sh` wraps the launch, forces `WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh,+relay`, and writes a timestamped log to `build/failure_<timestamp>.log`.  

  Use the log to:  

  - Identify which module caused the crash.  
  - Spot missing exports (`import_dll` warnings).  
  - Trace the exact sequence of `RtlUnwindEx` calls that lead to the stack overflow.  

### 5.3 Automated test harness (CI)

GitHub Actions (`.github/workflows/ci.yml`) runs on a **macOS‑latest** runner:

1. **Setup** – installs Homebrew, Xcode CLI, and the required dependencies.  
2. **Build** – runs `./scripts/build-wine.sh all`.  
3. **Test** – executes the integration suite (`scripts/test-integration.sh`).  
4. **Package** – creates a signed DMG and uploads it as an artifact.  

If any step fails, the workflow stops and posts a detailed log to the PR comments.

---  

## 6. CI/CD Pipeline

### 6.1 GitHub Actions workflows

| Workflow | Trigger | Main jobs |
|----------|---------|-----------|
| **ci.yml** | `push` to any branch, `pull_request` | *checkout* → *install deps* → *build wine* → *run integration tests* → *package artifact* |
| **release.yml** | `tags` (e.g. `v1.0.0`) | *build* → *sign* → *upload release asset* → *publish to GitHub Releases* |

Both workflows cache the `~/.cache/Homebrew` directory and the Wine build directory to speed up subsequent runs.

### 6.2 Artifact handling & caching

- **Cache key** – `hash of the repository root + hash of the `patches/` directory`.  
- **Cache directories** – `~/.cache/Homebrew`, `build/`, `~/.wine`, `~/Library/Application Support/CrossOver`.  

Caching reduces the build time from ~30 min to ~12 min on a fresh runner.

### 6.4 Release process

1. **Tag** the commit (`git tag -a v1.0.0 -m "First stable release"`).  
2. Push tags (`git push origin v1.0.0`).  
3. The `release.yml` workflow builds the signed DMG, signs it with an ad‑hoc certificate (`codesign --force --sign -`), and publishes it as a GitHub Release.  

> **NOTE** – The DMG is **not** notarized because the project does not redistribute CrossOver or the game; it only ships the patched CrossOver bundle and the scripts.

---  

## 6. Contribution Guidelines

### 5.1 Forking & branching

- Fork the repository on GitHub.  
- Create a **feature branch** named `feature/<short‑description>` (e.g. `feature/rosetta-nop-fix`).  
- Keep the branch **up‑to‑date** with `main` (`git rebase main` or `git merge main`).  

### 5.2 Pull‑request checklist

1. **Run the CI** – all checks must pass.  
2. **Update documentation** (`docs/` files) if you modify public APIs or scripts.  
3. **Add a test** that covers the changed behaviour (unit or integration).  
4. **Add a clear description** in the PR description: what problem is solved, what was changed, and any required user actions (e.g., “run `./scripts/build-wine.sh` after merging”).  
5. **Self‑review** – ensure the diff is small, focused, and that the commit message follows the required format.  

### 5.6 Commit message format

```html
<type>(<scope>): <short summary>

<body>
<longer description, wrapped at 72 chars>
<footer>
  - Why this change was needed
  - Reference to issue number (if any)
```html

*Supported `type`s*: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`.  

### 5.6 License & legal compliance

- The **patches** (`patches/`) are **LGPL‑2.1‑or‑later** (Wine’s license).  
- The **patcher‑app** and all scripts are **MIT**.  
- Do **not** modify the license headers of any upstream file; keep the original header intact.  

---  

## 6. Debugging & Troubleshooting

### 6.1 Common failure signatures

| Symptom | Typical cause | Quick check |
|---------|---------------|-------------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing ad‑hoc signature) | Run `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` |
| **White screen / “cannot load DXIL conversion library”** | Game launched in DX12 while bottle is set to DX11 | Verify launch flag (`-force-d3d11`) and bottle backend (`CX_GRAPHICS_BACKEND`). |
| **Error 1114 – “missing or corrupt”** | Overwritten `d3d11.dll`/`dxgi.dll` with Apple‑provided copies | Restore defaults from a stock CrossOver.app (`lib/wine/x86_64-windows/`). |
| **Launcher window closes instantly** | QtWebEngine renderer OOM under Wine | Use the **direct wine path** (`wine --bottle … --cx-app …`) instead of the GUI Start button. |
| **ACE “driver error 13”** | Missing `ntoskrnl.exe` export or ACE timing check failure | Verify that `ntoskrnl.exe` contains the em‑backported functions (check `nm -D lib/wine/x86_64-windows/ntoskrnl.exe`). |
| **Stack overflow / “collided unwind”** | VMProtect/TenProtect `0F 1F` NOP not being skipped | Ensure `handle_cet_nop` includes the `0F 1F` case (see §12). |

### 6.2 Log analysis workflow

1. **Enable full logging** – set `CX_LOG` and `WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh,+relay`.  
2. **Run the game** (preferably via `scripts/launch-endfield.sh`).  
3. **Inspect the log**:  

  - Look for `err:module:` lines – they indicate which DLL failed to load.  
  - Search for `WINEDEBUG` lines containing `0x6CD268` – they reveal the protector fault location.  
  - If you see `KeBugCheckEx 0x65636157`, the ACE‑CORE regression is active.  

4. **Correlate with system logs** (`log stream --predicate 'process CONTAINS "wine"'`) to see whether the crash happens before or after the OS‑level watchdog.  

### 6.4 Useful tools & commands

| Tool | Typical usage |
|------|---------------|
| `codesign --verify --deep --strict <app>` | Verify bundle integrity after a swap. |
| `xattr -drs com.apple.quarantine <app>` | Remove quarantine after a manual re‑sign. |
| `ditto --noextattr --noqtn <src> <dst>` | Copy files while preserving extended attributes (used in swap script). |
| `install_name_tool -add_rpath "@loader_path/../../../lib64" <file>` | Add the required rpath for `ntdll.so`. |
| `sysctl vm.swapusage` | Check current swap pressure (helps diagnose memory‑pressure freezes). |
| `top -l 1 -o mem -n 10` | Spot the biggest memory consumers (e.g., `Endfield.exe`, `wineserver`). |
| `iostat -w 1` | Monitor disk I/O – useful when the memory‑pressure freeze occurs. |

---  

## 7. Build & Release Process

### 7.1 Building the patched Wine

```bash

# 1. Ensure you are on an Apple‑Silicon Mac with Rosetta 2 installed

softwareupdate --install-rosetta --agree-to-license

# 2. Clone the repo (if you haven’t already)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 3. Build the Wine

./scripts/build-wine.sh all   # takes ~15‑45 min on an M4 Pro
```bash

*If the build fails because `bison` is too old, run:*  

```bash
brew install bison   # ensures version ≥ 3.0
export PATH="/opt/homebrew/opt/bison/bin:$PATH"
```bash

### 7.2 Swapping into CrossOver

```bash

# 1. Stage a copy of the original CrossOver

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Run the swap script (it will re‑sign the bundle)

./scripts/swap-into-crossover.sh
```bash

After the script finishes, verify:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

If verification fails, re‑run the script; it will move an old copy to the Trash and re‑seal the new one.

### 7.3 Code‑signing & notarization

1. **Ad‑hoc signing** (recommended for development):  

   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

2. **If you need notarization** (e.g., for distribution outside your machine):  

   ```bash

# 1. Create a Developer ID certificate (if you have one)

# 2. Sign the bundle

   codesign --deep --force --sign "Developer ID Application: Your Name (TEAMID)" \
            --options runtime --options entitlements.plist \
            /Applications/CrossOver_Endfield_Patch.app

# 3. Notarize (requires Apple ID)

   xcrun notarytool submit /Applications/CrossOver_Endfield_Patch.app \
        --apple-id "your@email.com" --password "@keychain:AC_PASSWORD" \
        --wait
```bash

   After notarization, staple the ticket:

   ```bash
   xcrun stapler staple /Applications/CrossOver_Endfield_Patch.app
```bash

### 7.4 Distribution

- **GitHub Releases** – create a new release, attach the signed DMG (or zip) and the `README.md`.  
- **DMG creation** – use `hdiutil` to compress the patched app and the scripts:  

  ```bash
  hdiutil create -volname "Endfield_FineWine" -srcfolder . -ov -format UDZO Endfield_FineWine.dmg
```python

- **Documentation** – include a short “Installation” section in the release notes that points users to `installation.md`.  

---  

## 8. Code Review Procedures

1. **Automated checks** – every PR must pass the CI pipeline (build, test, package).  
2. **Human review** – at least one reviewer with commit access must approve. Reviewers should verify:  

  - The change respects the **LGPL‑2.1** licensing of the patched Wine modules.  
  - No new binaries are bundled (the patch only modifies existing files or adds new scripts).  
  - The `patcher-app` UI reflects any new configuration options.  
  - Documentation (`docs/`) is updated for any new CLI flag or configuration key.  

3. **Reviewers** should ask:  

  - Does the change introduce any new runtime dependencies?  
  - Is the bundle still code‑signed after the modification?  
  - Are all new environment variables documented in `cxbottle.conf` or the Patcher‑app UI?  

4. **After approval** – the PR is merged, the CI runs a final build, and the release workflow creates a new DMG artifact.

---  

## 7. Links to Development Tools & Resources

| Resource | URL |
|----------|-----|
| Repository (source & issue tracker) | <https://github.com/stoicswe/Endfield_FineWine> |
| CI/CD pipelines (GitHub Actions) | <https://github.com/stoicswe/Endfield_FineWine/actions> |
| Issue tracker (bugs, feature requests) | <https://github.com/stoicswe/Endfield_FineWine/issues> |
| dw‑proton patch source (Wine fork) | <https://dawn.wine/dawn-winery/wine-dwproton> |
| CrossOver source & docs | <https://www.codeweavers.com/crossover> |
| CXPatcher (GUI patcher) | <https://github.com/italomandara/CXPatcher> |
| Apple Game Porting Toolkit (GPTK) | <https://developer.apple.com/games/game-porting-toolkit/> |
| WineHQ bug tracker (e.g., 59411) | <https://bugs.winehq.org/> |
| Apple SIP & notarization docs | <https://developer.apple.com/documentation/security/protecting_your_macos_system> |
| macOS SIP & SIP‑bypass notes | <https://support.apple.com/guide/mac-help/mh15855/mac> |
| Rosetta 2 documentation | <https://developer.apple.com/documentation/apple_silicon/about_the_rosetta_translation_environment> |

---  

## Appendix – Quick Reference Cheat‑Sheet

```bash

# 1️⃣ Build the patched Wine (x86_64 under Rosetta)

./scripts/build-wine.sh all

# 2️⃣ Swap patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3️⃣ Create a bottle (optional – GUI version)

./scripts/create-bottle.sh "Arknights Endfield"

# 4️⃣ Launch the game (direct, no launcher)

./scripts/launch-endfield.sh

# 5️⃣ Debug launch (full log)

export CX_LOG=~/endfield-debug/$(date +%s).log
./scripts/launch-endfield.sh --debugmsg "err+all"

# 6️⃣ Verify bundle signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 7️⃣ Remove quarantine after manual re‑signing

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```text

---  

*End of documentation.*
