# Running Games

FineWine lets you run Windows games on Apple Silicon Macs in two different ways. This page walks you through both methods, from creating a prefix or bottle to launching the game and tuning graphics settings.

> [!NOTE]
> This page is a **Getting Started** guide. For the full technical details behind each step, see the linked documentation pages throughout.

---

## Choose Your Method

FineWine has two independent projects. Pick the one that fits your game and setup:

| | **FineWine (standalone)** | **FineWine Patcher** |
|---|---|---|
| **What it is** | Menu bar app with its own Wine runtime | Patches a licensed copy of CrossOver 26.3 |
| **Games supported** | Many (Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft, Roblox, and more) | **Arknights: Endfield only** |
| **Needs CrossOver** | No | Yes (licensed 26.3) |
| **Needs Rosetta 2** | No (uses FEX for x64 code) | Yes (for the x64 variant) |
| **macOS** | 26 or newer | 15 or newer |
| **State** | Beta | Established way to play Endfield |
| **Best for** | Most games, set-it-and-forget-it | Endfield specifically, if you already own CrossOver |

> [!WARNING]
> Neither method bypasses anti-cheat. They adjust the Wine/compatibility environment so the game's own anti-cheat services can run. Using them is your choice, and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service.

---

## Method 1: FineWine (Standalone)

FineWine standalone is a menu bar application that manages Wine prefixes, installs Windows programs into them, and can create macOS app bundles for each game.

### Prerequisites

- Apple Silicon Mac (M1, M2, M3, M4, or later)
- macOS 26 or newer
- No CrossOver or Rosetta 2 required

### Step-by-Step

#### 1. Install FineWine

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open FineWine. It lives in the menu bar; its main window opens from there.

#### 2. Create a New Prefix

A *prefix* is a self-contained Windows environment (like a bottle in CrossOver).

1. In the FineWine window, click **Add New** (**+**) in the toolbar.
2. Choose **New Prefix**.
3. Give it a name (for example, `Arknights Endfield`).
4. Keep **FineWine Defaults** or select one of your own profiles. Game-specific requirements are applied automatically.

#### 3. Install the Game

1. Right-click the prefix and choose **Run Installer…**.
2. Select the game's Windows installer (`.exe` or `.msi`).
3. Follow the installer as you would on Windows.
4. When installation finishes, the installed programs appear in the prefix's program list.

#### 4. Run the Game

- Start a program directly from the prefix's program list, or from the FineWine menu bar.
- To make the game easy to launch from Finder, Launchpad, or the Dock, right-click the program and choose **Make Shortcut App**. This places it in `~/Applications/FineWine`.

#### 5. Importing an Existing CrossOver Bottle

If you already have the game installed in a CrossOver bottle:

1. Click **Add New** (**+**) → **Import CrossOver Bottle…**.
2. Select the bottle. FineWine creates a prefix from a copy of it; the original bottle is not changed.

> [!TIP]
> 32-bit Windows programs and installers also run under FineWine standalone, though 32-bit games have been tested less extensively. See the [FineWine standalone readme](../finewine-app/README.md) for details.

---

## Method 2: FineWine Patcher (Patched CrossOver)

The FineWine Patcher turns a licensed copy of **CrossOver 26.3** into a patched build that runs **Arknights: Endfield** (and its ACE anti-cheat) on macOS. Your original CrossOver is never modified.

> [!IMPORTANT]
> This method supports **Arknights: Endfield only**. For other games, use FineWine standalone.

### Prerequisites

- Apple Silicon Mac (M-series)
- macOS 15 (Sequoia) or newer
- **CrossOver 26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover))
- **Rosetta 2** installed:
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- Xcode Command Line Tools: `xcode-select --install`
- Homebrew (Apple Silicon, `/opt/homebrew`)
- A licensed copy of Arknights: Endfield

### Step-by-Step

#### 1. Install and Patch CrossOver

1. Install CrossOver 26.3 if you haven't already.
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. This:
  - Creates the patched copy at `/Applications/CrossOver_Endfield_Patch.app`;
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (you provide the DMG download yourself);
  - Asks for the Gryphline installer, creates the bottle, and starts the installer.

   Alternatively, choose **Create Patched Copy…** to only create the patched CrossOver app.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the app that created it, so a bottle or launcher made in the stock app keeps opening the stock CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

#### 2. Create the Bottle

If you used Automated Setup, the bottle is created for you. Otherwise:

- **Script:**
  ```bash
  ./scripts/create-bottle.sh
```bash
  This creates the `Arknights Endfield` bottle (Windows 11 64-bit, D3DMetal + DLSS (MetalFX) + MSync).

- **CrossOver by hand:** Create a **Windows 11 64-bit** bottle named `Arknights Endfield`. In its Advanced Settings, set Graphics → D3DMetal, DLSS → on, MSync → on. Leave High Resolution Mode off.

#### 3. Install the Gryphline Launcher

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Install it into the bottle:
  - From CrossOver: **Arknights Endfield** → *Install Application into Bottle*; or
  - From Terminal:
     ```bash
     /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
       --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript
3. Keep the default install location, log in, and let the launcher download the game.

#### 4. Run the Game

1. Open the launcher from the patched CrossOver's bottle page (**Start**).
2. Choose **Launch with DirectX 11** from the dropdown next to Start.

If the launcher window closes immediately, start it through the `wine` command instead (its Chromium renderer crashes on the GUI path):

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> [!CAUTION]
> Starting `Endfield.exe` directly (without the Gryphline launcher) is **not supported** and can stop at a black window on recent game builds. Use the launcher whenever possible.

---

## Graphics & Renderer Configuration

Once the game launches, the renderer and graphics backend have the biggest impact on performance and stability.

### Recommended Setup

| Setting | Value |
|---|---|
| **Game renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver backend** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT); DLSS via MetalFX with the NGX fix |
| **MSync** | On |

Start the game with the launcher's **Launch with DirectX 11** option, which passes `-force-d3d11`.

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth and fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works, but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Works, but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen; no 3D without the flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter; EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library`: white screen |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 has an NGX bug** that causes a black screen with DLSS in Endfield. Use **TAAU** or **AMD FSR3** on that build. DLSS upscaling works through MetalFX only with a DXMT build that includes the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Bottle Settings

In CrossOver, select the **Arknights Endfield** bottle → **Advanced Settings → Graphics** (or use the Patcher's **Tools → Bottle Settings…**):

- **Enable MSync.**
- **For DLSS ups
