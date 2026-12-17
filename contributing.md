# FineWine Development Documentation

FineWine enables Windows games—most notably **Arknights: Endfield**—to run on Apple Silicon Macs. The repository contains two distinct projects:

- **FineWine (standalone)** — a menu bar application with its own Wine runtime (ARM64 + FEX). No CrossOver or Rosetta 2 required. Supports many games.
- **FineWine Patcher** — patches a licensed copy of CrossOver 26.3 so Endfield and its ACE anti-cheat run on macOS. Endfield only.

This document is for **developers and contributors**. It covers environment setup, project architecture, build and release processes, testing, CI/CD, coding standards, contribution workflows, debugging, and code review.

---

## 1. Project Overview

### What FineWine Is

| Aspect | Detail |
|--------|--------|
| **Name** | FineWine |
| **Primary goal** | Run Windows games on Apple Silicon (ARM) macOS |
| **Tested games** | Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox |
| **macOS requirement** | 15 (Sequoia) or newer for Patcher; 26 or newer for standalone FineWine |
| **Hardware** | Apple Silicon (M-series). Intel is not supported. |
| **License** | Provided as-is; compatibility work only (see [Ethics & Scope](#ethics-and-scope)) |

### The Two Projects

```text
FineWine repository
├── finewine-app/          # Standalone menu bar app (Swift) + its own Wine runtime
├── patcher-app/           # FineWine Patcher GUI (Swift) for CrossOver 26.3
├── scripts/               # Build, deploy, bottle, launch, and test scripts
├── patches/               # Wine patches (x64 stage1/stage2, ARM stage1/stage2)
├── tests/                 # Test programs and test scripts
├── docs/                  # User-facing documentation
├── project-information/   # Engineering write-ups (numbered notes 00–59)
└── .github/               # CI/CD workflows and helper scripts
```text

### Architecture Summary

**FineWine (standalone)** uses:
- Wine 12 (native ARM64) with FineWine's own patches
- FEX for x64 and 32-bit Windows code translation (no Rosetta 2)
- DXMT for Direct3D 10/11 → Metal
- KosmicKrisp or MoltenVK for Vulkan → Metal
- vkd3d or vkd3d-proton for Direct3D 12 → Vulkan
- WineD3D, DXVK, or mtld3d for Direct3D 9 and older

**FineWine Patcher** uses:
- CrossOver 26.3 (licensed) as the base
- x86_64 Wine running under Rosetta 2
- Two novel Rosetta 2 signal-handling fixes (NOP skip, privileged instruction classification)
- Ported dw-proton anti-cheat patches (ntoskrnl backports, ACE-CORE support, dispatcher int3 spoof, QPC timing)
- A minimal module swap into a copy of CrossOver

---

## 2. Development Environment Setup

### Prerequisites

| Requirement | Installation Command / Notes |
|-------------|------------------------------|
| **Apple Silicon Mac** | M1/M2/M3/M4 series required |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` (Apple Silicon: `/opt/homebrew`) |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver 26.3** | Licensed install from [codeweavers.com](https://www.codeweavers.com/crossover) — required for the Patcher path |
| **Disk space** | ~5 GB for the build tree |

### Install Build Dependencies

```bash

# Xcode command line tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Build dependencies

brew install bison mingw-w64 pkgconf ccache

# Rosetta 2 (required for x86_64 Wine under Rosetta)

softwareupdate --install-rosetta --agree-to-license
```bash

> [!NOTE]
> `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on `PATH`. Verify with `which bison` — it must not resolve to `/usr/bin/bison`.

### Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### Verify the Environment

```bash

# Check architecture

uname -m          # should be arm64
sysctl -n machdep.cpu.brand_string

# Check Rosetta 2

pkgutil --pkg-info=com.apple.pkg.RosettaUpdateAuto

# Check CrossOver version (for Patcher development)

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```text

---

## 3. Project Structure and Architecture

### Top-Level Directory Layout

```python
Endfield_FineWine/
├── finewine-app/              # Standalone FineWine app (Swift, SwiftUI/AppKit)
├── patcher-app/               # FineWine Patcher app (Swift)
├── scripts/                   # Shell and Python build/deploy/test scripts
│   ├── build-wine.sh          # Build patched CrossOver Wine (deps, fetch, apply, configure, build)
│   ├── build-finewine-runtime.sh  # Build FineWine Wine runtime
│   ├── build-app.sh           # Build FineWine.app bundle
│   ├── swap-into-crossover.sh # Deploy patched modules into CrossOver copy
│   ├── create-bottle.sh       # Create CrossOver bottle for Endfield
│   ├── launch-endfield.sh     # Launch Endfield (unsupported direct path)
│   ├── 01-capture-failure.sh  # Capture failure logs for debugging
│   ├── capture-hang.sh        # Capture hang snapshots
│   ├── test-finewine-runtime.sh # Run the runtime test suite
│   └── lib/                   # Shared script libraries
├── patches/                   #
