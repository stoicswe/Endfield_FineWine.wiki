# Running the Game

Once you have completed the [installation](installation.md) and [graphics configuration](graphics-performance.md), this guide covers the day-to-day process of launching and playing **Arknights: Endfield** on your Apple Silicon Mac.

---

## Quick Launch Reference

| Method | Command / Action | Best For |
|--------|------------------|----------|
| **Launcher (GUI)** | Open `CrossOver_Endfield_Patch.app` → Bottle → GRYPHLINK → **Launch with DirectX 11** | Most users; handles login/session |
| **Launch Script** | `./scripts/launch-endfield.sh` | Quick terminal launch; debug logging |
| **Direct Wine** | `CXR/bin/wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11` | Automation / custom args |

---

## 1. Launching via the Gryphline Launcher (Recommended)

The Gryphline launcher manages game updates, login sessions, and passes the correct renderer flag.

### Steps

1. **Open the patched CrossOver app** — **not** the stock `CrossOver.app`:
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash
   Or find "CrossOver_Endfield_Patch" in Launchpad / Spotlight.

2. **Select the bottle** — Click **"Arknights Endfield"** in the bottle list.

3. **Start GRYPHLINK** — Double-click the **GRYPHLINK** entry (or "Launcher" if renamed).

4. **Choose DirectX 11** — In the launcher window, click the **dropdown arrow (▼) next to the Start button** and select **"Launch with DirectX 11"**.
   
   > ⚠️ **Do not click the plain "Start" button.** That launches the game's default **Vulkan** renderer, which requires a newer MoltenVK than CrossOver ships and will show a white/black screen. See [Graphics & Performance → DirectX 11 Requirement](graphics-performance.md#%EF%B8%8F-run-endfield-in-directx-11-or-experimentally-vulkan).

5. **Log in** — The game will reach the login screen. Enter your credentials and play.

---

## 2. Launching via the Helper Script

The repository includes a launch script that handles wineserver cleanup, forces DirectX 11, and supports debug logging.

```bash

# Standard launch (DirectX 11 forced)

./scripts/launch-endfield.sh

# With lightweight debug logging (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# With full CrossOver debug logging (heavy; for bug reports only)

DEBUG=1 ./scripts/launch-endfield.sh

# Override graphics args (e.g., to test Vulkan experimentally)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```text

### What the Script Does

- Kills any stale `wineserver` from previous runs
- Sets `WINEPREFIX` and `CX_ROOT` to the patched CrossOver
- Launches `Endfield.exe` with `-force-d3d11` (or your `GFXARGS`)
- Captures output to `~/endfield-launch.log` when `DEBUG` is set

---

## 3. Launching Directly with Wine (Advanced)

If you need custom arguments or are debugging launch issues:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
BOTTLE="Arknights Endfield"
GAME_EXE="C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"

"$CXR/bin/wine" --bottle "$BOTTLE" \
  --cx-app "$GAME_EXE" -force-d3d11
```bash

### Useful Wine Arguments

| Argument | Purpose |
|----------|---------|
| `-force-d3d11` | Force Unity to use DirectX 11 (required) |
| `-force-vulkan` | Force Vulkan renderer (experimental; needs MoltenVK 1.4.2+) |
| `-force-gfx-metal` | Force Metal (Unity 2021.3+; untested) |
| `-window-mode exclusive` | Exclusive fullscreen |
| `-screen-fullscreen 1` | Fullscreen on launch |
| `-nolog` | Suppress Unity `Player.log` (not recommended) |

---

## 4. Graphics Renderer: Why DirectX 11 Is Mandatory

| Renderer | Status | How to Enable |
|----------|--------|---------------|
| **DirectX 11** | ✅ **Works** — mature D3DMetal path | Launcher → **Launch with DirectX 11** or `-force-d3d11` |
| DirectX 12 | ❌ White screen — `vkd3d` cannot compile game's DXIL/SM6 shaders | Default if not overridden |
| Vulkan | ⚠️ Experimental — needs MoltenVK 1.4.2+; black screen on swapchain recreate | `-force-vulkan` + [patched MoltenVK](graphics-performance.md#experimental-the-vulkan-renderer) |

> **Game updates reset the renderer.** If you suddenly get a white screen after an update, the game reverted to Vulkan/DX12. Re-select **Launch with DirectX 11** in the launcher.

---

## 5. Debug Logging

### Lightweight (Recommended for Routine Use)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash
- Enables `err+all` (Wine errors only)
- Low overhead; safe during gameplay
- Output to `~/endfield-launch.log`

### Full Debug (For Bug Reports)

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash
- Enables CrossOver's default heavy channel set via `CX_LOG`
- Includes `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname`
- Large logs; use only when capturing a failure

### Manual Channel Selection

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+unwind,+ntoskrnl,+process" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** Do **not** use `WINEDEBUG=...` — CrossOver's `bin/wine` wrapper overwrites it. Use `--debugmsg` or `CX_LOG` instead.

---

## 6. In-Game Settings Recommendations

### For Best Stability (All Macs)

| Setting | Value | Reason |
|---------|-------|--------|
| **Graphics API** | DirectX 11 (via launcher) | Only working path |
| **Render Scale** | 100% (or 70–80% on 16 GB) | Reduces VRAM pressure |
| **Texture Quality** | Medium (Low on 16 GB) | Main memory consumer |
| **Shadow Quality** | Very Low | Reduces draw calls (CPU bound) |
| **Volumetric Fog/Cloud** | Off / Very Low | Heavy on unified memory |
| **DLSS / Image Enhancement** | DLAA or Quality | MetalFX upscaling via D3DMetal |
| **V-Sync** | Off (or 60 FPS cap) | Steadier frame pacing |
| **NVIDIA Reflex** | On | Reduces latency |
| **High Resolution Mode** (CrossOver bottle) | **OFF** | Causes white screen ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)) |

### For 16 GB Macs (Memory-Constrained)

See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md#settings-that-work-on-16-gb) for measured settings that avoid the memory-pressure freeze.

---

## 7. Common Runtime Issues & Quick Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to Vulkan/DX12 after update | Launcher → **Launch with DirectX 11** |
| **Black screen after FPS/V-Sync change (Vulkan)** | MoltenVK swapchain bug | Use DX11, or upgrade to MoltenVK 1.4.2+ |
| **Logged out / WindowServer killed (Snowy Forest)** | GPU hang with stock MoltenVK | Use DX11 or [patched MoltenVK](graphics-performance.md#experimental-the-vulkan-renderer) |
| **"unityplayer.dll missing or corrupt" (error 1114)** | Overwrote D3DMetal DLLs or bad working dir | Restore stock `d3d11/d3d12/dxgi.dll`; launch via launcher |
| **Two game instances running** | Launched via script + launcher | Quit both; start one |
| **Freeze with sound playing (16 GB)** | Memory pressure / swap exhaustion | Close apps; see [16 GB guide](14-performance-on-16gb-macs.md#the-memory-pressure-freeze) |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature seal | Re-run `./scripts/swap-into-crossover.sh` (re-seals) |

Full troubleshooting: [troubleshooting.md](troubleshooting.md)

---

## 8. Stopping the Game Cleanly

### Normal Exit

- Use the in-game menu → **Quit Game** → confirm.
- The launcher will remain open; you can relaunch from there.

### Force Quit (If Frozen)

```bash

