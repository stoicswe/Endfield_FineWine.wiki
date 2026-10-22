# Requirements

This page lists the hardware, software, and game requirements for running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine provided by the Endfield_FineWine project.

> [!IMPORTANT]
> This project provides **patches and scripts only**. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game itself. You must bring your own licensed copies of each component.

---

## Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Processor** | Apple Silicon (M-series) | **Intel Macs are not supported.** The patched Wine is an x86_64 build that runs under Rosetta 2. |
| **Cooling** | Actively cooled Mac | MacBook Air is **off-limits** — no active cooling means severe thermal throttling under sustained Rosetta 2 translation. Use a MacBook Pro, Mac Studio, or Mac mini. |
| **Memory** | 16 GB unified memory (minimum) | 24 GB+ recommended. Endfield's GPU allocations (5–6 GB) share unified memory with the OS and game. |
| **Storage** | ~5 GB free | For the Wine build tree. Additional space is needed for the game installation itself. |
| **Display** | Retina / external display | High Resolution Mode in CrossOver causes a white screen — leave it off. |

### Tested Configurations

| Machine | Chip | RAM | macOS | Result |
|---------|------|-----|-------|--------|
| MacBook Pro | M4 Pro (12-core) | 24 GB | 27.0 | ~120 FPS Max settings (DXMT + `-force-d3d11`) |
| MacBook Pro | M3 (8-core) | 24 GB | 27.2 | ~45–60 FPS Custom settings |
| MacBook Pro | M4 (10-core) | 16 GB | 27.0 | Playable at Low/Medium; memory-limited |

> [!WARNING]
> **MacBook Air — OFF LIMITS.** Sustained CPU translation under Rosetta 2 generates intense, continuous heat. Without active cooling, the device will thermal-throttle into heavy stuttering, freezes, and stalls very quickly.

---

## Software Requirements

### Operating System

| Requirement | Version | Notes |
|-------------|---------|-------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required | The patched Wine is x86_64 and runs under Rosetta 2 translation. |

**Install Rosetta 2:**

```bash
softwareupdate --install-rosetta --agree-to-license
```python

### CrossOver

| Requirement | Version | Notes |
|-------------|---------|-------|
| **CrossOver** | **26.3** | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped Wine modules must match CrossOver 26.3's Wine 11.0 ABI. |

> [!IMPORTANT]
> CrossOver point builds that all report `26.3` can ship different Wine modules. If you encounter issues, note your exact build version:
> ```bash
> defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
> ```

### Development Tools

| Tool | Command | Notes |
|------|---------|-------|
| **Xcode Command Line Tools** | `xcode-select --install` | Required for compilers and build headers. |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon installs to `/opt/homebrew`. Used for build dependencies (bison, mingw-w64, meson, pkg-config, etc.). |

**Verify installation:**

```bash
xcode-select -p
brew --version
```bash

---

