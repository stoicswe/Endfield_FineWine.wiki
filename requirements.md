# Requirements

Welcome to the requirements documentation for **Endfield_FineWine** — the project that lets you run **Arknights: Endfield** on an Apple Silicon Mac through a custom-patched CrossOver Wine.

This page covers everything you need before you begin: hardware, operating system, required software, disk space, time commitments, and the legal/ethical prerequisites. For a step-by-step walkthrough after you've met these requirements, see [installation.md](installation.md).

---

## Table of Contents

1. [Hardware Requirements](#hardware-requirements)
2. [Operating System](#operating-system)
3. [Software Dependencies](#software-dependencies)
4. [Disk Space & Build Time](#disk-space--build-time)
5. [Required Purchases & Licenses](#required-purchases--licenses)
6. [Optional but Recommended](#optional-but-recommended)
7. [Verification Checklist](#verification-checklist)
8. [Unsupported Configurations](#unsupported-configurations)

---

## Hardware Requirements

### Apple Silicon (M-series) — Required

| Requirement | Details |
|---|---|
| **Chip** | Apple Silicon: M1, M2, M3, M4, or any M-series variant |
| **Intel Macs** | ❌ **Not supported** — the patched Wine is an x86_64 build that requires Rosetta 2, which is unavailable on Intel hardware |

> **Why Apple Silicon only:** The patches target Rosetta 2's x86_64→ARM64 translation layer. Intel Macs lack this entirely and cannot run the patched binaries.

### Recommended Specifications

| Component | Minimum | Recommended | Notes |
|---|---|---|---|
| **RAM** | 16 GB unified memory | 24 GB+ | The game uses 8–12 GB alone; unified memory means GPU allocations share the same pool |
| **Storage** | 5 GB free (build tree) + ~15 GB (game install) | SSD with 20+ GB free | An SSD is strongly recommended for shader compilation and asset streaming |
| **Cooling** | Active cooling (fan(s)) required | MacBook Pro / Mac Studio / Mac mini | See [MacBook Air — OFF LIMITS](#macbook-air--off-limits) below |

> **Performance note:** On a base M4 with 16 GB, the game is playable at Low/Medium settings but memory-constrained. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements and tuning advice.

### ⚠️ MacBook Air — OFF LIMITS

**MacBook Airs are not supported.** They lack active cooling fans. Sustained CPU translation under Rosetta 2 generates intense, continuous heat that causes severe thermal throttling — resulting in heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

---

## Operating System

| Requirement | Version | Notes |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and macOS 26.5 |
| **Rosetta 2** | Required | The patched Wine is x86_64 and runs under Rosetta 2 translation |

### Installing Rosetta 2

If you haven't already, install Rosetta 2 with:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Verify it's installed:

```bash
arch -x86_64 /bin/echo "Rosetta 2 is available"
```bash

> **macOS version note:** If you're on macOS 26 (Tahoe), CrossOver's bundled **D3DMetal 3.0** is the matched version — no additional graphics work is needed. GPTK4 targets macOS 27 (beta era) and is an **optional, advanced** upgrade. See [graphics-performance.md](graphics-performance.md).

---

## Software Dependencies

### Required Software

| Software | Version | Where to Get | Purpose |
|---|---|---|---|
| **CrossOver** | **26.3** specifically | [codeweavers.com](https://www.codeweavers.com/crossover) | The Wine distribution we patch. A **licensed copy** is required. |
| **Arknights: Endfield** | Latest available | [endfield.gryphline.com](https://endfield.gryphline.com) | The game itself. You must own a licensed copy. |
| **Xcode Command Line Tools** | Latest | `xcode-select --install` | Provides the C compiler, make, and other build tools |
| **Homebrew** | Latest | [brew.sh](https://brew.sh) | Package manager for macOS build dependencies |

### CrossOver Version Specificity

**CrossOver 26.3 is required.** The swapped modules must match the build's Wine 11.0 ABI. Other versions (26.2, 27.x) will not work with the pre-built patcher or the build scripts as documented.

To check your installed CrossOver version:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```bash

### Build Dependencies (Homebrew)

If you plan to build the patched Wine from source, install these Homebrew packages:

```bash

# Toolchain

brew install bison flex mingw-w64 pkg-config meson

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Optional but useful

brew install git
```bash

> ⚠️ **The #1 documented build failure: `bison`.** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure dies with "Your bison version is too old" — often *after* a multi-hour build. Verify with:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> bison --version
> ```

### Rosetta 2 Verification

The patched Wine is an x86_64 binary that runs under Rosetta 2. Verify your Mac can run x86_64 code:

```bash
arch -x86_64 /bin/echo "x86_64 emulation works"
```bash

---

## Disk Space & Build Time

| Item | Space Required | Notes |
|---|---|---|
| **Build tree** | ~5 GB | The full Wine source tree with build artifacts |
| **CrossOver app** | ~1.5 GB | The patched copy (`CrossOver_Endfield_Patch.app`) |
| **Game install** | ~15 GB | Installed into the CrossOver bottle via the Gryphline launcher |
| **GPTK4 (optional)** | ~500 MB | Apple's Game Porting Toolkit 4 redistributable |
| **Total (estimated)** | **~22 GB** | Minimum recommended free space |

### Build Time Estimates

| Configuration | Estimated Time | Notes |
|---|---|---|
| 10-core M4 (local) | ~10 minutes | Fastest configuration |
| 8-core M3 (local) | ~20–30 minutes | Typical consumer-grade performance |
| 3-vCPU CI runner | ~1.5–2.5 hours (cold) | GitHub Actions default; used for automated builds |

> These estimates are for the `./scripts/build-wine.sh all` one-shot build. Individual steps (deps → fetch → patch → configure → build) can be run separately if you need to stop and resume.

---

## Required Purchases & Licenses

### You Must Own:

1. **A licensed copy of CrossOver 26.3** — from [CodeWeavers](https://www.codeweavers.com/crossover). CrossOver is a commercial product; the Free Software build path is possible but significantly more complex and is not the recommended route.

2. **A licensed copy of Arknights: Endfield** — from [Gryphline](https://endfield.gryphline.com). You download the Windows launcher and game files through their official channels.

3. **Apple's Game Porting Toolkit 4 (optional but recommended)** — downloaded separately from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/). It is **never bundled or redistributed** by this project; you must download it yourself with an Apple ID. A free Apple Developer account has historically been sufficient.

### What This Project Does NOT Provide

This project does **not** contain or redistribute:
- CrossOver (you bring your own licensed copy)
- Wine (built from source, not bundled)
- Apple's Game Porting Toolkit / D3DMetal (download separately)
- MoltenVK (bundled in the patcher app under Apache-2.0; source-available)
- The game itself (you bring your own licensed copy)

> **Scope & ethics:** This is compatibility work — the same category as Valve's Proton on Linux. It does **not** bypass anticheat, modify game logic, or circumvent DRM. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](LICENSE) for details.

---

## Optional but Recommended

### GPTK4 / D3DMetal 4

| Component | Recommended? | Why |
|---|---|---|
| **Apple GPTK4** | ✅ Highly recommended | Upgrades D3DMetal from 3.0 → 4.0, enabling Metal 4, MetalFX frame generation, and HDR. Measured gains: **120 FPS on Max settings** and ~50% RAM reduction vs. stock D3DMetal 3.0. |

> **Note:** GPTK4 is not a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path. If you use `CX_GRAPHICS_BACKEND=dxmt`, GPTK4 won't affect DXMT rendering.

To install GPTK4:
1. Download the "Evaluation environment for Windows games 4.x" DMG from Apple's developer site.
2. Mount the DMG.
3. Use the [FineWine Patcher.app](patcher-app/README.md) (Automated Setup → optional GPTK4 step) or run:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Xcode / Full Developer Tools

Full Xcode (not just the Command Line Tools) is needed only if you plan to:
- Build MoltenVK from source (`scripts/build-moltenvk.sh`)
- Modify the patcher app (`patcher-app/`)
- Contribute patches or build tooling

For basic usage (patcher app or pre-built scripts), Xcode CLT is sufficient.

---

## Verification Checklist

Before you begin the installation, verify you have everything:

- [ ] **Apple Silicon Mac** (M1/M2/M3/M4 — not Intel, not MacBook Air)
- [ ] **macOS 15 (Sequoia) or newer** installed
- [ ] **Rosetta 2** installed (`softwareupdate --install-rosetta --agree-to-license`)
- [ ] **Licensed CrossOver 26.3** installed at `/Applications/CrossOver.app`
- [ ] **Licensed Arknights: Endfield** downloaded (Gryphline launcher installer)
- [ ] **Xcode CLT** installed (`xcode-select --install`)
- [ ] **Homebrew** installed and working (`brew --version`)
- [ ] **~22 GB free disk space**
- [ ] **Apple GPTK4 DMG** downloaded (optional but recommended)
- [ ] **Time:** 10–30 minutes for the build on a modern Mac

---

## Unsupported Configurations

| Configuration | Status | Reason |
|---|---|---|
| **Intel Macs** | ❌ Not supported | No Rosetta 2 available; the patched Wine is x86_64 only |
| **MacBook Air (any chip)** | ❌ Not supported | No active cooling; thermal throttling makes gameplay impossible |
| **CrossOver versions other than 26.3** | ❌ Not supported | Module ABI must match Wine 11.0 |
| **macOS older than 15 (Sequoia)** | ❌ Not supported | Rosetta 2 AVX/AVX2 support requires macOS 15+ |
| **Native arm64 CrossOver** | ⚠️ Experimental | The int3 dispatcher spoof (`#ifdef __x86_64__`) does not compile on ARM. See [17-arm-logo-freeze.md](17-arm-logo-freeze.md). |
| **Linux** | ❌ Not supported by this project | This project targets macOS/Apple Silicon only. For Linux, use [dw-proton](https://dawn.wine/) directly. |

---

## Next Steps

Once you've verified all requirements, proceed to:

- **[installation.md](installation.md)** — Build the patched Wine, deploy it into CrossOver, create the bottle, install the game, and launch.
- **[graphics-performance.md](graphics-performance.md)** — Graphics backends, GPTK4 integration, and performance tuning.
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes.

---

> **Need help?** Check the [troubleshooting guide](troubleshooting.md) first. For deeper technical context, see [13-working-solution.md](13-working-solution.md) and the [project information index](project-information/README.md).
