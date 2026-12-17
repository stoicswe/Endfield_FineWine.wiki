# Running the Game

Run Windows games on Apple Silicon with FineWine. This page covers both ways to run games:

- **[FineWine (standalone)](#finewine-standalone)** — a menu bar app with its own Wine runtime. Works with many games, needs no CrossOver and no Rosetta 2. macOS 26 or newer.
- **[FineWine Patcher](#finewine-patcher)** — patches a licensed copy of CrossOver 26.3 so **Arknights: Endfield** and its ACE anti-cheat run. Endfield only, macOS 15 or newer.

> [!TIP]
> If you just want to play **Arknights: Endfield** and already own CrossOver 26.3, the Patcher path is the established way. For any other game, or if you don't want CrossOver at all, use FineWine standalone.

---

## Choose Your Path

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **Games supported** | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox, …) | Arknights: Endfield only |
| **Needs CrossOver** | No | Yes, 26.3, licensed |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes, for the x64 variant |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | Established way to play Endfield |
| **Best for** | Most games, simplest setup | Endfield specifically |

---

## Prerequisites

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, M4, or later). Intel Macs are not supported.
- **16 GB of unified memory or more recommended**. MacBook Air is supported but has no fan and will thermal-throttle under sustained play; an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is preferred.

### Software

| Requirement | FineWine standalone | FineWine Patcher |
|---|---|---|
| macOS | 26 or newer | 15 or newer |
| Rosetta 2 | Not needed | Required |
| CrossOver 26.3 | Not needed | Required, licensed |
| Game license | Yes | Yes |

Install Rosetta 2 if you are using the Patcher path:

```bash
softwareupdate --install-rosetta --agree-to-license
```

---

## Method 1: FineWine (standalone)

FineWine is a menu bar app that manages Wine prefixes, runs programs installed in them, and can make a Mac app for each game.

### 1. Install FineWine

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open it. FineWine lives in the menu bar; its main window opens from there.

### 2. Create a prefix

1. In the FineWine window, click **Add New** (**+**) in the toolbar and choose **New Prefix**.
2. Give it a name (for example, "Arknights Endfield").
3. Keep **FineWine Defaults** or pick one of your own profiles. Game-specific requirements are applied automatically.

### 3. Install the game

1. Right-click the prefix and choose **Run Installer…**.
2. Select the game's Windows installer.
3. The programs it installs appear in the prefix's list.

### 4. Run the game

1. Start a program from the prefix's list or from the menu bar.
2. (Optional) Choose **Make Shortcut App** to put it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

### 5. Import an existing CrossOver bottle (optional)

If you already have the game in a CrossOver bottle:

1. Click **Add New** (**+**) → **Import CrossOver Bottle…**.
2. FineWine makes a prefix from a copy of it; the original bottle is not changed.

> [!NOTE]
> 32-bit Windows programs run too: installers and ordinary programs have been tried, 32-bit games much less so. See the [FineWine standalone readme](finewine-app/README.md).

---

## Method 2: FineWine Patcher (Arknights: Endfield)

The Patcher turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### 1. Install CrossOver 26.3 and Rosetta 2

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed).
2. Install Rosetta 2:

   ```bash
   softwareupdate --install-rosetta --agree-to-license
   ```

### 2. Download and open the Patcher

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open it.

### 3. Run Automated Setup

Choose **Automated Setup…**. It:

- Creates the patched copy, `/Applications/CrossOver_Endfield_Patch.app`;
- Optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself;
- Asks for the Gryphline installer, creates the bottle in the patched app, and starts the installer.

**Create Patched Copy…** does only the first of these.

### 4. Create the bottle and install the game

