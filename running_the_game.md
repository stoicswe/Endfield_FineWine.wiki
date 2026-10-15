# Running the Game — Endfield_FineWine

> **Getting Started** · [README](../README.md) · [Installation](installation.md) · [Graphics & Performance](graphics-performance.md) · [Troubleshooting](troubleshooting.md)

This page covers how to **launch and play Arknights: Endfield** on Apple Silicon macOS once the patched CrossOver build has been built, swapped into CrossOver, and the game bottle has been created. If you have not completed those steps yet, start with [Installation](installation.md).

---

## 1. Before You Launch

Make sure the following are in place:

| Requirement | Detail |
|-------------|--------|
| **Patched CrossOver** | `/Applications/CrossOver_Endfield_Patch.app` (CrossOver 26.3 with the patched Wine modules swapped in). **Do not launch the game from the stock `CrossOver.app`.** |
| **Bottle** | A CrossOver bottle named `Arknights Endfield` (Windows 11, 64-bit). |
| **Game installed** | The Gryphline launcher installed into the bottle, and Arknights: Endfield downloaded through it. |
| **Launcher alias** | `Arknights Endfield.app` created next to the patched CrossOver (by `scripts/swap-into-crossover.sh` or `scripts/make-launcher-app.sh`). |
| **Rosetta 2** | Installed (`softwareupdate --install-rosetta --agree-to-license`). |

If any of these are missing, go back to [Installation](installation.md) and complete steps 1–4 first.

---

## 2. Launch Methods

There are three ways to start the game. Method 1 is recommended for daily play.

### Method 1 — Double-clickable launcher app (recommended)

The installer creates a double-clickable **`Arknights Endfield.app`** next to the patched CrossOver bundle (typically at `/Applications/Arknights Endfield.app`). You can (re)create it at any time with:

```bash
./scripts/make-launcher-app.sh
```bash

**What it does:** Opens the Gryphline launcher (`Launcher.exe`) through CrossOver's **direct wine path** (`wine --cx-app`). This path keeps the launcher's Chromium/QtWebEngine renderer alive, whereas the CrossOver GUI's bottle *Start* button crashes it ([docs/15](project-information/15-launcher-qtwebengine-crash.md)).

**How to use it:**

1. Double-click `Arknights Endfield.app`.
2. The Gryphline launcher opens. Log in if needed.
3. Install or update Arknights: Endfield from within the launcher.
4. Click **Play** / **Launch** in the launcher to start the game.

> **Tip:** The launcher alias is configured to pass `-force-d3d11` to the game. If you recreated it manually and want it to point at the game executable directly instead of the launcher, run:
> ```bash
> ./scripts/make-launcher-app.sh --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" --gfxargs "-force-d3d11"
> ```

### Method 2 — Direct game launch (skip the launcher)

Once the game is installed, you can bypass the Gryphline launcher entirely and start `Endfield.exe` directly. This is faster and avoids the launcher crash issue.

**Using the helper script (recommended):**

```bash
./scripts/launch-endfield.sh
```bash

The script handles `wineserver` cleanup, graphics arguments, and optional debug logging.

**Or invoke wine directly:**

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Method 3 — Via the CrossOver GUI Start button (not recommended)

You can open the bottle in `CrossOver_Endfield_Patch.app`, select **Arknights Endfield**, and click **Start**. However:

- The Gryphline launcher's Chromium renderer usually crashes on this path ([docs/15](project-information/15-launcher-qtwebengine-crash.md)).
- The plain Start button uses the game's default renderer (Vulkan/DX12), which does not render correctly under CrossOver 26.3.

If you use this method, make sure the game is set to **DirectX 11** in its graphics settings first, and prefer Method 1 or 2 instead.

---

## 3. Graphics Configuration (Critical)

Endfield must run in **DirectX 11** mode. The game defaults to Vulkan or DirectX 12, both of which fail to render under CrossOver 26.3:

- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → white/blank screen (`Cannot load DXIL conversion library`).
- **Vulkan** → requires a newer MoltenVK than CrossOver ships; experimental and prone to black screens after swapchain recreation.

### Recommended setup

| Setting | Value |
|---------|-------|
| **Game renderer** | DirectX 11 (`-force-d3d11`) |
| **CrossOver backend** | `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Upscaling** | **TAAU** or **AMD FSR3** |
| **NVIDIA DLSS** | ❌ **Disabled** (causes black screen under DXMT) |
| **GPTK4** | Optional; not required for DXMT |

### How to force DirectX 11

**Option A — Launcher dropdown (easiest):**
In the Gryphline launcher, use the dropdown next to the **Start** button and select **Launch with DirectX 11**. This passes `-force-d3d11`.

**Option B — Launch flag:**
Add `-force-d3d11` when launching `Endfield.exe` directly (the helper script and launcher alias do this automatically).

**Option C — In-game setting:**
Set the renderer to DirectX 11 in the game's graphics settings and confirm it persists.

> ⚠️ **Do NOT enable NVIDIA DLSS** in the in-game graphics settings when using DXMT — it causes a complete black screen / broken 3D rendering. Use **TAAU** (recommended first) or **AMD FSR3** instead.

### Bottle backend

Ensure the bottle's graphics backend is set to DXMT:

```bash

