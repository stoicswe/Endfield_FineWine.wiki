# Endfield_FineWine — Installation Guide

**Arknights: Endfield on Apple Silicon macOS** via a custom-patched CrossOver Wine.

> **What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

⚠️ These patches for CrossOver are provided **as-is**. While they allow the Endfield anti-cheat to operate on macOS like it does on Windows, using this tool is your choice and you take on the associated risks.

- **Releases page (patcher downloads):** <https://github.com/stoicswe/Endfield_FineWine/releases>
- **Project website:** <https://endfield-finewine.web.app>

---

## Table of contents

1. [System requirements](#system-requirements)
2. [Prerequisites & dependency installation](#prerequisites--dependency-installation)
3. [Installation methods](#installation-methods)
  - [Method A — FineWine Patcher.app (recommended)](#method-a--finewine-patcherapp-recommended)
  - [Method B — Manual build from source](#method-b--manual-build-from-source)
  - [Method C — Steam via NotProton (optional)](#method-c--steam-via-notproton-optional)
4. [Create the bottle and install the game](#create-the-bottle-and-install-the-game)
5. [Run the game](#run-the-game)
6. [Verify the installation](#verify-the-installation)
7. [Post-install configuration](#post-install-configuration)
8. [Troubleshooting installation issues](#troubleshooting-installation-issues)
9. [Uninstall](#uninstall)
10. [Related documentation](#related-documentation)

---

## System requirements

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel Macs are not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required (the patched Wine is x86_64) |
| **CrossOver** | **26.3** specifically — the swapped modules must match its Wine 11.0 ABI. Licensed copy from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores (1.5–2.5 h cold on a 3-vCPU CI runner) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher into a CrossOver bottle |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 for best performance — see [graphics-performance](docs/graphics-performance.md) |

> [!WARNING]
> **MacBook Air is off-limits** (no active cooling). Expect ~90 °C thermals on actively cooled machines; performance is CPU + RAM bound, not GPU. See [docs/performance.md](docs/performance.md).

> [!NOTE]
> **Platform support:** this is a **macOS / Apple Silicon only** project. There is no Windows or Linux build, and no pip/conda/Docker distribution — "installing" means deploying the patched Wine modules into a copy of CrossOver. Docker is not applicable.

---

## Prerequisites & dependency installation

The repository itself declares **no package dependencies** (`Dependencies: []`), but the build/deploy toolchain needs the following. Install them first:

```bash

# 1. Rosetta 2 (required — the patched Wine is x86_64)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (if missing) — see https://brew.sh

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 4. CrossOver 26.3 — download and install from https://www.codeweavers.com/crossover (licensed)

```python

The build script installs its own Homebrew dependencies (`bison`, `mingw-w64`, `meson`, `pkg-config`, …) when you run `./scripts/build-wine.sh deps`.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Installation methods

### Method A — FineWine Patcher.app (recommended)

Use the **latest available release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Download** the latest `FineWine Patcher.app` release and open it (if Gatekeeper complains, right-click → **Open**).
2. On the main page, select your **CrossOver 26.3** app.
3. Choose one of:
  - **Create Patched Copy…** — produces the patched CrossOver on its own (`/Applications/CrossOver_Endfield_Patch.app`), with a progress window.
  - **Automated Setup…** — the whole fresh install from the selected CrossOver:
     1. creates the patched copy,
     2. optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to Apple's download page — it is never bundled; mount the *"Evaluation environment for Windows games …"* DMG first),
     3. asks you to download the Gryphline installer,
     4. lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default),
     5. creates the bottle in the patched app and starts the installer.
4. Continue to [Run the game](#run-the-game).

> [!TIP]
> The pat
