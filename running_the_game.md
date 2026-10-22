# Running the Game

This guide covers everything you need to know to launch and run **Arknights: Endfield** on your Apple Silicon Mac using the patched CrossOver Wine. It assumes you've already completed the [Installation & Setup](installation.md) steps — building the patched Wine, deploying it into CrossOver, creating the bottle, and installing the game.

---

## Prerequisites

Before launching the game, ensure the following:

1. **Patched CrossOver App**: You must be running the patched CrossOver app (`CrossOver_Endfield_Patch.app`) — **not** the stock CrossOver. The anti-cheat patches are only active in the patched version.
2. **Bottle Created**: The `Arknights Endfield` bottle must have been created using the patched app.
3. **Game Installed**: The game must be fully installed via the Gryphline launcher.
4. **DirectX 11 Mode**: Endfield defaults to Vulkan/DX12, which does **not** work under CrossOver. You must launch the game in **DirectX 11** mode.

---

## Launching the Game

### Option 1: Using the Launch Script (Recommended)

The easiest and most reliable way to launch the game is via the provided launch script:

```bash
./scripts/launch-endfield.sh
```bash

This script:
- Cleans up any leftover Wine processes.
- Sets the correct graphics backend (`CX_GRAPHICS_BACKEND=dxmt`).
- Forces DirectX 11 mode with `-force-d3d11`.
- Optionally enables debug logging.

#### Launch Script Options

| Environment Variable | Description |
|---|---|
| `DEBUG=light` | Enables Wine error logging only (cheap, safe to leave on). |
| `DEBUG=1` | Enables full CrossOver debug logging (heavy, for troubleshooting). |
| `GFXARGS="-force-vulkan"` | Overrides the default `-force-d3d11` flag. |

Example with debug logging:

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

### Option 2: Manual Launch via Wine

If you prefer to launch the game manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** The game path may vary depending on your installation. Adjust the `--cx-app` argument accordingly.

---

## Graphics Backend Selection

The patched CrossOver supports multiple graphics backends. The recommended configuration for Endfield is **DXMT** with DirectX 11:

| Backend | Description | Status |
|---|---|---|
| **DXMT** | DirectX 11 → Metal (recommended) | ✅ Best performance |
| **D3DMetal** | DirectX 11/12 → Metal | ✅ Good, slightly slower |
| **DXVK** | DirectX 11 → Vulkan → Metal | ⚠️ Functional, slower |
| **Vulkan** | Native Vulkan → MoltenVK | ✅ Works with patched MoltenVK |

### Setting the Backend

The backend is configured in the bottle's `cxbottle.conf` file:

```ini
"CX_GRAPHICS_BACKEND" = "dxmt"
"DXMT_ENABLE_NVEXT" = "1"
"WINEMSYNC" = "1"
```sql

You can also set it via the CrossOver GUI:
1. Select the `Arknights Endfield` bottle.
2. Go to **Advanced Settings → Graphics**.
3. Choose **DXMT** from the backend dropdown.
4. Enable **MSync** and **DLSS (MetalFX)** if desired.

---

## Graphics Performance Tuning

For optimal performance, especially on 16 GB Macs, refer to the following resources:

- **[Graphics & Performance Guide](graphics-performance.md)**: Detailed backend comparison, GPTK4 integration, and Vulkan renderer notes.
- **[Performance on 16 GB Macs](14-performance-on-16gb-macs.md)**: Memory management tips, settings recommendations, and thermal behavior.

### Recommended Settings for 16 GB Macs

| Setting | Recommendation |
|---|---|
| **Graphics Quality** | Very Low to Low |
| **Resolution** | 1800×1169 (More Space) or 1512×982 (Default) |
| **Texture Quality** | Medium |
| **Shadow Quality** | Very Low |
| **Volumetric Fog/Cloud** | Off / Very Low |
| **Anti-Aliasing** | TAAU or AMD FSR3 (DLSS requires NGX fix) |
| **Frame Rate Cap** | 60 FPS |

---

## Troubleshooting Launch Issues

### White or Black Screen

This is almost always caused by the game defaulting to **DirectX 12**, which does not work under CrossOver.

**Fix:** Ensure you're launching with `-force-d3d11`:
- Use `./scripts/launch-endfield.sh` (which includes the flag automatically), or
- Select **"Launch with DirectX 11"** from the Gryphline launcher's dropdown menu next to the Start button.

### Game Crashes Immediately

1. **Verify you're using the patched app**: Ensure `CrossOver_Endfield_Patch.app` is running, not the stock CrossOver.
2. **Check for leftover processes**:
   ```bash
   killall wineserver; killall wine
```bash
3. **Recreate the bottle** if it was created with the stock CrossOver:
   ```bash
   ./scripts/create-bottle.sh
```bash

### Launcher Crashes (QtWebEngine)

The Gryphline launcher's Chromium renderer (`QtWebEngineProcess.exe`) may crash under Wine. This is a known issue with no Wine-side fix.

**Workaround:** Launch the game directly using `scripts/launch-endfield.sh` or the manual wine command above. The launcher is only needed for installation and updates.

### DLSS Not Working

If DLSS produces a black screen:
- You're likely using **CrossOver 26.3's stock DXMT 0.80**, which has an NGX resource-parameter bug.
- **Fix:** Use **TAAU** or **AMD FSR3** instead, or apply the [DXMT NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Updating the Game

To update Endfield:
1. Launch the Gryphline launcher from the patched CrossOver app.
2. If the launcher crashes, use the direct wine path:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```javascript
3. Let the launcher download and install the update.
4. After updating, verify the game still launches in DirectX 11 mode — updates can reset the renderer to DirectX 12.

---

## Debug Logging

To capture logs for troubleshooting:

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full logging (CrossOver debug channels)

DEBUG=1 ./scripts/launch-endfield.sh
```bash

Logs are written to `~/endfield-debug/<timestamp>/`.

For manual wine launches with debug output:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all,+loaddll,+seh,+process \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Next Steps

- **Fine-tune graphics settings**: See [Graphics & Performance](graphics-performance.md) for backend-specific optimizations.
- **Mod support**: Refer to the [Mod Injection Research](../mod-injection/README.md) for EFMI/XXMI compatibility.
- **Advanced troubleshooting**: Check the [Troubleshooting Guide](troubleshooting.md) for detailed solutions to common issues.

---

## Related Documentation

- [Installation & Setup](installation.md)
- [Graphics & Performance](graphics-performance.md)
- [Troubleshooting](troubleshooting.md)
- [Technical Architecture](technical.md)
- [Performance on 16 GB Macs](14-performance-on-16gb-macs.md)
