# Endfield_FineWine – Development Documentation

*Version 1.0 – 2026‑09‑23*  

---  

## Table of Contents

1. [Overview](#overview)  
2. [Development Environment Setup](#development-environment-setup)  
  - 2.1 [Hardware & OS Requirements](#hardware--os-requirements)  
  - 2.2 [CrossOver & Wine Installation](#crossover--wine-installation)  
  - 2.3 [Homebrew & System Dependencies](#homebrew--system-dependencies)  
  - 2.4 [Building the Patched Wine](#building-the-patched-wine)  
3. [Coding Standards & Guidelines](#coding-standards--guidelines)  
4. [Project Structure & Architecture](#project-structure--architecture)  
  - 4.1 [Root Layout](#root-layout)  
  - 4.2 [Key Sub‑packages](#key-sub‑packages)  
  - 4.3 [Runtime Architecture](#runtime-architecture)  
5. [Testing Procedures](#testing-procedures)  
6. [CI/CD Pipeline](#ci-cd-pipeline)  
7. [Contribution Guidelines](#contribution-guidelines)  
8. [Debugging & Troubleshooting](#debugging--troubleshooting)  
9. [Build & Release Process](#build--release-process)  
10. [Code Review Procedures](#code-review-procedures)  
11. [Links to Development Tools](#links-to-development-tools)  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and the **ACE** anti‑cheat) to run on **Apple Silicon macOS** through a **custom‑patched CrossOver Wine** build.  

The project does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself. All binaries are built from source, patched, and signed by the developer.  

The documentation is split into the sections below, each covering a specific aspect of the development lifecycle.

---  

## 2. Development Environment Setup

### 2.1 Hardware & OS Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M1, M2, M3, M4, …). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 (Sonoma) and 26.5 (Tahoe). |
| **CrossOver** | Version **26.3** (or 27‑Preview). Must be a licensed copy from <https://www.codeweavers.com/crossover>. |
| **Rosetta 2** | Required for the x86_64‑under‑Rosetta Wine build. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon `/opt/homebrew`). |
| **Git** | Any recent version (≥ 2.40). |

> **Note:** The project relies on an **x86_64** Wine build (Rosetta‑translated). A native arm64 CrossOver build would not contain the `#ifdef __x86_64__` int3 hack required for the ACE anti‑cheat.  

### 2.2 CrossOver & Wine Installation

1. **Download a licensed CrossOver** from CodeWeavers.  
2. Verify the installed version:  

   ```bash
   /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected output: wine-11.0 (or newer)

```bash

3. The **bottle** we will use is named `Arknights Endfield`.  
4. Keep the original CrossOver.app untouched; we will create a **patched copy** (`CrossOver_Endfield_Patch.app`) that contains the custom Wine binaries.

### 2.3 Homebrew & System Dependencies

```bash

# Core tools

brew install git wget curl gnupg

# Build toolchain

brew install bison flex mingw-w64 pkg-config meson ninja

# Runtime libraries (required by the patched Wine)

brew install freetype gnutls molten-vk sdl2

# Optional – useful for debugging

brew install strace lldb
```python

> **Important:** Homebrew’s `bison` must be **≥ 3.0** and must be first on `$PATH`. Verify with `which bison` (it should point to `/opt/homebrew/bin/bison`, not `/usr/bin/bison`).

### 2.4 Building the Patched Wine

The build process is orchestrated by `scripts/build-wine.sh`. The steps are:

1. **Clone the repository** (or your fork) and `cd` into it.  
2. **Run the build script**:  

   ```bash
   ./scripts/build-wine.sh all
```bash

   This performs:  

  - `deps` – installs missing Homebrew formulae.  
  - `fetch` – downloads the CrossOver 26.3 source tarball.  
  - `apply` – applies the 24 patches (see `patches/`).  
  - `configure` – runs `./configure` with the appropriate flags (64‑bit only, Rosetta‑compatible).  
  - `build` – compiles the patched Wine (`make -j$(sysctl -n hw.ncpu)`).  

   The build typically takes **20‑60 minutes** on an M4 Pro (10‑core) and longer on slower hardware.

3. **Verify the binary** (optional):  

   ```bash
   file build/wine64/bin/wine64

# Should report: Mach-O 64-bit executable x86_64

```bash

4. **Do NOT modify the source tree** after the build unless you intend to create a new patch set. All changes are committed to the repository for reproducibility.

---  

## 3. Coding Standards & Guidelines

| Area | Requirement |
|------|-------------|
| **Naming** | Use `snake_case` for scripts, `PascalCase` for Swift classes, `camelCase` for C/C++ functions. |
| **Comments** | Every public function must have a Doxygen‑style comment. Inline comments should explain *why* a decision was made, not *what* the code does. |
| **Formatting** | Run `clang-format` (LLVM style) on every commit. The repo ships a `.clang-format` file. |
| **Linting** | `clang-tidy` with the `-checks=*` set is run in CI; any new warning must be addressed or justified. |
| **Testing** | All scripts must exit with `0` on success; any failure aborts the CI pipeline. |
| **Commit messages** | Follow the conventional format: `type(scope): short description`. Example: `fix(wine): skip NOP‑fault handling`. |
| **Branching** | Use feature branches (`git checkout -b feat/int3-hack`) and squash merge into `main`. |
| **Documentation** | Keep `README.md`, `installation.md`, and `troubleshooting.md` up‑to‑date. Add new sections under the appropriate heading. |

---  

## 4. Project Structure & Architecture

### 4.1 Root Layout

```yaml
Endfield_FineWine/
├─ .github/
│   └─ workflows/
│       ├─ build.yml
│       └─ nightly.yml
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
├─ patches/
│   ├─ stage1-macos/
│   └─ stage2-dwproton/
├─ scripts/
│   ├─ build-wine.sh
│   ├─ swap-into-crossover.sh
│   ├─ create-bottle.sh
│   ├─ launch-endfield.sh
│   └─ 01-capture-failure.sh
├─ patcher-app/
│   ├─ Sources/
│   │   ├─ FineWinePatcher/
│   │   │   ├─ ModChain.swift
│   │   │   └─ ContentView.swift
│   │   └─ PatcherEngine.swift
│   └─ Resources/
│       └─ …
├─ patches/
│   └─ README.md
├─ .gitignore
├─ LICENSE
└─ README.md
```bash

### 4.2 Key Sub‑packages

| Sub‑package | Purpose |
|-------------|---------|
| `patches/` | Source of all Wine patches (stage 1 macOS fixes, stage 2 dw‑proton). |
| `scripts/` | Shell utilities for building, swapping, creating bottles, launching, and capturing logs. |
| `patcher-app/` | SwiftUI GUI (`FineWine Patcher.app`) that mirrors the script steps and provides a user‑friendly UI for module chaining. |
| `docs/` | Full technical reference, roadmap, and troubleshooting guides. |
| `mod-injection/` | Research notes on how XXMI Launcher / EFMI loads mods (not part of the core repo). |

### 4.3 Runtime Architecture

```bash
Endfield.exe (Unity IL2CPP)
   │
   ├─ EndfieldBase.dll (VMProtect/TenProtect “tpshell”)
   │    └─ triggers exception‑dispatch loop (stage 1)
   │
   ├─ ACE‑Base64.dll / ACE‑Service64.exe / ACE‑BASE.sys (kernel driver)
   │    └─ loads after stage 1 succeeds
   │
   └─ Unity engine (unityplayer.dll, GameAssembly.dll)
        └─ renders via D3DMetal (Apple’s Metal API)
```json

*Key components*  

- **Rosetta 2** translates the x86_64 Wine process to arm64.  
- **`win32on64`** runs 32‑bit Windows code inside a 64‑bit macOS process (only needed for legacy tools).  
- **Graphics stack**:  
  - **D3DMetal** – direct DX11 → Metal translation (bundled with CrossOver).  
  - **DXMT** – native D3D11 → Metal (used when the bottle backend is set to `dxmt`).  
  - **DXVK** – DX11 → Vulkan → MoltenVK (experimental).  
- **GPTK4** (optional) upgrades D3DMetal to version 4, enabling Metal 4 and MetalFX frame generation.  

---  

## 5. Testing Procedures

### 5.1 General Testing Policy

- **False** – the project does **not** ship automated unit tests for the Wine patches (they are low‑level C code).  
- **True** – CI/CD runs **integration‑style** tests that launch a dummy game process, capture logs, and verify that the patched Wine starts without crashing.  

### 5.2 Capture Logs

CrossOver’s `bin/wine` wrapper overwrites `WINEDEBUG`. Use the provided helper:

```bash

# Full log (includes CrossOver’s own messages)

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
./scripts/01-capture-failure.sh \
  --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$CX_LOG" 2>&1
```bash

- `--debugmsg` can be tuned (`+process`, `+loaddll`, `+seh`, `+relay`).  
- The log file is rotated automatically by the script; keep it for post‑mortem analysis.  

### 5.4 Milestone‑Based Validation

| Milestone | Goal | Success Criteria |
|-----------|------|------------------|
| **M0** | Environment inventory | `wine --version` shows Wine 11.0, CrossOver 26.3, Rosetta 2 active. |
| **M1** | Real failure capture | Log shows repeated `c0000005` execute‑fault at `0x6CD268` → collided unwind → stack overflow. |
| **M1b** | Launcher path test | Same log pattern when launching via `GRYPHLINK/Launcher.exe`. |
| **M4** | Build‑swap‑sign pipeline works | `CrossOver_Endfield_Patch.app` launches a trivial app (`winecfg`) without error. |
| **M6** | Minimal patch set launches Endfield past the 1‑frame crash | Endfield reaches the login screen; ACE loads; no `c0000005` loop. |

---  

## 6. CI/CD Pipeline

The repository uses **GitHub Actions** with three workflows:

| Workflow | Trigger | Main Steps |
|----------|---------|------------|
| `build.yml` | `push` to `main` or tag | 1. Checkout <br> 2. Install dependencies (Homebrew, Xcode) <br> 3. Build patched Wine (`./scripts/build-wine.sh all`) <br> 4. Run `scripts/swap-into-crossover.sh` on a fresh CrossOver copy <br> 5. Verify that `CrossOver_Endfield_Patch.app` launches a test app. |
| `nightly.yml` | `schedule` (daily at 02:00 UTC) | Same steps as `build.yml`; additionally uploads the built binaries as artifacts and posts a summary to the repository’s **Issues** page. |
| `release.yml` | `push` to a `release/*` tag | 1. Build and sign the patched app <br> 2. Create a GitHub Release <br> 3. Attach the signed `.app` bundle and the source tarball. |

**Artifacts**  

- `cxlog.txt` (capture log) – uploaded as an artifact for each run.  
- Build logs – stored in the workflow run’s artifacts.  

**Status badge** (example):  

```markdown
[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)
```yaml

---  

## 7. Contribution Guidelines

1. **Fork** the repository and create a **feature branch** (`git checkout -b feat/<short‑description>`).  
2. **Follow the coding standards** (naming, linting, commit messages).  
3. **Add tests** where applicable (e.g., scripts that verify a successful bottle creation).  
4. **Open a Pull Request** against `main`. The PR description must:  

  - Explain the problem being solved.  
  - Reference the relevant issue (if any).  
  - List any **breaking changes**.  
  - Include a short **“How to test”** section.  

5. **Code Review** – at least one reviewer must approve the PR. Review checklist includes:  

  - Correctness of the patch (does it apply cleanly?).  
  - Compliance with coding standards.  
  - No new warnings from `clang-tidy` or `clang-format`.  
  - Updated documentation (README, `installation.md`, relevant `docs/` pages).  

6. **Rebase** your branch onto the latest `main` before merging to avoid merge conflicts.  

7. **Sign‑off** – the maintainer may request a “signed‑off‑by” from a senior reviewer if the change touches core Wine patches.  

> **Note:** The project is **LGPL‑2.1‑or‑later** for the patches. Any redistribution of the patched binaries must also be under LGPL‑2.1‑or‑later and provide the source or a written offer to provide it.

---  

## 8. Debugging & Troubleshooting

### 8.1 Capture Logs

- Use `scripts/01-capture-failure.sh` (see §5.2).  
- Set `CX_LOG` environment variable to control where the log is written.  
- Enable **cross‑process** debugging with `--debugmsg "+process,+module,+loaddll,+seh"` to see which modules are loaded and when exceptions occur.  

### 8.2 Common Failure Patterns

| Symptom | Likely Cause | Quick Fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing quarantine removal or ad‑hoc signature). | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12; DX12 fails under CrossOver. | Launch with **DirectX 11** (`-force-d3d11` or the launcher’s “Launch with DirectX 11”). |
| **Error 1114 – “missing or corrupt”** | Overwritten `d3d11.dll` / `dxgi.dll` with Apple‑provided copies. | Restore the original `lib/wine/x86_64-windows/` files from a clean CrossOver copy; do **not** replace them with `apple_gptk` binaries. |
| **ACE “driver error 13” returns** | Patched `ntoskrnl.exe` or `kernel32.dll` not loading. | Verify the swap paths in `swap-into-crossover.sh`; re‑run the script. |
| **Freeze with sound still playing** | Memory‑pressure freeze (CPU‑bound, not GPU). | Quit background apps, free RAM, or relaunch. |
| **Vulkan mode black screen after FPS/V‑Sync change** | Swapchain recreation bug in bundled MoltenVK. | Upgrade to **MoltenVK 1.4.2+** (install via `scripts/package.sh` and `scripts/apply-modules.sh`). |

### 8.3 Helpful Commands

```bash

# Show which Wine binary is being used

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Verify the patched ntdll.so is the one we built

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Quick check that the int3 hack is compiled in

grep -R "needs_int3_hack" -n $(pwd)/dlls/kernel32/module.c
```bash

---  

## 9. Build & Release Process

1. **Build** – run `./scripts/build-wine.sh all`.  
2. **Swap** – execute `./scripts/swap-into-crossover.sh` (or the manual steps described in `05-swapping-into-crossover.md`).  
3. **Sign** the patched bundle:  

   ```bash

# Remove old quarantine & signature

   xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
   rm -rf CrossOver_Endfield_Patch.app/Contents/_CodeSignature
   rm -rf CrossOver_Endfield_Patch.app/Contents/CodeResources

# Ad‑hoc sign (required on Apple Silicon)

   codesign --force --deep --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

4. **Test** – launch the patched app and confirm the game reaches the login screen.  

5. **Package** – create a zip of the signed bundle and upload it to the GitHub Release (or distribute via your preferred channel).  

6. **Versioning** – follow Semantic Versioning (`MAJOR.MINOR.PATCH`). Increment `MAJOR` when the patch set changes incompatibly (e.g., new dw‑proton patches).  

---  

## 10. Code Review Procedures

| Review Item | Checklist |
|-------------|-----------|
| **Compilation** | `clang-format` passes, no warnings from `clang-tidy`. |
| **Patch applicability** | Patch applies cleanly to the target file(s) without conflicts. |
| **Correctness** | The change resolves the intended issue (verified by running the relevant test or manual verification). |
| **Documentation** | Updated `README.md`, `installation.md`, or `docs/` page as needed. |
| **License compliance** | No new LGPL‑violating code; any added files retain the same license as the surrounding directory. |
| **Test coverage** | If new code introduces a new code path, a corresponding test (or manual verification) is added. |
| **Reviewer sign‑off** | At least one reviewer with knowledge of Wine/CrossOver must approve. |

---  

## 11. Links to Development Tools

| Tool | Purpose | Link |
|------|---------|------|
| **GitHub** | Source control, PR workflow, issue tracking | <https://github.com/stoicswe/Endfield_FineWine> |
| **GitHub Actions** | CI/CD pipelines (`build.yml`, `nightly.yml`, `release.yml`) | <https://github.com/stoicswe/Endfield_FineWine/actions> |
| **Homebrew** | Package manager for macOS dependencies | <https://brew.sh> |
| **Xcode Command Line Tools** | Provides `clang`, `make`, and other build utilities | <https://developer.apple.com/xcode/> |
| **CLang‑Format / Clang‑Tidy** | Enforce coding style and catch common bugs | <https://clang.llvm.org/> |
| **Wine Debugging** | `WINEDEBUG` environment variable, `+loaddll`, `+seh`, `+relay` flags | <https://wiki.winehq.org/Debugging> |
| **CXPatcher** | GUI tool for applying graphics‑related patches (DXVK, D3DMetal, MoltenVK) | <https://github.com/italomandara/CXPatcher> |
| **CrossOver Support** | Official support portal for CrossOver versions and bottle configuration | <https://support.codeweavers.com> |
| **CodeWeavers Documentation** | Advanced CrossOver configuration, bottle management | <https://support.codeweavers.com> |
| **Anubis (Proof‑of‑Work) Wall** | Blocks direct HTTP fetches for some upstream repos; use a browser or `curl` with proper headers. | — |

---  

## 12. Closing Remarks

Endfield_FineWine demonstrates that **user‑space compatibility layers** can overcome seemingly insurmountable anti‑cheat and anti‑tamper obstacles on Apple Silicon. The key insights are:

- **Stage 1** (protector exception loop) is a *user‑space* bug that can be diagnosed and fixed with targeted Wine patches.  
- **Stage 2** (dw‑proton) provides the missing kernel‑API stubs and int3‑based dispatcher spoof, but it must be applied **after** Stage 1 is resolved.  
- The **x86_64‑under‑Rosetta** build path is the only viable route for the int3 hack; future native arm64 CrossOver will require a separate strategy.  

By following the roadmap, adhering to the coding standards, and using the provided scripts and CI pipelines, contributors can reliably build, test, and ship a patched CrossOver that lets Endfield run on macOS.  

---  

*End of Documentation*
