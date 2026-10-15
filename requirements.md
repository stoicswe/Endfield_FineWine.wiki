# Requirements

## Overview

**Arknights: Endfield** runs on Apple Silicon Macs through a **custom-patched CrossOver Wine**. This page covers everything you need to know before getting started: hardware, software, disk space, and expected performance.

> **What this project does NOT include:** It does not bundle CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must supply your own licensed copies of each. See [LICENSE](LICENSE) for details.

---

## System Requirements

### Hardware

| Requirement | Details |
|---|---|
| **Mac** | **Apple Silicon (M-series)** — M1, M2, M3, M4, M4 Pro, M4 Max, etc. |
| **Intel Macs** | ❌ **Not supported** — the patched Wine is x86_64 and requires Rosetta 2 translation on Apple Silicon |
| **RAM** | 16 GB minimum (see [14 GB performance notes](14-performance-on-16gb-macs.md)); 24 GB+ recommended for best experience |
| **Storage** | ~5 GB for the build tree (if building locally); game install size varies |

### macOS

| Requirement | Details |
|---|---|
| **Version** | **macOS 15 (Sequoia) or newer** — tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | **Required** — the patched Wine is x86_64 and runs under Rosetta 2. Install with: `softwareupdate --install-rosetta --agree-to-license` |

### ⚠️ MacBook Air — OFF LIMITS

MacBook Air models have **no active cooling fans**. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal throttling into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

---

## Required Software

### 1. CrossOver

| Requirement | Details |
|---|---|
| **Version** | **CrossOver 26.3** specifically — the swapped modules must match the build's Wine 11.0 ABI |
| **Source** | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Why 26.3?** | The patched Wine modules are built against the Wine 11.0 ABI that ships with CrossOver 26.3. Other versions may cause compatibility issues. |

### 2. Development Tools (for building locally)

| Tool | Purpose | Install |
|---|---|---|
| **Xcode CLT** | C compiler and build tools | `xcode-select --install` |
| **Homebrew** | Package manager for macOS | [brew.sh](https://brew.sh) |
| **Bison** | Parser generator (≥ 3.0 required) | `brew install bison` |
| **mingw-w64** | Windows cross-compiler | `brew install mingw-w64` |
| **Meson** | Build system | `brew install meson` |
| **pkg-config** | Build configuration | `brew install pkg-config` |
| **flex** | Lexical analyzer | `brew install flex` |

### 3. The Game

A licensed copy of **Arknights: Endfield**, installed via the Gryphline launcher into a CrossOver bottle. You must own the game; this project is compatibility work only.

### 4. Optional: Apple Game Porting Toolkit 4 (GPTK4)

| Requirement | Details |
|---|---|
| **What it is** | Apple's Game Porting Toolkit 4 — upgrades D3DMetal from version 3.0 to 4.0 for better performance |
| **Why use it** | Highly recommended for best performance (120 FPS, ~50% less RAM usage) |
| **How to get it** | Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) — sign in with an Apple ID |
| **Important** | GPTK4 is **evaluation-only software** — you must download it yourself. This repo cannot bundle or redistribute it. |
| **macOS requirement** | GPTK4 targets macOS 27 (beta). On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version. |

> **Note:** GPTK4 is **not** a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## Expected Performance

### Frame Rate Targets

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — see above | — |

> **Tested configuration:** Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using DXMT + `-force-d3d11`, ~8–12 GB RAM.

### Thermal & System Behavior

- **CPU:** Expect CPU to be **completely maxed out**. Rosetta 2 x86_64 JIT translation overhead combined with Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- **Temperatures:** Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.
- **Memory:** Gameplay performance is almost entirely dictated by **CPU single-core strength and RAM capacity / bandwidth**, not the GPU. Unified memory means GPU VRAM allocations (5–6 GB) and system RAM share the same pool. **Quit background applications** (browsers, Discord, heavy apps) before launching.

### ⚠️ Critical Graphics Setting

> **Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** first (or AMD FSR3 if you prefer its image) for upscaling.

---

## Disk Space & Build Time

| Item | Size / Time |
|---|---|
| Build tree | ~5 GB |
| Build time (10-core M4) | ~10 minutes |
| Build time (fewer cores) | 1.5–2.5 hours cold on a 3-vCPU CI runner |
| Game install | Varies (additional ~20–50 GB depending on settings) |

---

## Quick Dependency Checklist

Before starting, confirm you have:

- [ ] Apple Silicon Mac (M1 or newer)
- [ ] macOS 15 (Sequoia) or newer
- [ ] Rosetta 2 installed
- [ ] CrossOver 26.3 (licensed)
- [ ] Xcode CLT installed
- [ ] Homebrew installed
- [ ] Bison ≥ 3.0, mingw-w64, meson, pkg-config, flex installed via Homebrew
- [ ] Arknights: Endfield (licensed, via Gryphline launcher)
- [ ] ~5 GB free disk space for build
- [ ] (Optional) GPTK4 downloaded from Apple

---

## Next Steps

Once your requirements are met, proceed to:

- **[installation.md](installation.md)** — Full step-by-step installation guide (build, deploy, bottle setup, game install)
- **[graphics-performance.md](graphics-performance.md)** — Graphics backends, GPTK4 setup, and performance tuning
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** — Memory-constrained Mac guidance

---

## See Also

- [README](../README.md) — Project overview and quick start
- [patches/README.md](../patches/README.md) — The Wine patch inventory and licensing
- [scripts/README.md](../scripts/README.md) — Build, swap, bottle, and launch scripts
- [CONTRIBUTING.md](../CONTRIBUTING.md) — How to contribute
- [LICENSE](../LICENSE) — Licensing information