# Kill the game process tree via wineserver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
This is cleaner than `killall` and ensures the wineserver shuts down properly.

---

## 9. Updating the Game

1. Launch the **Gryphline launcher** via the patched CrossOver (as in Section 1).
2. The launcher will check for updates and download them automatically.
3. **After any update:** verify the renderer is still set to **DirectX 11** (the update may reset it).
4. If the game fails to launch post-update, see [Troubleshooting → White Screen After Update](troubleshooting.md#white--blank-screen-very-common-after-a-game-update).

---

## 10. Updating the Patched CrossOver

When a new CrossOver version is released (e.g., 26.3 → 26.4):

1. **Install the new CrossOver** from CodeWeavers (replaces `/Applications/CrossOver.app`).
2. **Rebuild the patched Wine** against the new version:
   ```bash
   cd Endfield_FineWine
   git pull
   ./scripts/build-wine.sh all
```bash
3. **Re-deploy into the new CrossOver**:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
4. **Test** — the bottle and game data are preserved in `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/`.

> The patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are version-specific to the Wine ABI. They must be rebuilt for each CrossOver/Wine version.

---

## 11. Performance Monitoring During Play

### Quick Health Check (Terminal)

```bash

# Swap usage

sysctl vm.swapusage

# Memory pressure

memory_pressure | tail -1

# Top memory users

top -l 1 -o mem -n 10 -stats command,mem

# GPU utilization (Apple Silicon)

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

### Warning Signs

- **Swap > 6 GB** with **free memory near zero** → memory-pressure freeze imminent
- **GPU memory collapsing** (e.g., 5 GB → 0.4 GB) while game thread spins at 100% → same freeze
- **CPU > 95°C sustained** → thermal throttling; ensure active cooling (MacBook Pro / Studio / mini only)

---

## 12. Related Documentation

| Topic | Document |
|-------|----------|
| Full installation & build | [installation.md](installation.md) |
| Graphics backends, GPTK4, Vulkan | [graphics-performance.md](graphics-performance.md) |
| Common failures & fixes | [troubleshooting.md](troubleshooting.md) |
| 16 GB Mac performance details | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Technical architecture deep-dive | [technical.md](technical.md) |
| Launch script source | [scripts/launch-endfield.sh](../scripts/launch-endfield.sh) |

---

## 13. Getting Help

If you encounter an issue not covered here:

1. **Capture a debug log**:
   ```bash
   DEBUG=1 ./scripts/launch-endfield.sh

# or use the failure capture script:

   ./scripts/01-capture-failure.sh
```text
2. **Check existing issues**: [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
3. **Open a new issue** with:
  - Mac model / chip / RAM / macOS version
  - CrossOver version
  - The debug log (trimmed to relevant section)
  - Steps to reproduce

---

> **Remember:** Always launch via **`CrossOver_Endfield_Patch.app`** (the patched copy), never the stock `CrossOver.app`. The anti-cheat fixes only exist in the patched modules.
