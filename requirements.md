# Requirements — Getting Started

> **Page:** Getting Started → Requirements  
> **Project:** Endfield_FineWine  
> **Status:** ✅ Current (verified against CrossOver 26.3 / Wine 11.0 / macOS 27.0)  
> **Audience:** macOS users preparing to build and run Arknights: Endfield through a custom-patched CrossOver Wine.

---

## 1. Overview

Endfield_FineWine is a set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them. It allows **Arknights: Endfield** to run on Apple Silicon Macs by fixing Rosetta 2 signal-handling bugs and porting the Linux dw-proton anti-cheat patches.

This page lists **everything you need before you begin** — hardware, software, licenses, disk space, and time. If any requirement is missing, the build or swap steps will fail with cryptic errors, so verify each item before proceeding.

> **What this project provides:** patches, scripts, and documentation only.  
> **What you must supply:** a licensed copy of CrossOver, Apple's Game Porting Toolkit (optional), and Arknights: Endfield itself.

---

## 2. Requirements at a Glance

| Category | Requirement | Notes |
|----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | Must match the Wine 11.0 ABI of the patched build |
| **Xcode CLT** | `xcode-select --install` | Provides clang, git, make, etc. |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon prefix at `/opt/homebrew` |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10 min – 2.5 h | Depends on CPU core count |
| **The game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher into a CrossOver bottle |
| **GPTK4** | Optional, recommended | Apple's Game Porting Toolkit 4 for best performance |

---

## 3. Hardware Requirements

### Supported Macs

| Chip | Cooling | Status | Expected Experience |
|------|---------|--------|---------------------|
| M4 Pro / M4 Max | Active (fan) | ✅ Recommended | ~120 FPS Max settings (DXMT + `-force-d3d11`) |
| M3 Pro / M3 Max | Active (fan) | ✅ Supported | High FPS, similar to M4 Pro |
| Base M1 / M2 / M3 / M4 | Active (fan) | ⚠️ Supported | ~45–60 FPS Medium/Low settings |
| **MacBook Air (any chip)** | **None (fanless)** | ❌ **Off-limits** | Severe thermal throttling, freezes, stalls |

### Why MacBook Air is excluded

Rosetta 2 x86_64 JIT translation keeps at least one CPU core at ~100% during gameplay. Without active cooling, the chip rapidly hits ~90 °C and thermal-throttles into heavy stuttering. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

### Memory

- **24 GB+ unified memory:** Comfortable headroom for the game (5–6 GB GPU allocations) plus macOS and background apps.
- **16 GB unified memory:** Playable at Low/Medium settings, but memory is the limit — quit browsers, Discord, and other heavy apps before launching. See [14-performance-on-16gb-macs.md](../docs/performance.md) for measured settings.

---

## 4. Software Requirements

### macOS

- **macOS 15 (Sequoia) or newer.**
- Tested on macOS 26.5 and 27.0.
- Older macOS versions may lack Rosetta 2 improvements (AVX/AVX2 support) required by the patched Wine.

### Rosetta 2

Rosetta 2 is mandatory because the patched Wine is an **x86_64 build translated to ARM64** at runtime.

```bash

# Install Rosetta 2 (requires administrator privileges and license agreement)

softwareupdate --install-rosetta --agree-to-license

# Verify installation

pgrep oahd  # should return a PID if the Rosetta daemon is running
```bash

### CrossOver 26.3

