# Endfield_FineWine Development Documentation

> **Arknights: Endfield on Apple Silicon** — A set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. This project enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine, addressing VMProtect/TenProtect protection, the ACE anti-cheat, and D3DMetal graphics translation.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Development Environment Setup](#2-development-environment-setup)
3. [Project Structure & Architecture](#3-project-structure--architecture)
4. [Coding Standards & Guidelines](#4-coding-standards--guidelines)
5. [Build Process](#5-build-process)
6. [Testing Procedures](#6-testing-procedures)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Debugging & Troubleshooting](#8-debugging--troubleshooting)
9. [Release Process](#9-release-process)
10. [Contribution Guidelines](#10-contribution-guidelines)
11. [Code Review Procedures](#11-code-review-procedures)
12. [Development Tools & Links](#12-development-tools--links)
13. [Appendix: License, Credits & References](#13-appendix-license-credits--references)

---

## 1. Overview

### What This Project Is

Endfield_FineWine provides compatibility patches and deployment tooling for running **Arknights: Endfield** on Apple Silicon Macs through CrossOver Wine. The project:

- Patches CrossOver's Wine with two novel **Rosetta 2 signal-handling fixes** and a port of the Linux **dw-proton** anti-cheat patches.
- Provides scripts to build a minimal 64-bit Wine, swap patched modules into CrossOver, create a game bottle, and launch the game.
- Ships a double-clickable `Arknights Endfield.app` launcher alias and (via releases/nightlies) `Arknights.Endfield.app.zip`.

### What This Project Is NOT

- It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game.
- It does **not** bypass anti-cheat; it adjusts the CrossOver environment so ACE services can run uninterrupted.
- It does **not** modify game logic, provide in-game advantages, or circumvent DRM.

### Scope & Ethics

> **Own the game.** This is compatibility work in the same category as Valve's Proton on Linux. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### License Summary

| Component | License |
|-----------|---------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) |
| Patches (`patches/`) — modifications to Wine | **LGPL-2.1-or-later** (Wine's license) |
| `stage2-dwproton/` patches | Retain upstream dw-proton/Dawn Winery authors' rights |
| Built artifacts (patched Wine modules) | LGPL-2.1-or-later |
| MoltenVK (bundled in patcher app) | Apache-2.0 |

---

## 2. Development Environment Setup

### 2.1 System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, 1.5–2.5 h cold on 3-vCPU CI |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### 2.2 Install System Dependencies

```bash

# 1. Install Xcode Command Line Tools

xcode-select --install

# 2. Install Homebrew (if not already present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install build dependencies

brew install bison mingw-w64 meson pkg-config

# 4. Verify bison version (Homebrew bison must be ≥ 3.0 and ahead of /usr/bin/bison)

which bison   # must NOT be /usr/bin/bison
bison --version
```bash

> [!NOTE]
> The `#1` documented build failure is `bison`. macOS ships bison 2.3; Wine configure requires ≥ 3.0. Ensure `$(brew --prefix bison)/bin/bison` is first on your `PATH`.

### 2.3 Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.4 Verify Environment

```bash

# CrossOver version and bundled Wine

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Wine binary architecture (must be x86_64 for Rosetta 2 builds)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# macOS and hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```text

---

## 3. Project Structure & Architecture

### 3.1 Repository Layout

```yaml
Endfield_FineWine/
├── .github/
│   ├── scripts/
│   │   ├── generate-wiki.py
│   │   └── generate-release-notes.py
│   └── workflows/
│       ├── build.yml
│       ├── nightly.yml
│       └── update-wiki.yml
├── patches/
│   ├── README.md
│   ├── stage1-macos/          # Rosetta 2 signal fixes (novel)
│   ├── stage2-dwproton/       # dw-proton ACE port
│   │   └── ace-core/          # ACE-CORE regression fixes
│   └── moltenvk/              # Patched MoltenVK (optional)
├── scripts/
│   ├── build-w
