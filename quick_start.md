# Quick Start — Endfield_FineWine

Run **Arknights: Endfield** and other Windows games on an Apple Silicon Mac.

Endfield_FineWine is two projects that share one goal: running Windows games on Apple Silicon macOS without CrossOver or Rosetta 2 (where possible).

| Project | What it is | Best for | Needs CrossOver | Needs Rosetta 2 |
|---|---|---|---|---|
| **FineWine (standalone)** | A menu bar app with its own Wine runtime (native ARM64 Wine + FEX) | Many Windows games; tested with Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II and more | No | No |
| **FineWine Patcher** | An app that patches a licensed copy of CrossOver 26.3 | Arknights: Endfield only | Yes (26.3, licensed) | Yes (for the x64 variant) |

> [!IMPORTANT]
> Both projects are provided as-is. Neither bypasses anti-cheat: they change the Wine compatibility environment so the game's own anti-cheat services can run. Using them is your choice and the risk is yours. You must own the game. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Before You Begin

### System Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M1, M2, M3, M4 or later). Intel Macs are not supported. |
| **macOS** | macOS 15 (Sequoia) or newer. Tested on macOS 26.5 and macOS 27.0. |
| **Rosetta 2** | Required for the FineWine Patcher path. Install with: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Required only for the FineWine Patcher path: CrossOver 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Disk space** | ~5 GB for the build/tools; the game itself is several GB. |
| **The game** | A licensed copy of Arknights: Endfield, obtained through the official Gryphline launcher. |

> [!NOTE]
> **MacBook Air:** MacBook Air models have no active cooling fans. Sustained CPU translation under Rosetta 2 generates intense heat and causes thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is strongly recommended. This applies to both FineWine and the patched CrossOver.

---

## Choose Your Path

Not sure which to use? Start here.

