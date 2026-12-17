# Quick Start — FineWine

Run **Arknights: Endfield** and other Windows games on Apple Silicon Macs. FineWine comes in two forms:

- **[FineWine (standalone)](#path-a-finewine-standalone-quick-start)** — a menu bar app with its own Wine runtime. Runs many games, needs no CrossOver and no Rosetta 2. macOS 26 or newer.
- **[FineWine Patcher](#path-b-finewine-patcher-quick-start)** — patches a licensed copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run. Endfield only. macOS 15 or newer.

> [!WARNING]
> Both are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Before You Begin

### System requirements

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| Mac | Apple Silicon (M-series) | Apple Silicon (M-series) |
| macOS | 26 or newer | 15 or newer |
| CrossOver | Not required | **26.3**, licensed |
| Rosetta 2 | Not required | **Required** |
| RAM | 8 GB+ (16 GB recommended) | 16 GB recommended |
| Disk space | ~2 GB for the app | ~5 GB for the build tree (or use the Patcher app) |

### Choose your path

| If you want to… | Use |
|---|---|
| Play many Windows games with a simple menu bar app | **FineWine (standalone)** |
| Play Arknights: Endfield with the established, most-tested setup | **FineWine Patcher** |
| Avoid installing CrossOver or Rosetta 2 | **FineWine (standalone)** |
| Already own a licensed CrossOver 26.3 | **FineWine Patcher** |

Not sure? Start with **FineWine (standalone)** — it is the simplest path and works for Endfield plus many other games.

---

## Path A: FineWine (standalone) — Quick Start

FineWine is a menu bar app that manages Wine prefixes, runs installed programs, and can make a Mac app for each game.

### Step 1 — Download and install

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.

### Step 2 — Open FineWine

1. Open `FineWine.app` from `/Applications`.
2. FineWine lives in the menu bar. Its main window opens from there.

### Step 3 — Create a prefix

A *prefix* is a Windows environment where a game is installed.

1. In the FineWine window, click **Add New** (**+**) in the toolbar.
2. Choose **New Prefix**.
3. Give it a name (for example, `Endfield`).
4. Keep **FineWine Defaults** or pick one of your own profiles. What a game needs is applied automatically.

### Step 4 — Install a game

1. Right-click the prefix and choose **Run Installer…**.
2. Select the game's Windows installer (for example, the Gryphline installer for Endfield).
3. The programs it installs appear in the prefix's list.

### Step 5 — Run the game

1. Start a program from the prefix's list or from the menu bar.
2. To make it available from Finder, Launchpad and the Dock, right-click the program and choose **Make Shortcut App**. It is placed in `~/Applications/FineWine`.

### Already have the game in CrossOver?

Use **Add New → Import CrossOver Bottle…** to make a FineWine prefix from a copy of a CrossOver bottle. The bottle itself is not changed.

> [!NOTE]
> 32-bit Windows programs run too: installers and ordinary programs have been tried, 32-bit games much less so. See the [detailed readme](finewine-app/README.md).

---

## Path B: FineWine Patcher — Quick Start

The FineWine Patcher turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Step 1 — Install CrossOver 26.3 and Rosetta 2

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed).
2. Install Rosetta 2:

   ```bash
   softwareupdate --install-rosetta --agree-to-license
   ```

### Step 2 — Download and open the Patcher

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open it.

### Step 3 — Run Automated Setup

1. Choose **Automated Setup…**. It:
   - creates the patched copy, `/Applications/CrossOver_Endfield_Patch.app`;
   - optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself;
   - asks for the Gryphline installer, creates the bottle in the patched app and starts the installer.

   **Create Patched Copy…** does only the first of these.

2. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com) if you haven't already.
3. When prompted, select the Gryphline installer. The bottle (`Arknights Endfield`) is created and the installer starts.

### Step 4 — Run the game

1. Start the game from the Gryphline launcher in the **patched** app.
2. Choose **Launch with DirectX 11** from the dropdown next to Start.

