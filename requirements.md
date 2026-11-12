# Requirements — Endfield_FineWine (Getting Started)

This page defines the hardware, software, and system requirements for running **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver Wine build.

> **What FineWine is:** a set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield — you bring your own licensed copies of each.
>
> **Scope:** compatibility work (same category as Valve's Proton on Linux). No in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Overview

| Requirement | Minimum | Recommended | Notes |
|---|---|---|---|
| **Mac** | Apple Silicon (M-series) | M4 Pro / M3 Pro / M4 Max | Intel is **not supported** |
| **macOS** | 15 (Sequoia) | 26.5 / 27.0 | Tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required | Required | x86_64 Wine runs under Rosetta 2 |
| **CrossOver** | 26.3 (licensed) | 26.3 | Must match the Wine 11.0 ABI of the patches |
| **RAM** | 16 GB unified | 24 GB unified | Game uses ~8–12 GB during play |
| **Storage** | ~5 GB free | ~10 GB free | For the build tree and bottle |
| **Cooling** | Active (fans) | Active (fans) | **MacBook Air is off-limits** |
| **Game** | Licensed Arknights: Endfield | Licensed Arknights: Endfield | Installed via Gryphline launcher |

---

## 1. Hardware Requirements

### Apple Silicon (M-series) — Required

Endfield_FineWine builds and runs **x86_64 Wine under Rosetta 2**. Native Intel Macs are not supported, and native ARM64 CrossOver builds do not currently contain the architecture-specific patches required by this project.

- **Supported:** MacBook Pro, Mac Studio, Mac mini, Mac with M1, M2, M3, or M4 series chips.
- **Tested configurations:**
  - Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB), macOS 27.0 — ~120 FPS on Max settings with DXMT + `-force-d3d11`.
  - Apple **M3** (MacBook Pro 14", 8-core CPU, 24 GB), macOS 27.2 — ~45–60 FPS at Custom quality.
  - Apple **M4** (10-core CPU, 16 GB), macOS 27.0 — playable at Low settings, memory-limited.

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained Rosetta 2 translation generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, or Mac mini) is required.

### Memory (RAM)

Gameplay performance is **CPU and RAM bound**, not GPU bound. Unified memory means the game's GPU allocations (5–6 GB) compete directly with the OS and game for the same physical RAM pool.

- **16 GB:** Playable at Low settings, but memory is the limit. You must quit background applications (browsers, Discord, Creative Cloud, AI assistants) before launching.
- **24 GB or more:** Recommended. Provides headroom for the game (~8–12 GB), the Gryphline launcher (~1 GB), and macOS compression/swap pressure.

> [!TIP]
> On 16 GB machines, prefer the **DXMT** backend (`CX_GRAPHICS_BACKEND=dxmt`) because it uses roughly half the RAM of the D3DMetal path. See [docs/performance.md](docs/performance.md) and [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md).

### Storage

- **~5 GB** free for the Wine build tree.
- Additional space for the CrossOver bottle, the Gryphline launcher, and the game itself (several GB).
- Build time: ~10 minutes on a 10-core M4; 1.5–2.5 hours cold on a 3-vCPU CI runner.

### Thermal Behaviour

Expect the chip to reach **~90 °C** under sustained play on actively cooled machines. This is normal for this workload; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling. CPU utilization will be completely maxed out (Rosetta 2 JIT translation overhead + Unity IL2CPP main render thread).

---

## 2. Software Requirements

### macOS

- **Minimum:** macOS 15 (Sequoia)
- **Tested:** macOS 26.5 and macOS 27.0
- Rosetta 2 must be installed and accepted.

### CrossOver 26.3 (Licensed) — Required

You must own a licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). The patched Wine modules are built against CrossOver 26.3's Wine 11.0 ABI, so the versions must match.

> [!IMPORTANT]
> Do **not** use the stock CrossOver app to create or launch the patched bottle. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it. A bottle or launcher made in the stock app keeps opening the **stock** CrossOver, bypassing the patches. Always create the bottle and install the launcher from `CrossOver_Endfield_Patch.app`.

### Rosetta 2 — Required

Rosetta 2 translates the x86_64 Wine build to ARM64. It must be installed and the license agreed to:

```bash
softwareupdate --install-rosetta --agree-to-license
```

Verify it is available:

```bash
pgrep oahd || echo "Rosetta 2 daemon not running"
```

### Xcode Command Line Tools

Required for the build toolchain (clang, make, headers):

```bash
xcode-select --install
```

### Homebrew & Build Dependencies

Homebrew is required to install build dependencies on Apple Silicon (`/opt/homebrew`):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

| Dependency | Purpose | Install command |
|---|---|---|
| **bison** | Parser generator (≥ 3.0 required; macOS system bison 2.3 is too old) | `brew install bison` |
| **mingw-w64** | Windows cross-compiler toolchain | `brew install mingw-w64` |
| **meson** | Build system | `brew install meson` |
| **pkg-config** | Library configuration tool | `brew install pkg-config` |
| **flex** | Lexical analyzer | Usually present; install if missing |

> [!NOTE]
> Put Homebrew's `bison` first on your `PATH` so the build does not accidentally use macOS's system `bison` (2.3). Verify with `which bison` — it must **not** be `/usr/bin/bison`.

---

## 3. Game Requirements

### Licensed Arknights: Endfield

You must own a licensed copy of Arknights: Endfield. This project does **not** include or redistribute the game.

### Gryphline Launcher

The game is installed and updated through the **Gryphline launcher** (`Launcher.exe` → `Games.exe`), downloaded from [endfield.gryphline.com](https://endfield.gryphline.com). The launcher is installed into the CrossOver bottle named `Arknights Endfield`.

> [!IMPORTANT]
> Starting `Endfield.exe` directly (e.g. with `scripts/launch-endfield.sh`) is **not supported** and can stop at a black window on recent game builds. Always start the game from the Gryphline launcher with **Launch with DirectX 11**.

---

## 4. Optional but Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 upgrades CrossOver's bundled D3DMetal 3.0 to D3DMetal 4 (DirectX 12 → Metal 4, MetalFX frame-generation, HDR). It is **macOS 27-era software** and should be treated as an optional, advanced upgrade.

- **Download it yourself** from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). You may not redistribute it, so this project cannot bundle it.
- Mount the *"Evaluation environment for Windows games …"* DMG and apply it via `swap-into-crossover.sh` or the FineWine Patcher app.
- **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### FineWine Patcher.app

A GUI alternative to the command-line scripts.