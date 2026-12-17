# Requirements

FineWine has two installation paths with different system requirements. This page lists what you need for each, how to verify your Mac meets them, and what is optional.

> [!TIP]
> Not sure which path to choose? Use **[FineWine (standalone)](finewine-app/README.md)** for most games, including Arknights: Endfield. Use the **[FineWine Patcher](patcher-app/README.md)** only if you specifically need the patched CrossOver route for Endfield and already own a licensed CrossOver 26.3.

---

## Requirements at a glance

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| Mac | Apple Silicon (M-series) | Apple Silicon (M-series) |
| macOS | 26 or newer | 15 or newer |
| CrossOver | Not required | **26.3 (licensed)** |
| Rosetta 2 | Not required | **Required** |
| Xcode Command Line Tools | Not required | Required (for building) |
| Homebrew | Not required | Required (for building) |
| Disk space | ~1 GB for the app | ~5 GB for the build tree |
| Licensed game | Yes | Yes (Arknights: Endfield) |

---

## Hardware requirements

### Apple Silicon Mac

FineWine runs Windows games through translation layers that target Apple Silicon. **Intel Macs are not supported.**

| Component | Minimum | Recommended |
|---|---|---|
| Processor | Apple M1 | Apple M3 or later |
| Memory | 8 GB | 16 GB or more |
| Storage | 1 GB free (app only) | 5 GB free (if building from source) |

### Memory guidance

> [!NOTE]
> **MacBook Air is supported, but 16 GB of RAM or more is recommended.** MacBook Air models have no fan, so they thermal-throttle under sustained load. Expect temperatures around 90 °C and frame rates that start high and drop after several minutes of play. Lower settings, a frame-rate cap, MetalFX upscaling, a cooling pad, or a hard flat surface help. This applies to both FineWine and the patched CrossOver.

Unified memory means the game's GPU allocations (typically 5–6 GB) compete directly with macOS and other apps for the same physical RAM. On 16 GB machines, quit browsers, Discord, and other heavy background apps before launching.

---

## Operating system requirements

### FineWine (standalone)

- **macOS 26 or newer**
- Apple Silicon only

The standalone app bundles its own Wine runtime (Wine 12, native ARM64) with FEX, DXMT, KosmicKrisp/MoltenVK, and other components. It does not depend on CrossOver or Rosetta 2.

### FineWine Patcher

- **macOS 15 (Sequoia) or newer**
- Tested on macOS 26.5 and 27.0
- Apple Silicon only

The patched modules are built for macOS 15.0 and later. The patched Wine is x86_64 and runs under Rosetta 2.

---

## FineWine (standalone) requirements

### What you need

1. An Apple Silicon Mac running macOS 26 or newer.
2. The latest FineWine release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
3. A licensed copy of the Windows game you want to play.

### What you do NOT need

- CrossOver (of any version)
- Rosetta 2
- Xcode or Homebrew
- Apple's Game Porting Toolkit (GPTK)

### Quick start

1. Download the newest FineWine zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open it. FineWine lives in the menu bar; its main window opens from there.
4. Click **Add New** (**+**) → **New Prefix**, give it a name, and keep **FineWine Defaults**.
5. Right-click the prefix → **Run Installer…** and select the game's Windows installer.

Full details: [finewine-app/README.md](finewine-app/README.md).

---

## FineWine Patcher requirements

The FineWine Patcher turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield with its ACE anti-cheat. Your original CrossOver is never changed.

### Required software

