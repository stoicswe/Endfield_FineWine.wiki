# Endfield_FineWine — Development Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Development Environment Setup](#development-environment-setup)
3. [Coding Standards & Guidelines](#coding-standards--guidelines)
4. [Project Structure & Architecture](#project-structure--architecture)
5. [Testing Procedures](#testing-procedures)
6. [CI/CD Pipeline](#ci-cd-pipeline)
7. [Contribution Guidelines](#contribution-guidelines)
8. [Debugging & Troubleshooting Tips](#debugging--troubleshooting-tips)
9. [Build & Release Processes](#build-and-release-processes)
10. [Code Review Procedures](#code-review-procedures)
11. [Links to Development Tools](#links-to-development-tools)

---

## 1. Project Overview

**Name:** `Endfield_FineWine`  
**Description:** Runs *Arknights: Endfield* on Apple Silicon macOS using a custom‑patched CrossOver Wine. The repository contains two intertwined projects:

| Project | What it is | Needs CrossOver |
|---------|------------|-----------------|
| **FineWine (standalone)** | Menu‑bar app with its own Wine runtime. No CrossOver required. | None |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 so the game’s protection and ACE anti‑cheat run uninterrupted. Your original CrossOver stays untouched. | Yes (CrossOver 26.3 licensed) |

Both share the goal of running *Arknights: Endfield* on an Apple Silicon Mac. The full engineering write‑up lives in `docs/` and the detailed guides in `README.md`.

⚠️ **Scope & ethics:** Compatibility work only – no DRM circumvention, no modified game logic. Running in unsupported configurations may violate the game’s Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. Repository does **not** contain CrossOver, Apple’s Game Porting Toolkit, or any game.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) · [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) · [![Generate Wiki](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## 2. Development Environment Setup

### 2.1 Hardware Requirements

- **Mac:** Apple Silicon (M‑series). Intel is **not supported**.
- **Recommended machine:** Actively cooled (e.g., MacBook Pro, Mac Studio, Mac mini). A MacBook Air is **not recommended** – it has no active cooling fans and overheats quickly.
- **Memory:** At least 16 GB unified memory (24 GB preferred). On 16 GB machines, memory is the primary bottleneck, not the GPU.

### 2.2 macOS Version

Tested on macOS **26.5**, **27.0**. Minimum recommended: **macOS 15 (Sequoia) or newer**.

### 2.3 Rosetta 2

Required because CrossOver Wine is an **x86_64 build translated by Rosetta 2** to ARM64. Install:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2.4 Toolchain & Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional (highly recommended for performance)

brew install apple-gaming-toolkit   # Game Porting Toolkit 4 (GPTK4)
```python

- **Xcode Command Line Tools:** `xcode-select --install`
- **Python:** Standard library; may need `pip install meson glslang` for DXVK/MoltenVK.
- **Homebrew:** Apple Silicon (`/opt/homebrew`).

### 2.5 Dependencies

No external dependencies listed; relies on system libraries (`pkg-config`, `git`, `make`, `flex`). Ensure `bison ≥ 3.0` (system `bison` is 2.3).

### 2.6 Disk Space

- Prefer **APFS** or **Mac OS Extended (HFS+)** volumes.
- Each new prefix needs ~755 MB before installation; leave **≥ 1.5 GB** free on the drive.

---

## 3. Coding Standards & Guidelines

- **Language:** Python (scripts and core logic); C++/Swift for the Patcher GUI.
- **Guard clauses:** Use `#ifdef __x86_64__` for Rosetta‑specific code (the int3 hack and NOP skips only exist in x86_64 Wine).
- **File ownership:** Do **not** add CrossOver-owned files to the repository or releases. Only swap the three patched modules inside the bundle.
- **Signing:** All Mach‑O files require `codesign --force --sign - --preserve-metadata=entitlements <file>`. Ad‑hoc signatures are used for swapped binaries (no Team ID certificate).
- **Quarantine:** Remove after modification: `xattr -drs com.apple.quarantine <file>`.
- **Memory
