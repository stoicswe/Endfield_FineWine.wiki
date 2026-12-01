# Endfield_FineWine — Overview

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Endfield_FineWine** runs **Arknights: Endfield** — and many other Windows games — on an **Apple Silicon Mac**. It does this by changing the Wine environment so the game's own **ACE (Anti-Cheat Expert)** services run uninterrupted, the same category of compatibility work as Valve's Proton on Linux.

This page is the front door to the wiki. It explains what the project is, which of the two tools you want, and where to go next. If you just want to get a game running, jump to [Getting started](#getting-started).

> [!IMPORTANT]
> Both tools are provided **as-is**. Neither bypasses anti-cheat. Using them is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service. This project is **not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple, and it does **not** contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## What is this project?

The repository holds **two projects** that share one goal — running Windows games on Apple Silicon — but take different routes to get there:

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **What it is** | Its own menu bar app + its own Wine runtime | Patches a copy of your licensed CrossOver |
| **Games** | Many — tested: Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, and more | Arknights: Endfield only |
| **Needs CrossOver** | No | Yes — CrossOver 26.3 (or the ARM preview), licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes, for the x64 variant |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | The established way to play Endfield |
| **Details** | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

Project website: **[endfield-finewine.web.app](https://endfield-finewine.web.app)**

---

## Which tool should I use?

Not sure which path is right for you? Use this decision guide:

- **You only play Arknights: Endfield and want the most battle-tested setup** → use **[FineWine Patcher](#finewine-patcher)**. It is the established, well-verified way to play Endfield.
- **You want to run many different Windows games, or you don't own CrossOver, or you're on macOS 26+ and want the no-Rosetta path** → use **[FineWine (standalone)](#finewine-standalone)**.
- **You already have a CrossOver bottle with the game installed** → FineWine standalone can [import it](finewine-app/README.md); the original bottle is not changed.

---

## FineWine (standalone)

A menu bar app that manages Wine prefixes, runs the programs installed in them, and makes a Mac app for each one. Its Wine runtime is built from this repository: **native ARM64 Wine**, **FEX** for x64 and 32-bit programs, **DXMT** for Direct3D 10/11 on Metal, and **MoltenVK** for Vulkan and Direct3D 12.

It is **not limited to Endfield.** Games tested so far include **Arknights: Endfield**, **Control Resonant**, **Zenless Zone Zero**, **Genshin Impact**, **Cities: Skylines II**, and more.

### Quick start

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it, and move `FineWine.app` to `/Applications`.
2. Open it. FineWine lives in the menu bar; its manager window opens from there.
3. Choose **New Prefix**, pick a profile (Standard, or Arknights: Endfield), and give it a name.
4. Right-click the prefix, choose **Run Installer…**, and select the game's Windows installer. The programs it installs appear in the prefix's list.
5. Start a program from the list or the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it.

> [!NOTE]
> 32-bit Windows programs run too. Installers and ordinary programs have been tried; 32-bit games have not. See the [detailed readme](finewine-app/README.md).

Full build/architecture/licensing details: **[finewine-app/README.md](finewine-app/README.md)**.

---

## FineWine Patcher

An app that turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed. It supports **Arknights: Endfield only** — for other games, use [FineWine standalone](#finewine-standalone).

### Quick start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher with the bundle identifier of the app that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple's GPTK4 / D3DMetal 4 from a DMG you download yourself, asks for the Gryphline installer, creates the bottle, and starts the installer. **Create Patched Copy…** does only the first step.
4. Start the game from the Gryphline launcher's **Launch with DirectX 11** option ([docs/installation.md](docs/installation.md#5-run-the-game)).

Prefer the shell? Build and deploy without the app:

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

Full requirements, manual deployment, bottle setup, and launch options: **[docs/installation.md](docs/installation.md)**. Problems: **[docs/troubleshooting.md](docs/troubleshooting.md)**.

---

## How it works (the short version)

Endfield was previously rated *"Installs, Will Not Run"* on macOS because three independent layers blocked it:

1. **VMProtect / TenProtect ("tpshell")** protector in `EndfieldBase.dll`
2. **ACE anti-cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-CORE*.sys`)
3. **Graphics translation** (Unity IL2CPP rendering through D3DMetal / DXMT)

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, and a **surgical module swap** into CrossOver — only a few core Wine modules are replaced, and everything else (graphics, audio, fonts) stays stock CodeWeavers.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe backported functions"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 to Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```python

The two Rosetta fixes are general CrossOver-on-Apple-Silicon bugs (WineHQ bug 45083 is the reference) and are worth reporting to CodeWeavers.

For the full architecture — the module swap, the `LC_RPATH`/`cxcompatdb.so` dependency, the graphics pipeline, and DLSS behavior — see **[docs/technical.md](docs/technical.md)**.

---

## Requirements at a glance

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Apple Silicon (M-series) |
| **macOS** | 26 or newer | 15 (Sequoia) or newer |
| **Rosetta 2** | Not required | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | Not required | 26.3, licensed (or the ARM preview) |
| **RAM** | 16 GB+ recommended | 16 GB+ recommended |
| **Disk / time** | — | ~5 GB build tree; build takes ~20–60 min |
| **GPTK4** | Optional | Optional, recommended for best performance |

> [!NOTE]
> **MacBook Air is supported**, with **16 GB of RAM or more recommended**. It has no fan, so it throttles under sustained load — expect roughly 90 °C and frame rates that start high and drop after several minutes. Lower settings, a frame-rate cap, or MetalFX upscaling help it hold a steadier rate. This applies to both tools.

---

## Performance summary

**Patched CrossOver (FineWine Patcher).** Tested on an Apple **M4 Pro** (12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3: **~120 FPS on Max settings** with **DXMT + `-force-d3d11`**, using about 8–12 GB RAM. A base M1–M4 with 16 GB reaches about **45–60 FPS on Medium/Low**. Performance is bound by CPU and RAM more than the GPU.

**FineWine standalone.** Measured layer by layer (not yet as game frame rates): on an Apple M3, x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64.

More detail:

- [docs/performance.md](docs/performance.md) — FPS targets per chip, thermals, swap pressure, tuning.
- [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) — 16 GB machines and the memory-pressure freeze.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. Also, CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen with DLSS in Endfield — use **TAAU** or **AMD FSR3** with it. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Getting started

Pick your path and follow the guide:

- **FineWine Patcher (Endfield only):**
  1. [docs/installation.md](docs/installation.md) — build, deploy, create the bottle, install, and run.
  2. [docs/graphics-performance.md](docs/graphics-performance.md) — the DirectX 11 rule, backends, and the optional GPTK4 upgrade.
  3. [docs/troubleshooting.md](docs/troubleshooting.md) — when something goes wrong.
- **FineWine (standalone, many games):**
  1. [finewine-app/README.md](finewine-app/README.md) — build, architecture, and licensing.
  2. [docs/finewine-runtime-format.md](docs/finewine-runtime-format.md) — describing another Wine build so FineWine can use it.
- **Running Endfield through Steam:** [docs/notproton.md](docs/notproton.md) — Steam Play via NotProton.

---

## Documentation map

The wiki is organized so you can go as deep as you like. Start with the user guides; the engineering write-ups are there when you want the *why*.

### User guides

| Doc | What it covers |
|---|---|
| [docs/installation.md](docs/installation.md) | Requirements, building the patched Wine, deploying into CrossOver, creating the bottle, installing and running the game, debug logging. |
| [docs/graphics-performance.md](docs/graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal / DXMT / DXVK), and the optional GPTK4 upgrade. |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, and more). |
| [docs/performance.md](docs/performance.md) | Hardware specs and real-world performance. |
| [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Memory-constrained Macs and the memory-pressure freeze. |
| [docs/notproton.md](docs/notproton.md) | Running Endfield through Steam with NotProton. |

### How it works — the solution

| Doc | What it covers |
|---|---|
| [docs/technical.md](docs/technical.md) | The full architecture: the two Rosetta fixes, the anti-cheat port, the module swap, the graphics paths. |
| [docs/project-information/13-working-solution.md](docs/project-information/13-working-solution.md) | The complete story of what worked, with the operational gotchas learned after it ran. |
| [docs/project-information/14-ace-core-reg
