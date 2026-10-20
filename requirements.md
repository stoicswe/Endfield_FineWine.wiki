# Requirements

## Overview

This page lists everything you need to run **Arknights: Endfield** on an Apple Silicon Mac using the FineWine patched CrossOver Wine. The requirements fall into four categories: **hardware**, **software**, **licensed content**, and **build tools** (only needed for source builds).

> **TL;DR:** An Apple Silicon Mac (M1/M2/M3/M4 series), macOS 15 or newer, CrossOver 26.3, Rosetta 2, and a licensed copy of the game. For source builds you additionally need Xcode CLT, Homebrew, and ~5 GB of disk space.

---

## 1. Hardware Requirements

### 1.1 Required

| Requirement | Details |
|---|---|
| **CPU** | Apple Silicon (M-series: M1, M2, M3, M4, Pro, Max, Ultra). **Intel Macs are not supported** — the patched Wine is x86_64 and requires Rosetta 2, which is Apple-Silicon-only. |
| ** Cooling** | **Actively cooled Mac required.** MacBook Air models are **OFF-LIMITS** — they have no fans and will thermal-throttle into unplayable stuttering within minutes. MacBook Pro, Mac Studio, or Mac mini are recommended. |

### 1.2 Recommended Specifications

| Tier | Configuration | Expected Experience |
|---|---|---|
| **Best** | M4 Pro / M3 Pro / M4 Max, 24 GB+ unified memory | Max settings, ~120 FPS with DXMT + `-force-d3d11` |
| **Good** | Base M1 / M2 / M3 / M4, 16 GB | Medium/Low settings, ~45–60 FPS, playable |
| **Minimum** | M1 / M2 / M3 / M4, 16 GB | Very Low settings, ~30–45 FPS, may hit memory-pressure warnings |

> **Memory note:** Unified memory means the game's GPU allocations (5–6 GB) share the same 16 GB pool as the OS and everything else. A PC with 16 GB RAM *plus* an 8 GB graphics card has effectively half again as much. See [14 — Performance on 16 GB Macs](project-information/14-performance-on-16gb-macs.md).

---

## 2. Software Requirements

### 2.1 Operating System

| Requirement | Version | Notes |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5. Sequoia added AVX/AVX2 support under Rosetta 2, which is important for the patched Wine. |
| **Rosetta 2** | Included with macOS | Required — the patched Wine is x86_64 and runs under Rosetta 2 translation. Install if prompted: `softwareupdate --install-rosetta --agree-to-license` |

### 2.2 Required Software