## Game Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Arknights: Endfield** | Licensed copy | You must own the game. This project does not provide game files. |
| **Gryphline Launcher** | Windows installer | Download from [endfield.gryphline.com](https://endfield.gryphline.com). Installed into the CrossOver bottle. |
| **Bottle Configuration** | Windows 11 64-bit | Created with the patched CrossOver app. Graphics backend: D3DMetal or DXMT. |

> [!NOTE]
> The Gryphline launcher is only needed to install and update the game. Once installed, launch `Endfield.exe` directly with `-force-d3d11` (see [installation.md](installation.md#5-run-the-game)).

---

## Optional but Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

| Component | Status | Notes |
|-----------|--------|-------|
| **GPTK4 / D3DMetal 4** | Highly recommended | Upgrades the D3DMetal backend from 3.0 to 4. Documented gains: ~120 FPS and ~50% RAM reduction on reference hardware. |

> [!IMPORTANT]
> Apple's GPTK is **evaluation-only software**. You must download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). It is never bundled or redistributed by this project.

- **macOS 27:** GPTK4 is the recommended configuration.
- **macOS 26:** CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed.
- GPTK4 only affects the separate D3DMetal backend; it does **not** change DXMT rendering behavior.

See [graphics-performance.md](graphics-performance.md#installing-gptk4-optional) for installation instructions.

---

## What This Project Does NOT Provide

The repository's source and documentation do **not** include:

- **CrossOver** — proprietary; obtain from CodeWeavers under your own license.
- **Wine** — LGPL-2.1-or-later; the project patches Wine source but does not redistribute binaries.
- **Apple's Game Porting Toolkit** — evaluation-only; download from Apple.
- **Arknights: Endfield** — proprietary game; obtain from Gryphline.
- **MoltenVK** — Apache-2.0; bundled in the patched Wine build artifacts only.

Built artifacts (e.g. `FineWine Patcher.app`) bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**). See [patcher-app/README.md](../patcher-app/README.md) for the corresponding-source offer.

---

## Verifying Your Setup

Run these checks before beginning installation:

### 1. Confirm Apple Silicon

```bash
uname -m

# Expected: arm64

```bash

If this returns `x86_64`, you are on an Intel Mac and **cannot** use this project.

### 2. Confirm macOS Version

```bash
sw_vers

# Expected: ProductName: macOS, ProductVersion: 27.0 (or 15+/26.5+)

```bash

### 3. Confirm Rosetta 2 is Installed

```bash
pgrep oahd

# If no output, Rosetta 2 is not installed. Run:

softwareupdate --install-rosetta --agree-to-license
```bash

### 4. Confirm CrossOver Version

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Expected: 26.3

```bash

### 5. Confirm Xcode CLT and Homebrew

```bash
xcode-select -p

# Expected: /Library/Developer/CommandLineTools

brew --version

# Expected: Homebrew version output

```text

---

## Build Time & Disk Space Estimates

| Item | Estimate | Notes |
|------|----------|-------|
| **Build tree disk space** | ~5 GB | Source, objects, and intermediate build artifacts. |
| **Build time (10-core M4)** | ~10 minutes | Warm build on a fast Apple Silicon Mac. |
| **Build time (fewer cores)** | 1.5–2.5 hours | Cold build on CI runners or older hardware. |
| **CrossOver swap** | ~1 minute | `scripts/swap-into-crossover.sh` copies and re-seals the bundle. |
| **Bottle creation** | ~5–10 minutes | Depends on disk speed and bottle size. |

---

## Troubleshooting Requirement Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `uname -m` returns `x86_64` | Intel Mac | This project does not support Intel. |
| macOS version < 15 | Too old | Upgrade to macOS 15 (Sequoia) or newer. |
| Rosetta 2 not installed | Missing translation layer | Run `softwareupdate --install-rosetta --agree-to-license`. |
| CrossOver version ≠ 26.3 | ABI mismatch | Install CrossOver 26.3 from CodeWeavers. The patched modules must match the Wine 11.0 ABI. |
| `xcode-select` fails | Missing CLT | Run `xcode-select --install`. |
| `brew: command not found` | Missing Homebrew | Install from [brew.sh](https://brew.sh). |
| Build fails with "bison version too old" | System bison (2.3) | Install `bison` via Homebrew and ensure it precedes `/usr/bin` on PATH. |

---

## Related Documentation

| Document | Relevance |
|----------|-----------|
| [installation.md](installation.md) | Full step-by-step build, deploy, bottle creation, and launch instructions. |
| [technical.md](technical.md) | Architectural deep dive on Rosetta fixes, anti-cheat ports, and graphics pipeline. |
| [graphics-performance.md](graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK) and optional GPTK4 installation. |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes during setup and gameplay. |
| [performance.md](performance.md) | Hardware specs, real-world FPS targets, and thermal behavior. |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured performance on memory-constrained 16 GB Macs. |

---

## Next Steps

Once you have verified all requirements above, proceed to:

1. **[Build the patched Wine](installation.md#1-build-the-patched-wine)** — `./scripts/build-wine.sh all`
2. **[Deploy into CrossOver](installation.md#2-deploy-into-crossover---scripted-recommended)** — `./scripts/swap-into-crossover.sh`
3. **[Create the bottle and install the game](installation.md#4-create-the-bottle-and-install-the-game)** — `./scripts/create-bottle.sh`
4. **[Run the game](installation.md#5-run-the-game)** — `./scripts/launch-endfield.sh`
