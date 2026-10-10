# Running the Game

This guide covers everything you need to know to launch and run **Arknights: Endfield** on your Apple Silicon Mac using the patched CrossOver Wine. It assumes you've already completed the [Installation & Setup](installation.md) steps (build → swap → bottle → game install). If you haven't, start there.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Launching the Game](#launching-the-game)
3. [DirectX 11 Mode (Required)](#directx-11-mode-required)
4. [Launch Options & Flags](#launch-options--flags)
5. [Debug Logging](#debug-logging)
6. [Performance Tips](#performance-tips)
7. [Troubleshooting](#troubleshooting)
8. [See Also](#see-also)

---

## Prerequisites

Before launching, ensure you have completed all steps in [Installation & Setup](installation.md):

| Requirement | Status |
|---|---|
| Patched CrossOver app (`CrossOver_Endfield_Patch.app`) | ✅ Required |
| Bottle named `Arknights Endfield` | ✅ Required |
| Gryphline launcher + Endfield installed in the bottle | ✅ Required |
| Game set to **DirectX 11** renderer | ✅ Required (see below) |
| GPTK4 installed *(highly recommended)* | ⚠️ Optional but strongly advised |

> **⚠️ Critical:** You must launch the game through `CrossOver_Endfield_Patch.app` — **not** the stock `CrossOver.app`. The stock app uses unpatched Wine that fails the ACE anti-cheat.

---

## Launching the Game

### Method 1: Through the Gryphline Launcher (Recommended)

1. Open **`CrossOver_Endfield_Patch.app`** (not the stock CrossOver).
2. Select the **Arknights Endfield** bottle.
3. Double-click **GRYPHLINK** to open the launcher.
4. Use the **dropdown next to the Start button** → select **"Launch with DirectX 11"**.

   > The plain **Start** button launches the game's default renderer (Vulkan/DX12), which does not work under CrossOver 26.3. Always use the DirectX 11 option.

5. Log in and play.

### Method 2: Direct Launch via Script

The repository includes a convenience launcher script that handles wineserver cleanup, graphics arguments, and optional debug logging:

```bash
./scripts/launch-endfield.sh
```bash

This script:
- Ensures no stale `wineserver` processes are running
- Sets the correct `WINEPREFIX` and `CX_ROOT`
- Passes `-force-d3d11` to the game
- Optionally captures debug logs (see [Debug Logging](#debug-logging))

### Method 3: Direct Launch via Wine

For advanced users who want full control:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** Launching `Endfield.exe` directly bypasses the Gryphline launcher's working directory setup. If you encounter `unityplayer.dll` errors, use the launcher instead.

---

## DirectX 11 Mode (Required)

**Endfield must run in DirectX 11 mode.** The game defaults to Vulkan or DirectX 12, neither of which works correctly under CrossOver 26.3:

| Renderer | Status | Issue |
|---|---|---|
| **DirectX 11** | ✅ Works | Uses the mature D3DMetal/DXMT path |
| DirectX 12 | ❌ Broken | `vkd3d` cannot compile the game's DXIL/SM6 shaders → white screen |
| Vulkan | ⚠️ Experimental | Requires MoltenVK 1.4.2+ (see [Graphics Performance](graphics-performance.md#experimental-the-vulkan-renderer)) |

### How to Set DirectX 11

**Via the Gryphline launcher:**
- Use the dropdown next to the Start button → **"Launch with DirectX 11"**

**Via launch flag:**
- Add `-force-d3d11` to the game's launch arguments

**Via in-game settings:**
- The game's graphics settings do not expose a renderer selection. You must use one of the methods above.

> **⚠️ Game updates can reset the renderer back to Vulkan/DX12.** If you get a white/blank screen after an update, re-select DirectX 11.

---

## Launch Options & Flags

### Essential Flags

| Flag | Purpose |
|---|---|
| `-force-d3d11` | Forces the game to use DirectX 11 (required) |
| `-force-metal` | Forces D3DMetal backend (alternative to DX11) |
| `-force-vulkan` | Forces Vulkan renderer (experimental) |

### Graphics Backend Environment Variable

Set the CrossOver graphics backend via environment variable:

```bash
export CX_GRAPHICS_BACKEND=dxmt   # Recommended for best performance

# or

export CX_GRAPHICS_BACKEND=d3dmetal  # Default, works well
```html

| Backend | Description | Performance |
|---|---|---|
| `dxmt` | DXMT (DirectX 11 → Metal) | ⭐ Best with GPTK4 |
| `d3dmetal` | Apple D3DMetal (DirectX → Metal) | Good |
| `dxvk` | DXVK (DirectX → Vulkan → Metal) | Slower, fallback |
| `wined3d` | Wine's built-in D3D | Not recommended |

> See [Graphics Performance](graphics-performance.md) for detailed backend comparisons.

### Example: Launch with Custom Flags

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_GRAPHICS_BACKEND=dxmt \
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 -popupwindow
```bash

---

## Debug Logging

### Using the Launch Script

The `launch-endfield.sh` script supports debug logging via the `DEBUG` environment variable:

```bash

# Light logging (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver logging (heavy — use for troubleshooting)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Logs are written to `~/endfield-debug/<timestamp>/`.

### Using Wine Directly

When calling `bin/wine` directly, use `--debugmsg` to specify debug channels:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+seh,+virtual,+process,+module" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```python

> **⚠️ Important:** CrossOver's `bin/wine` wrapper overwrites the `WINEDEBUG` environment variable. Always use `--debugmsg` instead of setting `WINEDEBUG` directly.

### Useful Debug Channels

| Channel | What It Shows |
|---|---|
| `+loaddll` | DLL/module loading (most useful for mod debugging) |
| `+seh` | Structured Exception Handling |
| `+virtual` | Virtual memory operations |
| `+process` | Process creation/termination |
| `+module` | Module loading/unloading |
| `+relay` | Function call relay (very verbose) |

### Capturing Failure Logs

For bug reports, use the failure capture script:

```bash
./scripts/01-capture-failure.sh
```bash

This runs the game with full logging and captures all output to a timestamped directory.

---

## Performance Tips

### Recommended Configuration

| Setting | Value |
|---|---|
| **Graphics Backend** | `dxmt` (DXMT) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK4** | ✅ Installed (highly recommended) |
| **Upscaling** | TAAU or AMD FSR3 |
| **MSync** | ✅ Enabled |

### In-Game Graphics Settings

| Setting | Recommendation |
|---|---|
| **Resolution** | 1080p or use render scale 70-80% |
| **NVIDIA DLSS** | ❌ **Do NOT enable** — causes black screen under DXMT |
| **AMD FSR3** | ✅ Safe alternative |
| **TAAU** | ✅ Safe alternative |
| **V-Sync** | Off (for 120 FPS) or On (for stable frame pacing) |
| **Frame Rate Cap** | 120 (if stable) or 60 (for steadier pacing) |

### System-Level Tips

- **Close background applications** before launching (browsers, Discord, Creative Cloud)
- **Use an actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) — MacBook Air will thermal-throttle severely
- **16 GB Macs:** See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for memory-constrained optimization

### Expected Performance

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + GPTK4 | ~120 FPS |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + GPTK4 | ~45-60 FPS |
| MacBook Air (any chip) | ❌ Not recommended | — |

> See [Performance](performance.md) for the full breakdown.

---

## Troubleshooting

### Common Issues

#### White / Blank Screen

**Cause:** The game is running in Vulkan or DirectX 12 mode.

**Fix:** Launch with `-force-d3d11` or use the Gryphline launcher's **"Launch with DirectX 11"** option.

> A game update can reset the renderer. Re-select DirectX 11 if this happens.

#### Black Screen with NVIDIA DLSS

**Cause:** DLSS is not supported under DXMT.

**Fix:** Disable NVIDIA DLSS in the in-game graphics settings. Use **TAAU** or **AMD FSR3** instead.

#### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** The patched bundle's code signature seal is broken.

**Fix:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run the swap script:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you edited files inside the patched app manually, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

#### ACE "Driver Error 13"

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Fix:**
1. Verify you launched through `CrossOver_Endfield_Patch.app`, not the stock `CrossOver.app`
2. Verify the swap paths are correct
3. Re-run `./scripts/swap-into-crossover.sh`

#### `unityplayer.dll` "Missing or Corrupt" (Error 1114)

**Cause:** DLL initialization failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly.

**Fix:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` files
2. Launch via the Gryphline launcher (not directly)

#### Two Copies of the Game Running

**Cause:** A direct `launch-endfield.sh` start plus one from the launcher.

**Fix:** Quit both instances and start only one.

#### Freeze with Sound Still Playing (16 GB Macs)

**Cause:** Memory-pressure freeze (see [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)).

**Fix:** Force-quit the game, free memory, relaunch.

### Getting Help

If you encounter an issue not covered here:

1. Capture a failure log:
   ```bash
   ./scripts/01-capture-failure.sh
```bash
2. Check the [Troubleshooting](troubleshooting.md) page for more detailed guidance
3. Open an issue on [GitHub](https://github.com/stoicswe/Endfield_FineWine/issues) with your logs

---

## See Also

- [Installation & Setup](installation.md) — Build, deploy, and install the game
- [Graphics Performance](graphics-performance.md) — Backend selection, GPTK4, and Vulkan
- [Performance](performance.md) — Hardware specs and real-world performance
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — Memory-constrained optimization
- [Troubleshooting](troubleshooting.md) — Detailed troubleshooting guide
- [Technical Architecture](technical.md) — Deep dive into how the patches work

---

## Quick Reference

```bash

# Launch the game (recommended)

./scripts/launch-endfield.sh

# Launch with debug logging

DEBUG=light ./scripts/launch-endfield.sh

# Launch directly with Wine

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11

# Capture failure logs for bug reports

./scripts/01-capture-failure.sh
```text