> [!TIP]
> The Patcher app can also handle the optional GPTK4 / D3DMetal 4 upgrade. Mount Apple's *"Evaluation environment for Windows games …"* DMG, and the Patcher's optional GPTK4 step installs it into the copy it creates. Nothing is bundled or redistributed; the app reads the DMG you supplied.

### Shell alternative (without the Patcher app)

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```

Full requirements, a manual (auditable) deployment, the bottle setup and launch options: **[docs/installation.md](docs/installation.md)**. Problems: **[docs/troubleshooting.md](docs/troubleshooting.md)**.

---

## Performance at a Glance

### Patched CrossOver

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

| Configuration | Expected FPS |
|---|---|
| Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1–M4 with 16 GB, Medium/Low | ~45–60 FPS |

Performance is bound by CPU and RAM more than by the GPU.

### FineWine standalone

Measured layer by layer on an Apple M3: x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64. MSync, automatic MetalFX upscaling and Game Mode are on by default.

> [!NOTE]
> **MacBook Air is supported**, with **16 GB of RAM or more recommended**. It has no fan, so it throttles under sustained load: expect about 90 °C, and frame rates that start high and drop after several minutes of play. Lower settings, a frame-rate cap or MetalFX upscaling help it hold a steadier rate, and so does a cooling pad or a hard, flat surface. This applies to both FineWine and the patched CrossOver.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.
>
> **DLSS on DXMT depends on the DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that gives a black screen in Endfield; use **TAAU** or **AMD FSR3** with it.

More on performance:

- [docs/performance.md](docs/performance.md) — FPS targets per chip, thermals, swap pressure and tuning for the patched CrossOver.
- [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) — 16 GB machines.
- [docs/project-information/22-performance.md](docs/project-information/22-performance.md) and [docs/project-information/29-performance-analysis.md](docs/project-information/29-performance-analysis.md) — the FineWine runtime's measurements.

---

## Troubleshooting

### Common issues

| Symptom | Likely cause | What to do |
|---|---|---|
| Launcher opens and immediately closes | QtWebEngine renderer crash on the GUI path | Start the launcher through `wine --cx-app` instead (see [installation.md §5](docs/installation.md#5-run-the-game)) |
| Game stops launching after an update | Renderer reset to DirectX 12 | Run with **Launch with DirectX 11** (passes `-force-d3d11`) |
| Old shortcut opens stock CrossOver | Bundle identifier baked into old launcher | Delete stubs under `~/Applications/CrossOver/…` and re-create from the patched app |
| White or blank screen | DirectX 12 or DXMT swapchain issue | Use DirectX 11; see [troubleshooting.md](docs/troubleshooting.md#white-or-blank-screen-very-common-after-a-game-update) |
| Freeze with sound still playing | Memory-pressure freeze (16 GB Macs) | Force-quit, free memory, relaunch |
| `CrossOver_Endfield_Patch is damaged` | Broken code signature seal | Re-run `./scripts/swap-into-crossover.sh` to re-seal |

### Capturing logs

To capture logs for a bug report, see **[Debug logging](docs/installation.md#debug-logging)**. For anything not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) and open an issue.

---

## Next Steps

| For | Read |
|---|---|
| Patched CrossOver: setup and problems | [installation.md](docs/installation.md), [troubleshooting.md](docs/troubleshooting.md), [graphics-performance.md](docs/graphics-performance.md) |
| Patched CrossOver: how it works | [technical.md](docs/technical.md) — the two Rosetta 2 fixes, the anti-cheat port, the module swap, the graphics paths |
| FineWine standalone | [finewine-app/README.md](finewine-app/README.md) |
| Using another Wine build in FineWine | [finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Patches and scripts | [patches/README.md](patches/README.md), [scripts/README.md](scripts/README.md) |
| Engineering write-ups | [docs/project-information/](docs/project-information/README.md) |
| Contributing | [CONTRIBUTING.md](CONTRIBUTING.md) |

---

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).