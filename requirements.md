# Requirements

> **Getting Started → Requirements**
>
> This page lists everything you need to build, deploy, and run **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver Wine. Read it in full before beginning — several requirements are version-specific and order-dependent.

---

## Overview

Endfield_FineWine is a set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself — you must bring your own licensed copies of each.

The project is tested on **Apple Silicon Macs** running **macOS 15 (Sequoia) or newer**, with **CrossOver 26.3** specifically. Intel Macs are not supported.

---

## Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Processor** | Apple Silicon (M-series) | M1, M2, M3, M4 (Pro/Max/Ultra included). **Intel is not supported.** |
| **Memory** | 16 GB unified memory minimum | 24 GB+ recommended. The game uses ~8–12 GB on DXMT and up to ~16 GB on D3DMetal. |
| **Cooling** | Active cooling required | **MacBook Air is off-limits** — no active cooling means severe thermal throttling under sustained Rosetta 2 translation. Use a MacBook Pro, Mac Studio, or Mac mini. |
| **Storage** | ~5 GB free | For the build tree and patched CrossOver copy. Additional space for the game itself (~20–30 GB). |

> [!WARNING]
> **MacBook Air — OFF LIMITS**
>
> MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta 2 generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. An actively cooled Mac is required for this workload.

### Real-World Performance Reference

| Machine | Configuration | Expected FPS |
|---------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | ~120 FPS |
| M3 (base, 8-core) — 24 GB | Custom, 1080p-class, cap 60 FPS | ~45–60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |

> [!TIP]
> Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU bound. Rosetta 2 JIT translation overhead and Unity IL2CPP single-threaded render dispatch are the primary bottlenecks.

---

## Software Requirements

### Operating System

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and macOS 26.5. CrossOver 27 requires macOS 14 Sonoma or later. |

### Rosetta 2

Rosetta 2 is **mandatory**. The patched Wine is an x86_64 build that runs under Rosetta 2 translation on Apple Silicon.

```bash

# Install Rosetta 2 (requires administrator privileges)

softwareupdate --install-rosetta --agree-to-license

# Verify installation

pgrep oahd  # should return a PID if Rosetta is running
```python

### CrossOver

| Requirement | Version | Notes |
|-------------|---------|-------|
| **CrossOver** | **26.3** specifically | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match this build's Wine 11.0 ABI. |

> [!IMPORTANT]
> Do **not** use CrossOver 26.2, 27, or point releases unless explicitly documented. The patched modules are built against CrossOver 26.3's Wine 11.0 ABI. Using a mismatched version will cause module load failures, signature errors, or silent fallback to wined3d.

### Developer Tools

