# Requirements — Endfield_FineWine

> **Getting Started · Endfield_FineWine wiki**
>
> This page lists every hardware, software, and dependency requirement to build, deploy, and run **Arknights: Endfield** on Apple Silicon macOS using the FineWine-patched CrossOver Wine. Read this page in full before starting — several requirements are order-sensitive, and missing any one will cause the build, the bottle, or the game itself to fail.

---

## 1. Overview

Endfield_FineWine is a set of patches to CrossOver's Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

| Component | Status | Notes |
|---|---|---|
| **Patched Wine modules** | Built by you | From this repository's patches + CrossOver 26.3 source |
| **CrossOver.app** | You provide | Licensed, version 26.3 from CodeWeavers |
| **Apple GPTK4 / D3DMetal** | Optional | Downloaded from Apple; never bundled |
| **Arknights: Endfield** | You provide | Licensed game, installed via Gryphline launcher |

---

## 2. Hardware Requirements

### 2.1 Minimum Hardware

| Requirement | Detail |
|---|---|
| **CPU architecture** | Apple Silicon (M-series) — M1, M2, M3, M4, or later |
| **CPU cooling** | Active cooling required (fans) |
| **Memory** | 16 GB unified memory (absolute minimum) |
| **Storage** | ~5 GB free for the build tree; additional space for the game bottle |

### 2.2 Recommended Hardware

| Requirement | Detail | Why |
|---|---|---|
| **Chip** | M4 Pro, M3 Pro, M4 Max, or M3 (base) | Best FPS targets; see [performance.md](../performance.md) |
| **Memory** | 24 GB+ unified memory | Comfortable headroom for game + macOS + background apps |
| **Mac model** | MacBook Pro, Mac Studio, or Mac mini | Actively cooled; sustained Rosetta 2 translation generates heavy heat |

### 2.3 Hardware That Is NOT Supported

> [!WARNING]
> **MacBook Air — OFF-LIMITS**
>
> MacBook Airs have **no active cooling fans**. Sustained CPU translation under Rosetta 2 generates intense, continuous heat, causing the device to severely thermal-throttle into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required** for this workload.

> [!WARNING]
> **Intel Macs — NOT SUPPORTED**
>
> The patched Wine is an **x86_64 build running under Rosetta 2**. Intel Macs do not run Rosetta 2 and cannot execute this build. There is no Intel support path planned.

---

## 3. Software Requirements

### 3.1 macOS

| Requirement | Version | Notes |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and macOS 26.5 |
| **Rosetta 2** | Required | Install with `softwareupdate --install-rosetta --agree-to-license` |

> [!IMPORTANT]
> Rosetta 2 is mandatory. The patched Wine is **x86_64** and runs under Rosetta 2 translation on Apple Silicon. Without Rosetta 2, the patched modules will not load.

### 3.2 CrossOver

| Requirement | Version | Source |
|---|---|---|
| **CrossOver** | **26.3** (licensed) | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) |

> [!IMPORTANT]
> **Version 26.3 specifically.** The swapped modules must match the build's Wine 11.0 ABI. Other CrossOver versions (including 27 Preview) have different Wine modules and are not guaranteed to work with this patch set.

### 3.3 Developer Tools