| If you want to… | Use this path |
|---|---|
| Play **Arknights: Endfield** and you already own (or are willing to buy) CrossOver 26.3 | **[FineWine Patcher](#path-b-finewine-patcher-quick-start)** |
| Play **Arknights: Endfield** or other Windows games without buying CrossOver | **[FineWine (standalone)](#path-a-finewine-standalone-quick-start)** |
| Evaluate both before deciding | Try **FineWine (standalone)** first — it needs no CrossOver license. |

---

## Path A: FineWine (Standalone) — Quick Start

FineWine is a menu bar app that manages Wine prefixes, runs Windows programs installed in them, and can create a Mac app for each program. It includes its own Wine runtime built from this repository: native ARM64 Wine, FEX for x64 and 32-bit programs, DXMT for Direct3D 10/11 on Metal, and MoltenVK for Vulkan and Direct3D 12.

### Step 1: Download and Install

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip the archive.
3. Move `FineWine.app` to `/Applications`.

### Step 2: Open FineWine

1. Open `FineWine.app` from `/Applications` or Launchpad.
2. FineWine lives in the menu bar. Its manager window opens from the menu bar icon.

### Step 3: Create a Prefix

1. In the FineWine manager window, choose **New Prefix**.
2. Pick a profile:
  - **Standard** — for general Windows programs.
  - **Arknights: Endfield** — pre-configured for the game.
3. Give the prefix a name (e.g. `Arknights Endfield`).

### Step 4: Install the Game

1. Right-click the prefix and choose **Run Installer…**.
2. Select the game's Windows installer (the Gryphline launcher installer, downloaded from [endfield.gryphline.com](https://endfield.gryphline.com)).
3. Follow the installer. The programs it installs appear in the prefix's list.

### Step 5: Launch the Game

1. Start the program from the prefix's list or from the FineWine menu bar.
2. In the Gryphline launcher, choose **Launch with DirectX 11** from the dropdown next to Start (the game defaults to Vulkan/DX12, which does not work under CrossOver's Wine translation layer).

### Step 6: Make a Shortcut App (Optional)

1. Choose **Make Shortcut App** from the prefix or program context menu.
2. The app is placed in `~/Applications/FineWine` and appears in Finder, Launchpad, and the Dock.

> [!TIP]
> Already have the game in a CrossOver bottle? Choose **Import CrossOver Bottle…** to make a FineWine prefix from a copy of it. The original bottle is not changed.

> [!NOTE]
> 32-bit Windows programs run under FineWine too. Installers and ordinary programs have been tried; 32-bit games have not been extensively tested. See the [FineWine standalone readme](finewine-app/README.md) for details.

---

## Path B: FineWine Patcher — Quick Start

The FineWine Patcher turns a licensed copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield, including its ACE anti-cheat. Your original CrossOver is never changed.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Step 1: Install Prerequisites

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed).
2. Install Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

### Step 2: Download and Open the Patcher

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open the patcher app.

### Step 3: Run Automated Setup

1. Choose **Automated Setup…**.
2. The patcher:
  - Creates the patched copy at `/Applications/CrossOver_Endfield_Patch.app`.
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (you must download the GPTK DMG yourself from Apple; the repo cannot redistribute it).
  - Asks for the Gryphline installer.
  - Creates the `Arknights Endfield` bottle in the patched app.
  - Starts the installer.

> [!TIP]
> **Create Patched Copy…** does only the first step (creates the patched CrossOver copy) if you prefer to set up the bottle manually.

### Step 4: Launch the Game

1. Start the game from the Gryphline launcher in the **patched** app.
2. Choose **Launch with DirectX 11** from the dropdown next to Start.
3. See [docs/installation.md#5-run-the-game](docs/installation.md#5-run-the-game) for full launch details.

---

## Shell-Based Setup (Advanced)

Instead of the patcher app, you can build and deploy from the shell:

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle and install the launcher

./scripts/create-bottle.sh

# 4. Run the patched app

open /Applications/CrossOver_Endfield_Patch.app
```text

Full requirements, a manual (auditable) deployment, bottle setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Next Steps

After you have the game running, explore these topics:

| Topic | Document |
|---|---|
| Graphics backends (D3DMetal, DXMT, DXVK) and GPTK4 | [docs/graphics-performance.md](docs/graphics-performance.md) |
| Performance tuning, thermals, and 16 GB Macs | [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| Common failures and fixes | [docs/troubleshooting.md](docs/troubleshooting.md) |
| Technical architecture (Rosetta fixes, anti-cheat port, graphics pipeline) | [docs/technical.md](docs/technical.md) |
| Running through Steam with NotProton | [docs/notproton.md](docs/notproton.md) |
| FineWine runtime format (`runtime.json`) | [docs/finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Engineering write-ups | [docs/project-information/](docs/project-information/) |

---

## Troubleshooting

| Problem | Likely cause | What to do |
|---|---|---|
| `"CrossOver_Endfield_Patch is damaged and can't be opened"` | Broken code-signature seal | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. See [docs/troubleshooting.md](docs/troubleshooting.md). |
| Clicking a bottle program opens the **stock** CrossOver | Launcher stubs are bound to the original app | Delete stubs under `~/Applications/CrossOver/…` and re-create them from `CrossOver_Endfield_Patch.app`. |
| White / blank screen after a game update | Game reset its renderer to DirectX 12 | Launch with **Launch with DirectX 11** (or `-force-d3d11`). |
| ACE "driver error 13" | Patched modules not loading | Verify you launched the *patched* app and that the module swap completed. |
| Launcher window closes immediately | QtWebEngine renderer crash on the GUI path | Start the launcher through the `wine` command directly (see [docs/installation.md#5-run-the-game](docs/installation.md#5-run-the-game)). |
| `unityplayer.dll` missing or corrupt (error 1114) | D3D DLLs overwritten incorrectly | Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch via the Gryphline launcher. |
| Game stops launching after a late-2026 update | New `ACE-CORE*.sys` driver | Apply the `ace-core` patches; see [docs/project-information/14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md). |

For deeper issues, capture a failure log with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) and open an issue on GitHub.

---

## Scope & Ethics

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Project Badges

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
