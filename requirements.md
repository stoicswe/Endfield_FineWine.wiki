# Requirements

**Arknights: Endfield** on Apple Silicon macOS requires a specific stack of hardware, software, and legal prerequisites. This page consolidates everything you must have before building the patched Wine, deploying it into CrossOver, and running the game. For the full setup procedure, see [installation.md](installation.md); for performance expectations, see [performance.md](performance.md).

---

## 1. Overview

The Endfield_FineWine project is a **compatibility layer** — it does **not** bundle CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself. You must supply your own licensed copies of each. The requirements below are divided into **mandatory** (the project will not work without them) and **optional** (improve experience or enable advanced features).

---

## 2. Hardware Requirements

| Requirement | Details | Notes |
|-------------|---------|-------|
| **CPU** | Apple Silicon (M‑series: M1, M2, M3, M4, Pro, Max, Ultra) | ⚠️ **Intel Macs are not supported** — the patched Wine is x86_64 and relies on Rosetta 2, which is unavailable on Intel. |
| **Cooling** | Actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) | ❌ **MacBook Air is off‑limits** — no fans lead to severe thermal throttling and unpredictable behaviour. |
| **RAM** | 16 GB minimum (playable but constrained), 24 GB+ recommended | Unified memory means the GPU shares system RAM; the game allocates 5–6 GB for VRAM. See [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md). |
| **Disk space** | ~5 GB for the build tree (source, patches, build artifacts) | Additional space for CrossOver (~2 GB), the game (~30–50 GB), and the bottle (~10 GB). |
| **Build time** | ~10 minutes on a 10‑core M4; 1.5–2.5 hours on a 3‑vCPU CI runner | Times are for the Wine build only; swapping and bottle creation add a few minutes. |

---

## 3. Software Requirements

### 3.1 Operating System

- **macOS 15 (Sequoia) or newer** — tested on macOS 26.5 and 27.0.
- Older macOS versions may lack required Rosetta 2 features or security updates.

### 3.2 Rosetta 2

The patched Wine is an **x86_64** binary; it must run under Apple’s Rosetta 2 translation layer.

```bash

# Install Rosetta 2 if not already present

softwareupdate --install-rosetta --agree-to-license
```bash

Verify installation:

```bash

# Should print "Rosetta is installed" or similar

softwareupdate --check-rosetta
```bash

### 3.3 CrossOver

