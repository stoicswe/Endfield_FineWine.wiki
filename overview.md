# Endfield_FineWine Wiki — Overview

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

Welcome to the **Endfield_FineWine** wiki. This is the home page for the project documentation.

FineWine lets you run **Arknights: Endfield** and other Windows games on Apple Silicon (ARM) Macs through a custom-patched Wine compatibility layer — no CrossOver required for the standalone app, and no Rosetta 2 needed for x64 code (it runs through FEX).

---

## What is FineWine?

FineWine is a gaming compatibility project for Apple Silicon macOS. It holds two related projects that share the goal of running Windows games — primarily **Arknights: Endfield** — on Mac:

| Project | What it is | Games supported | Needs CrossOver? | Needs Rosetta 2? | macOS | State |
|---|---|---|---|---|---|---|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime | Many; tested: Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II and more | No | No (x64 code runs through FEX) | 26 or newer | Beta |
| **FineWine Patcher** | App that patches a licensed copy of CrossOver | Arknights: Endfield only | Yes, 26.3 (or the ARM preview), licensed | Yes for the x64 variant | 15 or newer | Established way to play Endfield |

Both projects are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## FineWine (standalone)

A menu bar app that manages Wine prefixes, runs the programs installed in them, and makes a Mac app for each one. Its Wine runtime is built from this repository:

- Native ARM64 Wine
- FEX for x64 and 32-bit programs
- DXMT for Direct3D 10/11 on Metal
- MoltenVK for Vulkan and Direct3D 12

It is **not limited to Endfield**. Games tested with it so far include Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, and Cities: Skylines II.

### Quick start

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open it. FineWine lives in the menu bar; its manager window opens from there.
4. Choose **New Prefix** and give it a name. Keep **FineWine Defaults**, or pick one of your own profiles.
5. Right-click the prefix, choose **Run Installer…**, and select the game's Windows installer.
6. Start a program from the prefix's list or from the menu bar. Use **Make Shortcut App** to put it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

Already have the game in a CrossOver bottle? **Import CrossOver Bottle…** makes a FineWine prefix from a copy of it; the bottle itself is not changed.

> [!NOTE]
> 32-bit Windows programs run too, which is new: installers and ordinary programs have been tried, 32-bit games have not. See the [detailed readme](finewine-app/README.md).

---

## FineWine Patcher

An app that turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

The patcher supports **Arknights: Endfield only**. For other games, use [FineWine (standalone)](#finewine-standalone).

### Quick start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It creates the patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself, asks for the Gryphline installer, creates the bottle in the patched app, and starts the installer. **Create Patched Copy…** does only the first of these.
4. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

Building and deploying from the shell instead, without the app:

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

Full requirements, a manual (auditable) deployment, the bottle setup and launch options: [docs/installation.md](docs/installation.md). Problems: [docs/troubleshooting.md](docs/troubleshooting.md).

---

## Performance

**Patched CrossOver.** Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3: **120 FPS on Max settings** with **DXMT + `-force-d3d11`**, about 8–12 GB of RAM. A base M1–M4 with 16 GB reaches about 45–60 FPS on Medium/Low. Performance is bound by CPU and RAM more than by the GPU.

> [!NOTE]
> **MacBook Air is supported**, with **16 GB of RAM or more recommended**. It has no fan, so it throttles under sustained load: expect about 90 °C, and frame rates that start high and drop after several minutes of play. Lower settings, a frame-rate cap or MetalFX upscaling help it hold a steadier rate. A cooling pad or a hard, flat surface helps too. This applies to both FineWine and the patched CrossOver.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.
>
> **DLSS on DXMT depends on the DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield; use **TAAU** or **AMD FSR3** with it. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

**FineWine standalone.** Measured layer by layer, not yet as game frame rates: on an Apple M3, x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64. MSync, automatic MetalFX upscaling and Game Mode are on by default.

More performance documentation:

- [docs/performance.md](docs/performance.md) — FPS targets per chip, thermals, swap pressure and tuning for the patched CrossOver.
- [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) — 16 GB machines.

---

## Documentation index

| Document | What it covers |
|---|---|
| [installation.md](docs/installation.md) | Full requirements, building the patched Wine, deploying it into CrossOver (scripted + manual), creating the bottle, installing the game, running it, debug logging. |
| [troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …). |
| [technical.md](docs/technical.md) | How the CrossOver patches work: the two Rosetta 2 fixes, the anti-cheat port, the module swap, the graphics paths. |
| [graphics-performance.md](docs/graphics-performance.md) | Graphics backends (D3DMetal, DXMT, DXVK), Endfield's renderers, and the optional GPTK4 upgrade. |
| [finewine-runtime-format.md](docs/finewine-runtime-format.md) | Describing another Wine build so FineWine can use it. |
| [performance.md](docs/performance.md) | Hardware specs and real-world performance measurements. |
| [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, settings that play well. |
| [notproton.md](docs/notproton.md) | Running Arknights: Endfield through Steam with NotProton. |
| [patches/README.md](patches/README.md) | Every patch and where it came from. |
| [docs/project-information/](docs/project-information/) | Engineering write-ups, in the order the work was done. |

---

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

## ⚠️ Scope & ethics

Both FineWine and FineWine Patcher are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Related links

- **Repository:** [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases:** [github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **CrossOver:** [codeweavers.com/crossover](https://www.codeweavers.com/crossover)
- **Apple Game Porting Toolkit:** [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
