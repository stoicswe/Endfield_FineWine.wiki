# Requirements

Welcome to the requirements documentation for **Endfield_FineWine** — the custom-patched CrossOver Wine that lets you run **Arknights: Endfield** on Apple Silicon Macs. This page covers everything you’ll need: hardware, operating system, software dependencies, and the tools required to build from source. Use the checklist at the bottom to verify your setup before you begin.

---

## 1. Hardware Requirements

| Requirement | Details |
|-------------|---------|
| **Mac** | **Apple Silicon (M‑series)** — M1, M2, M3, M4, M4 Pro, M4 Max, etc. **Intel Macs are not supported.** |
| **Architecture** | The patched Wine is built as an **x86_64** binary and runs under **Rosetta 2**. A native arm64 build is not provided. |
| **RAM** | **8 GB minimum**, **16 GB recommended** (24 GB+ for comfortable play). The game’s GPU allocations share unified memory, so memory pressure is the primary limit. |
| **Storage** | **~5 GB** free for the build tree, plus space for CrossOver, the game, and the bottle. |
| **Cooling** | **Active cooling required** — MacBook Pro, Mac Studio, or Mac mini. MacBook Air models will thermal‑throttle severely and are **not recommended**. |

> **Why Apple Silicon?** The project relies on Rosetta 2 to translate x86_64 Wine into arm64, and on Apple’s D3DMetal graphics layer. Intel Macs lack both and are unsupported.

---

## 2. Operating System

| Requirement | Details |
|-------------|---------|
| **macOS** | **15 (Sequoia) or newer**. Tested on **macOS 27.0** and **macOS 26.5**. |
| **Rosetta 2** | **Required** — even though you have an Apple Silicon Mac, Rosetta 2 must be installed to run the x86_64 Wine. Install it with: |
|             | ```bash |
|             | softwareupdate --install-rosetta --agree-to-license |
|             | ``` |

> **Note:** If Rosetta 2 is missing, the build scripts and the patched Wine will not run.

---

## 3. Software Requirements

### 3.1 CrossOver (Commercial)

