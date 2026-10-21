# Running the Game

**Arknights: Endfield** runs on Apple Silicon macOS through a custom-patched CrossOver Wine build. After the patched build is deployed ([installation guide](installation.md)) and the game is installed into the `Arknights Endfield` bottle, the final step is launching the game. This page covers how to start the game, which launch options to use, and how to debug launches that fail.

---

## Overview

Once the patched CrossOver environment is set up, launching Endfield is a two-path process:

1. **The game itself** — launched directly via the patched CrossOver's `wine` binary, with the `-force-d3d11` flag (or via the Gryphline launcher's DirectX 11 option). The game has its own login screen, so the launcher is not needed for normal play.
2. **The Gryphline launcher** — needed only for installing, updating, and (in some cases) launching the game through its own UI.

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. See [Installation → Create the bottle and install the game](installation.md#create-the-bottle-and-install-the-game).

---

## Prerequisites

Before launching, confirm the following:

| Requirement | Expected state |
|---|---|
| Patched app | `/Applications/CrossOver_Endfield_Patch.app` exists and verifies |
| Bottle | `Arknights Endfield` (Windows 11 64-bit) exists in the patched app |
| Game install | `C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe` present in the bottle |
| Game version | Any recent build; note that game updates can reset the renderer (see [Troubleshooting](#troubleshooting)) |
| Graphics backend | DXMT recommended with `-force-d3d11`, or D3DMetal via GPTK4 (optional) |

If any of these are missing, follow the [Installation guide](installation.md) before proceeding.

---

## Launch Methods

### Recommended: `scripts/launch-endfield.sh`

The repository ships a convenience launcher script that handles wineserver cleanup, applies the graphics arguments, and manages debug logging:

```bash
./scripts/launch-endfield.sh
```bash

By default the script launches the game with **`-force-d3d11`** (the DirectX 11 renderer that works under CrossOver; see [Graphics & performance](graphics-performance.md)).

Useful environment overrides:

| Command | Effect |
|---|---|
| `GFXARGS=-force-vulkan ./scripts/launch-endfield.sh` | Launch via the **Vulkan** renderer instead of DirectX 11 (through the patched MoltenVK) |
| `DEBUG=light ./scripts/launch-endfield.sh` | Wine errors only — cheap enough to leave on while playing |
| `DEBUG=1 ./scripts/launch-endfield.sh` | Full CrossOver log — heavy; use when debugging |

### Manual Launch via Wine

If you prefer invoking Wine directly (or the script is not on your `PATH`), use the patched CrossOver's `wine` binary:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

The `--cx-app` flag points the launch at the game's executable inside the `Arknights Endfield` bottle.

### Launching Through the Gryphline Launcher (Install / Update / Login)

The Gryphline launcher is **only needed to install and update the game**. Once the game is installed, start it **directly** — the game has its own login screen, which skips the launcher entirely and adds `-force-d3d11`.

To install or update the game, open the Gryphline launcher from the patched CrossOver's bottle page (**Start**).

> [!WARNING]
> **If the launcher opens and then immediately closes when started from the CrossOver app's bottle *Start* button**, the launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on that GUI path. This is unrelated to the anti-cheat fixes and **no bottle setting fixes it** (MSync off, High Resolution off, other backends, GPU flags, and `--single-process` were all tested and still crashed). It *does* stay up via the direct `wine --cx-app` path — use that instead (command above). See [15 — The Gryphline launcher crash](../project-information/15-launcher-qtwebengine-crash.md).

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

---

## Launch Options

### DirectX 11 vs. Vulkan

Endfield defaults to **Vulkan / DirectX 12**. Under CrossOver 26.3:

- **DirectX 12 fails** — `vkd3d` cannot compile the game's DXIL/SM6 shaders (`Cannot load DXIL conversion library`) → white screen.
- **DirectX 11 works** — via the mature D3DMetal/DXMT path; launch with `-force-d3d11` or select **Launch with DirectX 11** in the Gryphline launcher.
- **Vulkan works** — through the patched MoltenVK the Patcher bundles; launch with `-force-vulkan`.

```bash

# DirectX 11 (recommended default)

./scripts/launch-endfield.sh

# Vulkan
