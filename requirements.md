# Requirements

Before building or running **Arknights: Endfield** on Apple Silicon macOS, ensure your system meets the following requirements. This page covers hardware, software, and dependencies needed for the manual build path. If you prefer the easiest route, see the [Quick Start](../README.md#quick-start) for the pre-built Patcher.app option.

## Overview

Endfield_FineWine runs Arknights: Endfield through a custom-patched CrossOver Wine on Apple Silicon. The project requires a specific toolchain to build the patched Wine modules and a licensed copy of CrossOver to deploy them.

> **Note:** This project does **not** distribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must provide your own licensed copies.

## Hardware requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **Memory** | 16 GB minimum recommended (8 GB may work but is tight; see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)) |
| **Disk** | ~5 GB free for the build tree and dependencies |

## Software requirements

### macOS version

- **macOS 15 (Sequoia) or newer** required
- Tested on macOS 27.0 and 26.5
- Earlier versions are unsupported

### CrossOver

- **Version 26.2** specifically (the swapped modules must match the build's Wine 11.0 ABI)
- Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)
- Later versions (27+) may work but are not officially supported yet

### Rosetta 2

Required for running x86_64 Wine binaries under Apple Silicon:

```bash
softwareupdate --install-rosetta --agree-to-license
```

### Developer tools

- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew** (Apple Silicon, `/opt/homebrew`): [brew.sh](https://brew.sh)

## Dependencies

Install the following via Homebrew before building:

| Tool | Purpose | Install command |
|------|---------|-----------------|
| `bison` (≥3.0) | Parser generator | `brew install bison` |
| `mingw-w64` | Windows cross-compiler | `brew install mingw-w64` |
| `meson` | Build system | `brew install meson` |
| `pkg-config` | Library dependency tracking | `brew install pkgconfig` |
| `flex` | Lexer generator | `brew install flex` |
| `freetype` | Font rendering | `brew install freetype` |
| `gnutls` | TLS library | `brew install gnutls` |
| `molten-vk` | Vulkan → Metal translation | `brew install molten-vk` |
| `sdl2` | Input/audio abstraction | `brew install sdl2` |

> **⚠️ Critical:** Homebrew's `bison` must be **version ≥3.0** and **ahead of macOS's system bison (2.3)** on your PATH, or the Wine configure step will fail with "Your bison version is too old." Verify with `which bison` — it must **not** be `/usr/bin/bison`.

## Build resources

| Resource | Estimate |
|----------|----------|
| **Disk space** | ~5 GB (build tree + dependencies) |
| **Build time** | ~10–60 minutes on a 10-core M4; 1.5–2.5 hours on a 3-vCPU CI runner |
| **CPU** | Apple Silicon M-series (M1/M2/M3/M4/M4 Pro/Max tested) |

## What's next

Once requirements are met:

1. **Build the patched Wine** → [Installation guide](installation.md#1-build-the-patched-wine)
2. **Deploy into CrossOver** → [Swapping guide](installation.md#2-deploy-into-crossover--scripted-recommended)
3. **Create the bottle & install game** → [Installation guide](installation.md#4-create-the-bottle-and-install-the-game)

## Troubleshooting

- **"CrossOver.app is version X, expected 26.2"** — The swap requires matching Wine ABI. Install CrossOver 26.2.
- **`bison` version too old** — Ensure `brew install bison` puts the Homebrew version first in PATH: `export PATH="/opt/homebrew/bin:$PATH"`.
- **Rosetta not installed** — The build runs under `arch -x86_64`; without Rosetta, the x86_64 Wine cannot be built or executed.
- **Disk space** — The build tree is ~5 GB. Ensure adequate free space before running `build-wine.sh`.

For other failures, see [Troubleshooting](troubleshooting.md).