| Requirement | Details |
|-------------|---------|
| **Version** | **CrossOver 26.3** specifically — the swapped modules must match the build’s Wine 11.0 ABI. |
| **License** | A **licensed** copy of CrossOver from [CodeWeavers](https://www.codeweavers.com/crossover). The project does not redistribute CrossOver. |
| **Installation** | Install CrossOver 26.3 in `/Applications/CrossOver.app`. The swap scripts create a patched copy (`CrossOver_Endfield_Patch.app`) from this original. |

> **Why 26.3?** The build is tied to the Wine ABI of that release. Other versions will cause module‑swap failures.

### 3.2 The Game

| Requirement | Details |
|-------------|---------|
| **Game** | A licensed copy of **Arknights: Endfield**, installed via the [Gryphline launcher](https://endfield.gryphline.com). |
| **Scope** | This is compatibility work — the same category as Valve’s Proton. No game logic is modified, no DRM is circumvented. You must own the game. |

### 3.3 Apple Game Porting Toolkit (Optional)

| Requirement | Details |
|-------------|---------|
| **GPTK4** | Optional upgrade for macOS 27+. Provides D3DMetal 4 (DirectX 12 → Metal 4). Not required — CrossOver 26.3 already bundles D3DMetal 3.0, which renders the game correctly. |
| **Download** | From [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/) (evaluation‑only). The project cannot redistribute it. |

---

## 4. Building from Source — Development Dependencies

If you plan to build the patched Wine yourself (rather than using the pre‑built patcher app), you’ll need the following tools. The build script `./scripts/build-wine.sh` handles most of these automatically.

### 4.1 Command‑Line Tools

| Tool | Purpose | How to Install |
|------|---------|----------------|
| **Xcode Command Line Tools** | C/C++ compiler, `make`, `git`, etc. | `xcode-select --install` |
| **Homebrew** | Package manager for macOS | Follow [brew.sh](https://brew.sh) |
| **Bison** | Parser generator (≥ 3.0) | `brew install bison` — **must be ahead of the system bison (2.3) on PATH** |
| **Flex** | Lexical analyser | `brew install flex` |
| **pkg‑config** | Library detection | `brew install pkg-config` |
| **meson** | Build system (for some deps) | `brew install meson` |
| **mingw‑w64** | Cross‑compiler for Windows PE modules | `brew install mingw-w64` |

### 4.2 Runtime Libraries

```bash

# Core libraries needed by the build

brew install freetype gnutls molten-vk sdl2

# Additional libraries pulled in by the build script

brew install gphoto2 gst-plugins-base krb5 sane-backends
```html

> **Note:** The build is intentionally minimal — it does **not** bundle fonts, TLS, or graphics libraries. Those come from CrossOver itself when you swap the patched modules.

### 4.3 Disk Space & Build Time

| Resource | Estimate |
|----------|----------|
| **Build tree** | **~5 GB** |
| **Build time** | **~10 minutes** on a 10‑core M4; **1.5–2.5 hours** on a 3‑vCPU CI runner |

---

## 5. Prerequisites Checklist

Before you begin, verify each item below. Everything must be in place for the build and swap to succeed.

### 5.1 Hardware & OS

- [ ] Mac with Apple Silicon (M‑series)
- [ ] macOS 15 (Sequoia) or newer
- [ ] Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- [ ] At least 8 GB RAM (16 GB+ recommended)
- [ ] At least 5 GB free disk space
- [ ] Active cooling (MacBook Pro / Mac Studio / Mac mini)

### 5.2 Software

- [ ] CrossOver 26.3 installed in `/Applications/CrossOver.app`
- [ ] Licensed Arknights: Endfield downloaded via Gryphline launcher
- [ ] (Optional) GPTK4 downloaded for macOS 27+

### 5.3 Development Tools (for source build)

- [ ] Xcode Command Line Tools installed
- [ ] Homebrew installed
- [ ] `bison` ≥ 3.0 (not the system version)
- [ ] `flex`, `pkg-config`, `meson`, `mingw-w64` installed
- [ ] `freetype`, `gnutls`, `molten-vk`, `sdl2` installed

### 5.4 Quick Verification Commands

Run these in Terminal to check your setup:

```bash

# 1. Confirm Apple Silicon

uname -m

# Expected: arm64

# 2. Check macOS version

sw_vers | grep Version

# 3. Verify Rosetta 2

/usr/bin/arch -x86_64 /bin/echo "Rosetta 2 works"

# Should print "Rosetta 2 works"

# 4. Check CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Should be 26.3

# 5. Check that the system bison is not being used

which bison

# Should NOT be /usr/bin/bison (which is 2.3)

bison --version | head -1

# Should be >= 3.0

# 6. Verify Homebrew is on Apple Silicon

brew --prefix

# Should be /opt/homebrew

```bash

---

## 6. Step‑by‑Step Setup Instructions

### 6.1 Install Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 6.2 Install Homebrew (if missing)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

### 6.3 Install Development Tools

```bash

# Xcode CLT

xcode-select --install

# Core build dependencies

brew install bison flex pkg-config meson mingw-w64
brew install freetype gnutls molten-vk sdl2
```python

> **Important:** Ensure the Homebrew `bison` (≥ 3.0) appears **before** the system bison on your `PATH`. If `which bison` returns `/usr/bin/bison`, restart your Terminal or run `export PATH="/opt/homebrew/bin:$PATH"`.

### 6.4 Install CrossOver 26.3

Download CrossOver 26.3 from [CodeWeavers](https://www.codeweavers.com/crossover) and install it in `/Applications/`.

### 6.5 Acquire the Game

Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com) and install Arknights: Endfield through CrossOver. Detailed bottle setup instructions are in [installation.md](installation.md).

---

## 7. Troubleshooting Common Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| **“CrossOver.app is version X, expected 26.3”** | Wrong CrossOver version | Install CrossOver 26.3 specifically |
| **“bison version too old” during build** | System bison (2.3) on PATH | `brew install bison` and ensure `/opt/homebrew/bin` is first in PATH |
| **“cx‑llvm not found”** | Homebrew `gcenx/wine/cx‑llvm` bottle unavailable | Compile the bundled LLVM/Clang from the CrossOver source tarball, or use the pre‑built patcher app |
| **Build fails with “missing distversion.h”** | Missing generated header | Create `wine/include/distversion.h` manually (see [04-building-crossover-wine.md](04-building-crossover-wine.md)) |
| **Patched app “damaged and can’t be opened”** | Broken code signature | Re‑seal with `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **MacBook Air thermal throttling** | No active cooling | Use a MacBook Pro, Mac Studio, or Mac mini instead |
| **Insufficient memory / swap pressure** | Too many background apps | Quit browsers, chat apps, and other heavy programs before launching |

> For a full list of failures and fixes, see [troubleshooting.md](troubleshooting.md).

---

## 8. Related Documentation

| Document | Description |
|----------|-------------|
| [installation.md](installation.md) | Full step‑by‑step guide: build, swap, bottle creation, launching |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4 upgrade, and performance tuning |
| [troubleshooting.md](troubleshooting.md) | Common failures and their solutions |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory‑constrained Mac measurements and settings |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Deep dive into building CrossOver’s Wine from source |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Swapping modules into CrossOver and code‑signing |
| [README.md](../README.md) | Project overview and quick start |

---

## 9. License & Compliance

- **Scripts and documentation:** [MIT](LICENSE)
- **Patches (modifications to Wine):** [LGPL‑2.1‑or‑later](LICENSE) (Wine’s license)
- **dw‑proton patches:** retain upstream authors’ rights — see [patches/README.md](patches/README.md)
- **Built artifacts (e.g., FineWine Patcher.app):** bundle patched Wine modules (LGPL) and MoltenVK (Apache‑2.0) — see [patcher-app/README.md](patcher-app/README.md)

> **Remember:** You must own licensed copies of **CrossOver**, **Apple’s GPTK** (if used), and **Arknights: Endfield**. This project does not redistribute any of those.

---

**Ready?** Move on to [installation.md](installation.md) to build the patched Wine, deploy it into CrossOver, and launch the game.