If you did not use Automated Setup, or want to do it manually:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Open `CrossOver_Endfield_Patch.app`.
3. Create a **Windows 11 64-bit** bottle named `Arknights Endfield`.
4. In its Advanced Settings, set Graphics → **D3DMetal**, DLSS → **on**, MSync → **on**. Leave High Resolution Mode off.
5. Install the Gryphline launcher into the bottle:

   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
     --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
   ```

6. Keep the default install location, log in, and let the launcher download the game.

### 5. Run the game

1. Open the launcher from the patched CrossOver's bottle page (**Start**).
2. Choose **Launch with DirectX 11** from the dropdown next to Start.

If the launcher's window closes immediately, start it through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

> [!CAUTION]
> Starting `Endfield.exe` directly, without the Gryphline launcher, is not supported. On recent game builds it can stop at a black window. Use the launcher.

---

## Launch Options and Settings

### Renderer: DirectX 11 (recommended)

Endfield defaults to Vulkan/DX12, but DirectX 12 does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL shaders → white screen).

**Always run in DirectX 11:**

- **Supported:** use the Gryphline launcher's **Launch with DirectX 11** (passes `-force-d3d11`).
- **Unsupported:** launch `Endfield.exe` with `-force-d3d11` yourself. A direct launch can stop at a black window on recent game builds.

A game update can reset the renderer to DirectX 12; that is the usual cause when a white screen "comes back."

### Graphics backend

In CrossOver, select the **Arknights Endfield** bottle → **Advanced Settings → Graphics** (or use the Patcher's **Tools → Bottle Settings…**):

| Backend | Translates | Notes |
|---|---|---|
| **D3DMetal** | DirectX 11/12 → Metal | DLSS upscaling served by MetalFX. GPTK updates replace this backend's D3DMetal payload. |
| **DXMT** | DirectX 11 → Metal | DLSS upscaling through MetalFX only with the NGX resource-parameter fix. With stock DXMT 0.80, use TAAU or AMD FSR3. |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | Fallback; an extra hop, no DLSS. |

Then:

- **Enable MSync.**
- **For DLSS upscaling**, enable **DLSS (MetalFX)** with D3DMetal, or with a DXMT build that has the NGX fix. With CrossOver 26.3's stock DXMT 0.80, use **TAAU** or **AMD FSR3**.
- **Scripted:** [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) sets the backend and its DLSS toggle (`BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh`).

### Frame rate cap

On D3DMetal you can cap the frame rate with `D3DM_MAX_FPS`:

```bash
UPDATE=1 MAX_FPS=60 ./scripts/create-bottle.sh
```

Or in the Patcher: **Tools → Bottle Settings…** → *D3DMetal FPS Cap*.

Capping at 60 FPS paces the frame loop more evenly on GPU-bound Macs and lowers sustained heat.

---

## Troubleshooting (Running)

| Symptom | Likely cause | What to do |
|---|---|---|
| **White or blank screen** | Game reset to DirectX 12 after an update | Run with **Launch with DirectX 11** (`-force-d3d11`) |
| **Launcher opens and immediately closes** | QtWebEngine renderer crash on the GUI path | Start the launcher with `wine --cx-app` (see above) |
| **Program stub opens the stock CrossOver** | Launcher was created before patching | Delete stubs under `~/Applications/CrossOver/…` and re-create from the patched app |
| **ACE "driver error 13"** | Patched modules not loading | Verify you launched the *patched* app; re-run `swap-into-crossover.sh` |
| **Freeze with sound still playing** | Memory-pressure freeze (16 GB Macs) | Force-quit, free memory, relaunch; close background apps |
| **Black window on direct `Endfield.exe` launch** | Direct launches are unsupported | Use the Gryphline launcher |

For anything not listed here, capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue.

See also:

- [troubleshooting.md](troubleshooting.md) — common failures and fixes
- [installation.md](installation.md) — full setup steps and debug logging
- [graphics-performance.md](graphics-performance.md) — backends, Vulkan, GPTK4
- [performance.md](performance.md) — expected FPS by Mac tier
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — memory-constrained Macs

---

## Related Documentation

| For | Read |
|---|---|
| Full setup (patched CrossOver) | [installation.md](installation.md) |
| Graphics backends and GPTK4 | [graphics-performance.md](graphics-performance.md) |
| Expected performance | [performance.md](performance.md) |
| 16 GB Macs | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Common failures | [troubleshooting.md](troubleshooting.md) |
| How it works | [technical.md](technical.md) |
| FineWine standalone app | [finewine-app/README.md](../finewine-app/README.md) |
| Documentation index | [docs/README.md](docs/README.md) |

---

> [!WARNING]
> Both FineWine and the FineWine Patcher are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.