# Requirements — Endfield_FineWine (Getting Started)

This page lists every hardware, software, and account requirement needed to build, deploy, and run **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine from the Endfield_FineWine project.

> **Scope:** These requirements cover the full Getting Started workflow: building the patched Wine, swapping it into CrossOver, creating the game bottle, installing the game via the Gryphline launcher, and launching. Optional performance upgrades (GPTK4, DXMT tuning) are noted where relevant.

---

## 1. At a Glance

| Category | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel Macs are **not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed) | Must match the Wine 11.0 ABI of the patched build |
| **Xcode CLT** | Required | `xcode-select --install` |
| **Homebrew** | Required | [brew.sh](https://brew.sh) |
| **Disk space** | ~5 GB | For the build tree |
| **Build time** | ~10–60 min | Depends on CPU core count |
| **Game** | Licensed Arknights: Endfield | Installed via the Gryphline launcher |
| **GPTK4** | Optional, recommended | Apple Game Porting Toolkit 4 |

---

## 2. Hardware Requirements

### Supported Macs

Endfield_FineWine builds and runs **x86_64 Wine under Rosetta 2**, so only Apple Silicon Macs are supported.

| Chip family | Support status | Notes |
|---|---|---|
| **M1** | ✅ Supported | Base M1 / M1 Pro / M1 Max / M1 Ultra |
| **M2** | ✅ Supported | Base M2 / M2 Pro / M2 Max / M2 Ultra |
| **M3** | ✅ Supported | Base M3 / M3 Pro / M3 Max |
| **M4** | ✅ Supported | Base M4 / M4 Pro / M4 Max |
| **Intel** | ❌ Not supported | No Rosetta 2; no x86_64 translation layer |

### Memory (RAM)

| Configuration | Experience |
|---|---|
| **16 GB** | Playable at Low/Medium settings; memory is the limiting factor. See [14-performance-on-16gb-macs.md](../project-information/14-performance-on-16gb-macs.md). |
| **24 GB+** | Recommended. Tested reference machine: M4 Pro with 24 GB unified memory (~120 FPS on Max settings with DXMT). |

> **Unified memory note:** On Apple Silicon, GPU VRAM and system RAM share the same pool. Endfield can allocate 5–6 GB of GPU memory, which comes directly out of your total unified memory. Close browsers, Discord, and other heavy apps before launching.

### Cooling

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Air models have no active cooling fans. Sustained Rosetta 2 CPU translation generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, or Mac mini) is required.

Expected thermals on actively cooled machines: ~90 °C under sustained play. This is normal; Apple Silicon throttles at 100–105 °C.

---

## 3. Software Requirements

### macOS

| Version | Status |
|---|---|
| **macOS 15 (Sequoia)** | Minimum supported |
| **macOS 26.5** | Tested |
| **macOS 27.0** | Tested (reference platform) |

Check your version:
```bash
sw_vers
```bash

### Rosetta 2

The patched Wine is an **x86_64 build** that runs under Apple's Rosetta 2 translation layer. Rosetta 2 must be installed and licensed before building or running.

**Install Rosetta 2:**
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

**Verify it is installed:**
```bash
/usr/bin/pgrep oahd
```bash
If the process is running, Rosetta 2 is active.

### CrossOver

| Requirement | Detail |
|---|---|
| **Version** | **26.3** specifically |
| **License** | Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **ABI match** | The swapped Wine modules must match CrossOver 26.3's Wine 11.0 ABI |

> **Why 26.3?** The patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are built against CrossOver 26.3's Wine 11.0. Using a different CrossOver version will cause ABI mismatches and crashes.

Check your installed version:
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### Xcode Command Line Tools

Required for compilers, headers, and build tooling.

**Install:**
```bash
xcode-select --install
```bash

**Verify:**
```bash
xcode-select -p

# Should print: /Library/Developer/CommandLineTools

```bash

### Homebrew

Required for build dependencies (bison, mingw-w64, meson, pkg-config, etc.).

**Install (if not already present):**
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

On Apple Silicon, Homebrew installs to `/opt/homebrew`. Ensure it is early in your `PATH`.

**Verify:**
```bash
brew --version
```bash

---

## 4. Build Requirements

### Disk Space

| Component | Approximate size |
|---|---|
| Wine source tree | ~142 MB (download) |
| Build tree (intermediate objects) | ~5 GB |
| Final patched modules | A few hundred MB |
| CrossOver copy (for swap) | Several GB |

Ensure you have at least **5 GB of free space** on the volume where you clone the repository and run the build.

### Build Time

| Machine | Estimated build time |
|---|---|
| M4 Pro (10-core+) | ~10 minutes |
| M1 / M2 / M3 (fewer cores) | 20–60 minutes |
| CI runner (3 vCPU) | 1.5–2.5 hours (cold build) |

