# Requirements

This page lists the hardware, software, and game requirements for building and running **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine from the [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) project.

Use this page to verify your system is ready before following the [installation guide](installation.md).

---

## Overview

Endfield_FineWine provides patches for CrossOver's Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you must bring your own licensed copies of each.

> [!IMPORTANT]
> These patches are provided as-is. Using this tool is your choice, and you take on the risks associated with running the game in an unsupported configuration (see [LICENSE](LICENSE) and the [scope & ethics note](README.md#scope--ethics)).

---

## Hardware Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | **Intel Macs are not supported.** The patched Wine is x86_64 and runs under Rosetta 2. |
| **Chip family** | M1, M2, M3, M4 (Pro/Max/Ultra included) | Tested on M4 Pro, M3, and base M4. |
| **Memory (RAM)** | 16 GB minimum; 24 GB+ recommended | Unified memory is shared between the system, game, and GPU allocations (5–6 GB VRAM). |
| **Cooling** | Active cooling required | **MacBook Air is off-limits** — no active cooling leads to severe thermal throttling, stuttering, and freezes. Use a MacBook Pro, Mac Studio, or Mac mini. |
| **Disk space** | ~5 GB free | For the build tree and patched CrossOver copy. |

### Real-World Performance Context

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3:

- **~120 FPS** on Max settings using DXMT + `-force-d3d11`
- ~8–12 GB RAM usage
- Expect ~90 °C thermals under sustained play

Performance is **CPU and RAM bound**, not GPU bound. See [performance.md](performance.md) for per-chip FPS targets and optimisation tips.

---

## Software Requirements

| Component | Requirement | Install / Verify |
|-----------|-------------|------------------|
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | Required | `xcode-select --install` |
| **Homebrew** | Required | [brew.sh](https://brew.sh) (Apple Silicon: `/opt/homebrew`) |
| **Git** | Required (via Xcode CLT or Homebrew) | `git --version` |

### CrossOver Version Note

CrossOver **26.3** is required because the swapped Wine modules must match the build's Wine 11.0 ABI. Other CrossOver point builds may all report `26.3` but ship different Wine modules, which can cause mismatches. If a previous FineWine release worked for you, cross-check against it when reporting issues.

---

## Game Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Game** | Licensed Arknights: Endfield | You must own the game. |
| **Launcher** | Gryphline launcher | Download from [endfield.gryphline.com](https://endfield.gryphline.com) |
| **Install location** | CrossOver bottle | Installed via the Gryphline launcher into a CrossOver bottle named `Arknights Endfield` |

The project does **not** contain or redistribute the game. You bring your own licensed copy.

---

## Optional but Recommended

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **GPTK4 / D3DMetal 4** | Apple Game Porting Toolkit 4 | Highly recommended for best performance (120 FPS, ~50% RAM reduction on reference hardware). Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). Never bundled or redistributed by this project. |
| **24 GB+ RAM** | Recommended | Provides comfortable headroom for unified memory pressure. |

> [!IMPORTANT]
> GPTK4 is **not** a DXMT dependency. DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## Not Supported

The following configurations are explicitly **not supported**:

- **Intel Macs** — Apple Silicon (M-series) only.
- **macOS older than 15 (Sequoia)** — Rosetta 2 behavior and Wine compatibility are not guaranteed.
- **CrossOver versions other than 26.3** — module ABI matching is required for the surgical swap.
- **MacBook Air (any chip)** — no active cooling; sustained Rosetta 2 translation causes severe thermal throttling.
- **DirectX 12** — fails under CrossOver 26.3 (`vkd3d` cannot compile DXIL/SM6 shaders). Use DirectX 11 (`-force-d3d11`) or Vulkan.

---

## Verify Your System

Run these commands in Terminal to confirm your machine meets the requirements:

### 1. Check Apple Silicon

```bash
uname -m

# Expected: arm64

sysctl -n machdep.cpu.brand_string

# Expected: Apple M-series (e.g., "Apple M4 Pro")

```bash

### 2. Check macOS version

```bash
sw_vers

# Expected: ProductVersion: 15.x or newer

```bash

### 3. Check Rosetta 2

```bash
/usr/bin/pgrep oahd >/dev/null && echo "Rosetta 2 appears installed" || echo "Rosetta 2 NOT installed"

# If missing:

softwareupdate --install-rosetta --agree-to-license
```bash

### 4. Check CrossOver 26.3

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# Expected: 26.3

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Expected: wine-11.0 (CrossOver 26.3 ABI)

```bash

### 5. Check Xcode CLT and Homebrew

```bash
xcode-select -p

# Expected: /Library/Developer/CommandLineTools (or similar path)

brew --version

# Expected: Homebrew version output

```bash

### 6. Check available disk space

```bash
df -h /Applications | tail -1

# Ensure ~5 GB free for the build tree

```bash

---

## Build Time Estimates

| Mac Chip | Cores | Estimated Build Time |
|----------|-------|----------------------|
| M4 Pro / M4 Max | 10+ cores | ~10 minutes |
| M3 Pro / M4 | 8–10 cores | ~20–40 minutes |
| Base M1 / M2 / M3 | 8 cores | ~1–2 hours |
| CI runner (3 vCPU) | 3 cores | 1.5–2.5 hours (cold build) |

Build scripts render a live dashboard in the terminal (step checklist, progress bars, scrolling log tail). Full logs are written to `build/<step>.log`. Set `NO_UI=1` to force plain log output for piped/CI usage.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [README](README.md) | Project overview, quick start, license, and credits |
| [installation.md](installation.md) | Full step-by-step build, deploy, bottle setup, and launch instructions |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [performance.md](performance.md) | Hardware specs, real-world performance, and optimisation tips |
| [graphics-performance.md](graphics-performance.md) | Graphics backends (D3DMetal, DXMT, DXVK) and optional GPTK4 upgrade |
| [technical.md](technical.md) | Technical architecture deep dive |

---

## Next Steps

Once you have verified that your system meets all requirements above, proceed to the [installation guide](installation.md) to:

1. Build the patched Wine from source
2. Deploy it into a copy of CrossOver 26.3
3. Create the `Arknights Endfield` bottle
4. Install the game via the Gryphline launcher
5. Launch and play
