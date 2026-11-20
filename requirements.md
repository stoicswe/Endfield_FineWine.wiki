# Requirements

System requirements and prerequisites for running **Arknights: Endfield** on Apple Silicon macOS with FineWine.

---

## Overview

FineWine runs **Arknights: Endfield** and other Windows games on an Apple Silicon Mac through a patched CrossOver Wine environment. This page covers everything you need before you begin.

There are two ways to use FineWine:

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **What it is** | Its own app and Wine runtime | Patches for a CrossOver you own |
| **Needs CrossOver** | No | Yes, 26.3 (or the ARM preview), licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes for the x64 variant |
| **macOS** | 26 or newer | 15 or newer |

---

## System Requirements

### Hardware

| Requirement | Details |
|---|---|
| **CPU** | Apple Silicon (M-series: M1, M2, M3, M4, M5, Pro, Max, Ultra). Intel Macs are **not supported**. |
| **RAM** | **16 GB minimum**, 24 GB+ recommended for best experience |
| **Storage** | At least **5 GB** free for the build tree (if building from source) |

> **⚠️ MacBook Air is not recommended.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling into heavy stuttering, freezes, and stalls very quickly. An **actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) is required.

> **Performance note:** On a base M1–M4 with 16 GB, expect about 45–60 FPS on Medium/Low settings. On an M4 Pro with 24 GB, expect ~120 FPS on Max settings with DXMT + `-force-d3d11`.

### macOS Version

| Variant | Minimum macOS | Tested On |
|---|---|---|
| **FineWine Patcher** | macOS 15 (Sequoia) or newer | macOS 26.5, macOS 27.0 |
| **FineWine (standalone)** | macOS 26 or newer | macOS 27.2 |

---

## Required Software

### 1. CrossOver (for FineWine Patcher)

If using the **FineWine Patcher** route, you need:

- **CrossOver 26.3** specifically — the swapped modules must match the build's Wine 11.0 ABI
- A **licensed** CrossOver install from [CodeWeavers](https://www.codeweavers.com/crossover)
- CrossOver 26.2 also works but 26.3 is the recommended version

> The FineWine standalone app does **not** require CrossOver — it has its own Wine runtime.

### 2. Rosetta 2 (for FineWine Patcher)

The patched Wine is x86_64 and runs under Rosetta 2 on Apple Silicon:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

> The FineWine standalone app does **not** require Rosetta 2 — x64 code runs through FEX.

### 3. The Game

- A **licensed** copy of **Arknights: Endfield**, installed via the Gryphline launcher
- The game is downloaded and managed through the [Gryphline launcher](https://endfield.gryphline.com)

---

## Development Tools (if building from source)

If you plan to build the patched Wine yourself rather than using a pre-built release, you'll need:

### Command Line Tools

```bash
xcode-select --install
```bash

### Homebrew

Install [Homebrew](https://brew.sh) for Apple Silicon (installed at `/opt/homebrew`):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### Required Homebrew Packages

```bash

# Build tools

brew install bison mingw-w64 meson pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2
```python

> **⚠️ Important:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old." Verify with `which bison` (must NOT be `/usr/bin/bison`).

---

## Optional but Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 provides D3DMetal 4 for best performance (120 FPS, ~50% less RAM). It is **evaluation-only software** — you must download it yourself from [Apple's developer site](https://developer.apple.com/games/game-porting-toolkit/). This repository cannot bundle or redistribute it.

> **Note:** GPTK4 is not a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path.

### CrossOver ARM Preview (experimental)

For running without Rosetta 2, you can use the [CrossOver ARM Preview](https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview) (build 27.0.0.41303+). This requires macOS 26.5+.

---

## Disk Space & Time

| Item | Approximate Size |
|---|---|
| Build tree | ~5 GB |
| Build time | ~20–60 minutes |
| CrossOver app (existing) | ~1.5 GB |
| Game installation | ~50 GB (varies) |

---

## Quick Checklist

Before you begin, verify you have:

- [ ] Apple Silicon Mac (M1 or newer)
- [ ] macOS 15+ (Patcher) or macOS 26+ (standalone)
- [ ] 16 GB+ RAM (24 GB+ recommended)
- [ ] Actively cooled Mac (not MacBook Air)
- [ ] Licensed CrossOver 26.3 (Patcher route only)
- [ ] Rosetta 2 installed (Patcher route only)
- [ ] Licensed Arknights: Endfield
- [ ] Xcode CLT installed (if building from source)
- [ ] Homebrew installed (if building from source)
- [ ] ~5 GB free disk space (build tree)
- [ ] Optional: GPTK4 downloaded for best performance

---

## Next Steps

Once you've confirmed your requirements are met:

- **FineWine Patcher route:** See [installation.md](installation.md) for building, deploying, and setup
- **FineWine standalone route:** See [finewine-app/README.md](finewine-app/README.md)
- **Performance expectations:** See [performance.md](performance.md)
- **Troubleshooting:** See [troubleshooting.md](troubleshooting.md)
