# Endfield_FineWine – Development Documentation

*Version: 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
4. [Project Structure & Architecture](#project-structure--architecture)  
5. [Build & Release Process](#build--release-process)  
6. [CI/CD Pipeline](#ci-cd-pipeline)  
7. [Testing (False)](#testing-false)  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Contribution Guidelines](#contribution-guidelines)  
10. [Code Review Procedures](#code-review-procedures)  
11. [Links to Development Tools](#links-to-development-tools)  

---  

## Overview

Endfield_FineWine is a **patches‑only** project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a **custom‑patched CrossOver Wine**.  

- It does **not** contain CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself.  
- All patches are **LGPL‑2.1‑or‑later** (Wine) or **Apache‑2.0** (MoltenVK).  
- The repository ships **scripts** and **documentation** that automate the build, deployment, and launch steps.  

The project is **CI/CD enabled** (GitHub Actions) and **has no automated tests** (`False`).  

---  

## Development Environment Setup

### 1. System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Mac** | Apple Silicon (M‑series) | M4 / M3 Pro (10‑core) |
| **macOS** | 15 (Sequoia) or newer | 27.0 (Ventura) / 26.5 (Monterey) |
| **Rosetta 2** | Required (x86_64 → arm64) | Installed via `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | 26.3 (exact ABI) |
| **Xcode Command Line Tools** | Required | `xcode-select --install` |
| **Homebrew** | Required | `/opt/homebrew` (Apple Silicon) |
| **Disk Space** | ~5 GB for build tree | ~5 GB (build) + ~5 GB (game) |
| **Time** | ~10 min (M4) | 1.5–2.5 h on a 3‑vCPU CI runner (cold start) |

### 2. Install System Dependencies

```bash

# Core toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional utilities (optional but recommended)

brew install gphoto2 gst-plugins-base krb5 sane-backends
```bash

> **NOTE** – `bison` must be **≥ 3.0** and **must be first on `$PATH`**. Verify with `which bison` (should point to Homebrew, not `/usr/bin/bison`).  

### 3. Install CrossOver

1. Download the **26.3** installer from the official site: <https://www.codeweavers.com/crossover>  
2. Install it to `/Applications/CrossOver.app`.  

> **Do not** modify the original bundle; all work is done on a copy.  

### 4. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 5. Verify Rosetta 2 is Enabled

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 6. Confirm Architecture

```bash
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Expected output (on Apple Silicon):

# Mach-O 64-bit executable x86_64

```text

If the binary is `arm64`, you are running a **native arm64** CrossOver (future direction). For this project you need the **x86_64** build that runs under Rosetta 2.  

---  

## Coding Standards & Guidelines

| Area | Guideline |
|------|-----------|
| **File naming** | Use `snake_case` for scripts (`*.sh`), `kebab-case` for configuration files (`*.conf`), and `PascalCase` for Swift source files (`*.swift`). |
| **Commit messages** | Follow **Conventional Commits** (`type(scope): subject`). Example: `feat(swap): add ad‑hoc signing step`. |
| **Branch naming** | `feature/<short‑description>`, `bugfix/<issue‑id>`, `hotfix/<issue‑id>`. |
| **Linting** | Use `shellcheck` for shell scripts and `clang-format` (LLVM style) for C/C++/C# files. |
| **Documentation** | All public functions must have a docstring/comment block. README files must be kept up‑to‑date. |
| **Security** | Never hard‑code secrets. Use environment variables or the CrossOver bottle’s `EnvironmentVariables` section for any credentials. |
| **Versioning** | The repository follows **Semantic Versioning** (`MAJOR.MINOR.PATCH`). Increment `PATCH` for bug‑fixes, `MINOR` for new features, `MAJOR` for breaking API changes. |
| **CI enforcement** | GitHub Actions will run `shellcheck` and `clang-format` checks on every PR. Failures must be addressed before merging. |

---  

## Project Structure & Architecture

```yaml
Endfield_FineWine/
│
├─ .github/
│   └─ workflows/
│        ├─ build.yml          # CI: build patched Wine
│        ├─ nightly.yml        # CI: nightly build
│        └─ update-wiki.yml    # CI: generate wiki from docs
│
├─ patches/
│   ├─ stage1-macos/          # Rosetta 2 NOP‑skip & privileged‑instruction fixes
│   ├─ stage2-dwproton/       # dw‑proton ACE patches (ntoskrnl em‑backports, int3 hack)
│   └─ README.md              # Patch inventory & licensing notes
│
├─ scripts/
│   ├─ build-wine.sh          # Full build pipeline (deps → fetch → configure → build)
│   ├─ swap-into-crossover.sh # Deploy patched modules into a copy of CrossOver.app
│   ├─ create-bottle.sh       # Create/configure the Arknights Endfield bottle
│   ├─ launch-endfield.sh     # Wrapper that adds -force-d3d11 and debug logging
│   └─ 01-capture-failure.sh  # Capture logs for failure analysis
│
├─ patches/ (legacy)          # Historical patches (not used in current workflow)
│
├─ docs/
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
│   ├─ 14-PERFORMANCE-ON-16GB-MACS.md
│   └─ troubleshooting.md
│
├─ patcher-app/
│   └─ README.md              # GUI tool (SwiftPM) for graphics payloads
│
└─ .gitignore
```text

### Key Directories

- **`scripts/`** – All automation. Each script is idempotent and documented in its own README.  
- **`patches/`** – The *only* source of Wine modifications. The `stage1-macos` folder contains the Rosetta‑specific fixes; `stage2-dwproton` contains the dw‑proton ACE patches.  
- **`docs/`** – Human‑readable engineering notes, troubleshooting guides, and the roadmap.  

---  

## Build & Release Process

### 1. Build the Patched Wine

```bash

# One‑shot command (recommended)

./scripts/build-wine.sh all
```bash

If you need to inspect individual steps:

```bash
./scripts/build-wine.sh deps      # install Homebrew deps
./scripts/build-wine.sh fetch     # download CrossOver 26.3 source (~142 MiB)
./scripts/build-wine.sh apply     # apply all 24 patches (verified clean)
./scripts/build-wine.sh configure # 64‑bit only, under `arch -x86_64`
./scripts-build-wine.sh build     # make -j$(sysctl -n hw.ncpu)
```python

**Important notes**  

- The build **requires** an x86_64 CrossOver base (Rosetta 2).  
- No `cx-llvm` or `win32on64` compiler is needed because the game is **64‑bit only**.  
- The build produces `wine64` (64‑bit) and `wine32on64` (32‑bit) binaries in `build/wine-build64` and `build/wine32on64`.  

### 2. Deploy Patched Modules into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script:  

1. Copies the original `CrossOver.app` to `CrossOver_Endfield_Patch.app`.  
2. Replaces the three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the freshly built patched versions.  
3. Re‑signs each binary (`codesign --force --sign -`).  
4. Removes quarantine attributes and re‑seals the outer bundle (`codesign --force --sign - --preserve-metadata=entitlements`).  

> **Verified recipe (2026‑09, CrossOver 26.3, macOS 27, M4)** – see the detailed steps in **05‑swapping‑into‑crossover.md**.  

### 3. Create the Game Bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named **Arknights Endfield** with the following settings (editable via `cxbottle.conf`):  

- **Graphics backend** – `d3dmetal` (recommended)  
- **DLSS** – enabled (MetalFX)  
- **MSync** – enabled (Mach‑semaphore sync)  

You can re‑apply the same settings later with `UPDATE=1 ./scripts/create-bottle.sh`.  

### 4. Install the Gryphline Launcher

*Download* the Windows launcher from <https://endfield.gryphline.com>, then use CrossOver’s **GUI** → *Install Application into Bottle* or run:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<ver>.exe
```bash

### 5. Run the Game

**Recommended** – use the Gryphline launcher, select the **Arknights Endfield** bottle, and click **Launch with DirectX 11** (dropdown next to the Start button).  

**Alternative** – launch `Endfield.exe` directly with `-force-d3d11`:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### 5.1 Debug Logging

- **Light** – `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only).  
- **Full** – `DEBUG=1 ./scripts/launch-endfield.sh` (CrossOver log, heavy).  

You can also pass `--debugmsg` directly to `wine` (e.g. `--debugmsg err+all`).  

---  

## CI/CD Pipeline

The repository uses **GitHub Actions** with three workflows:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `build.yml` | `push` to `main` or PR | Builds the patched Wine, runs static analysis (`shellcheck`, `clang-format`), and produces a release artifact (`FineWine Patcher.app`). |
| `nightly.yml` | `schedule` (daily at 02:00 UTC) | Re‑builds the patched Wine against the latest CrossOver source, ensuring compatibility with newer macOS releases. |
| `update-wiki.yml` | `push` to `main` | Regenerates the project wiki from the Markdown docs (using a custom script). |

**Artifacts**  

- `FineWine Patcher.app` (zipped) – the final distributable that bundles the patched Wine and re‑signed CrossOver copy.  
- Build logs are stored as GitHub Actions logs; you can download the full log from the Actions UI.  

**Secrets**  

- `CROSSOVER_LICENSE` – your CrossOver license key (used only for internal CI checks).  
- `GITHUB_TOKEN` – automatically provided for pushing release assets.  

---  

## Testing (False)

The project **does not ship automated unit or integration tests** (`False`).  

- **Manual verification** is required after each build.  
- The **`launch-endfield.sh`** script includes a `--debugmsg` flag that lets you capture detailed logs for any failure.  
- The **`01-capture-failure.sh`** script automates log collection for reproducible bug reports.  

---  

## Debugging & Troubleshooting

### 1. Capture Failure Logs

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```html

Logs are written to `~/endfield-debug/<timestamp>/` and contain:

- `cxlog.txt` – CrossOver’s internal log (includes timestamps, PIDs, SEH events).  
- `wine.log` – if you redirect `wine` output.  

### 2. Common Failure Scenarios

| Symptom | Likely Cause | Quick Fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (quarantine or missing ad‑hoc signature). | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **White / blank screen** | Game defaulted to Vulkan/DX12; CrossOver 26.3 cannot handle those renderers. | Launch with **DirectX 11** (`Launch with DirectX 11` or `-force-d3d11`). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs (e.g., Apple GPTK copies) overwritten the default `d3d11/d3d12/dxgi.dll`. | Restore the original DLLs from a fresh CrossOver copy or re‑run `swap-into-crossover.sh`. |
| **High‑Resolution Mode white screen** | Known bug – keep **High Resolution Mode** disabled. |
| **Black screen on later launches** | Corrupted in‑game registry data (`HKCU\Software\Gryphline\Endfield`). | Use CrossOver → *Run Command* → `regedit` and delete the relevant keys, then log in again. |
| **Freeze with sound still playing** | Memory‑pressure freeze (swap > 6 GB, free memory ≈ 0). | Quit other apps, free memory, force‑quit the game, then relaunch. |
| **Two copies of the game running** | Competing for the same files (`Player.log` errors). | Ensure only one instance runs; use `ps -M` to verify. |
| **Process killed with exit 137** | Bundle signature invalid (missing ad‑hoc signature). | Re‑sign the bundle as described in **05‑swapping‑into‑crossover.md** (ad‑hoc signature). |

### 3. Capture a Failure (Step‑by‑Step)

```bash

# 1. Choose a bottle name (e.g., "Arknights Endfield")

BOTTLE="Arknights Endfield"

# 2. Run the game with full debug logging

DEBUG=1 ./scripts/launch-endfield.sh \
  --bottle "$BOTTLE" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 \
  --debugmsg "+process,+seh,+unwind,+module,+loaddll,+threadname" \
  > ~/endfield-debug/$(date +%F_%T).log 2>&1
```bash

*Analyze* the log for the first `c0000005` (execute‑fault) or `c000001d` (illegal instruction) entries.  

---  

## Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feat/your‑feature`).  
2. **Follow coding standards** (naming, linting, commit messages).  
3. **Add tests** only if you are adding new functionality that can be exercised automatically; otherwise, provide **clear manual verification steps** in the PR description.  
4. **Open a Pull Request** with:  

  - A concise description of the change.  
  - Reference to the relevant issue (if any).  
  - Explanation of why the change is needed (link to docs if applicable).  
  - Any required **manual test steps**.  

5. **Code Review**  

  - Reviewers must check:  

    - Compliance with coding standards.  
    - Correctness of the algorithm/logic.  
    - No introduction of new security concerns (e.g., hard‑coded secrets).  
    - Proper signing and quarantine handling for any binary changes.  

  - If a reviewer requests changes, address them before merging.  

6. **Merge**  

  - Only maintainers may merge to `main`.  
  - All CI checks must pass.  

### 4.1 Code of Conduct

- Be respectful, constructive, and inclusive.  
- No harassment or discrimination.  

---  

## Code Review Procedures

| Review Checklist | Description |
|------------------|-------------|
| **Functionality** | Does the change achieve the intended goal? Are edge cases handled? |
| **Correctness** | Are there any off‑by‑one errors, uninitialized variables, or misuse of APIs? |
| **Style** | Follow naming, indentation, and comment conventions. |
| **Build Impact** | Does the change require new dependencies or alter the build pipeline? |
| **Signing & Quarantine** | If binaries are modified, is the bundle re‑signed and quarantine cleared? |
| **Documentation** | Are relevant docs updated (README, scripts, roadmap)? |
| **Tests** | If tests exist, do they pass? If not, are manual steps documented? |
| **Risk Assessment** | Does the change affect the ACE anti‑cheat flow, the Rosetta 2 translation, or the code‑signing pipeline? |

If any item fails, request changes before merging.  

---  

## Links to Development Tools

| Tool | URL | Purpose |
|------|-----|---------|
| **GitHub** | <https://github.com/stoicswe/Endfield_FineWine> | Source control, PR workflow, CI status |
| **GitHub Actions** | <https://github.com/stoicswe/Endfield_FineWine/actions> | Build, nightly, and wiki generation |
| **Homebrew** | <https://brew.sh> | Package manager for macOS dependencies |
| **Xcode Command Line Tools** | <https://developer.apple.com/download/all/> | Required for `clang`, `make`, etc. |
| **CrossOver** | <https://www.codeweavers.com/crossover> | Commercial Wine distribution (26.3) |
| **CXPatcher** | <https://github.com/italomandara/CXPatcher> | GUI for applying graphics payloads (optional) |
| **Procyon** | <https://github.com/italomandara/Procyon> | Successor to CXPatcher – supports GPTK 4 |
| **MoltenVK** | <https://github.com/KhronosGroup/MoltenVK> | Vulkan‑to‑Metal layer (bundled in patched Wine) |
| **Game Porting Toolkit (GPTK)** | <https://developer.apple.com/games/game-porting-toolkit/> | Apple’s official graphics translation framework (optional upgrade) |
| **Debugging Scripts** | `scripts/01-capture-failure.sh`, `scripts/launch-endfield.sh` | Capture logs, add `-force-d3d11`, set environment variables |

---  

## Final Remarks

- The **core challenge** is the **stage‑1 protector fault** (`EndfieldBase.dll` → `0x6CD268` → colliding unwind → stack overflow). This is a **user‑space** issue that can be addressed with the **int3 `KiUser*Dispatcher` spoof** and careful re‑signing of the patched bundle.  
- All **build, swap, and sign steps** are scripted; follow the documented workflow to avoid common pitfalls (quarantine, bundle seal, SIP).  
- **CI/CD** ensures that every commit is built against the latest CrossOver source, keeping the patched Wine compatible with future macOS releases.  
- Contributions are welcomed, but **all changes must pass CI**, respect the **code‑signing and quarantine** requirements, and be accompanied by clear manual verification steps.  

Happy hacking, and may your builds be clean! 🚀
