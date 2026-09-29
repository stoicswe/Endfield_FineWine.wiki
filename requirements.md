# Endfield_FineWine — Getting Started: Requirements

## 📋 System & Software Requirements

This page outlines all requirements needed to build and run **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver Wine. Review each section carefully before proceeding.

---

## 🖥️ Hardware Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **Mac Chip** | Apple Silicon (M-series) | M4 Pro / M4 Max (12-core+ CPU, 24 GB+ RAM) |
| **macOS Version** | 15 (Sequoia) or newer | 27.0 (fully tested) / 26.5 (M3 tested) |
| **Memory** | 16 GB unified memory | 24 GB+ unified memory |
| **Storage** | ~5 GB for build tree | ~5 GB SSD space (build artifacts + bottle) |

⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta 2 translation generates ~90 °C thermals and full CPU utilization.

> **Performance tiers** (from [performance.md](performance.md)):
> - **M4 Pro / M3 Pro / M4 Max (24 GB+)**: ~60 FPS on Medium at 100% render scale
> - **Base M1 / M2 / M3 / M4 (16 GB)**: 30–45 FPS on Low/Very Low settings
> - **MacBook Air**: Not supported

---

## 💻 Software Requirements

### Operating System

- **macOS 15 (Sequoia) or newer** — tested on 27.0 and 26.5
- Rosetta 2 must be installed (see below)

### CrossOver

- **Version 26.3 specifically** — the patched modules must match the build's Wine 11.0 ABI
- Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover)
- **Note**: CrossOver 27.x retires `win32on64`/32-bit bottles and Intel Mac support; pin to 26.3 for compatibility

### Rosetta 2

Required for running the x86_64 Wine build on Apple Silicon.

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify installation

sysctl -n sysctl.proc_translated

# Output should be "1" if Rosetta 2 is active

```bash

### Build Dependencies (Homebrew)

Install these before building the patched Wine:

```bash

# Core toolchain

brew install bison flex mingw-w64 pkg-config git make

# Graphics and audio libraries

brew install freetype gnutls sdl2

# Optional but recommended

brew install molten-vk  # Patched MoltenVK for Vulkan support
```bash

> **Critical**: Homebrew's `bison` must be ≥ 3.0. Verify with `which bison` — it must NOT be `/usr/bin/bison` (which is v2.3). If needed, force the Homebrew version:
> ```bash
> echo 'export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"' > ~/.zprofile
> ```

### The Game

- A **licensed copy of Arknights: Endfield**
- Installed via the **Gryphline launcher** into a CrossOver bottle
- Download from [endfield.gryphline.com](https://endfield.gryphline.com)

---

## 📦 Disk & Time Estimates

| Resource | Size | Time |
|----------|------|------|
| **Build tree** | ~5 GB | ~20–60 min (10-core M4) |
| **CrossOver app** | ~1–2 GB (licensed) | — |
| **Bottle (game install)** | ~10–20 GB (game files) | — |
| **Total disk space** | ~15–25 GB recommended | — |

> **Build timing**: On a 10-core M4, the full `./scripts/build-wine.sh all` takes ~20–60 minutes. On fewer cores (3-vCPU CI runner), cold builds take 1.5–2.5 hours.

---

## 🛠️ Optional Components

### Apple Game Porting Toolkit 4 (GPTK4)

- **Purpose**: Upgrades bundled D3DMetal 3.0 → D3DMetal 4 (Metal 4, MetalFX frame-generation, HDR)
- **Optional**: CrossOver 26.3 ships D3DMetal 3.0 by default; GPTK4 is an advanced upgrade
- **Requirements**: macOS 27 (beta); Apple ID for download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
- **Installation**: See [graphics-performance.md](graphics-performance.md#installing-gptk4-optional) for scripted/manual steps

> **Note**: GPTK4 is evaluation-only software — you must download and accept Apple's license terms. This repo cannot bundle or redistribute it.

---

## 🔍 Verification Checklist

Before starting the build, verify each requirement:

```bash

# 1. Check macOS version

sw_vers -productVersion

# Should be 15.x (Sequoia) or newer

# 2. Verify Rosetta 2 is active

sysctl -n sysctl.proc_translated

# Expected: 1

# 3. Check CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: 26.3.x

# 4. Verify Homebrew dependencies

which bison      # Must not be /usr/bin/bison
which mingw-w64  # Should exist
which pkg-config # Should exist

# 5. Confirm game is licensed

# Have a valid Arknights: Endfield account and launcher download

```yaml

---

## 📚 Related Documentation

| Document | Section | Purpose |
|----------|---------|---------|
| [installation.md](installation.md) | Full requirements, building, deployment, launch | Complete step-by-step guide |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, configure flags | Build-specific details |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Module swap, code-signing, SIP | Deployment instructions |
| [graphics-performance.md](graphics-performance.md) | Backend selection, GPTK4 upgrade | Graphics configuration |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes | Problem resolution |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Mac behavior | Performance tuning |

---

## ⚠️ Important Notes

### CrossOver Version Locking

The entire build and deployment pipeline is tested against **CrossOver 26.3**. Using a different version (e.g., 26.2, 27.0) may require re-patching modules or adjusting scripts. Always match the CrossOver version installed on your system to the requirements.

### Rosetta 2 Dependency

The DIY FOSS build produces **x86_64 Wine binaries that run under Rosetta 2** — it is **not** a native arm64 Wine. This is intentional: the dw-proton int3 hack is `#ifdef __x86_64__`, and this build path is exactly where it compiles.

### GPTK4 Integration

GPTK4 is **optional** but recommended for best performance. If you do not have GPTK4 installed, the build will use CrossOver's bundled D3DMetal 3.0, which still provides full functionality for Endfield.

### License Compliance

- This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game
- You must bring your own licensed copies of each
- Running the game in an unsupported configuration may violate its Terms of Service — risk is yours

---

## 🆘 Need Help?

If you're unsure whether your system meets these requirements:

1. **Run the verification checklist** above
2. **Check the troubleshooting guide** in [troubleshooting.md](troubleshooting.md)
3. **Open an issue** on the project repository with:
  - Your macOS version and chip model
  - CrossOver version
  - Output of `sw_vers` and `sysctl -n machdep.cpu.brand_string`
  - Steps you've already taken

> **First-time users**: Start with the [Quick Start](README.md#quick-start) section, then return to these requirements before building.

---

*Document generated from Endfield_FineWine wiki source. Last updated: 2026-09-23. For the latest version, see the project [wiki](https://github.com/stoicswe/Endfield_FineWine/wiki).*