| Component | Requirement | How to install / verify |
|---|---|---|
| **CrossOver** | 26.3, licensed | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **Xcode Command Line Tools** | Required | `xcode-select --install` |
| **Homebrew** | Required (Apple Silicon, `/opt/homebrew`) | [brew.sh](https://brew.sh) |
| **The game** | Licensed Arknights: Endfield | [endfield.gryphline.com](https://endfield.gryphline.com) |

> [!IMPORTANT]
> The swapped Wine modules must match CrossOver 26.3's Wine ABI. Do not use CrossOver 26.2, 27, or any other version for the patcher path.

### Disk space and build time

- About **5 GB** for the build tree.
- The build script quotes about **10 minutes** on an M4 with 10 cores; smaller machines take longer.

### Build dependencies

`scripts/build-wine.sh` installs these via Homebrew:

- `bison` (version 3.0 or newer; must be ahead of macOS's system bison 2.3 on PATH)
- `mingw-w64`
- `pkgconf`
- `ccache`

Run:

```bash
./scripts/build-wine.sh deps
```bash

---

## Optional requirements

### GPTK4 (Game Porting Toolkit 4)

GPTK4 is **optional** and upgrades only the D3DMetal backend. It is **not** required for the DXMT path (the recommended configuration).

- Apple's GPTK is evaluation-only software. Download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/); it cannot be redistributed.
- Targets macOS 27. On macOS 26, stay on CrossOver's bundled D3DMetal 3.0.
- The FineWine Patcher can install it for you if you mount the GPTK DMG, or you can apply it manually with `swap-into-crossover.sh`.

Full details: [graphics-performance.md](docs/graphics-performance.md#installing-gptk4-optional).

---

## What is NOT required

| Item | FineWine standalone | FineWine Patcher |
|---|---|---|
| CrossOver | ❌ Not needed | ✅ Required (26.3) |
| Rosetta 2 | ❌ Not needed | ✅ Required |
| Xcode / Homebrew | ❌ Not needed | ✅ Needed for building |
| GPTK4 | ❌ Not needed | ⚠️ Optional |
| Wine source code | ❌ Not needed | ⚠️ Needed only if building manually |
| A second Windows license | ❌ Not needed | ❌ Not needed |

> [!WARNING]
> Neither FineWine nor the FineWine Patcher bypasses anti-cheat. They change the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Verifying your system

Run these commands in Terminal to check your setup:

```bash

# Check Apple Silicon

uname -m

# Expected: arm64

# Check macOS version

sw_vers

# FineWine standalone: 26 or newer

# FineWine Patcher: 15 or newer

# Check memory

sysctl hw.memsize

# Divide by 1024^3 to get GB; 16 GB+ recommended

# Check Rosetta 2 (Patcher path only)

/usr/bin/pgrep oahd >/dev/null && echo "Rosetta 2 is running" || echo "Rosetta 2 may not be installed"

# Or: softwareupdate --install-rosetta --agree-to-license

# Check CrossOver version (Patcher path only)

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Expected: 26.3

# Check Homebrew

brew --version

# Check Xcode CLT

xcode-select -p
```sql

---

## Troubleshooting requirements issues

| Problem | Likely cause | Fix |
|---|---|---|
| `uname -m` returns `x86_64` | Intel Mac | FineWine does not support Intel Macs. |
| macOS older than 26 (standalone) | OS too old | Use macOS 26+, or use the Patcher path on macOS 15+. |
| CrossOver version is not 26.3 | Wrong CrossOver | Install CrossOver 26.3 from CodeWeavers. |
| Rosetta 2 not installed | Missing component | Run `softwareupdate --install-rosetta --agree-to-license`. |
| `brew: command not found` | Homebrew missing | Install from [brew.sh](https://brew.sh). |
| `xcode-select: error` | Xcode CLT missing | Run `xcode-select --install`. |
| Not enough disk space | Build tree needs ~5 GB | Free space or use the pre-built Patcher app instead. |

---

## Related documentation

| For | Read |
|---|---|
| FineWine standalone quick start | [README.md](../README.md#finewine-standalone) |
| FineWine Patcher quick start | [README.md](../README.md#finewine-patcher) |
| Installing the patched CrossOver | [docs/installation.md](docs/installation.md) |
| Graphics backends and GPTK4 | [docs/graphics-performance.md](docs/graphics-performance.md) |
| Performance expectations by Mac tier | [docs/performance.md](docs/performance.md) |
| Building the patched Wine | [project-information/04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| Contributing | [CONTRIBUTING.md](../CONTRIBUTING.md) |

---

> [!NOTE]
> This page covers system requirements only. For step-by-step installation instructions, see the [Getting Started](../README.md) section or the [installation guide](docs/installation.md) for the patched CrossOver path.
