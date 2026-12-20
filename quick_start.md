# FineWine Quick Start

Run **Arknights: Endfield** and other Windows games on an Apple Silicon Mac.

FineWine is two projects that share that goal:

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **What it is** | A menu bar app with its own Wine runtime | An app that patches a copy of CrossOver you own |
| **Games** | Many; tested include Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft and Roblox | Arknights: Endfield only |
| **Needs CrossOver** | No | Yes, 26.3 (or the ARM preview), licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes, for the x64 variant |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | The established way to play Endfield |

> [!WARNING]
> Both are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Choose Your Path

| If you want to... | Start with |
|---|---|
| Run many Windows games with no extra software | [FineWine (standalone)](#quick-start-finewine-standalone) |
| Play Arknights: Endfield with the most tested setup | [FineWine Patcher](#quick-start-finewine-patcher) |
| Already have the game in a CrossOver bottle | [FineWine (standalone) → Import CrossOver Bottle](#import-a-crossover-bottle) |

---

## Quick Start: FineWine (standalone)

FineWine is a menu bar app that manages Wine prefixes, runs the programs installed in them, and makes a Mac app for each one. It needs no CrossOver and no Rosetta 2.

### 1. Download and install

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open it. FineWine lives in the menu bar; its main window opens from there.

### 2. Create a prefix

1. Click **Add New** (**+**) in the window's toolbar and choose **New Prefix**.
2. Give it a name.
3. Keep **FineWine Defaults** or pick one of your own profiles. What a game needs (Arknights: Endfield's included) is applied automatically.

### 3. Install a game

1. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer.
2. The programs it installs appear in the prefix's list.

### 4. Launch the game

- Start a program from the list or from the menu bar.
- **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock.

### 5. Import an existing CrossOver bottle (optional)

Already have the game in a CrossOver bottle?

1. Click **Add New** (**+**) → **Import CrossOver Bottle…**
2. FineWine makes a prefix from a copy of it; the bottle itself is not changed.

> [!NOTE]
> 32-bit Windows programs run too: installers and ordinary programs have been tried, 32-bit games much less so. See the [detailed readme](finewine-app/README.md).

---

## Quick Start: FineWine Patcher

FineWine Patcher turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### 1. Install prerequisites

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed).
2. Install Rosetta 2:

   ```bash
   softwareupdate --install-rosetta --agree-to-license
   ```

3. Install Xcode Command Line Tools:

   ```bash
   xcode-select --install
   ```

### 2. Download and open the Patcher

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
2. Choose **Automated Setup…**. It:
   - creates the patched copy, `/Applications/CrossOver_Endfield_Patch.app`;
   - optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself;
   - asks for the Gryphline installer, creates the bottle in the patched app and starts the installer.

   **Create Patched Copy…** does only the first of these.

### 3. Create the bottle and install the game

> [!IMPORTANT]
> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app.

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In the patched CrossOver, create a **Windows 11 64-bit** bottle named `Arknights Endfield`.
3. In its Advanced Settings, set Graphics → D3DMetal, DLSS → on, MSync → on. Leave High Resolution Mode off.
4. Install the launcher into the bottle (**Arknights Endfield** → *Install Application into Bottle*).
5. Keep the default install location, log in, and let the launcher download the game.

### 4. Run the game

1. Open the launcher from the patched CrossOver's bottle page (**Start**).
2. Choose **Launch with DirectX 11** from the dropdown next to Start.

If the launcher's window closes immediately, start it through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

---

## Command-line alternative (Patcher)

Building and deploying from the shell instead, without the app:

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```

Full requirements, a manual (auditable) deployment, the bottle setup and launch options: **[docs/installation.md](docs/installation.md)**. Problems: **[docs/troubleshooting.md](docs/troubleshooting.md)**.

---

## Performance expectations

**Patched CrossOver.** Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3: **120 FPS on Max settings** with **DXMT + `-force-d3d11`**, about 8–12 GB of RAM. A base M1–M4 with 16 GB reaches about 45–60 FPS on Medium/Low. Performance is bound by CPU and RAM more than by the GPU.

**FineWine standalone.** Measured layer by layer, not yet as game frame rates: on an Apple M3, x64 code under FEX runs integer and memory work at about native speed, and a Direct3D 11 frame of 10,000 draws takes 6.0 ms as ARM64 and 8.3 ms as x64. MSync, automatic MetalFX upscaling and Game Mode are on by default.

> [!NOTE]
> **MacBook Air is supported**, with **16 GB of RAM or more recommended**. It has no fan, so it throttles under sustained load: expect about 90 °C, and frame rates that start high and drop after several minutes of play. Lower settings, a frame-rate cap or MetalFX upscaling help it hold a steadier rate, and so does a cooling pad or a hard, flat surface. This applies to both FineWine and the patched CrossOver.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal; GPTK4 only changes the separate D3DMetal path.

More on performance:

- [docs/performance.md](docs/performance.md) — FPS targets per chip, thermals, swap pressure and tuning for the patched CrossOver.
- [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) — 16 GB machines.

---

## Troubleshooting

### Setup & deployment

| Symptom | What to do |
|---|---|
| "CrossOver.app is version X, expected 26.3" | Install CrossOver 26.3. |
| "CrossOver_Endfield_Patch is damaged and can't be opened" | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. Click **Cancel** (not *Move to Trash*). |
| Clicking a bottle's program opens the *stock* CrossOver | Delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher from `CrossOver_Endfield_Patch.app`. |
| Program stubs reported as damaged | Start programs from the CrossOver window, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`. |

### Launcher and start-up

| Symptom | What to do |
|---|---|
| The Gryphline launcher opens and immediately closes | Start it through `wine --cx-app` instead of the bottle's *Start* button (see Quick Start step 4). |
| The launcher never shows a window with D3DMetal, but works with DXMT | Use the FineWine Patcher's **Repair D3DMetal** button, or re-patch with the GPTK DMG mounted. |
| Game stopped launching after a late-2026 update; the log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` | Apply the `ace-core` patches (`patches/x64/stage2-dwproton/ace-core/`). See [docs/troubleshooting.md](docs/troubleshooting.md). |

### In-game graphics

| Symptom | What to do |
|---|---|
| White or blank screen | Run the game in **DirectX 11** (the launcher's **Launch with DirectX 11**, or `-force-d3d11`). DirectX 12 does not work under CrossOver 26.3. |
| DXMT turns white after changing resolution or V-Sync | Rebuild and reapply the patched Wine modules, or use **Fullscreen Window** and avoid changing V-Sync. |
| DXMT: enabling DLSS turns the scene black | Use **TAAU** or **AMD FSR3** with CrossOver 26.3's stock DXMT 0.80. |

### General

| Symptom | What to do |
|---|---|
| Black window when starting `Endfield.exe` directly | Direct launches are not supported. Start the game from the Gryphline launcher. |
| Freeze with sound still playing on a 16 GB Mac | The memory-pressure freeze. Force-quit, free memory, relaunch. See [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md). |
| Two copies of the game running | Quit both and start one. |

To capture logs for a bug report, see [Debug logging](docs/installation.md#debug-logging). For anything not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) and open an issue.

---

## Next steps

| For | Read |
|---|---|
| Patched CrossOver: setup and problems | [installation.md](docs/installation.md), [troubleshooting.md](docs/troubleshooting.md), [graphics-performance.md](docs/graphics-performance.md) |
| Patched CrossOver: how it works | [technical.md](docs/technical.md) |
| FineWine standalone | [finewine-app/README.md](finewine-app/README.md) |
| Using another Wine build in FineWine | [finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Patches and scripts | [patches/README.md](patches/README.md), [scripts/README.md](scripts/README.md) |
| Contributing | [CONTRIBUTING.md](CONTRIBUTING.md) |

---

## Project links

- **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)
- **Releases:** [github.com/stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Documentation index:** [docs/README.md](docs/README.md)

---

> [!TIP]
> New to Wine on macOS? Start with **FineWine (standalone)** if you want to try many games with no extra software. If your goal is specifically **Arknights: Endfield**, the **FineWine Patcher** path is the most tested and established way to play.