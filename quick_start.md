# Quick Start

Get **Arknights: Endfield** running on an Apple Silicon Mac through a custom-patched CrossOver Wine. This page is the fastest path from a fresh download to a playable game. For the full engineering background, see the [Technical Architecture](technical.md) and [Installation & setup](installation.md) guides.

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While they allow Endfield's anti-cheat to operate on macOS much as it does on Windows, **you choose to use this tool and take on the risks associated with that**. Running the game in an unsupported configuration may violate its Terms of Service — that risk is yours. See [LICENSE](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE).

---

## What This Is

Endfield_FineWine is a set of **patches to CrossOver's (LGPL) Wine**, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This project is the first known working setup.

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## What You'll Need

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 and 26.5 |
| **Rosetta 2** | Required. Install with `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 (longer on fewer cores) |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 — only affects the separate D3DMetal backend, not DXMT |

> [!WARNING]
> **MacBook Air is off-limits.** It has no active cooling fans, and sustained CPU translation under Rosetta generates intense heat that causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## Before You Begin: Order Matters

> [!IMPORTANT]
> **Fresh installs: patch CrossOver *first*, then create the bottle and install the Gryphline launcher *from the patched app*.**
>
> CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it. A bottle or launcher made in the stock app keeps opening the **stock** CrossOver — which lacks the anti-cheat patches and will crash.
>
> If you already created launchers in the stock app, delete them from `~/Applications/CrossOver/…` and re-create them from the patched copy.

---

## Option A — FineWine Patcher (Recommended)

The GUI patcher does the whole fresh install for you. No developer tools required.

### 1. Download the patcher

Grab the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### 2. Run **Automated Setup…**

From the CrossOver selected on the patcher's main page, **Automated Setup…** will:

1. Create the patched copy of CrossOver (`CrossOver_Endfield_Patch.app`).
2. Optionally install **Apple's GPTK4 / D3DMetal 4** — it links to Apple's download page and reads from the DMG you supply; it is **never bundled**.
3. Ask you to download the Gryphline installer.
4. Let you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
5. Create the bottle in the patched app and start the installer.

> **Prefer a la carte?** **Create Patched Copy…** produces the patched CrossOver on its own, with a progress window, if you want to manage the bottle yourself.

### 3. Install the game

Follow the Gryphline installer's prompts. Keep the default install location, log in, and let the launcher download the game.

### 4. Launch the game

Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

> [!IMPORTANT]
> **DirectX 11 is required.** The game defaults to DirectX 12, which does not initialize under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen). `-force-d3d11` selects the DirectX 11 backend, which translates cleanly. The plain **Start** button uses the default renderer.

---

## Option B — Manual Build and Installation

For advanced users who want to audit or customize the build.

### Dependencies

```bash

# Xcode command-line tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license
```bash

### Clone and build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle

# (Win11 64-bit, D3DMetal + DLSS + MSync by default)

./scripts/create-bottle.sh
```bash

The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling log tail). Full logs land in `build/*.log`. Set `NO_UI=1` to force plain output (useful in CI).

### Install the game

Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com), then install it into the bottle:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Keep the default install location, log in, and let the launcher download the game.

### Launch the game

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

Then start the game from the Gryphline launcher with **Launch with DirectX 11** (dropdown next to Start).

> [!NOTE]
> Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not a supported way** to use FineWine. It stays available for reference and can stop at a black window on recent game builds.

---

## Recommended Graphics Settings

The best-tested configuration on Apple Silicon:

| Setting | Value |
|---|---|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch flag** | `-force-d3d11` (or "Launch with DirectX 11") |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT |
| **MSync** | On |
| **GPTK4** | Optional — only affects the separate D3DMetal backend |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!WARNING]
> **DLSS on stock DXMT is broken.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. DLSS upscaling through MetalFX requires a DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 does not ship that fix. See [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds).

For the full breakdown — per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips — see [Hardware Specs & Real-World Performance](performance.md).

---

## Verify the Patch Is Active

After deploying, confirm the three patched modules are in place and the bundle verifies:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# The three swapped modules should exist

ls -l "$CXR/lib/wine/x86_64-unix/ntdll.so" \
      "$CXR/lib/wine/x86_64-windows/kernel32.dll" \
      "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# The bundle seal must verify before first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

Confirm the bottle's graphics backend:

```bash
grep -E 'CX_GRAPHICS_BACKEND|WINEMSYNC' \
  "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"
```bash

You should see `CX_GRAPHICS_BACKEND = "dxmt"` (or `"d3dmetal"`) and `WINEMSYNC = "1"`.

---

## Quick Troubleshooting

| Symptom | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh` — it re-seals the bundle. |
| **White / blank screen** | The game reset to DirectX 12 after an update. Relaunch with **Launch with DirectX 11** (or `-force-d3d11`). |
| **Gryphline launcher opens then immediately closes** | The launcher's Chromium renderer crashes on the GUI Start path. Start it through `wine --cx-app` instead — see [installation.md §5](installation.md#5-run-the-game). |
| **Clicking a bottle program opens the *stock* CrossOver** | Launchers created before patching stay bound to the stock app. Delete them from `~/Applications/CrossOver/…` and re-create from the patched app. |
| **ACE "driver error 13"** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify the swap paths and that you launched the *patched* app. |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | You overwrote CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies. Restore the defaults and launch via the Gryphline launcher. |
| **Freeze with sound still playing (16 GB Macs)** | Memory-pressure freeze. Force-quit `Endfield.exe` (progress is saved server-side), free memory, relaunch. See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md). |

For the complete list, see [Troubleshooting](troubleshooting.md).

---

## Next Steps

- **[Installation & setup](installation.md)** — full requirements, manual (auditable) deployment, bottle/Gryphline setup, launch options, and debug logging.
- **[Graphics & performance](graphics-performance.md)** — backend selection (D3DMetal / DXMT / DXVK), the Vulkan renderer, and the optional GPTK4 upgrade.
- **[Hardware Specs & Real-World Performance](performance.md)** — per-chip FPS targets, thermal behaviour, and optimisation tips.
- **[Technical Architecture](technical.md)** — the two novel Rosetta 2 bug fixes, the dw-proton anti-cheat port, and the surgical module-swap design.
- **[NotProton Integration](notproton.md)** — running Endfield through Steam on macOS.
- **[Troubleshooting](troubleshooting.md)** — when something goes wrong.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
