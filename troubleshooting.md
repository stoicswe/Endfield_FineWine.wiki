# Troubleshooting Guide — Endfield_FineWine

> **Arknights: Endfield on Apple Silicon macOS via patched CrossOver Wine**
> Last updated: 2026-09-28

This guide covers common failures when running Arknights: Endfield through the patched CrossOver build, organized by symptom. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](#debug-logging-and-log-capture) below.

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [In-Game Graphics](#in-game-graphics)
3. [Performance & Hardware](#performance--hardware)
4. [Anti-Cheat & ACE Errors](#anti-cheat--ace-errors)
5. [Bottle & Configuration](#bottle--configuration)
6. [Build & Development](#build--development)
7. [Mod Injection (EFMI/XXMI)](#mod-injection-efmixxmi)
8. [General Issues](#general-issues)
9. [Debug Logging & Log Analysis](#debug-logging-and-log-capture)
10. [Escalation & Support](#escalation--support)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.3"

**Solution:** The module swap requires a matching Wine ABI. Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules (ntdll.so, kernel32.dll, ntoskrnl.exe) must match the build's Wine 11.0 ABI. Other versions will not work.

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

**Symptoms:** The patched app bundle's signature seal is missing or broken. macOS flags it as damaged and kills every binary inside.

**Solution:**
1. Click **Cancel** (not *Move to Trash*) when macOS prompts you.
2. Re-run the swap script, which re-seals the bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```javascript
   The script moves an old copy (that macOS won't let it delete directly) to the Trash and creates a fresh, properly sealed bundle.

3. **If you edited files inside the patched app by hand**, re-seal it manually:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

**Root cause:** A bundle with a broken seal gets flagged as "damaged" on first launch, and every binary inside is SIGKILLed (exit 137). This commonly happens after:
- Manually editing files inside the patched app
- Copying the app with tools that don't preserve attributes
- The app having a `com.apple.provenance` xattr when the seal was stripped

**Prevention:** Never launch the patched app before verifying it with `codesign --verify --deep --strict`. See [installation.md → Verified recipe](installation.md) for the complete sealing procedure.

### ACE "driver error 13" comes back

**Symptoms:** The game launches but ACE anti-cheat fails with driver error 13, or the game force-quits shortly after launch.

**Solution:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify:
1. You launched the **patched** app (`CrossOver_Endfield_Patch.app`), **not** the stock `CrossOver.app` — the stock app's unpatched Wine fails the anti-cheat.
2. The swap paths are correct. Re-run `./scripts/swap-into-crossover.sh`.
3. The bottle's `CX_GRAPHICS_BACKEND` is set correctly (see [Bottle & Configuration](#bottle--configuration)).

### Start programs from the CrossOver window, not per-program app stubs

**Symptoms:** Clicking a program icon in `~/Applications/CrossOver/` (or Spotlight/Launchpad) fails or reports the app is damaged.

**Solution:** Always start programs from the **main CrossOver window**, not the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`. Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged. This is a known CrossOver behavior, not a FineWine issue.

### GRYPHLINK isn't listed in the bottle

**Symptoms:** CrossOver shows only "Uninstall GRYPHLINK" instead of the launcher in the bottle's programs list.

**Solution:** The launcher's shortcuts weren't registered with CrossOver's menus (common after installing the launcher from the command line). Re-register them:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

Then reopen the bottle's page in CrossOver.

---

## In-Game Graphics

### White / blank screen (very common after a game update)

**Symptoms:** The game launches but shows a white or blank screen. This is the **most common** post-update issue.

**Root cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3:
- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Vulkan** → needs a newer MoltenVK than CrossOver ships (see [Vulkan mode issues](#vulkan-mode-issues))

**Solution: Run the game in DirectX 11.**
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button). The plain Start button uses the default renderer.
- Or launch Unity with `-force-d3d11`.

DX11 uses the mature D3DMetal/DXMT path and renders correctly.

⚠️ **Do NOT fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies** — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Background:** [graphics-performance.md](graphics-performance.md)

### Vulkan mode: screen goes black after changing FPS or V-Sync

**Symptoms:** In Vulkan mode, changing the FPS cap or V-Sync setting causes the screen to go black. The game keeps running but won't close normally.

**Root cause:** CrossOver's bundled MoltenVK (1.2.10) doesn't survive the game recreating its swapchain. This is a known MoltenVK issue ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).

**Solution:**
1. Stop the game with:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
2. Install **MoltenVK 1.4.2** or the patched one from this repo (`patches/moltenvk`). See [graphics-performance.md → Experimental: the Vulkan renderer](graphics-performance.md#experimental-the-vulkan-renderer).
3. Or simply **play in DirectX 11** — the recommended path.

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Symptoms:** In Vulkan mode, teleporting to the Snowy Forest area causes a GPU hang that makes macOS kill WindowServer, logging you out with all apps closed.

**Root cause:** A GPU hang in the patched MoltenVK when rendering that specific area. See [issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22).

**Solution:**
- The repo's **patched MoltenVK** (`patches/moltenvk`, ported from mary-ext's fork) is meant to fix this.
- With stock MoltenVK, **play that area in DirectX 11**.

### Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines)

**Symptoms:** After updating the patched MoltenVK, vegetation renders as odd, stretched polygons or blocky lines.

**Root cause:** The game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds MSL/pipelines compiled under the previous module build. Once modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match, drawing meshes with wrong shader/descriptor data.

**Solution:** Quit the game, delete the cache, and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.

### Vulkan mode: a few pipelines fail to compile

**Symptoms:** `VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`

**Root cause:** MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit and its pipeline isn't created. These are usually unused material permutations.

**Solution:** If a visible object is missing or black, this is the cause. This is an upstream MoltenVK limitation. Visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture. Play in DirectX 11 to avoid it.

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptoms:** Windows error 1114 when launching the game.

**Root cause:** A DLL-init failure, usually from:
- Swapping graphics DLLs (see white screen section above)
- Launching `Endfield.exe` directly without the launcher's working directory

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` (from a stock `CrossOver.app` if modified).
2. Launch via the **Gryphline launcher**, not directly.

### High Resolution Mode renders a white screen

**Symptoms:** Enabling High Resolution Mode in the bottle's Advanced Settings causes a white screen.

**Solution:** Leave High Resolution Mode **off**. See [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

### Black screen on later launches

**Symptoms:** The game shows a black screen on subsequent launches after a previous successful run.

**Solution (reported workaround):** Delete the game's registry data and log in again:
- `HKCU\Software\Gryphline\Endfield`
- `…\Gryphline\sdk_data\…`

Access via CrossOver → *Run Command* → `regedit`. This resets in-game settings and the login cache. See [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

---

## Performance & Hardware

### General performance expectations

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium/Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

**Key performance facts:**
- Gameplay is **CPU + RAM bound**, not GPU bound. Rosetta 2 JIT translation overhead + Unity IL2CPP main render thread pegs at least one core at ~100% sustained.
- Expect ~90 °C thermals on actively cooled machines — this is normal.
- **GPTK4 is highly recommended** for ~50% RAM reduction (~8–12 GB vs ~16 GB) and better framerates.
- **Do NOT enable NVIDIA DLSS** in graphics settings under DXMT — it causes a black screen. Use **TAAU** or **AMD FSR3** instead.

### Freeze with sound still playing on a 16 GB Mac

**Symptoms:** The game freezes while sound continues playing. Memory pressure causes a stall.

**Solution:**
1. Force-quit `Endfield.exe` (progress is saved server-side).
2. Free memory by closing background applications (browsers, Discord, chat apps, Creative Cloud, AI assistants).
3. Relaunch.

**Early warning sign:** Swap climbing past ~6 GB with free memory near zero.

See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for the full breakdown.

### MacBook Air is OFF-LIMITS

**Reason:** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta generates intense, continuous heat, causing severe thermal-throttling into heavy stuttering, freezes, and stalls very quickly. **An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.**

### Two copies of the game running

**Symptoms:** "The process cannot access the file…" errors in `Player.log`.

**Solution:** You have two instances running (e.g., a direct `launch-endfield.sh` start plus one from the launcher). They fight over the same files. Quit both and start only one.

---

## Anti-Cheat & ACE Errors

### "driver error 13" / ACE fails to initialize

See [Setup & Deployment → ACE "driver error 13" comes back](#setup--deployment) above.

**Technical context:** The ACE anti-cheat (`ACE-BASE.sys` kernel driver + user-mode components) requires specific Wine kernel APIs (`ntoskrnl.exe` exports) that stock Wine doesn't implement. The patched `ntoskrnl.exe` provides 17 backported functions. The `KiUser*Dispatcher` int3 spoof in `kernel32.dll` defeats the tpshell/VMProtect dispatcher probe. Both Rosetta 2 signal fixes in `ntdll.so` (0F 1F NOP-skip + privileged instruction classification) are required.

### Game relaunches in a loop after crash

**Symptoms:** After a crash, the game automatically relaunches and crashes again.

**Solution:** This is the anti-tamper watchdog behavior. Force-quit completely (kill `Endfield.exe` and any `ACE-*.exe` processes), then investigate the root cause using the debug logging steps below.

---

## Bottle & Configuration

### Graphics backend selection

The bottle's `CX_GRAPHICS_BACKEND` setting in `cxbottle.conf` determines the D3D→Metal translation path:

| Backend | Best for | Notes |
|---|---|---|
| **DXMT** (`dxmt`) | DX11 games, best performance | Recommended. 120 FPS at max settings with GPTK4 |
| **D3DMetal** (`d3dmetal`) | DX12 games, DLSS via MetalFX | Functional but slower than DXMT for DX11 |
| **DXVK** (`dxvk`) | Fallback, Vulkan path | Extra Vulkan→Metal hop, no DLSS |
| **Wine (wined3d)** | Not recommended | Slowest, least compatible |

The `create-bottle.sh` script configures: `CX_GRAPHICS_BACKEND=dxmt`, `DXMT_ENABLE_NVEXT=1` (DLSS/MetalFX), `WINEMSYNC=1` (MSync).

### Enabling DLSS causes black screen

**Symptoms:** Enabling NVIDIA DLSS in the in-game graphics settings causes a complete black screen under DXMT.

**Solution:** Use **TAAU** or **AMD FSR3** for upscaling instead. DLSS requires actual NVIDIA tensor cores — the MetalFX spoof available through D3DMetal is not available through DXMT.

### MSync settings

**Symptoms:** Stuttering, audio glitches, or input lag.

**Solution:** MSync (Mach-semaphore synchronization) should be **enabled** (`WINEMSYNC=1`). It's already configured by `create-bottle.sh`. If you experience issues, verify it's set in the bottle's `cxbottle.conf`.

### Bottle arch mismatch

**Symptoms:** Various launch failures.

**Solution:** The bottle must be **Windows 11 64-bit** (`win64`). CrossOver 27+ retires 32-bit bottles. Ensure you created the bottle