| Tool | Installation | Notes |
|------|--------------|-------|
| **Xcode Command Line Tools** | `xcode-select --install` | Required for compilers, headers, and build tooling. |
| **Homebrew** | [brew.sh](https://brew.sh) | Install to `/opt/homebrew` on Apple Silicon. Required for build dependencies (bison, mingw-w64, meson, pkg-config, etc.). |

---

## Build Requirements

If you are building the patched Wine from source (rather than using the FineWine Patcher.app), you need the following:

### Build Dependencies

Install via Homebrew:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> [!NOTE]
> macOS ships with `bison` 2.3, which is too old. Homebrew's `bison` (≥ 3.0) must be first on your `PATH`, or the build will fail — often after a multi-hour compile. Verify with `which bison` (it must **not** be `/usr/bin/bison`).

### Build Resources

| Resource | Requirement | Notes |
|----------|-------------|-------|
| **Disk space** | ~5 GB | For the build tree (`build/wine-src`, `build/wine-build64`, etc.). |
| **Build time** | ~10–60 minutes | ~10 min on a 10-core M4; 1.5–2.5 hours cold on a 3-vCPU CI runner. Longer on fewer cores. |
| **Source download** | ~142 MB | CrossOver 26.3 Wine source tarball. |

### Build Scripts

The repository provides `scripts/build-wine.sh` with the following steps:

```bash
./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # Configure 64-bit-only Wine
./scripts/build-wine.sh build      # Compile (make -j)
./scripts/build-wine.sh all        # Run all of the above in sequence
```yaml

---

## Game Requirements

| Requirement | Notes |
|-------------|-------|
| **Licensed copy of Arknights: Endfield** | You must own the game. This project does not provide game files. |
| **Gryphline launcher** | Download from [endfield.gryphline.com](https://endfield.gryphline.com). Install into the CrossOver bottle via the patched CrossOver app. |
| **DirectX 11 launch** | The game must be launched with `-force-d3d11` (via the Gryphline launcher's "Launch with DirectX 11" option). DirectX 12 does not work under CrossOver 26.3. |

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

---

## Optional but Recommended

| Component | Recommendation | Notes |
|-----------|----------------|-------|
| **Apple Game Porting Toolkit 4 (GPTK4)** | Highly recommended | Upgrades the bundled D3DMetal 3.0 → 4.0 for better performance and shader compilation. **Not bundled** — download from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) and apply manually or via the FineWine Patcher.app. Requires macOS 27-era software; treat as optional/advanced. |
| **Metal Performance HUD** | Optional | Enable via `METAL_HUD=1 ./scripts/create-bottle.sh` or the Patcher.app **Tools → Metal HUD…** for on-screen GPU metrics. |

> [!NOTE]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## What This Project Does NOT Provide

The following are **not** included in the repository or built artifacts. You must obtain them yourself under their own licenses:

- **CrossOver** (licensed, from CodeWeavers)
- **Wine** (source is patched, but the base Wine comes from CrossOver)
- **Apple's Game Porting Toolkit / D3DMetal** (evaluation-only software from Apple)
- **Arknights: Endfield** (licensed game from Gryphline/Hypergryph)
- **MoltenVK** source (bundled patched in the patcher app under Apache-2.0; see `patcher-app/README.md`)

Built artifacts (e.g. `FineWine Patcher.app`) bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**).

---

## Verification Checklist

Run these commands to confirm your environment meets the requirements before starting:

```bash

# 1. Apple Silicon

uname -m                    # should output: arm64
sysctl -n machdep.cpu.brand_string  # should show an Apple M-series chip

# 2. macOS version

sw_vers                     # ProductVersion should be 15 or newer

# 3. Rosetta 2

pgrep oahd                  # should return a process ID

# or:

sysctl -n sysctl.proc_translated  # 1 = Rosetta active (for x86 processes)

# 4. CrossOver 26.3

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# should output: 26.3

# 5. Xcode CLT

xcode-select -p             # should print a path like /Library/Developer/CommandLineTools

# 6. Homebrew

brew --version              # should print Homebrew version
brew --prefix               # should print /opt/homebrew on Apple Silicon

# 7. Build dependencies

which bison                 # should NOT be /usr/bin/bison
which mingw-w64             # or check brew list mingw-w64
which meson
which pkg-config
```yaml

---

## Troubleshooting Requirements Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `bison: version too old` | System `bison` 2.3 is being used instead of Homebrew's | Ensure `/opt/homebrew/bin` is before `/usr/bin` on your `PATH` |
| `CrossOver.app is version X, expected 26.3` | Wrong CrossOver version installed | Download and install CrossOver 26.3 from CodeWeavers |
| `softwareupdate: command not found` | Not running as administrator | Run with `sudo` or ensure you have admin privileges |
| `xcode-select: error: command line tools are already installed` | CLT already present | This is fine — proceed |
| Build fails with missing `clang`/`llvm` | `cx-llvm` bottle unavailable | Endfield is 64-bit only; you do **not** need `win32on64` or the patched CrossOver clang. Build 64-bit-only Wine with the standard toolchain. |
| `uname -m` returns `x86_64` | Running on Intel Mac | This project does not support Intel. Stop here. |

---

## Related Documentation

- **[Installation & Setup](installation.md)** — Full step-by-step guide: building patched Wine, deploying into CrossOver, creating the bottle, installing the game, and launching.
- **[Graphics & Performance](graphics-performance.md)** — Backend selection (D3DMetal / DXMT / DXVK), optional GPTK4 upgrade, and performance tuning.
- **[Hardware Specs & Real-World Performance](performance.md)** — Measured FPS, thermals, memory usage, and the MacBook Air warning.
- **[Technical Architecture](technical.md)** — Deep dive into Rosetta 2 fixes, anti-cheat patches, and the module swap architecture.
- **[Troubleshooting](troubleshooting.md)** — Common failures and fixes, including damaged bundle errors, white screens, and ACE driver errors.

---

> **Next step:** Once you have verified all requirements above, proceed to **[Installation & Setup](installation.md)** to build the patched Wine and deploy it into CrossOver.