- **Version 26.3** specifically — the swapped Wine modules must match the build’s Wine 11.0 ABI.
- A **licensed** copy from [CodeWeavers](https://www.codeweavers.com/crossover).
- CrossOver provides the graphics stack (D3DMetal, MoltenVK), fonts, TLS, and the bottle infrastructure.

> **Why 26.3?** The project’s patches are rebased against CrossOver 26.3’s Wine 11.0 source. Other versions may require re‑porting the patches.

### 3.4 Development Tools

| Tool | Purpose | Install |
|------|---------|---------|
| **Xcode Command Line Tools** | C compiler (clang), make, git, etc. | `xcode-select --install` |
| **Homebrew** | Package manager for macOS dependencies | [brew.sh](https://brew.sh) |
| **Bison** | Build tool (≥ 3.0; macOS ships 2.3, which is too old) | `brew install bison` |
| **mingw-w64** | Cross‑compilation of Windows PE modules | `brew install mingw-w64` |
| **Meson** | Build system for some components | `brew install meson` |
| **pkg-config** | Dependency detection | `brew install pkg-config` |
| **flex** | Lexer generator | `brew install flex` |

Additional runtime libraries (installed via Homebrew for the build):

```bash
brew install freetype gnutls molten-vk sdl2
```bash

### 3.5 The Game

- A **licensed** copy of **Arknights: Endfield**, installed via the [Gryphline launcher](https://endfield.gryphline.com).
- The game must be installed into a CrossOver bottle (see [installation.md](installation.md) §4).

---

## 4. Optional Dependencies

### 4.1 Apple Game Porting Toolkit 4 (GPTK4)

- **What it provides:** D3DMetal 4 (DirectX 12 → Metal 4), MetalFX frame generation, HDR.
- **When to use it:** Optional performance upgrade for DX12‑heavy scenes; not required for the base experience.
- **How to obtain:** Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) (requires an Apple Developer account). The project cannot redistribute it.
- **Integration:** Point `swap-into-crossover.sh` at the GPTK4 `redist/lib/external` directory, or use [CXPatcher](https://github.com/italomandara/CXPatcher) / [Procyon](https://github.com/italomandara/Procyon).

### 4.2 Debugging Tools

- **Wine debug logging** — built into CrossOver; see [installation.md → Debug logging](installation.md#debug-logging).
- **`scripts/01-capture-failure.sh`** — captures a full failure log for bug reports.

---

## 5. Legal & Ethical Requirements

| Requirement | Rationale |
|-------------|-----------|
| **Own a licensed copy of the game** | Compatibility work is in the same category as Valve’s Proton — no modified game logic, no DRM circumvention. |
| **Own a licensed copy of CrossOver** | The project patches CrossOver’s Wine; it does not redistribute it. |
| **Accept the risk of running in an unsupported configuration** | Running the game may violate the publisher’s Terms of Service; that risk is yours. See [LICENSE](LICENSE). |
| **Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple** | The project is an independent community effort. |

---

## 6. Verification Checklist

Run the following commands to confirm each requirement before starting the build.

```bash

# 1. Apple Silicon

uname -m        # must output "arm64"

# 2. macOS version

sw_vers         # ProductVersion: 15.0 or later

# 3. Rosetta 2

softwareupdate --check-rosetta

# 4. CrossOver version

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# must be "26.3"

# 5. Homebrew

which brew      # should exist

# 6. Xcode CLT

xcode-select -p # should print a path

# 7. Disk space

df -h ~         # ensure at least 10 GB free

# 8. Memory

sysctl hw.memsize   # in bytes; 16 GB = 17179869184

# 9. Active cooling (manual check)

# MacBook Pro / Mac Studio / Mac mini → OK

# MacBook Air → NOT OK

```bash

---

## 7. Quick Dependency Installation Script

Once the verification passes, install all build dependencies in one step:

```bash

# Update Homebrew

brew update

# Install all required packages

brew install bison mingw-w64 meson pkg-config flex \
    freetype gnutls molten-vk sdl2

# Ensure Xcode CLT is installed

xcode-select --install  # if not already done
```sql

> ⚠️ **Bison version trap:** macOS ships bison 2.3, which is too old. The Homebrew install above places the newer bison in `/opt/homebrew/bin`, but you must ensure it appears **before** `/usr/bin` on your `PATH`. Check with `which bison` — it must **not** be `/usr/bin/bison`.

---

## 8. Troubleshooting Requirement Issues

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `uname -m` returns `x86_64` | Running on an Intel Mac | Apple Silicon is mandatory; Intel Macs are not supported. |
| macOS version < 15 | Older OS | Upgrade to macOS 15 (Sequoia) or newer. |
| Rosetta 2 not installed | Missing translation layer | `softwareupdate --install-rosetta --agree-to-license` |
| CrossOver version ≠ 26.3 | Wrong Wine ABI | Install CrossOver 26.3 from CodeWeavers. |
| `which bison` → `/usr/bin/bison` | System bison shadows Homebrew’s | Prepend Homebrew’s bin to PATH: `export PATH="/opt/homebrew/bin:$PATH"` |
| `xcode-select -p` returns nothing | Xcode CLT missing | Run `xcode-select --install` |
| Disk space < 10 GB | Insufficient room for build + game | Free space or use an external drive. |
| MacBook Air thermal throttling | No active cooling | Switch to an actively cooled Mac. |

---

## 9. Next Steps

When all requirements are satisfied:

1. **Build the patched Wine:** `./scripts/build-wine.sh all`
2. **Deploy into CrossOver:** `./scripts/swap-into-crossover.sh`
3. **Create the game bottle:** `./scripts/create-bottle.sh`
4. **Install the game** via the CrossOver GUI (see [installation.md](installation.md) §4).
5. **Launch** with the Gryphline launcher’s “Launch with DirectX 11” option.

For the full procedure, see [installation.md](installation.md). For performance tuning, see [performance.md](performance.md). For the engineering background, see [technical.md](technical.md).
