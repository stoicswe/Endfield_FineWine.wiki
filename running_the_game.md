# Running the Game

This guide covers launching and playing **Arknights: Endfield** on Apple Silicon macOS using the patched CrossOver Wine. For the full build and install process, see [Installation & Setup](installation.md).

## Before You Run

Ensure the setup is complete:

- [ ] Patched Wine built (`./scripts/build-wine.sh all`)
- [ ] Modules swapped into CrossOver (`./scripts/swap-into-crossover.sh`)
- [ ] Bottle created (`./scripts/create-bottle.sh`)
- [ ] Gryphline launcher installed into the "Arknights Endfield" bottle

> **Critical:** Always launch via **`CrossOver_Endfield_Patch.app`**, never the stock `CrossOver.app`. The stock app uses unpatched Wine that fails the ACE anti-cheat.

## Launch Methods

### Method 1: Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`**
2. Select the **Arknights Endfield** bottle
3. Double-click **GRYPHLINK**
4. Use the **dropdown next to the Start button → "Launch with DirectX 11"**
  - The plain **Start** button uses the game's default Vulkan renderer (experimental)

### Method 2: Launch Script

```bash
./scripts/launch-endfield.sh
```bash

This script handles wineserver cleanup, appends `-force-d3d11`, and supports debug logging via the `DEBUG` environment variable.

### Method 3: Direct Wine Invocation

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Graphics Renderer: The DirectX 11 Rule

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan/DX12, and under CrossOver 26.3 both fail:

| Renderer | Status | Notes |
|---|---|---|
| **DirectX 11** | ✅ Works | Routes to D3DMetal/DXMT. Use this. |
| **DirectX 12** | ❌ White screen | `vkd3d` cannot compile the game's DXIL/SM6 shaders. |
| **Vulkan** | ⚠️ Experimental | Requires MoltenVK 1.4.2+; stock 1.2.10 goes black after FPS/V-Sync changes. |

A game update can reset the renderer back to Vulkan/DX12 — if the white screen returns, re-select **"Launch with DirectX 11"** in the launcher.

## In-Game Settings

Once past the login screen:

- **Graphics API:** DirectX 11 (persists in `Software\Gryphline\Endfield` registry)
- **Resolution:** 1080p or 70–80% render scale on 16 GB Macs
- **High Resolution Mode:** Leave **OFF** (causes white screen, [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2))
- **DLSS:** Enabled via CrossOver bottle settings (MetalFX), not in-game

## Performance While Running

On a 16 GB Mac, monitor memory pressure:

```bash

# System-wide free memory percentage

memory_pressure | tail -1

# Swap usage

sysctl vm.swapusage

# Per-thread CPU of the game process

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

**Warning signs:**
- Swap climbing past ~6 GB with free memory near zero → likely freeze incoming
- One game thread at ~100% CPU is normal (Rosetta JIT + Unity main thread)
- GPU busy at 55–65% indicates CPU is the bottleneck

## Troubleshooting Runtime Issues

### "CrossOver_Endfield_Patch is damaged" / exit 137

The bundle signature seal is broken. Re-run the swap script:
```bash
./scripts/swap-into-crossover.sh
```bash
If you edited files manually, re-seal:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### White screen after game update

The update reset the renderer to Vulkan/DX12. Re-launch with **"Launch with DirectX 11"** from the launcher dropdown.

### Black screen on later launches

Delete the game's registry data to reset settings:
```bash

# Via CrossOver GUI: Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield and HKCU\Software\Gryphline\sdk_data

```bash

### Two copies of the game running

Quit both the direct `launch-endfield.sh` instance and the launcher instance. They fight over `Player.log` ("The process cannot access the file…").

### Freeze with sound still playing (16 GB Macs)

Memory-pressure freeze. Force-quit `Endfield.exe`, free memory (close browsers/Discord/Creative Cloud), and relaunch. See [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md).

### Vulkan mode: black screen after FPS change

CrossOver's bundled MoltenVK doesn't survive swapchain recreation. Either:
- Switch to DirectX 11, or
- Upgrade to MoltenVK 1.4.2+ (see [Graphics & Performance](graphics-performance.md#experimental-the-vulkan-renderer))

## Debug Logging

Capture logs when reporting issues:

```bash

# Light logging (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

For direct `wine` calls, use `--debugmsg` (not `WINEDEBUG`, which CrossOver's wrapper overwrites):
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "..."
```bash

To capture the failure signature for bug reports, use the capture helper:
```bash
./scripts/01-capture-failure.sh
```bash

## Next Steps

- **Graphics tuning:** [Graphics & Performance](graphics-performance.md) — backend selection, GPTK4 upgrade
- **16 GB optimization:** [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — measured settings and memory-pressure freeze diagnosis
- **When something breaks:** [Troubleshooting](troubleshooting.md) — comprehensive failure modes and fixes
- **How it works:** [Technical Architecture](technical.md) — Rosetta fixes, anti-cheat port, module swap design