### Build Dependencies

The build script installs these automatically via Homebrew, but you can pre-install them:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> **Note:** macOS ships with `bison 2.3`, which is too old. Homebrew's `bison` (≥3.0) must be first on your `PATH`, or `configure` will fail with "Your bison version is too old."

---

## 5. Game Requirements

### Licensed Copy of Arknights: Endfield

You must own a licensed copy of the game. This project does **not** contain or redistribute the game.

**Download:** [endfield.gryphline.com](https://endfield.gryphline.com)

### Gryphline Launcher

The game is installed and updated through the **Gryphline launcher** (`Launcher.exe` / `Games.exe`), which runs inside a CrossOver bottle.

- Install the Windows launcher into the `Arknights Endfield` bottle.
- Log in with your Gryphline account.
- Let the launcher download the game files.

> **Launcher note:** The Gryphline launcher's Chromium/QtWebEngine renderer crashes when started from CrossOver's GUI *Start* button. Use the double-clickable **`Arknights Endfield.app`** created by the installer (or `scripts/make-launcher-app.sh`), which launches via the direct `wine --cx-app` path. See [15-launcher-qtwebengine-crash.md](../project-information/15-launcher-qtwebengine-crash.md).

---

## 6. Optional but Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 upgrades CrossOver's bundled D3DMetal 3.0 to D3DMetal 4, improving DirectX 12 → Metal translation and MetalFX frame generation.

| Detail | Value |
|---|---|
| **Required?** | No (optional) |
| **Recommended?** | Yes, for best performance |
| **macOS** | 27-era software; best on macOS 27 |
| **Source** | Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) |
| **Redistribution** | Not allowed — you must download and mount the DMG yourself |

Apply it with:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

See [graphics-performance.md](../graphics-performance.md#installing-gptk4-optional) for full instructions.

---

## 7. What Is NOT Required / NOT Supported

| Item | Status | Reason |
|---|---|---|
| **Intel Macs** | ❌ Not supported | No Rosetta 2; x86_64 Wine cannot run natively |
| **CrossOver 26.2 or earlier** | ❌ Not supported | ABI mismatch with patched Wine 11.0 modules |
| **CrossOver 27+** | ⚠️ Untested | May work but not validated; pin to 26.3 |
| **Wine (standalone)** | ❌ Not used | This project patches CrossOver's Wine specifically |
| **Apple GPTK (bundled)** | ❌ Not bundled | License restrictions; you supply it optionally |
| **CrossOver (bundled)** | ❌ Not bundled | You must provide your own licensed copy |
| **Arknights: Endfield (bundled)** | ❌ Not bundled | You must provide your own licensed copy |
| **32-bit bottles** | ❌ Not supported | Endfield is 64-bit only; build is 64-bit-only Wine |

---

## 8. Verify Your System Before Starting

Run this checklist before cloning the repository:

```bash

# 1. Confirm Apple Silicon

uname -m

# Expected: arm64

# 2. Confirm macOS version

sw_vers

# Expected: macOS 15 or newer

# 3. Confirm Rosetta 2

/usr/bin/pgrep oahd

# Should return a PID

# 4. Confirm CrossOver 26.3

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: wine-11.0 (CrossOver 26.3)

# 5. Confirm Xcode CLT

xcode-select -p

# 6. Confirm Homebrew

brew --version

# 7. Confirm free disk space (5 GB+)

df -h /
```text

If any check fails, resolve it before proceeding to [installation.md](../installation.md).

---

## 9. Related Documentation

| Document | Relevance |
|---|---|
| [installation.md](../installation.md) | Full build, deploy, bottle, and launch instructions |
| [graphics-performance.md](../graphics-performance.md) | Graphics backends, DXMT/D3DMetal, and optional GPTK4 upgrade |
| [troubleshooting.md](../troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [14-performance-on-16gb-macs.md](../project-information/14-performance-on-16gb-macs.md) | Memory-constrained Mac performance and settings |
| [technical.md](../technical.md) | Deep dive into the patch architecture and graphics pipeline |
| [README.md](../README.md) | Project overview, quick start, and license |

---

## 10. Next Steps

Once your system meets all requirements above, proceed to:

1. **[Installation & setup](../installation.md)** — build the patched Wine, swap it into CrossOver, create the bottle, and install the game.
2. **[Graphics & performance](../graphics-performance.md)** — choose your backend (DXMT recommended) and optionally install GPTK4.
3. **[Troubleshooting](../troubleshooting.md)** — if something goes wrong during setup or launch.

> **Ethics reminder:** This project provides compatibility patches only. It does not bypass anti-cheat, modify game logic, or grant in-game advantages. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See the [LICENSE](../LICENSE) and the project README for details.
