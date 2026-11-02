# Running the Game

Complete guide to launching and playing **Arknights: Endfield** on Apple Silicon macOS using the FineWine-patched CrossOver.

---

## Overview

Once you've completed the [installation](installation.md) and [graphics configuration](graphics-performance.md), this page covers the actual process of running the game, launch options, debugging, and optimizing your gameplay experience.

> **Key Principle:** Always launch the game **through the Gryphline launcher** using the patched CrossOver app (`CrossOver_Endfield_Patch.app`). Direct launches of `Endfield.exe` are not supported and may result in a black window on recent game builds.

---

## Supported Launch Methods

### 1. Gryphline Launcher — **Recommended & Supported**

This is the only fully supported way to play. The launcher handles game updates, authentication, and passes the required `-force-d3d11` flag automatically.

#### Steps:

1. **Open the patched CrossOver app** (not the stock CrossOver):
   ```bash
   open /Applications/CrossOver_Endfield_Patch.app
```bash

2. **Select the "Arknights Endfield" bottle** in the CrossOver sidebar.

3. **Click the "Start" button dropdown** (▼ next to "Start") and choose:
   > **Launch with DirectX 11**

   This passes `-force-d3d11` to the game, selecting the DirectX 11 renderer which works with D3DMetal/DXMT.

   ![Launcher dropdown showing "Launch with DirectX 11"](docs/screenshot_launcher_dropdown.png)

4. **Log in** to your Gryphline account and start the game.

> **Why the dropdown?** The plain "Start" button uses the game's default renderer (Vulkan/DirectX 12), which fails under CrossOver 26.3 with a white screen. The dropdown explicitly selects DirectX 11.

---

### 2. Command Line (Launcher via Wine) — **Fallback if GUI Fails**

If the launcher window closes immediately when started from CrossOver's GUI (a known QtWebEngine/Chromium renderer crash under Wine), launch it directly via the `wine` command:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

- `--wait-children` keeps the wrapper attached until the game process exits.
- `--cx-app` uses CrossOver's launcher resolution (respects bottle settings, graphics backend, etc.).

This bypasses the CrossOver GUI's `cxmenu` path that triggers the renderer crash. See [troubleshooting → Launcher QtWebEngine crash](troubleshooting.md#the-gryphline-launcher-opens-and-then-immediately-closes).

---

### 3. Direct Game Launch — **Unsupported (Reference Only)**

> ⚠️ **Not supported.** Starting `Endfield.exe` directly without the Gryphline launcher is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash

# Using the launch script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Why it's unsupported:**
- The launcher sets up the game's working directory and session state
- Direct launches can hit `unityplayer.dll` init failure (Windows error 1114)
- No automatic game updates or authentication handling
- Recent game builds may stop at a black window

---

## Launch Flags & Renderer Selection

| Flag | Effect | When to Use |
|------|--------|-------------|
| `-force-d3d11` | Forces DirectX 11 renderer (→ D3DMetal/DXMT) | **Default for FineWine** — most stable, best mod support |
| `-force-vulkan` | Forces Vulkan renderer (→ MoltenVK) | Testing Vulkan path; requires patched MoltenVK 1.4.2+ |
| `-force-metal` | Forces D3DMetal backend with DX11 | Alternative DX11 path; slower than DXMT |
| *(no flag)* | Game default (Vulkan/DX12) | **Don't use** — DX12 fails (white screen), Vulkan needs MoltenVK 1.4.2+ |

### Setting Flags in the Launcher

The Gryphline launcher's **Launch with DirectX 11** dropdown automatically adds `-force-d3d11`. No manual flag entry needed.

### Setting Flags for Direct Launch

```bash

# DirectX 11 (recommended)

GFXARGS="-force-d3d11" ./scripts/launch-endfield.sh

# Vulkan (experimental)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```sql

---

## Graphics Backend Selection

The bottle's graphics backend determines how DirectX calls are translated to Metal. Set this in CrossOver → **Arknights Endfield** → **Advanced Settings → Graphics**:

