# Endfield_FineWine Development Documentation

> **Endfield_FineWine** — Compatibility patches and tooling to run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine.
>
> This repository provides patches to CrossOver's LGPL Wine, build/deploy scripts, and documentation. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

---

## 1. Overview

### 1.1 Project Purpose

Endfield_FineWine enables Arknights: Endfield to run on Apple Silicon Macs by patching CrossOver's Wine to handle:

- **VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
- **ACE (Anti-Cheat Expert) anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel drivers)
- **Graphics translation** (DX11 → Metal via DXMT/D3DMetal)

The project does **not** bypass anti-cheat, modify game logic, or circumvent DRM. It adjusts the CrossOver environment so the game's existing anti-cheat services can run uninterrupted.

### 1.2 License Summary

| Component | License | Notes |
|-----------|---------|-------|
| Project tooling, scripts, documentation, patcher UI | [GNU GPL-3.0-or-later](LICENSE) | Original project code |
| Wine patches (`patches/`) | [LGPL-2.1-or-later](patches/README.md) | Modifications to Wine; cannot be relicensed |
| `stage2-dwproton/` patches | Upstream authors' rights | Originate from dw-proton (Dawn Winery) |
| Built artifacts (Patcher.app) | LGPL-2.1-or-later + Apache-2.0 | Patched Wine modules + MoltenVK |

### 1.3 Ethics & Scope

- You must own a licensed copy of Arknights: Endfield and CrossOver.
- Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. Development Environment Setup

### 2.1 System Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 (licensed) | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | Command Line Tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon: `/opt/homebrew` |
| **Disk / time** | ~5 GB build tree | Build ~10 min on 10-core M4; 1.5–2.5 h cold on 3-vCPU CI |

### 2.2 Install Core Tooling

```bash

# 1. Install Xcode Command Line Tools

xcode-select --install

# 2. Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 3. Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 4. Install build dependencies

brew install bison mingw-w64 meson pkg-config
```python

> **Important:** Homebrew's `bison` must be **≥ 3.0** and must appear before macOS's system `bison` (2.3) on `PATH`. Verify with `which bison` — it must **not** be `/usr/bin/bison`.

### 2.3 Clone the Repository

```bash

# Clone your fork

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Add the upstream remote

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git

# Verify the clone

git status
```bash

### 2.4 Verify Environment

```bash

# Check architecture

uname -m

# Expected: arm64

# Check Rosetta 2

pgrep oahd

# Should return a process ID

# Check CrossOver installation

ls -la /Applications/CrossOver.app
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Expected: 26.3

```text

---

## 3. Project Structure & Architecture

### 3.1 Repository Layout

```python
Endfield_FineWine/
├── .github/
│   ├── scripts/              # CI/CD and automation scripts (Python)
│   └── workflows/            # GitHub Actions workflows
├── docs/                     # User and technical documentation
├── patches/                  # Wine patches (LGPL-2.1-or-later)
├── patcher-app/              # FineWine Patcher.app (SwiftPM GUI)
├── scripts/                  # Build, swap, bottle, launch scripts
├── tests/                    # Test suite
├── LICENSE                   # GPL-3.0-or-later
├── README.md                 # Quick start and project overview
└── CONTRIBUTING.md           # Contribution guidelines
```python

### 3.2 Python Scripts (CI/CD & Automation)

Located in `.github/scripts/`:

| Script | Purpose |
|--------|---------|
| `update-issue-version-dropdowns.py` | Update GitHub issue version dropdowns |
| `generate-wiki.py` | Generate wiki documentation from markdown |
| `validate-issue-version.py` | Validate issue version fields |
| `announce-discord-release.py` | Announce releases on Discord |
| `generate-release-notes.py` | Generate release notes from commit history |
| `post-bluesky-thread.py` | Post release threads to Bluesky |

Located in `patcher-app/scripts/`:

| Script | Purpose |
|--------|---------|
| `verify-app-payload.py` | Verify patcher application payload integrity |
| `check-telemetry-privacy.py` | Check telemetry and privacy compliance |

### 3.3 Shell Scripts (Build & Deploy)

Located in `scripts/`:

| Script | Purpose |
|--------|---------|
| `build-wine.sh` | Build patched Wine (deps → fetch → patch → configure → build) |
| `swap-into-crossover.sh` | Deploy patched modules into CrossOver copy |
| `create-bottle.sh` | Create and configure the game bottle |
| `launch-endfield.sh` | Launch the game (reference/unsupported direct launch) |
| `notproton-register.sh` | Register FineWine in NotProton for Steam |
| `01-capture-failure.sh` | Capture failure logs for debugging |

### 3.4 Architecture Overview

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|DirectX 11 (-force-d3d11)| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```javascript

### 3.5 Surgical Module Swap

Instead of replacing the entire CrossOver application, only **three core modules** are swapped:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### 3.6 Licensing Compliance

- All original project code is GPL-3.0-or-later.
- Wine-derived patches remain LGPL-2.1-or-later.
- Third-party binaries (CrossOver, GPTK, game) are **not** bundled.
- Built Patcher.app bundles patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0).

---

## 4. Coding Standards & Guidelines

### 4.1 Python Standards

All Python automation scripts in `.github/scripts/` and `patcher