# Check current backend

grep CX_GRAPHICS_BACKEND "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxbottle.conf"

# Or set it via the CrossOver GUI:

# Bottle → Advanced Settings → Graphics → DXMT

```yaml

The `create-bottle.sh` script configures this automatically. GPTK4 upgrades the separate D3DMetal backend but is **not loaded by DXMT**, so it is optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## 4. Performance Expectations

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3:

| Configuration | Expected FPS |
|---------------|--------------|
| **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| Medium, 100% render scale, D3DMetal | ~60 FPS |
| Medium / Low, DXMT + `-force-d3d11` + TAAU (M1/M2/M3/M4 base, 16 GB) | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** |

### Important hardware notes

- **MacBook Air is OFF-LIMITS.** It has no active cooling. Sustained Rosetta 2 CPU translation causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).
- Expect CPU to be **completely maxed out** (Rosetta 2 JIT + Unity IL2CPP main thread). Temperatures around **~90 °C** are normal on actively cooled machines.
- Performance is **CPU and RAM bound**, not GPU bound. Unified memory means GPU VRAM (5–6 GB) competes with system RAM. Quit background apps (browsers, Discord, etc.) before launching.
- Expect **8–12 GB RAM** usage with DXMT (up to 50% less than D3DMetal's ~16 GB).

For per-chip FPS targets, thermal behavior, swap pressure, and 16 GB Mac specifics, see [performance.md](performance.md) and [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

---

## 5. Debug Logging

If the game fails to launch or behaves unexpectedly, capture a debug log before filing an issue.

**Lightweight (Wine errors only — safe to leave on while playing):**

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

**Full CrossOver log (heavy — use only for debugging):**

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.

When calling `bin/wine` directly, pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), not `WINEDEBUG`. CrossOver's wrapper overwrites `WINEDEBUG` with its own defaults.

For failure capture, use [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) with `WINEDEBUG=+ntoskrnl,+module,+loaddll`.

---

## 6. Troubleshooting (Running-Specific)

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **White / blank screen** | Game reset to Vulkan or DirectX 12 after an update | Force DirectX 11: launcher dropdown **Launch with DirectX 11**, or add `-force-d3d11` |
| **Black screen** | NVIDIA DLSS enabled under DXMT | Disable DLSS; use TAAU or FSR3 |
| **Launcher opens then closes** | QtWebEngine renderer crash on CrossOver GUI Start path | Use `Arknights Endfield.app` (direct path) or `scripts/launch-endfield.sh` |
| **"CrossOver_Endfield_Patch is damaged"** | Broken code-signature seal on patched bundle | Re-run `./scripts/swap-into-crossover.sh` (re-seals the bundle) |
| **ACE "driver error 13"** | Patched modules not loading | Verify you launched the *patched* app, not stock CrossOver |
| **Game freezes, sound keeps playing** | Memory-pressure freeze (common on 16 GB Macs) | Quit background apps, lower Texture Quality, relaunch |
| **Two copies running** | Direct launch + launcher simultaneously | Quit both, start only one |
| **`unityplayer.dll` error 1114** | Graphics DLLs swapped incorrectly, or wrong working directory | Restore default DLLs; launch via Gryphline launcher |
| **High Resolution Mode white screen** | Bottle setting incompatible | Leave High Resolution Mode **off** |

For the full troubleshooting reference, see [troubleshooting.md](troubleshooting.md).

---

## 7. Daily Play Checklist

1. Quit heavy background applications (browsers, Discord, Creative Cloud, etc.).
2. Open `Arknights Endfield.app` (or run `./scripts/launch-endfield.sh`).
3. Confirm the game is in **DirectX 11** mode.
4. Confirm **NVIDIA DLSS is off**; use TAAU or FSR3.
5. Play. Expect ~90 °C thermals on actively cooled Macs — this is normal.
6. When finished, quit the game cleanly. If it hangs, use:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

---

## 8. Related Documentation

- [Installation](installation.md) — build, deploy, bottle creation, and first-time setup
- [Graphics & Performance](graphics-performance.md) — backend selection, GPTK4, DXMT vs D3DMetal, upscaling
- [Performance](performance.md) — hardware specs, FPS targets, thermals, MacBook Air warning
- [14 — Performance on 16 GB Macs](14-performance-on-16gb-macs.md) — memory-constrained tuning
- [Troubleshooting](troubleshooting.md) — common failures and fixes
- [Technical Architecture](technical.md) — how the patches work under the hood
- [Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md) — why the direct launch path is used

---

> **Reminder:** This project provides compatibility patches only. It does not bypass anti-cheat, modify game logic, or redistribute CrossOver, Wine, GPTK, or the game. Running in an unsupported configuration may violate the game's Terms of Service; that risk is yours. See the [README](../README.md) and [LICENSE](LICENSE) for details.
