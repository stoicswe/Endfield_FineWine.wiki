# Running the Game

Once you have successfully installed Arknights: Endfield using the Endfield_FineWine patcher or manual installation process, there are several ways to launch and play the game. This guide covers the recommended methods for running the game on your Apple Silicon Mac.

## Recommended Launch Methods

### Using the Launcher Alias (Recommended for Most Users)

The Endfield_FineWine installer creates a double-clickable **`Arknights Endfield.app`** alias next to your patched CrossOver application (typically in `/Applications/`). This is the recommended way to launch the game for most users.

**To run the game:**
1. Locate the `Arknights Endfield.app` alias (created next to your patched CrossOver app)
2. Double-click the application icon

This launcher opens the Gryphline launcher through the direct Wine path, which avoids the Chromium renderer crash that occurs when launching from the CrossOver GUI's Start button.

> **Why use the launcher alias?**  
> The Gryphline launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes when started from the CrossOver app's bottle **Start** button, but it stays up when started via the direct `wine --cx-app` path used by this alias. See [docs/15](project-information/15-launcher-qtwebengine-crash.md) for technical details.

### Starting the Game Directly (Bypassing the Launcher)

Once the game is installed and you've logged in at least once, you can start the game directly without going through the launcher using the provided script:

```bash
./scripts/launch-endfield.sh
```bash

This script:
- Handles Wine server cleanup
- Sets appropriate graphics arguments (`-force-d3d11`)
- Provides options for debug logging
- Launches `Endfield.exe` directly

## Alternative Launch Methods

### Manual Wine Invocation

For advanced users who prefer direct control, you can launch the game manually using Wine:

```bash

# Set paths to your patched CrossOver installation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"

# Launch the game directly

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### CrossOver GUI (Not Recommended for Launcher)

While you can attempt to launch the game through the CrossOver GUI:
1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the "Arknights Endfield" bottle
3. Click the **Start** button

**⚠️ Warning:** This method will cause the Gryphline launcher to crash immediately due to the Chromium renderer issue. Use the launcher alias or `launch-endfield.sh` instead.

## Managing the Launcher Alias

### Recreating the Launcher Alias

If you need to recreate the `Arknights Endfield.app` alias (for example, after moving your patched CrossOver application):

```bash
./scripts/make-launcher-app.sh
```bash

### Pointing the Alias Directly at the Game

To make the launcher alias start the game directly (bypassing the Gryphline launcher):

```bash
./scripts/make-launcher-app.sh \
  --target "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  --gfxargs "-force-d3d11"
```bash

After running this command, double-clicking the `Arknights Endfield.app` alias will launch the game directly.

## Graphics Configuration

For optimal performance and stability, Arknights: Endfield must be run in DirectX 11 mode. The game defaults to Vulkan/DirectX 12, which causes rendering issues under CrossOver.

### Setting DirectX 11 via Launcher

1. Launch the Gryphline launcher using the `Arknights Endfield.app` alias
2. Click the dropdown next to the **Start** button
3. Select **"Launch with DirectX 11"**
4. Click **Start**

### Setting DirectX 11 via Launch Arguments

All recommended launch methods automatically include `-force-d3d11`:
- The `launch-endfield.sh` script includes this flag
- Manual Wine invocation includes `-force-d3d11`
- The launcher alias points to a target with this flag when configured

> **⚠️ Critical: Do NOT enable NVIDIA DLSS**  
> Enabling NVIDIA DLSS in the graphics settings causes a black screen under DXMT. Use **TAAU** (Temporal Anti-Aliasing Upscaling) or **AMD FSR3** instead for upscaling.

## Debug Logging

When troubleshooting or reporting issues, capturing detailed logs is essential.

### Light Debug Logging (Recommended for General Use)

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash
- Shows Wine errors only
- Low performance impact
- Suitable to leave enabled while playing

### Full Debug Logging (For Detailed Troubleshooting)

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash
- Shows the complete CrossOver log
- Higher performance impact
- Use only when troubleshooting specific issues

### Manual Wine Debug Logging

If invoking Wine directly, use the `--debugmsg` parameter:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** CrossOver's Wine wrapper overwrites the `WINEDEBUG` variable, so you must use `--debugmsg` instead of setting `WINEDEBUG` in your environment.

## Common Issues and Solutions

### Launcher Crashes Immediately

**Symptom:** The Gryphline launcher opens and closes within 1-2 seconds when started from CrossOver's Start button.

**Solution:** Always use the `Arknights Endfield.app` launcher alias or `scripts/launch-endfield.sh` to start the launcher via the direct Wine path.

### Game Fails to Launch After Update

**Symptom:** White/blank screen after a game update, with logs showing `Cannot load DXIL conversion library`.

**Cause:** The game updated its renderer to Vulkan/DirectX 12, which doesn't work properly under CrossOver 26.3.

**Solution:**
1. Launch the Gryphline launcher using the `Arknights Endfield.app` alias
2. Select **"Launch with DirectX 11"** from the dropdown next to Start
3. Or ensure your launch method includes `-force-d3d11`

### Performance Issues on 16GB Macs

**Symptom:** Stuttering, freezing, or poor performance on Macs with 16GB unified memory.

**Solution:**
- Quit background applications (browsers, Discord, etc.) before launching
- Use `-force-d3d11` (DirectX 11) for better memory efficiency
- Consider lowering Texture Quality from High to Medium
- See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed guidance

### Needing to Reset Game Settings

**Symptom:** Persistent black screen or graphical issues.

**Solution:**
1. Launch the Gryphline launcher
2. Navigate to Settings → Graphics
3. Reset to default values
4. Or delete the game's registry data via CrossOver → Run Command → `regedit`:
  - `HKEY_CURRENT_USER\Software\Gryphline\Endfield`
  - `HKEY_CURRENT_USER\Software\Gryphline\sdk_data`

## Best Practices

1. **Always use DirectX 11:** Launch with `-force-d3d11` or select "Launch with DirectX 11" in the launcher
2. **Avoid DLSS:** Use TAAU or AMD FSR3 for upscaling instead of NVIDIA DLSS
3. **Use the launcher alias:** For reliable launcher access, use the double-clickable `Arknights Endfield.app`
4. **Close background apps:** Free up memory before launching, especially on 16GB systems
5. **Keep your bottle updated:** Periodically re-run `./scripts/create-bottle.sh` to refresh bottle settings
6. **Monitor temperatures:** Expect sustained CPU usage and temperatures around 90°C on actively cooled Macs

## Related Documentation

- [Installation Guide](installation.md) - Detailed setup instructions
- [Graphics & Performance](graphics-performance.md) - Backend selection and optimization tips
- [Troubleshooting](troubleshooting.md) - Solutions to common problems
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md) - Memory-constrained system guidance
- [Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md) - Technical details on the launcher issue

By following these guidelines, you should be able to reliably run Arknights: Endfield on your Apple Silicon Mac using the Endfield_FineWine patched CrossOver Wine build.
