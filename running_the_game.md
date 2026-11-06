# Running Arknights: Endfield on macOS

> **Part of the [Getting Started](../README.md) guide** — This page covers launching and playing the game after you've completed the [installation](installation.md). For build/deploy steps, see [Installation & Setup](installation.md). For graphics backend selection and performance tuning, see [Graphics & Performance](graphics-performance.md).

---

## Quick Launch Checklist

Before launching, verify:

- [ ] **Patched CrossOver** is at `/Applications/CrossOver_Endfield_Patch.app` (not the stock CrossOver)
- [ ] **Bottle** named `Arknights Endfield` exists in the patched app
- [ ] **Gryphline launcher** is installed in that bottle
- [ ] **Game files** are downloaded via the launcher
- [ ] **Background apps** closed (browsers, Discord, etc.) — see [Performance](performance.md#thermal--cpu-behaviour)

---

## Supported Launch Method

### Via the Gryphline Launcher (Recommended)

This is the **only supported way** to run Endfield with FineWine.

1. Open **`CrossOver_Endfield_Patch.app`** (the patched copy, not the stock CrossOver)
2. Select the **`Arknights Endfield`** bottle
3. Click **Start** → choose **`GRYPHLINK`** / **`Launcher.exe`**
4. In the launcher window, click the **dropdown next to the Start button**
5. Select **`Launch with DirectX 11`**

> **Why this works:** The launcher passes `-force-d3d11` to the game, selecting the DirectX 11 renderer which translates cleanly through D3DMetal/DXMT. The plain "Start" button uses the game's default renderer (Vulkan/DX12), which fails on macOS.

### If the Launcher Closes Immediately

The launcher's QtWebEngine renderer crashes when started via CrossOver's GUI "Start" button. This is a known Chromium-under-Wine issue ([details](project-information/15-launcher-qtwebengine-crash.md)).

**Workaround:** Launch the launcher from Terminal:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

Once the launcher is open, use its **Launch with DirectX 11** dropdown as normal.

---

## Launch Options Reference

| Method | Command / Action | Supported? | Notes |
|--------|------------------|------------|-------|
| **Launcher → Launch with DirectX 11** | GUI dropdown | ✅ **Yes** | Primary supported method |
| **Launcher → Start (plain)** | GUI button | ❌ No | Uses default renderer (DX12/Vulkan) → white screen |
| **`scripts/launch-endfield.sh`** | Direct `Endfield.exe` launch | ⚠️ Reference only | Can stop at black window on recent builds |
| **`wine --cx-app Endfield.exe -force-d3d11`** | Direct with flag | ⚠️ Reference only | Bypasses launcher session setup |

### Why Direct Launch Isn't Supported

- The launcher establishes the game's working directory and session state
- Direct launches can hit `unityplayer.dll` init failure (Windows error **1114**)
- Recent game builds may show a black window and never progress
- The launcher also handles game updates and authentication

---

## Graphics Backend & Renderer

The game's renderer and CrossOver's backend are **two independent settings**:

| Game Renderer (set in launcher) | CrossOver Backend (bottle setting) | Result |
|--------------------------------|-----------------------------------|--------|
| **DirectX 11** (`-force-d3d11`) | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | ⭐ **Best** — 120 FPS on M4 Pro, ~8–12 GB RAM |
| DirectX 11 | D3DMetal | 🔶 Works, slower, ~16 GB RAM |
| Vulkan (`-force-vulkan`) | (uses MoltenVK, not bottle backend) | ✅ Works, ~half GPU memory, smoother pacing |
| DirectX 12 (default) | Any | ❌ White screen — `vkd3d` can't compile DXIL shaders |

### Recommended Configuration (2026-10)

```ini

# Bottle: Arknights Endfield

CX_GRAPHICS_BACKEND = dxmt
WINEMSYNC = 1
DXMT_ENABLE_NVEXT = 1   # DLSS via MetalFX (needs DXMT NGX fix)
```bash

> **DLSS Note:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing black screen with DLSS. Use **TAAU** or **AMD FSR3** on stock DXMT. The fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS via MetalFX — not included in FineWine 1.2.3. See [Technical: DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds).

### Changing the Backend

```bash

# Via script (re-applies all recommended settings)

UPDATE=1 BACKEND=dxmt ./scripts/create-bottle.sh

# Or manually in CrossOver_Endfield_Patch.app:

# Bottle → Advanced Settings → Graphics → DXMT

# Enable: MSync, DLSS (MetalFX)

```yaml

---

## In-Game Graphics Settings

Once at the login screen, configure these for best performance:

| Setting | Recommended Value | Reason |
|---------|-------------------|--------|
| **Graphics Quality** | Custom | Fine-tune per below |
| **Resolution** | 1080p or 70–80% render scale | Reduces GPU memory pressure |
| **FPS Cap** | 60 or 120 | 60 = steadier pacing; 120 = max if stable |
| **V-Sync** | Off | Lower latency |
| **Texture Quality** | Medium (Low on 16 GB) | Main memory lever — textures live in unified memory |
| **Shadow Quality** | Very Low | Adds draw calls (CPU bottleneck) |
| **Volumetric Fog / Cloud** | Off / Very Low | Expensive GPU effects |
| **Image Enhancement** | TAAU or AMD FSR3 Native AA | DLSS broken on stock DXMT 0.80 |
| **NVIDIA Reflex** | On | Reduces latency |
| **Chromatic Aberration** | Off | Free sharpness gain |
| **Sharpening** | 0.3–0.5 | Helps with upscaler softness |

> **16 GB Macs:** See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — memory is the limit. Close all background apps, use Low/Medium textures, cap at 60 FPS.

---

## Runtime Troubleshooting

### White / Blank Screen

**Cause:** Game reset to DirectX 12 renderer (common after game updates).

**Fix:** Use **Launch with DirectX 11** in the launcher dropdown. Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` (error 1114).

### Black Window on Launch

**Cause:** Direct launch without launcher, or DX12 renderer selected.

**Fix:**
1. Launch via launcher with **Launch with DirectX 11**
2. If using `launch-endfield.sh`, add `-force-d3d11` (but prefer launcher)

### Game Freezes, Sound Continues (16 GB Macs)

**Cause:** Memory-pressure freeze — unified memory exhausted, compressor stalled.

**Fix:**
1. Force-quit `Endfield.exe` (progress saved server-side)
2. Close background apps, lower Texture Quality, cap FPS at 60
3. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md#the-memory-pressure-freeze)

### Launcher Won't Stay Open

**Cause:** QtWebEngine renderer crash under CrossOver GUI path.

**Fix:** Launch launcher via Terminal (see [If the Launcher Closes Immediately](#if-the-launcher-closes-immediately)).

### "CrossOver_Endfield_Patch is damaged"

**Cause:** Bundle signature seal broken after manual edits.

**Fix:** Re-run `./scripts/swap-into-crossover.sh` (re-seals the bundle). Or manually:
```bash
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### Two Game Instances Running

**Cause:** Launcher start + direct launch, or double-click.

**Fix:** Quit both (`pkill -9 Endfield.exe wineserver`), restart one via launcher.

---

## Debug Logging

### Lightweight (errors only, safe for gameplay)

```bash
DEBUG=light ./scripts/launch-endfield.sh

# Log: ~/endfield-debug/<timestamp>/cxlog.txt

```bash

### Full CrossOver Log (heavy, for bug reports)

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

### Manual Wine Debug Channels

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg "err+all,+seh,+module,+loaddll" \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> **Note:** Use `--debugmsg`, not `WINEDEBUG` — CrossOver's wrapper overwrites `WINEDEBUG`.

---

## Performance Monitoring

### Real-Time Metals HUD

Enable Apple's Metal Performance HUD for live FPS, frame timing, GPU memory:
```bash
METAL_HUD=1 ./scripts/create-bottle.sh

# Or in Patcher app: Tools → Metal HUD…

```bash
Restart the bottle after toggling.

### Command-Line Diagnostics

```bash

# Swap usage

sysctl vm.swapusage

# Memory pressure

memory_pressure | tail -1

# GPU utilization & VRAM

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Game thread CPU usage

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# 5-second call stack sample (look for MTLCompiler/AGXMetal)

sample "$(pgrep -f 'Endfield[.]exe' | head -1)" 5 1
```bash

---

## Mods (EFMI / XXMI)

Mod support is **experimental** and requires additional configuration:

1. Install XXMI Launcher + EFMI in the bottle
2. Apply the **mod chain** fix so 3DMigoto hands off to CrossOver's D3D11 backend:
   ```bash
   MOD_CHAIN=1 ./scripts/swap-into-crossover.sh

# Or in Patcher app: Mod chain (EFMI) → Apply

```bash
3. Launch via XXMI Launcher (not Gryphline directly)

See [Mod Injection Research](../mod-injection/README.md) for full details, load-order mechanics, and the `[System] proxy_d3d11` chain configuration.

---

## Steam / NotProton Integration

To run via Steam with NotProton:

```bash

# Register FineWine as a Steam compatibility tool

./scripts/notproton-register.sh

# Restart Steam, then in game Properties → Compatibility:

# Force compatibility tool → "CrossOver 26.3 - Endfield FineWine - Rosetta"

# Launch Options: -force-d3d11

```text

See [NotProton Integration](notproton.md) for full setup, logging, and troubleshooting.

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Installation & initial setup | [installation.md](installation.md) |
| Graphics backends, GPTK4, performance | [graphics-performance.md](graphics-performance.md) |
| Hardware specs & measured FPS | [performance.md](performance.md) |
| 16 GB Mac tuning & memory freeze | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Common failures & fixes | [troubleshooting.md](troubleshooting.md) |
| Technical architecture deep-dive | [technical.md](technical.md) |
| NotProton / Steam integration | [notproton.md](notproton.md) |
| Mod injection (EFMI/XXMI) | [mod-injection/README.md](../mod-injection/README.md) |

---

## Getting Help

If you hit an issue not covered here:

1. **Capture a failure log:**
   ```bash
   ./scripts/01-capture-failure.sh

# Output: ~/endfield-debug/<timestamp>/

```bash

2. **Check existing issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)

3. **Open a new issue** with:
  - macOS version (`sw_vers`)
  - CrossOver version (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`)
  - Chip (M1/M2/M3/M4, Pro/Max/Base)
  - RAM
  - The captured log
  - What you've already tried

---

> **Remember:** This is compatibility work (like Valve's Proton), not a cheat or DRM bypass. Running the game in an unsupported configuration may violate its Terms of Service — that risk is yours. See [LICENSE](../LICENSE) and the [README](../README.md#scope--ethics).
