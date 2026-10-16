# Requirements

Before you can run **Arknights: Endfield** on Apple Silicon with Endfield_FineWine, your system must meet the following requirements. This page covers hardware, software, and licensing prerequisites, plus the optional components that improve performance.

---

## Hardware Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel Macs are not supported.** |
| **Cooling** | An actively cooled Mac is required. **MacBook Air (any model) is off-limits** — see [Performance](performance.md#macbook-air--off-limits) for details. |
| **RAM** | 16 GB minimum; **24 GB or more recommended** for max settings. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for memory-constrained tuning. |
| **Disk Space** | ~5 GB for the build tree; additional space for CrossOver, the game, and the bottle. |

---

## Software Requirements

### macOS

| Requirement | Details |
|---|---|
| **macOS Version** | **15 (Sequoia) or newer** — tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required. Install with: `softwareupdate --install-rosetta --agree-to-license` |

### CrossOver

| Requirement | Details |
|---|---|
| **Version** | **CrossOver 26.3** specifically. The swapped Wine modules must match the build's Wine 11.0 ABI. |
| **License** | A licensed CrossOver install from [codeweavers.com](https://www.codeweavers.com/crossover). |

### Build Tools

These are needed only if you are building the patched Wine from source (the [Patcher.app](patcher-app/README.md) handles this automatically).

| Tool | Install Command |
|---|---|
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [Install from brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |

---

## Game and Licensing

| Component | Requirement |
|---|---|
| **Arknights: Endfield** | A licensed copy, installed via the Gryphline launcher into a CrossOver bottle. |
| **Gryphline Launcher** | Download from [endfield.gryphline.com](https://endfield.gryphline.com). |

---

## Optional: Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 is **highly recommended** for best performance (120 FPS, ~50% less RAM usage).

| Requirement | Details |
|---|---|
| **macOS** | GPTK4 requires **macOS 27 (Tahoe)** or newer. On macOS 26, use the bundled D3DMetal 3.0. |
| **Download** | Apple's "Evaluation environment for Windows games 4.x" DMG from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). Sign in with an Apple ID. |
| **Installation** | Mount the DMG and use the [Patcher.app](patcher-app/README.md) or `GPTK_DIR="/Volumes/<volume>/redist/lib/external" ./scripts/swap-into-crossover.sh` to install it. |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## Optional: Upscaling (DLSS, FSR3, TAAU)

| Upscaler | Backend | Notes |
|---|---|---|
| **DLSS** | D3DMetal or DXMT (with NGX fix) | D3DMetal presents an NVIDIA adapter; DXMT needs the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). |
| **AMD FSR3** | D3DMetal or DXMT | Works out of the box. |
| **TAAU** | D3DMetal or DXMT | Works out of the box. |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug** that causes a black screen in Endfield when using DLSS. Use **TAAU** or **AMD FSR3** with that build. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds) for details.

---

## Quick Check

To verify your system is ready:

```bash

# Check Apple Silicon

uname -m  # Should output: arm64

# Check macOS version

sw_vers

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Verify CrossOver version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```text

---

## Next Steps

Once your system meets these requirements:

1. **Use the Patcher.app** (recommended): Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and follow the guided setup.
2. **Manual build**: Follow the [Installation guide](installation.md) to build from source and deploy manually.

---

## Related Documentation

- [Installation & Setup](installation.md) — Full step-by-step build and deployment guide.
- [Graphics & Performance](graphics-performance.md) — Backend selection, GPTK4, and renderer configuration.
- [Troubleshooting](troubleshooting.md) — Common issues and fixes.
- [Technical Architecture](technical.md) — Deep dive into the patches and how they work.
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained optimization guide.