| Backend | `CX_GRAPHICS_BACKEND` | Best For | DLSS Support |
|---------|----------------------|----------|--------------|
| **DXMT** | `dxmt` | **Best performance** (120 FPS on M4 Pro), lowest RAM (~8–12 GB), mod support | TAAU/FSR3 on stock; DLSS via MetalFX with [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **D3DMetal** | `d3dmetal` | Compatibility fallback, DLSS via MetalFX (stock) | ✅ Native MetalFX DLSS |
| **DXVK** | `dxvk` | Fallback only; extra Vulkan hop | ❌ No DLSS |

> **Default for FineWine:** `dxmt` with `-force-d3d11` (set by `create-bottle.sh` and the Patcher's Automated Setup).

### Changing Backend After Creation

```bash

# Via script (updates cxbottle.conf)

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# Or manually in CrossOver GUI:

# Bottle → Advanced Settings → Graphics → select backend → OK

```sql

---

## Debug Logging

Capture logs when troubleshooting launch issues or reporting bugs.

### Light Debug (Errors Only — Safe for Playing)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash
Uses `--debugmsg err+all` — cheap enough to leave on during gameplay.

### Full Debug (Heavy — For Bug Reports)

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash
Uses CrossOver's default heavy channel list. Large logs; use only for capture.

### Manual Wine Command with Custom Channels

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg +loaddll,+module,+ntoskrnl,+seh,+process \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" 2>&1 | tee launch.log
```python

> **Important:** Pass channels via `--debugmsg`, **not** `WINEDEBUG`. CrossOver's `bin/wine` wrapper overwrites `WINEDEBUG` (with `-all` or its own `CX_LOG` channels).

### Log Locations

| Method | Log Location |
|--------|--------------|
| `DEBUG=light/1` scripts | `~/endfield-debug/<timestamp>/cxlog.txt` |
| Manual `--debugmsg` | Stdout/stderr (pipe to file) |
| Steam/NotProton | `~/Library/Application Support/Steam/steamapps/compatdata/<AppID>/finewine-run.log` |

---

## Performance Optimization

### Quick Wins

| Action | Impact |
|--------|--------|
| **Close background apps** (browser, Discord, Creative Cloud, AI tools) | Frees unified memory; biggest single gain on 16 GB Macs |
| **Use DXMT backend** (`CX_GRAPHICS_BACKEND=dxmt`) | ~50% less RAM vs D3DMetal; 120 FPS on M4 Pro |
| **Cap FPS at 60** (in-game or `D3DM_MAX_FPS=60`) | Smoother frame pacing, less heat, lower memory pressure |
| **Set Texture Quality to Medium/Low** (16 GB Macs) | Main memory lever; textures live in unified memory |
| **Disable Volumetric Fog/Cloud** | Expensive GPU effects; main thread bottleneck |

### Per-Hardware Targets

| Mac | Config | Expected FPS |
|-----|--------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M3 Base (8-core, 24 GB) | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — no active cooling | — |

> **Thermals:** Expect ~90 °C on actively cooled Macs under sustained play. This is normal (Apple Silicon throttles at 100–105 °C).

### Memory Pressure Freeze (16 GB Macs)

**Symptom:** Picture freezes, sound continues, swap >6 GB, free memory ~0.

**Fix:** Force-quit `Endfield.exe` (progress saved server-side), close other apps, relaunch.

See [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) for full analysis.

---

## Common Launch Issues & Fixes

| Symptom | Cause | Fix |
|---------|-------|-----|
| **White/blank screen** | Game reset to DirectX 12 after update | Use **Launch with DirectX 11** in launcher dropdown |
| **Launcher opens then closes** | QtWebEngine renderer crash in CrossOver GUI | Launch via `wine --cx-app Launcher.exe` (see [§2](#2-command-line-launcher-via-wine---fallback-if-gui-fails)) |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code signature seal | Re-run `./scripts/swap-into-crossover.sh` (re-seals bundle) |
| **Opens stock CrossOver instead of patched** | Launcher stubs bound to old bundle ID | Delete `~/Applications/CrossOver/` stubs; recreate bottle from patched app |
| **Black window on direct launch** | Unsupported launch method | Use Gryphline launcher with **Launch with DirectX 11** |
| **DLSS enables → black screen** | CrossOver 26.3 DXMT 0.80 NGX bug | Use **TAAU** or **AMD FSR3**; DLSS needs [DXMT NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **Vulkan: logged out after Snowy Forest** | GPU hang kills WindowServer (MoltenVK <1.4.2) | Use DX11 or ensure patched MoltenVK 1.4.2+ is active |
| **Two game instances running** | Direct launch + launcher launch | Quit both; start one via launcher |

Full troubleshooting: [troubleshooting.md](troubleshooting.md)

---

## Mod Support (EFMI/XXMI)

FineWine supports the **EFMI mod platform** (3DMigoto-based) when using the DirectX 11 path.

### Requirements

- Bottle backend: **DXMT** (recommended) or **D3DMetal**
- Game renderer: **DirectX 11** (`-force-d3d11`)
- EFMI installed via XXMI Launcher into the bottle

### Configuration

The mod chain is configured via `d3dx.ini` → `[System] proxy_d3d11` pointing at CrossOver's backend `d3d11.dll`. The FineWine Patcher and `swap-into-crossover.sh` can apply this automatically:

```bash

# Enable mod chain for current backend (DXMT example)

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

Or use the **FineWine Patcher.app** → **Mod chain (EFMI)** group box.

See [Mod Injection Research](../mod-injection/README.md) for full details.

---

## Steam / NotProton Integration

If you added Endfield as a non-Steam game or own it on Steam, you can use the FineWine-patched CrossOver via **NotProton**:

```bash

# Register FineWine as a Steam compatibility tool

./scripts/notproton-register.sh

# Then in Steam: Properties → Compatibility → Force "CrossOver 26.3 - Endfield FineWine - Rosetta"

# Launch Options: -force-d3d11

```text

See [NotProton Integration](notproton.md) for full setup.

---

## Verification Checklist

After launching, verify everything is working:

- [ ] Game reaches **login screen** (not white/black screen)
- [ ] **ACE anti-cheat passes** — no "driver error 13" or crash
- [ ] Graphics backend shows in log: `using dxmt as the graphics backend` (or `d3dmetal`)
- [ ] **DirectX 11 renderer active** — check in-game settings or log for `D3D11`
- [ ] **FPS counter** (enable in-game or via Metal HUD) shows playable frame rate
- [ ] **No memory pressure freeze** within first 10 minutes
- [ ] **Mods load** (if using EFMI) — check `EFMI/d3d11_log.txt` for `Proxy loading active`

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Full installation & build process | [installation.md](installation.md) |
| Graphics backends, GPTK4, DLSS | [graphics-performance.md](graphics-performance.md) |
| Troubleshooting common issues | [troubleshooting.md](troubleshooting.md) |
| Performance on 16 GB Macs | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Technical architecture deep dive | [technical.md](technical.md) |
| NotProton/Steam integration | [notproton.md](notproton.md) |
| Mod injection (EFMI/XXMI) | [mod-injection/README.md](../mod-injection/README.md) |

---

## Quick Reference Card

```bash

# 1. Open patched CrossOver (NOT stock)

open /Applications/CrossOver_Endfield_Patch.app

# 2. In CrossOver GUI: Bottle "Arknights Endfield" → Start ▼ → "Launch with DirectX 11"

# 3. If launcher crashes immediately, use terminal fallback:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# 4. For debug logs:

DEBUG=light ./scripts/launch-endfield.sh

# 5. Switch backend (DXMT recommended):

BACKEND=dxmt UPDATE=1 ./scripts/create-bottle.sh

# 6. Enable mod chain:

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```yaml

---

> **Remember:** This project provides compatibility patches — it does **not** bypass anti-cheat. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](../LICENSE).
