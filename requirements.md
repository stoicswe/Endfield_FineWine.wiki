# Requirements

This page lists the hardware, software, and account requirements for running **Arknights: Endfield** on Apple Silicon Macs with FineWine. FineWine is distributed in two forms, and each has different requirements:

- **[FineWine (standalone)](#finewine-standalone-requirements)** — a menu bar app with its own Wine runtime. No CrossOver or Rosetta 2 needed.
- **[FineWine Patcher](#finewine-patcher-requirements)** — patches a copy of CrossOver 26.3 so Endfield and its ACE anti-cheat run. Requires a licensed CrossOver and Rosetta 2.

> [!TIP]
> If you just want to play Endfield and do not need to build anything, start with the [FineWine Patcher app](../patcher-app/README.md) or the [standalone FineWine app](../finewine-app/README.md) quick starts. This page is for understanding what your Mac needs before you begin.

---

## FineWine (standalone) requirements

FineWine standalone ships its own Wine runtime (Wine 12, FEX, DXMT, KosmicKrisp, etc.) and does not depend on CrossOver.

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel Macs are not supported. |
| **macOS** | **26 or newer**. FineWine.app and its runtime require macOS 26 (`LSMinimumSystemVersion` and `MACOS_MIN` are 26.0). |
| **Rosetta 2** | Not required. x64 Windows code runs through FEX, not Rosetta 2. |
| **CrossOver** | Not required. FineWine brings its own Wine build. |
| **The game** | A licensed copy of Arknights: Endfield (or another supported Windows game), installed via its Windows installer. |
| **Disk space** | Varies by game; the FineWine app itself is a normal macOS application. |
| **RAM** | 16 GB or more recommended. See [16 GB Macs](#memory-considerations) below. |

> [!NOTE]
> FineWine standalone is in **Beta**. It supports many games beyond Endfield (Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox, and others), but compatibility varies by title.

---

## FineWine Patcher requirements

The FineWine Patcher path patches a copy of **CrossOver 26.3** so Arknights: Endfield and its ACE anti-cheat run on Apple Silicon. This route supports Endfield only.

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | **15 (Sequoia) or newer**. The patched modules are built for macOS 15.0 and later; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | **Required.** The patched Wine is x86_64 and runs under Rosetta 2. Install it with:<br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3 specifically**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match CrossOver 26.3's Wine ABI. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield, installed through the Gryphline launcher into a CrossOver bottle. |
| **Disk / time** | About **5 GB** for the build tree. The script quotes about **10 minutes** on an M4 with 10 cores; smaller machines take longer. |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 upgrades the D3DMetal backend only (DXMT does not use it). See [graphics-performance.md](../graphics-performance.md#installing-gptk4-optional). |

> [!IMPORTANT]
> CrossOver 26.3 is required because the patched Wine modules are built against its Wine ABI. Other CrossOver versions (including 27 or the ARM preview) are not supported by the x64 patcher path without additional work.

---

## NotProton integration requirements (optional)

If you want to launch Endfield from **Steam** using NotProton and the FineWine-patched CrossOver:

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | M1/M2/M3/M4; 16 GB+ recommended |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| **Patched CrossOver** | CrossOver 26.3 with FineWine patches | Made by `scripts/swap-into-crossover.sh` or the FineWine Patcher |
| **Steam for macOS** | Installed | Default path `~/Library/Application Support/Steam` |
| **NotProton** | Installed | Default path `~/Library/Application Support/notproton` |

See [notproton.md](../notproton.md) for the full setup guide.

---

## Hardware recommendations

FineWine is CPU- and memory-bound, not GPU-bound. Gameplay performance is dictated mostly by **CPU single-core strength and RAM capacity/bandwidth**, because Rosetta 2 translates x86_64 code at runtime and the game's GPU allocations share unified memory with the rest of the system.

### Recommended

| Component | Recommendation |
|---|---|
| **Mac model** | MacBook Pro, Mac Studio, or Mac mini (actively cooled) |
| **Chip** | M4 Pro, M3 Pro, M4 Max, or better |
| **Memory** | 16 GB unified memory or more |
| **Storage** | SSD with at least 5–10 GB free for the build and game files |

### MacBook Air: not recommended

> [!WARNING]
> **MacBook Air is not recommended for this workload.** MacBook Airs have **no fan**. Sustained CPU translation under Rosetta 2 generates continuous heat, and the machine thermal-throttles into heavy stuttering, freezes, and stalls very quickly. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) instead.

This applies to both FineWine standalone and the patched CrossOver.

### 16 GB Macs

> [!NOTE]
> Endfield runs on 16 GB Macs, but **memory is the limit, not the GPU**. Unified memory means the game's 5–6 GB of GPU allocations come out of the same 16 GB as everything else. A PC with 16 GB of RAM plus an 8 GB graphics card has effectively more memory available.

- Quit other apps before playing (browsers, chat, Creative Cloud, AI assistants).
- With other apps open, a 16 GB Mac can be deep in swap before the game gets going.
- Measured settings and how to recognize the memory-pressure freeze: [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md).

---

## Software prerequisites

If you plan to build the patched Wine modules yourself (FineWine Patcher path), install these first:

### 1. Rosetta 2

```bash
softwareupdate --install-rosetta --agree-to-license
```

### 2. Xcode Command Line Tools

```bash
xcode-select --install
```

### 3. Homebrew

Install [Homebrew](https://brew.sh) for Apple Silicon (defaults to `/opt/homebrew`), then install the build dependencies:

```bash
brew install bison mingw-w64 pkgconf ccache
```

The build script (`./scripts/build-wine.sh deps`) handles this for you.

---

## Build requirements (FineWine Patcher only)

If you are building from source rather than using the FineWine Patcher app with pre-built modules:

| Item | Requirement |
|---|---|
| **Source** | Clone the repository: `git clone <your-fork-url> Endfield_FineWine` |
| **CrossOver source** | Downloaded automatically by `./scripts/build-wine.sh fetch` (~150 MB, SHA-256 verified) |
| **Build tree** | About 5 GB of disk space |
| **Build time** | ~10 minutes on an M4 with 10 cores; longer on smaller machines |
| **Environment overrides** | `CX_VER` (default `26.3.0`), `BUILD_DIR`, `JOBS`, `CX_SHA256` |

Build steps:

```bash
./scripts/build-wine.sh deps   # Homebrew dependencies
./scripts/build-wine.sh fetch  # Download and verify CrossOver 26.3 source
./scripts/build-wine.sh apply  # Apply the 53 patches
./scripts/build-wine.sh configure  # 64-bit-only configure
./scripts/build-wine.sh build  # Build the swapped modules
```

See [installation.md](../installation.md#1-build-the-patched-wine) for the full build guide.

---

## Getting started checklist

1. [ ] Verify you have an **Apple Silicon Mac** running **macOS 15 or newer** (macOS 26+ for FineWine standalone).
2. [ ] Install **Rosetta 2** if using the FineWine Patcher path.
3. [ ] Install **CrossOver 26.3** (licensed) if using the FineWine Patcher path.
4. [ ] Install **Xcode Command Line Tools** and **Homebrew** if building from source.
5. [ ] Obtain a licensed copy of **Arknights: Endfield** and the Gryphline launcher installer.
6. [ ] Follow the [FineWine Patcher quick start](../patcher-app/README.md#quick-start) or the [FineWine standalone quick start](../README.md#finewine-standalone).
7. [ ] Create the bottle and install the game from the **patched** CrossOver app (order matters — patch first, then create the bottle).
8. [ ] Launch the game with **Launch with DirectX 11**.

---

## Related documentation

| For | Read |
|---|---|
| FineWine Patcher setup | [installation.md](../installation.md) |
| FineWine Patcher app | [patcher-app/README.md](../patcher-app/README.md) |
| FineWine standalone app | [finewine-app/README.md](../finewine-app/README.md) |
| Graphics backends and GPTK4 | [graphics-performance.md](../graphics-performance.md) |
| Performance by Mac tier | [performance.md](../performance.md) |
| 16 GB Mac settings | [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) |
| NotProton / Steam integration | [notproton.md](../notproton.md) |
| Troubleshooting | [troubleshooting.md](../troubleshooting.md) |

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `"CrossOver.app is version X, expected 26.3"` | Wrong CrossOver version | Install CrossOver 26.3 specifically. |
| Rosetta 2 not installed | Missing Rosetta 2 | Run `softwareupdate --install-rosetta --agree-to-license`. |
| Build fails on `bison` | System bison is too old (2.3) | `brew install bison` and ensure it is first on `PATH`. |
| Not enough disk space | Build tree needs ~5 GB | Free space or build to an external drive. |
| Game unplayable / stutters on MacBook Air | Thermal throttling | Use an actively cooled Mac; see [MacBook Air](#macbook-air-not-recommended). |
| Memory-pressure freeze | 16 GB Mac under memory pressure | Quit background apps; lower Texture Quality; see [16 GB Macs](#16-gb-macs). |

If something is not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue.