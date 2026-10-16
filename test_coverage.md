# Endfield_FineWine Development Documentation

**Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine**

This document is the comprehensive developer reference for the Endfield_FineWine project. It covers environment setup, project architecture, build and release processes, testing, CI/CD, coding standards, code review, debugging, and contribution guidelines.

---

## 1. Project Overview

### 1.1 Purpose

Endfield_FineWine provides compatibility patches and deployment tooling to run **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine build. The project addresses three independent blocking layers:

1. **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

### 1.2 What This Is

- A set of **patches** to CrossOver's (LGPL) Wine
- **Scripts** and **documentation** to build and deploy them
- Compatibility work in the same category as Valve's Proton on Linux

### 1.3 What This Is NOT

- Does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game
- Does **not** bypass anti-cheat; it adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted
- Does **not** provide in-game advantage, modified game logic, or DRM circumvention

### 1.4 Scope & Ethics

> ⚠️ These patches for CrossOver are provided as-is. You take on the risks associated with using this tool. Running the game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

### 1.5 License Summary

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) and documentation (`docs/`, README) | MIT | |
| Patches (`patches/`) | LGPL-2.1-or-later | Modifications to Wine; cannot be relicensed as MIT |
| `stage2-dwproton/` patches | Upstream authors' rights | Originate from dw-proton (Dawn Winery) |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later + Apache-2.0 | Bundles patched Wine modules and MoltenVK |

---

## 2. Development Environment Setup

### 2.1 Hardware Requirements

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series) — **Intel is not supported** |
| **Recommended** | Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) |
| **Not supported** | MacBook Air (no active cooling; will thermal-throttle under sustained Rosetta 2 load) |
| **Memory** | 16 GB minimum; 24 GB+ recommended for Max settings |

### 2.2 Software Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| macOS | 15 (Sequoia) or newer | Tested on 26.5 / 27.0 |
| Rosetta 2 | Required | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver | **26.3** (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| Xcode Command Line Tools | Latest | `xcode-select --install` |
| Homebrew | Latest | [brew.sh](https://brew.sh) |
| Git | Latest | Version control |

### 2.3 Installing Prerequisites

```bash

# 1. Install Xcode Command Line Tools

xcode-select --install

# 2. Install Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 4. Install build dependencies via Homebrew

brew install bison mingw-w64 meson pkg-config

# 5. Verify CrossOver 26.3 is installed and licensed

ls /Applications/CrossOver.app
```bash

### 2.4 Cloning the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2.5 Environment Verification

```bash

# Verify Rosetta 2 is installed

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Verify CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Verify Wine architecture (should be x86_64 under Rosetta 2)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
```text

---

## 3. Project Structure & Architecture

### 3.1 Directory Layout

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
├── docs/
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── performance.md
│   ├── technical.md
│   ├── graphics-performance.md
│   └── project-information/
│       ├── 00-EXECUTIVE-SUMMARY.md
│       ├── 01-ace-anticheat-and-endfield.md
│       ├── 02-dwproton-ace-patches.md
│       ├── 03-crossover-wine-architecture.md
│       ├── 04-building-crossover-wine.md
│       ├── 05-swapping-into-crossover.md
│       ├── 06-graphics-and-gptk.md
│       ├── 07-rosetta-and-windows-spoofing.md
│       ├── 08-risks-unknowns-open-questions.md
│       ├── 09-implementation-roadmap.md
│       ├── 10-milestone-1-results.md
│       ├── 11-linux-vs-macos-comparison.md
│       ├── 12-stage1-protector-fault.md
│       ├── 13-working-solution.md
│       ├── 14-ace-core-regression.md
│       ├── 14-performance-on-16gb-macs.md
│       ├── 15-launcher-qtwebengine-crash.md
│       └── references.md
├── mod-injection/
│   ├── README.md
│   ├── 01-xxmi-efmi-mod-loading.md
│   ├── 02-wine-dll-loading-and-mod-dlls.md
│   ├── 03-crossover-backend-landscape.md
│   ├── 04-dwproton-and-related-patches.md
│   ├── 05-known-issues-and-references.md
│   ├── 06-experiment-plan.md
│   ├── 07-load-ordering-and-chaining.md
│   └── 08-patcher-integration-plan.md
├── patches/
│   ├── README.md
│   ├── stage1-macos/
│   ├── stage2-dwproton/
│   │   └── ace-core/
│   └── moltenvk/
├── patcher-app/
│   ├── README.md
│   └── Sources/
├── scripts/
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── launch-endfield.sh
│   ├── make-launcher-app.sh
│   ├── 01-capture-failure.sh
│   └── README.md
├── tests/
│   └── test-msync-waitall.py
├── LICENSE
├── README.md
└── CONTRIBUTING.md
```python

### 3.2 Code Structure (Python)

| File | Purpose |
|------|---------|
| `.github/scripts/generate-wiki.py` | Generates wiki documentation from markdown source |
| `.github/scripts/generate-release-notes.py` | Generates release notes for GitHub releases |
| `tests/test-msync-waitall.py` | Tests MSync wait-all behavior |

### 3.3 Technical Architecture

#### 3.3.1 Rosetta 2 Bug Fixes

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP (`0F 1F`) skip:** VMProtect emits `0F 1F` NOPs pervasively. Rosetta 2 erroneously raises illegal-instruction faults on them. The fix decodes the instruction length and advances `RIP` past the NOP.

2. **Privileged instruction classification:** ACE's driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. Rosetta 2 generates an invalid-opcode fault instead of `#GP`. The fix inspects the faulting opcode with `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

#### 3.3.2 Anti-Cheat Port (dw-proton)

Ported from Linux dw-proton (Dawn Winery):

- **17 `ntoskrnl.exe` kernel backports:** Guarded mutex primitives, process/session metadata, token & security, bug check callbacks, memory & thread tracking
- **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** Satisfies tpshell hooks without exposing real dispatcher addresses
- **`NtDelayExecution` via QPC timing (`ntdll.so`):** High-resolution QueryPerformanceCounter spin loops for timing-sensitive ACE checks

#### 3.3.3 Surgical Module Swap

Only **three core modules** are swapped into CrossOver:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### 3.3.4 `LC_RPATH` Dependency

CrossOver's `ntdll.so` loads `cxcompatdb.so`, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. The build scripts
