# Running the Game

This guide explains how to **launch Arknights: Endfield** through your patched CrossOver setup. The Gryphline launcher is only needed to install and update the game — once installed, you can start the game directly, which is faster and more reliable.

---

## Prerequisites

Before running the game, ensure you have completed the following:

1. **Patched CrossOver** — built and deployed via [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.md) or the [FineWine Patcher.app](../patcher-app/README.md).
2. **Bottle created** — named `Arknights Endfield`, configured with D3DMetal + DLSS + MSync via [`scripts/create-bottle.sh`](../scripts/create-bottle.sh).
3. **Game installed** — via the Gryphline launcher into the `Arknights Endfield` bottle.

> **Important:** Always launch the game from the **patched** CrossOver app (`/Applications/CrossOver_Endfield_Patch.app`), not the stock `/Applications/CrossOver.app`. The patched app contains the anti-cheat fixes and graphics backend integrations.

---

## Option 1: Launch Directly (Recommended)

Once the game is installed, you can bypass the Gryphline launcher entirely and start `Endfield.exe` directly. This is faster and avoids launcher-related crashes.

### Using the launch script

The easiest way is to use the provided launch script:

```bash
./scripts/launch-endfield.sh
```bash

This script:
- Ensures no stale `wineserver` processes are running.
- Sets the correct graphics backend and launch flags.
- Optionally captures debug logs.

#### Launch flags

By default, the script launches the game with `-force-d3d11`, which forces DirectX 11 rendering — the most stable path on macOS. You can override this with the `GFXARGS` environment variable:

```bash
GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh
```bash

To use Vulkan instead:

```bash
GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```bash

> **Note:** DirectX 12 is not supported under CrossOver 26.3 and will result in a white screen.

### Manual launch via `wine`

If you prefer to invoke `wine` directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Option 2: Launch via the Gryphline Launcher

Use the Gryphline launcher if you need to:
- Install or update the game.
- Change game settings that are only accessible through the launcher.

### From the CrossOver GUI

1. Open `CrossOver_Endfield_Patch.app`.
2. Select the `Arknights Endfield` bottle.
3. Click **Start** next to the Gryphline launcher.

### Direct wine launch of the launcher

If the GUI Start button causes the launcher to crash (see [Troubleshooting](#troubleshooting)), launch it directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Known issue:** The Gryphline launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) may crash under Wine. See [Troubleshooting](#troubleshooting) for details and workarounds.

---

## Debug Logging

To capture logs for troubleshooting:

### Using the launch script

```bash

# Light logging (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver logging (heavy — use for diagnostics only)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Manual logging with `wine`

When calling `bin/wine` directly, use `--debugmsg` to specify channels:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all,+ntoskrnl,+module,+loaddll \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** CrossOver's `bin/wine` wrapper overwrites the `WINEDEBUG` environment variable. Always use `--debugmsg` instead.

---

## Graphics Backend Selection

The game's rendering path is controlled by the **bottle's graphics backend** setting. Ensure your bottle is configured correctly:

| Backend | Recommended For | Notes |
|---|---|---|
| **DXMT** | Best performance, lowest memory | Use with `-force-d3d11`. TAAU or FSR3 recommended for upscaling. |
| **D3DMetal** | Good performance, DLSS support | Use with `-force-d3d11`. DLSS works via MetalFX. |
| **DXVK** | Fallback option | Extra Vulkan hop; slower. |

Set the backend in CrossOver → **Arknights Endfield** bottle → **Advanced Settings → Graphics**.

> **Important:** Setting the CrossOver backend to D3DMetal does **not** reroute the game's DX12 renderer off `vkd3d`. The game itself must be set to **DirectX 11** or **Vulkan** via the launcher or launch flags.

---

## Troubleshooting

### The game shows a white/blank screen

This is almost always caused by the game defaulting to **DirectX 12**, which is unsupported under CrossOver 26.3.

**Fix:** Launch the game with `-force-d3d11`:
- Use the Gryphline launcher's **Launch with DirectX 11** dropdown option, or
- Use `scripts/launch-endfield.sh` (which adds `-force-d3d11` by default), or
- Add `-force-d3d11` to the game's launch options manually.

> A game update can reset the renderer back to DirectX 12. If the white screen returns, re-select DirectX 11.

### The Gryphline launcher opens and immediately closes

The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes under Wine. This is **not** an anti-cheat issue.

**Workaround:** Launch the launcher directly via `wine --cx-app` instead of through the CrossOver GUI's Start button:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Alternatively, skip the launcher entirely and launch the game directly (see [Option 1](#option-1-launch-directly-recommended)).

### "CrossOver_Endfield_Patch is damaged and can't be opened"

This occurs when the patched bundle's code signature seal is broken.

**Fix:**
1. Click **Cancel** (not *Move to Trash*).
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle.
3. If you edited files inside the patched app manually, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" returns

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly.

**Fix:**
1. Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver.
2. Re-run `./scripts/swap-into-crossover.sh` to ensure all modules are correctly deployed.
3. Check that the bottle was created **after** patching.

### Two copies of the game running

If you started the game both directly and via the launcher, they will conflict.

**Fix:** Quit both instances and start only one.

### Black screen on later launches

Try deleting the game's registry data:

1. Open CrossOver → **Arknights Endfield** bottle → **Run Command**.
2. Run `regedit`.
3. Delete `HKCU\Software\Gryphline\Endfield` and `HKCU\Software\Gryphline\sdk_data`.
4. Restart the game and log in again.

This resets in-game settings.

---

## Next Steps

- For performance tuning and hardware-specific settings, see [Performance & Hardware](performance.md).
- For graphics backend details and GPTK4 integration, see [Graphics & Performance](graphics-performance.md).
- For more troubleshooting scenarios, see [Troubleshooting](troubleshooting.md).
- For the full technical architecture, see [Technical Architecture](technical.md).

---

## See Also

- [Installation & Setup](installation.md) — Build, deploy, and configure the patched CrossOver.
- [Performance & Hardware](performance.md) — FPS targets, thermal behavior, and optimization tips.
- [Graphics & Performance](graphics-performance.md) — Backend selection and GPTK4 integration.
- [Troubleshooting](troubleshooting.md) — Common failures and fixes.
- [Technical Architecture](technical.md) — Deep dive into the compatibility layer.