- **Version 26.3 specifically.** The swapped Wine modules must match CrossOver's Wine 11.0 ABI. Other versions (26.2, 27, etc.) will not work with this patch set.
- Must be **licensed** and installed from [codeweavers.com](https://www.codeweavers.com/crossover).
- Do **not** use the Mac App Store version unless you can confirm it is exactly 26.3.

### Xcode Command Line Tools

```bash
xcode-select --install
```bash

Provides `clang`, `git`, `make`, `flex`, `bison` (system bison is too old — see Homebrew below), and headers needed by the build scripts.

### Homebrew

Install [Homebrew](https://brew.sh) if you don't already have it:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

On Apple Silicon, Homebrew installs to `/opt/homebrew`. Add it to your shell profile if needed:

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
```python

### Homebrew packages required by the build

```bash
brew install bison mingw-w64 meson pkg-config
```python

> **Important:** macOS ships `bison 2.3`, but the build requires **bison ≥ 3.0**. Ensure Homebrew's `bison` comes first on your `PATH`:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> ```

---

## 5. Disk Space and Time

| Item | Requirement |
|------|-------------|
| Build tree | ~5 GB |
| CrossOver app copy | ~2–3 GB (staging copy during swap) |
| Game bottle | Variable (game download size) |
| Build time | ~10 min on a 10-core M4 Pro; 1.5–2.5 h cold on a 3-vCPU CI runner |

---

## 6. The Game

You must own a licensed copy of **Arknights: Endfield**.

- Download the Windows **Gryphline launcher** from [endfield.gryphline.com](https://endfield.gryphline.com).
- Install it into a CrossOver bottle named `Arknights Endfield` (Windows 11, 64-bit).
- Log in and let the launcher download the game files.

The project does **not** contain or redistribute the game.

---

## 7. Optional but Recommended: GPTK4

Apple's **Game Porting Toolkit 4 (GPTK4)** upgrades CrossOver's bundled D3DMetal 3.0 to D3DMetal 4, improving DirectX 12 → Metal translation and MetalFX frame generation.

- **Not required** for DXMT (`-force-d3d11`) — DXMT has its own D3D11→Metal path.
- **macOS 27-era software** — treat as an optional, advanced upgrade.
- **Never bundled or redistributed** by this project — you must download the "Evaluation environment for Windows games" DMG from Apple yourself.

See [graphics-performance.md](../docs/graphics-performance.md#installing-gptk4-optional) for installation steps.

---

## 8. What Is NOT Required / NOT Supported

| Item | Status | Reason |
|------|--------|--------|
| Intel Macs | ❌ Not supported | Rosetta 2 translates x86_64 → ARM64; no Intel path |
| `cx-llvm` / `win32on64` | ❌ Not needed | Endfield is 64-bit only; standard toolchain suffices |
| CrossOver source code | ❌ Not needed | You swap prebuilt modules into your installed CrossOver |
| Wine source in the repo | ❌ Not included | Patches only; you fetch CrossOver's Wine source during build |
| The game | ❌ Not included | You bring your own licensed copy |
| GPTK4 | ⚠️ Optional | Recommended but not required for DXMT |

---

## 9. Pre-Installation Checklist

Complete these steps **before** running the build scripts:

- [ ] You are on an Apple Silicon Mac with active cooling (not a MacBook Air).
- [ ] macOS 15 or newer is installed.
- [ ] Rosetta 2 is installed (`softwareupdate --install-rosetta --agree-to-license`).
- [ ] CrossOver 26.3 is installed and licensed at `/Applications/CrossOver.app`.
- [ ] Xcode Command Line Tools are installed (`xcode-select --install`).
- [ ] Homebrew is installed and `/opt/homebrew/bin` is on your `PATH`.
- [ ] Homebrew packages `bison`, `mingw-w64`, `meson`, `pkg-config` are installed.
- [ ] You have ~5 GB of free disk space.
- [ ] You have a licensed copy of Arknights: Endfield and the Gryphline launcher installer.
- [ ] (Optional) You have downloaded Apple's GPTK4 DMG from developer.apple.com.

---

## 10. Step-by-Step Preparation

### Step 1: Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### Step 2: Install Xcode Command Line Tools

```bash
xcode-select --install
```bash

### Step 3: Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```bash

### Step 4: Install build dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```bash

Verify `bison` is the Homebrew version:

```bash
which bison

# Expected: /opt/homebrew/bin/bison (NOT /usr/bin/bison)

bison --version

# Expected: bison (GNU Bison) 3.x

```bash

### Step 5: Confirm CrossOver version

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should report Wine 11.0 (CrossOver 26.3)

```bash

---

## 11. Verification Commands

Run these to confirm your environment is ready:

```bash

# 1. Apple Silicon

uname -m

# Expected: arm64

# 2. macOS version

sw_vers

# Expected: ProductVersion: 26.x or 27.x

# 3. Rosetta 2

pgrep oahd

# Should return a process ID

# 4. CrossOver 26.3

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# 5. Homebrew

brew --version

# 6. Build tools

which clang git make bison meson pkg-config

# All should resolve to /opt/homebrew/bin/... or /usr/bin/...

```bash

---

## 12. Troubleshooting Requirement Issues

| Problem | Cause | Fix |
|---------|-------|-----|
| `bison: command not found` or `bison version too old` | System bison 2.3 is being used | Ensure `/opt/homebrew/bin` is before `/usr/bin` on PATH; run `brew install bison` |
| `xcode-select: error: command line tools are already installed` | Already installed | Ignore; proceed |
| `softwareupdate: command not found` | Not on macOS | This project is macOS-only |
| CrossOver version is not 26.3 | Wrong CrossOver installed | Download CrossOver 26.3 from CodeWeavers |
| `Permission denied` during build | Missing admin rights | Run scripts with a user that owns `~/` and `/opt/homebrew`; no `sudo` needed for the build itself |
| Build fails with `clang: command not found` | Xcode CLT missing | Run `xcode-select --install` |

### "CrossOver.app is version X, expected 26.3"

The swap script checks the Wine ABI. If you have CrossOver 26.2 or 27 installed, the patched modules will not load correctly.

**Fix:** Uninstall your current CrossOver and install exactly **26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).

### Rosetta 2 not installed

The patched Wine is x86_64 and will not launch without Rosetta 2.

**Fix:** Run `softwareupdate --install-rosetta --agree-to-license` and reboot if necessary.

---

## 13. Related Documentation

| Document | Relevance |
|----------|-----------|
| [installation.md](../docs/installation.md) | Full build, swap, bottle, and launch instructions |
| [quick-start](../README.md#quick-start) | High-level overview of the patcher and manual flow |
| [graphics-performance.md](../docs/graphics-performance.md) | Backend selection and optional GPTK4 installation |
| [performance.md](../docs/performance.md) | Hardware specs, FPS targets, and thermal behavior |
| [troubleshooting.md](../docs/troubleshooting.md) | Common failures after requirements are met |
| [technical.md](../docs/technical.md) | Deep dive into the patch architecture |
| [scripts/README.md](../scripts/README.md) | Every script used in the build/deploy pipeline |

---

## 14. Next Steps

Once all requirements above are satisfied, proceed to the [installation guide](../docs/installation.md) to:

1. Build the patched Wine (`./scripts/build-wine.sh all`)
2. Deploy it into a copy of CrossOver (`./scripts/swap-into-crossover.sh`)
3. Create the game bottle (`./scripts/create-bottle.sh`)
4. Install and launch Arknights: Endfield

---

> **License note:** Scripts and documentation are [MIT](LICENSE). Patches are modifications to Wine and are **LGPL-2.1-or-later**. This repository does not include CrossOver, Wine, Apple's GPTK, or the game — you bring your own licensed copies of each.
