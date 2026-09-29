# Running the Game

This guide covers launching **Arknights: Endfield** after you have built the patched Wine, deployed it into CrossOver, and created the game bottle. If you have not completed setup yet, see [installation.md](installation.md) first.

---

## Launch Methods

### Method 1: FineWine Patcher.app (easiest)

1. Open the latest **FineWine Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Mount the *"Evaluation environment for Windows games …"* DMG if you want GPTK4/D3DMetal 4 (optional — the patcher reads it, never bundles it).
3. Follow the GUI to build, swap, and create the bottle.
4. Launch the game from the patcher or from `CrossOver_Endfield_Patch.app`.

### Method 2: Scripts (recommended for transparency)

```bash
cd Endfield_FineWine

# Build patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Deploy into a fresh CrossOver copy

./scripts/swap-into-crossover.sh

# Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# Launch

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Method 3: Direct wine invocation

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Via the Gryphline launcher (recommended working directory + session setup)

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Or use the convenience script (handles wineserver cleanup + debug logging)

./scripts/launch-endfield.sh
```python

> **Important:** Always launch through `CrossOver_Endfield_Patch.app`, **not** the stock `CrossOver.app`. The stock app contains unpatched Wine and will fail the ACE anti-cheat.

---

## Choosing a Renderer

| Renderer | Status | How to select |
|---|---|---|
| **DirectX 11** | ✅ **Recommended** | Dropdown next to Start button in Gryphlink → *"Launch with DirectX 11"*, or `-force-d3d11` |
| **Vulkan** | ⚠️ Experimental | Requires MoltenVK 1.4.2+; see [graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer) |
| **DirectX 12** | ❌ White screen | `vkd3d` cannot compile the game's DXIL/SM6 shaders; do not use |

A game update can reset the renderer back to Vulkan/DX12, causing a white screen. Re-select **DirectX 11** in the launcher if this happens.

---

## First Launch Checklist

1. **Verify the bundle signature** before first launch:
   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash
   If this fails, re-run `./scripts/swap-into-crossover.sh` — do not launch with a broken seal or macOS will kill every binary inside it.

2. **Confirm the bottle** exists: CrossOver → *Arknights Endfield* → should show GRYPHLINK installed.

3. **Check the graphics backend** in the bottle's Advanced Settings:
  - `CX_GRAPHICS_BACKEND` = `d3dmetal` (default from `create-bottle.sh`)
  - DLSS → on, MSync → on

4. **Launch via the Gryphlink launcher**, not by double-clicking `Endfield.exe` directly. The launcher sets the working directory and passes `-force-d3d11`; launching the EXE directly can trigger `unityplayer.dll` error 1114.

---

## Capturing Logs (if something goes wrong)

```bash

# Lightweight log (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```text

If you are calling `bin/wine` directly, pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), **not** `WINEDEBUG` — CrossOver's wrapper overwrites that variable.

Save the logs and open an issue if the game fails to launch.

---

## Troubleshooting Launch Failures

| Symptom | Likely cause | Fix |
|---|---|---|
| *"CrossOver_Endfield_Patch is damaged"* / exit 137 | Broken bundle seal | Re-run `swap-into-crossover.sh`; do not move to Trash, click Cancel |
| White/blank screen | Game reset to Vulkan/DX12 after update | Use **Launch with DirectX 11** or `-force-d3d11` |
| ACE "driver error 13" | Patched modules not loading | Verify you launched the *patched* app, not stock CrossOver |
| `unityplayer.dll` missing/corrupt (1114) | Swapped D3DMetal DLLs or direct EXE launch | Restore stock `d3d11/d3d12/dxgi.dll`; launch via launcher |
| GRYPHLINK not listed in bottle | Shortcuts not registered | Run `cxmenu --bottle "Arknights Endfield" --install` |

For deeper issues, see [troubleshooting.md](troubleshooting.md).

---

## What to Expect

- **First launch** compiles MoltenVK pipelines (if Vulkan) or warms D3DMetal shaders — may take 1–2 minutes.
- **CPU:** Maxed out on one core (Rosetta 2 JIT + Unity IL2CPP main thread).
- **Thermals:** ~90 °C on actively cooled Macs; normal.
- **FPS:** ~60 FPS on Medium at 100% render scale on M4 Pro / 24 GB.
- **Memory:** 5–6 GB GPU allocations share unified RAM; quit browsers/Discord before playing.

> ⚠️ **MacBook Air is off-limits** — no active cooling, severe thermal throttling.

---

## Related Documentation

- **[Installation & setup](installation.md)** — full build, deploy, bottle, and debug-logging instructions.
- **[Graphics & performance](graphics-performance.md)** — backend selection, GPTK4 install, Vulkan experiment.
- **[Troubleshooting](troubleshooting.md)** — complete failure reference with log captures.
- **[16 GB Mac performance](14-performance-on-16gb-macs.md)** — measured memory pressure, settings that play.
- **[Technical architecture](technical.md)** — how the Rosetta fixes, anti-cheat port, and module swap work.
