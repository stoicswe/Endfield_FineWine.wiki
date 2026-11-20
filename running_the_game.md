# Running the Game — Getting Started

This page walks you through getting **Arknights: Endfield** running on an Apple Silicon Mac. It covers both supported methods, how to choose between them, and the settings that give the best results.

If you are looking for the engineering details behind the patches, see the [technical documentation](technical.md) and the [project write-ups](project-information/). If something goes wrong, start with the [troubleshooting section](#troubleshooting) below.

---

## Overview: Two Ways to Run Endfield

Endfield_FineWine provides two independent approaches. Both run the same Windows game, but they use different compatibility layers.

| | **FineWine (standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | A menu bar app with its own Wine runtime | An app that patches a CrossOver you already own |
| **Needs CrossOver** | No | Yes — CrossOver 26.3, licensed |
| **Needs Rosetta 2** | No (uses FEX for x64 code) | Yes |
| **macOS** | 26 or newer | 15 or newer |
| **Current state** | Beta | The established way to play Endfield |
| **Best for** | New users who don't want CrossOver | Users who already have CrossOver 26.3 |

> [!TIP]
> **If you are new to this project, start with FineWine (standalone).** It requires no CrossOver license and no Rosetta 2, and it is the actively developed path.

> [!NOTE]
> Both projects are provided as-is. Neither bypasses anti-cheat; they adjust the Wine environment so the game's own ACE anti-cheat services can run. Using them is your choice and the risk is yours. Running the game in an unsupported configuration may violate its Terms of Service. This project is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Before You Begin

### System Requirements

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| Mac | Apple Silicon (M-series) | Apple Silicon (M-series) |
| macOS | 26 or newer | 15 or newer |
| Rosetta 2 | Not required | Required |
| CrossOver | Not required | 26.3, licensed |
| Game license | Required | Required |
| Disk space | ~5 GB for app + prefix | ~5 GB for build + bottle |
| Cooling | Actively cooled Mac recommended | Actively cooled Mac recommended |

> [!WARNING]
> **MacBook Air is not recommended.** It has no active cooling fan. Sustained x86 translation under Rosetta 2 generates intense heat, causing thermal throttling, stuttering, and freezes. Use a MacBook Pro, Mac Studio, or Mac mini.

### What You Need

1. **A licensed copy of Arknights: Endfield.** The project does not contain or redistribute the game.
2. **The Gryphline launcher** (`Launcher.exe` / `Games.exe`), downloaded from [endfield.gryphline.com](https://endfield.gryphline.com).
3. **For the Patcher method only:** A licensed [CrossOver 26.3](https://www.codeweavers.com/crossover) installation.

---

## Option A: FineWine (Standalone)

FineWine is a menu bar application that manages Wine prefixes, runs Windows programs installed in them, and can create macOS shortcut apps for each program.

### Step 1: Install FineWine

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip the archive and move `FineWine.app` to `/Applications`.
3. Open FineWine. It lives in the menu bar; its manager window opens from there.

### Step 2: Create a Wine Prefix

1. In the FineWine manager window, choose **New Prefix**.
2. Pick a profile — **Standard** or **Arknights: Endfield** — and give the prefix a name.
3. FineWine creates the prefix and lists it in the manager.

### Step 3: Install Arknights: Endfield

1. Right-click your prefix and choose **Run Installer…**.
2. Select the game's Windows installer (the Gryphline installer you downloaded).
3. Follow the installer prompts. Keep the default install location.
4. When installation finishes, the game appears in the prefix's program list.

### Step 4: Launch the Game

1. Select the game from the prefix's program list, or start it from the FineWine menu bar.
2. Use the Gryphline launcher's **Launch with DirectX 11** option (dropdown next to Start).
3. Log in and play.

### Step 5: Create a Shortcut App (Optional)

1. Right-click the game in the prefix list and choose **Make Shortcut App**.
2. FineWine places the app in `~/Applications/FineWine`, where it can be opened from Finder, Launchpad, or the Dock.

### Importing an Existing CrossOver Bottle

If you already have Endfield installed in a CrossOver bottle:

1. In FineWine, choose **Import CrossOver Bottle…**.
2. FineWine creates a new prefix from a copy of your bottle; the original bottle is not changed.

> [!NOTE]
> FineWine cannot run 32-bit Windows programs. It installs common 32-bit installers itself and reports the rest; see the [FineWine standalone readme](finewine-app/README.md) for details.

---

## Option B: FineWine Patcher (CrossOver)

The Patcher converts a licensed copy of CrossOver 26.3 into a build that runs Endfield's anti-cheat and graphics stack on Apple Silicon. Your original CrossOver is never modified.

### Step 1: Install Rosetta 2 and CrossOver 26.3

```bash

# Install Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# Install CrossOver 26.3 from CodeWeavers (licensed)

# Download: https://www.codeweavers.com/crossover

```text

### Step 2: Patch CrossOver

1. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
2. Choose **Automated Setup…**.
3. The patcher:
  - Creates a patched copy at `/Applications/CrossOver_Endfield_Patch.app`
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (you supply the DMG download yourself)
  - Asks for the Gryphline installer
  - Creates the bottle in the patched app and starts the installer

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the stock CrossOver. Delete any stock-app launchers under `~/Applications/CrossOver/` and re-create them from the patched copy.

### Step 3: Create the Bottle

If you prefer the command line instead of the Patcher app:

```bash
./scripts/create-bottle.sh
```javascript

This creates the **"Arknights Endfield"** bottle (Windows 11 64-bit, D3DMetal, DLSS, MSync enabled).

### Step 4: Install the Gryphline Launcher

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver, go to the **Arknights Endfield** bottle → **Install Application into Bottle**.
3. Select the downloaded `GRYPHLINK_<version>.exe` installer.
4. Keep the default install location, log in, and let the launcher download the game.

Alternatively, from Terminal:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```python

### Step 5: Launch the Game

1. Open the patched CrossOver app (`CrossOver_Endfield_Patch.app`).
2. Go to the **Arknights Endfield** bottle page and click **Start** to open the Gryphline launcher.
3. From the dropdown next to Start, choose **Launch with DirectX 11**.
4. Log in and play.

> [!IMPORTANT]
> Always launch from the **patched** app. Launchers created by the stock CrossOver will open the stock app, which does not have the anti-cheat patches.

---

## Configuring the Game for Best Results

### Renderer: Use DirectX 11

Endfield defaults to Vulkan/DirectX 12. DirectX 12 does not work under CrossOver 26.3 (white screen). **DirectX 11 is the recommended renderer.**

- In the Gryphline launcher, choose **Launch with DirectX 11** from the dropdown next to Start.
- This passes `-force-d3d11` to the game.

### Graphics Backend

In CrossOver, select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Recommendation | Notes |
|---|---|---|
| **DXMT** | ✅ Recommended | DirectX 11 → Metal. Best performance and lowest memory use (~8–12 GB RAM). |
| **D3DMetal** | ⚠️ Acceptable | Works, but noticeably lower FPS and higher memory use (~16 GB). |
| **DXVK** | ❌ Not recommended | Extra Vulkan hop, no DLSS, heavy shader stutter. |

Enable **MSync** (Mach-semaphore synchronization) for lower latency on locks and events.

### Upscaling

| DXMT build | Recommended upscaler |
|---|---|
| Stock CrossOver 26.3 / DXMT 0.80 | **TAAU** or **AMD FSR3** |
| DXMT with NGX resource-parameter fix | **DLSS via MetalFX** |

> [!IMPORTANT]
> CrossOver 26.3's bundled DXMT 0.80 has an NGX bug that causes a black screen with DLSS in Endfield. Use TAAU or AMD FSR3 until the fix is included. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Launch Flags

The supported way to launch is through the Gryphline launcher with **Launch with DirectX 11**. Direct launches of `Endfield.exe` are not supported and can stop at a black window on recent game builds.

---

## Troubleshooting

### Quick Reference

| Symptom | Likely cause | First thing to try |
|---|---|---|
| Game won't launch / crashes immediately | Wrong renderer (DX12) | Launch with **DirectX 11** (`-force-d3d11`) |
| Black / white screen | Renderer reset after game update | Re-select DirectX 11 in launcher settings |
| Launcher window closes after 1–2 seconds | QtWebEngine renderer crash | Start the launcher via the `wine` command directly |
| ACE "driver error 13" | Patched modules not loading | Verify you launched the **patched** CrossOver app |
| Old shortcut opens stock CrossOver | Launcher bound to old bundle ID | Delete stubs under `~/Applications/CrossOver/` and re-create from patched app |
| Stuttering / freezes on 16 GB Mac | Memory pressure | Quit background apps; lower Texture Quality; cap FPS at 60 |

### Launcher Closes Immediately

The Gryphline launcher's Chromium/QtWebEngine renderer crashes when started from CrossOver's GUI **Start** button. This is unrelated to the anti-cheat patches.

**Workaround:** Start the launcher directly through Wine:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$