| Tool | Command / Source | Purpose |
|---|---|---|
| **Xcode Command Line Tools** | `xcode-select --install` | Compiler, headers, build tools |
| **Homebrew** | [brew.sh](https://brew.sh) | Package manager for build dependencies |
| **Homebrew prefix** | `/opt/homebrew` (Apple Silicon) | Standard Homebrew location on Apple Silicon |

### 3.4 Build Dependencies (Manual Build Only)

If you are building the patched Wine from source (rather than using the Patcher.app), install these via Homebrew:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

Additional useful packages:

```bash
brew install freetype gnutls molten-vk sdl2
```bash

> [!TIP]
> **Bison version matters.** Homebrew's `bison` must be **≥ 3.0** and must come **before** macOS's system `bison` (2.3) on your `PATH`. Verify with:
> ```bash
> which bison   # must NOT be /usr/bin/bison
> bison --version   # must report 3.x or higher
> ```

---

## 4. Game Requirements

| Requirement | Detail |
|---|---|
| **Game** | Licensed copy of **Arknights: Endfield** |
| **Launcher** | Gryphline launcher (from [endfield.gryphline.com](https://endfield.gryphline.com)) |
| **Installation method** | Into a CrossOver bottle named `Arknights Endfield` |
| **Renderer** | DirectX 11 (`-force-d3d11`) or Vulkan; DirectX 12 does not work |

> [!NOTE]
> You must own the game. This project provides compatibility patches only — it does not include game files, and it does not bypass or modify the game's anti-cheat.

---

## 5. Optional but Recommended Components

### 5.1 Apple Game Porting Toolkit 4 (GPTK4)

| Requirement | Detail |
|---|---|
| **GPTK4** | Optional, highly recommended for best performance |
| **macOS** | 27 (beta) era software; on macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version |
| **Source** | Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) |
| **File** | "Evaluation environment for Windows games 4.x" DMG |
| **Bundled?** | **No** — you must download and mount the DMG yourself; it is never redistributed |

> [!IMPORTANT]
> GPTK4 upgrades the separate **D3DMetal** backend. It is **not** loaded by DXMT, so it should not be expected to change DXMT FPS or shader translation behavior. See [graphics-performance.md](../graphics-performance.md#installing-gptk4-optional) for installation instructions.

### 5.2 NotProton (Steam Integration)

| Requirement | Detail |
|---|---|
| **Steam for macOS** | Installed (default path: `~/Library/Application Support/Steam`) |
| **NotProton** | Installed (default path: `~/Library/Application Support/notproton`) |
| **Patched CrossOver** | Built via `scripts/swap-into-crossover.sh` or Patcher app |

See [notproton.md](../notproton.md) for full integration instructions.

---

## 6. Disk Space & Time Estimates

| Item | Estimate | Notes |
|---|---|---|
| **Build tree** | ~5 GB | Source + build artifacts |
| **Build time** | ~10 min | On a 10-core M4 |
| **Build time (CI)** | 1.5–2.5 h | Cold build on the 3-vCPU CI runner |
| **Build time (manual)** | ~20–60 min | Varies by machine and core count |
| **Bottle + game** | Variable | Depends on game updates and DLC |

---

## 7. What Is NOT Required / NOT Provided

> [!NOTE]
> **Licensing scope — read carefully.**
>
> This repository's source does **not** include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](../patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK, and the game from their own sources, under their own licenses.

| Item | Provided by this repo? | You must obtain |
|---|---|---|
| CrossOver.app | ❌ No | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Apple GPTK4 / D3DMetal | ❌ No | [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) |
| Arknights: Endfield | ❌ No | [endfield.gryphline.com](https://endfield.gryphline.com) |
| Wine source | ❌ No | Fetched automatically by build scripts from CrossOver source |
| Patched Wine modules | ✅ Yes (built by you) | Via `scripts/build-wine.sh` |

---

## 8. System Verification Checklist

Before beginning installation, verify your system meets all requirements:

### 8.1 Check Apple Silicon and macOS Version

```bash

# Verify Apple Silicon

uname -m          # should output: arm64

# Verify macOS version

sw_vers           # should show 15.x or newer

# Verify chip model

sysctl -n machdep.cpu.brand_string
```bash

### 8.2 Check Rosetta 2

```bash

# Check if Rosetta 2 is installed

pgrep oahd >/dev/null && echo "Rosetta 2: installed" || echo "Rosetta 2: NOT installed"

# Install if missing (requires admin)

softwareupdate --install-rosetta --agree-to-license
```bash

### 8.3 Check CrossOver Version

```bash
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Should output: 26.3.x

```bash

### 8.4 Check Developer Tools

```bash

# Xcode CLT

xcode-select -p   # should print a path, not error

# Homebrew

brew --version    # should print version info

# Build dependencies

bison --version   # should be 3.0+
which bison       # should NOT be /usr/bin/bison
```bash

### 8.5 Check Available Disk Space

```bash
df -h ~/          # ensure ~5 GB+ free for build tree
```python

---

## 9. Installation Order Matters

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

**Correct order:**
1. Verify all requirements above are met
2. Build the patched Wine (`scripts/build-wine.sh all`)
3. Deploy into a copy of CrossOver (`scripts/swap-into-crossover.sh`)
4. Create the bottle (`scripts/create-bottle.sh`)
5. Install the Gryphline launcher into the bottle from the patched app
6. Launch the game from the patched app

If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and re-create them from `CrossOver_Endfield_Patch.app`.

---

## 10. Related Documentation

| Document | Relevance to Requirements |
|---|---|
| [installation.md](../installation.md) | Full step-by-step build, deploy, bottle, and launch instructions |
| [performance.md](../performance.md) | Hardware specs, real-world FPS targets, thermal behavior |
| [14-performance-on-16gb-macs.md](../14-performance-on-16gb-macs.md) | Measured requirements for 16 GB Macs |
| [graphics-performance.md](../graphics-performance.md) | GPTK4 installation and graphics backend requirements |
| [notproton.md](../notproton.md) | NotProton/Steam integration requirements |
| [troubleshooting.md](../troubleshooting.md) | Common requirement-related failures and fixes |

---

## 11. Troubleshooting Requirement Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| `CrossOver.app is version X, expected 26.3` | Wrong CrossOver version | Install CrossOver 26.3 from CodeWeavers |
| Rosetta 2 not installed | Missing Rosetta 2 | Run `softwareupdate --install-rosetta --agree-to-license` |
| `bison version too old` | System bison (2.3) taking precedence | Install `bison` via Homebrew and ensure `/opt/homebrew/bin` precedes `/usr/bin` on PATH |
| Build fails with missing dependencies | Homebrew packages not installed | Run `brew install bison mingw-w64 meson pkg-config` |
| Intel Mac detected | Wrong architecture | This project does not support Intel Macs |
| MacBook Air thermal throttling | No active cooling | Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) |

---

## 12. Next Steps

Once you have verified all requirements:

1. **Clone the repository:**
   ```bash
   git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

2. **Build the patched Wine:**
   ```bash
   ./scripts/build-wine.sh all
```bash

3. **Continue to [Installation & Setup](../installation.md)** for deployment, bottle creation, and game launch instructions.

---

> **Need help?** If your system meets all requirements above but you still encounter issues, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-f