| Software | Version | Where to Get | Notes |
|---|---|---|---|
| **CrossOver** | **26.3** specifically | [codeweavers.com](https://www.codeweavers.com/crossover) | A licensed copy. The swapped modules must match the build's Wine 11.0 ABI. CrossOver 26.3 is the only version this project is verified against. |
| **Arknights: Endfield** | Latest | [endfield.gryphline.com](https://endfield.gryphline.com) | A licensed copy of the game, installed via the Gryphline launcher into a CrossOver bottle. |
| **FineWine Patcher** | Latest release | [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) | The easiest way to apply the patches. Releases ship `Arknights.Endfield.app.zip` — a double-clickable launcher alias. |

### 2.3 Optional but Recommended

| Software | Version | Where to Get | Notes |
|---|---|---|---|
| **Apple Game Porting Toolkit 4 (GPTK4)** | 4.x | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) | Upgrades D3DMetal 3.0 → 4.0 (DirectX 12 → Metal 4, MetalFX frame generation, HDR). **Highly recommended** for best performance (120 FPS, ~50% less RAM). You must download it yourself — it is evaluation-only and cannot be redistributed. |
| **CrossOver 27 / Procyon** | Latest | [codeweavers.com](https://www.codeweavers.com/crossover) | Alternative route for GPTK4 integration. CrossOver 27 retires 32-bit bottles and requires Apple Silicon + macOS 14+. |

> **GPTK4 note:** GPTK4 upgrades the separate D3DMetal backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior. If using DXMT (`CX_GRAPHICS_BACKEND=dxmt`), GPTK4 is optional.

---

## 3. Build Tools (Source Build Only)

If you want to build the patched Wine from source rather than using the pre-built patcher, you'll need these tools.

### 3.1 Required Build Tools

| Tool | How to Install | Purpose |
|---|---|---|
| **Xcode Command Line Tools** | `xcode-select --install` | C compiler, linker, and build essentials |
| **Homebrew** | [brew.sh](https://brew.sh) | Package manager for macOS |
| **bison** | `brew install bison` | **Must be ≥ 3.0** and ahead of macOS's system bison (2.3) on PATH, or configure fails |
| **flex** | `brew install flex` | Lexer generator |
| **pkg-config** | `brew install pkg-config` | Build configuration helper |
| **meson** | `brew install meson` | Build system (for MoltenVK) |
| **mingw-w64** | `brew install mingw-w64` | Windows PE cross-compiler |

### 3.2 Optional Build Tools

| Tool | How to Install | Purpose |
|---|---|---|
| **Xcode (full)** | Mac App Store | Needed only if building the patched MoltenVK (`scripts/build-moltenvk.sh`) |
| **Git** | Included with Xcode CLT | For cloning the repository |

### 3.3 Disk Space and Time

| Resource | Estimate |
|---|---|
| **Build tree** | ~5 GB |
| **CrossOver app copy** | ~1.5 GB |
| **Game installation** | ~30–50 GB (varies by update) |
| **Build time** | ~10 min on a 10-core M4; 1.5–2.5 hours cold on a 3-vCPU CI runner |

---

## 4. Licensed Content — What You Must Provide

This project is **compatibility work** in the same category as Valve's Proton on Linux. It does **not** contain or redistribute:

| Component | License | Where to Get |
|---|---|---|
| **CrossOver** | Proprietary (CodeWeavers) | [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Apple Game Porting Toolkit** | Apple Evaluation License | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |
| **Arknights: Endfield** | Gryphline / Hypergryph EULA | [endfield.gryphline.com](https://endfield.gryphline.com) |
| **Wine** | LGPL-2.1-or-later | Bundled with CrossOver |

> **Scope & ethics:** You must own the game; this is compatibility work — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 5. Network Requirements

| Requirement | Details |
|---|---|
| **Internet access** | Required for: downloading the game via the Gryphline launcher, checking for updates, and accessing online features. |
| **GitHub access** | For cloning the repository and downloading release artifacts. |
| **Apple Developer account** | A free account is historically enough to download GPTK4 from the Apple Developer portal. |

---

## 6. Pre-Flight Checklist

Before starting, verify you have everything:

- [ ] **Apple Silicon Mac** (M1/M2/M3/M4 series — Intel not supported)
- [ ] **macOS 15 (Sequoia) or newer** (check with `sw_vers`)
- [ ] **Rosetta 2 installed** (run `softwareupdate --install-rosetta --agree-to-license` if needed)
- [ ] **Actively cooled Mac** (MacBook Pro, Mac Studio, or Mac mini — not MacBook Air)
- [ ] **CrossOver 26.3** installed and licensed
- [ ] **Licensed copy of Arknights: Endfield** (or ability to download it)
- [ ] **Sufficient disk space** (~5 GB for build tree + ~1.5 GB for CrossOver copy + ~30–50 GB for game)
- [ ] **Xcode CLT and Homebrew** installed (for source builds)
- [ ] **GPTK4 DMG downloaded** (optional but recommended — mount it before running the patcher)

---

## 7. Version Compatibility Matrix

| Component | Version | Required? | Notes |
|---|---|---|---|
| macOS | 15 (Sequoia) | ✅ Required | Tested on 27.0 and 26.5 |
| CrossOver | 26.3 | ✅ Required | Other versions may not work with the swapped modules |
| Wine (bundled) | 11.0 | ✅ Required | The patches target Wine 11.0 ABI |
| Rosetta 2 | Latest | ✅ Required | Included with macOS 15+ |
| GPTK4 | 4.x | 🔶 Recommended | Upgrades D3DMetal; macOS 27-era software |
| Xcode CLT | Latest | 🔶 Required for source builds | `xcode-select --install` |
| Homebrew | Latest | 🔶 Required for source builds | [brew.sh](https://brew.sh) |

---

## 8. Troubleshooting Requirements Issues

### "CrossOver is version X, expected 26.3"

Install CrossOver 26.3 specifically. The swapped modules must match the build's Wine 11.0 ABI. Older or newer versions will not work.

### "Rosetta 2 is not installed"

Run:
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### "My Mac is an Intel MacBook"

Intel Macs are not supported. The patched Wine is x86_64 and requires Rosetta 2, which is Apple-Silicon-only. There is no supported path for Intel Macs.

### "My Mac is a MacBook Air"

MacBook Air models have no active cooling. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal-throttling into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

### "I don't have enough disk space"

The minimum free disk space should be:
- ~5 GB for the build tree (source build only)
- ~1.5 GB for the CrossOver app copy
- ~30–50 GB for the game installation

Clean up unnecessary files, or consider offloading the game to an external drive (though performance may suffer).

### "Do I need to pay for CrossOver?"

Yes. CrossOver is a commercial product from CodeWeavers. A licensed copy is required. There is no free alternative that supports the module-swapping technique this project relies on.

---

## 9. Next Steps

Once you've verified all requirements:

1. **Using the Patcher (recommended):** Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). It handles everything automatically.

2. **Manual build:** Follow the [installation guide](installation.md) for step-by-step instructions on building the patched Wine, deploying it into CrossOver, creating the bottle, and launching the game.

3. **Performance tuning:** See [graphics-performance.md](graphics-performance.md) for backend selection and [performance.md](performance.md) for measured FPS targets per chip.

---

## See Also

- [installation.md](installation.md) — Full setup instructions
- [graphics-performance.md](graphics-performance.md) — Graphics backends and GPTK4
- [performance.md](performance.md) — Hardware specs and real-world FPS
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md) — Memory-constrained Macs
