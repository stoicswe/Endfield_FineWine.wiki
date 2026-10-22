# Running the Game

This guide walks you through launching **Arknights: Endfield** after you've built and deployed the patched CrossOver Wine. It covers the two supported launch paths, the graphics flags you need, and how to capture debug logs when something goes wrong.

> **Prerequisite:** Complete [Installation & Setup](installation.md) first — you must have a patched `CrossOver_Endfield_Patch.app` and a bottle named `Arknights Endfield` with the game installed via the Gryphline launcher.

---

## Quick Reference

| What you want to do | Command |
|---|---|
| Launch the game directly (recommended) | `./scripts/launch-endfield.sh` |
| Launch the Gryphline launcher | `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| Launch with Vulkan instead of DirectX 11 | `GFXARGS=-force-vulkan ./scripts/launch-endfield.sh` |
| Capture a debug log | `DEBUG=light ./scripts/launch-endfield.sh` |

---

## 1. Launch the Game Directly (Recommended)

Once the game is installed, you can skip the Gryphline launcher entirely and start `Endfield.exe` directly. This is faster and avoids the launcher's known QtWebEngine crash (see [Troubleshooting](troubleshooting.md#the-gryphline-launcher-crashes-qtwebengine-renderer)).

### Using the launch script

The easiest way is the bundled helper script, which handles wineserver cleanup, graphics flags, and optional logging:

```bash
cd /path/to/Endfield_FineWine
./scripts/launch-endfield.sh
```bash

This script:
- Ensures no stale `wineserver` processes are running.
- Sets `CX_GRAPHICS_BACKEND=dxmt` (the recommended backend).
- Passes `-force-d3d11` to the game (see [Graphics Backends](graphics-performance.md) for why).
- Optionally writes a debug log if `DEBUG` is set.

### Launching wine directly

If you prefer to invoke wine yourself:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** The game has its own login screen, so you don't need the Gryphline launcher to play — only to install or update the game.

---

## 2. Launch the Gryphline Launcher

Use the launcher when you need to **install**, **update**, or **repair** the game.

### From the CrossOver GUI

1. Open `CrossOver_Endfield_Patch.app`.
2. Select the **Arknights Endfield** bottle.
3. Click **Start** next to the Gryphline launcher.

> **⚠️ Known issue:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) can crash on the GUI path under Wine. If the launcher window opens and immediately closes, use the **direct wine path** instead (below).

### Direct wine path (launcher workaround)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

This bypasses the CrossOver GUI's Start button and launches the launcher through wine directly. See [Troubleshooting → The Gryphline launcher crashes (QtWebEngine renderer)](troubleshooting.md#the-gryphline-launcher-crashes-qtwebengine-renderer) for details.

---

## 3. Graphics Backends and Launch Flags

Endfield supports **DirectX 11** and **Vulkan**. DirectX 12 does **not** work under CrossOver 26.3 (see [Troubleshooting → White/blank screen](troubleshooting.md#white--blank-screen)).

### Recommended: DirectX 11 with DXMT

```bash
./scripts/launch-endfield.sh

# or with explicit args:

GFXARGS="-force-d3d11" CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

- **Backend:** `dxmt` (DXMT's D3D11→Metal translation).
- **Flag:** `-force-d3d11` forces the game to use DirectX 11.
- **Upscaling:** Use **TAAU** or **AMD FSR3** (see [DLSS compatibility](technical.md#dlss-under-dxmt-stock-and-patched-builds)).

### Alternative: Vulkan

```bash
GFXARGS=-force-vulkan ./scripts/launch-endfield.sh
```bash

- **Backend:** Uses the patched MoltenVK bundled by the patcher.
- **Upscaling:** TAAU or AMD FSR3 (no DLSS under Vulkan).
- See [Graphics Performance](graphics-performance.md#the-vulkan-renderer) for details.

### Alternative: DirectX 11 with D3DMetal

```bash
GFXARGS="-force-d3d11" CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh
```bash

- **Backend:** `d3dmetal` (Apple's D3DMetal via GPTK).
- Slower than DXMT but supports DLSS via MetalFX.

---

## 4. Debug Logging

When something goes wrong, capture a debug log to diagnose the issue.

### Using the launch script

```bash

# Light logging (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (heavy — CrossOver's default channels + yours)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Logs are written to `~/endfield-debug/<timestamp>/`.

### Using wine directly

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$HOME/endfield-debug/$(date +%s)/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **Important:** CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader`. An exported `WINEDEBUG` environment variable is overwritten unless you use `--debugmsg` or set `CX_LOG`. See [Installation → Debug logging](installation.md#debug-logging) for details.

---

## 5. Common Launch Issues

### Two copies of the game running

If you started the game both directly and through the launcher, they will conflict over save files:

```text
The process cannot access the file...
```text

**Fix:** Quit both instances and start only one.

### Game stopped launching after an update

A game update may have reset the renderer to DirectX 12. See [Troubleshooting → White/blank screen](troubleshooting.md#white--blank-screen).

### Black screen on later launches

See [Troubleshooting → Black screen on later launches](troubleshooting.md#black-screen-on-later-launches).

---

## 6. Next Steps

- **Optimize performance:** See [Graphics Performance](graphics-performance.md) and [Performance on 16 GB Macs](14-performance-on-16gb-macs.md).
- **Install mods:** See [Mod Injection](mod-injection/README.md) for EFMI/XXMI support.
- **Troubleshoot issues:** See [Troubleshooting](troubleshooting.md).

---

## See Also

- [Installation & Setup](installation.md) — Build, deploy, and install the game.
- [Graphics Performance](graphics-performance.md) — Backend selection and GPTK4.
- [Troubleshooting](troubleshooting.md) — Common failures and fixes.
- [Technical Architecture](technical.md) — How the patches work under the hood.
