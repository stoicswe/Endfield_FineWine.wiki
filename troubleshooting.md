# Endfield_FineWine — Troubleshooting Guide

> **Purpose:** Diagnose and resolve common failures when running Arknights: Endfield through the patched CrossOver Wine build. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](#debug-logging).

---

## Table of Contents

1. [Quick Diagnosis](#quick-diagnosis)
2. [Setup & Deployment Failures](#setup--deployment-failures)
3. [Graphics & Rendering Failures](#graphics--rendering-failures)
4. [Anti-Cheat & Launch Failures](#anti-cheat--launch-failures)
5. [Runtime & Performance Problems](#runtime--performance-problems)
6. [Configuration & Environment Issues](#configuration--environment-issues)
7. [Debugging Procedures](#debugging-procedures)
8. [Log Analysis Guidance](#log-analysis-guidance)
9. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
10. [Integration & Compatibility Issues](#integration--compatibility-issues)
11. [Escalation & Support](#escalation--support)

---

## Quick Diagnosis

| Symptom | Likely Cause | Jump To |
|---|---|---|
| App says "damaged" or exits with code 137 | Broken bundle signature | [Setup & Deployment](#setup--deployment-failures) |
| White screen after game update | Renderer reset to Vulkan/DX12 | [Graphics](#graphics--rendering-failures) |
| "driver error 13" from ACE | Patched modules not loading | [Anti-Cheat](#anti-cheat--launch-failures) |
| `unityplayer.dll` error 1114 | Wrong DLLs or launch method | [Graphics](#graphics--rendering-failures) |
| Freeze with sound still playing | Memory pressure (16 GB Mac) | [Performance](#runtime--performance-problems) |
| Black screen after teleport | GPU hang / MoltenVK swapchain | [Graphics](#graphics--rendering-failures) |

---

## Setup & Deployment Failures

### "CrossOver.app is version X, expected 26.3"

**Cause:** The swap needs a matching Wine ABI. CrossOver 26.3 ships Wine 11.0; other versions have different module layouts.

**Fix:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). Verify with:
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```javascript

### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeated) / binaries killed with exit 137

**Cause:** The patched bundle's signature seal is missing or broken. macOS kills every binary inside a damaged-signed app.

**Fix:**
1. Click **Cancel** (not *Move to Trash*).
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle (it moves an old copy macOS won't let it delete to the Trash).
3. If you edited files inside the patched app by hand, re-seal manually:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```javascript

**Details:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### ACE "driver error 13" comes back

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading — wrong swap paths, or you launched the stock CrossOver app instead of the patched one.

**Fix:**
- Verify the swap paths: `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, `lib/wine/x86_64-windows/ntoskrnl.exe`.
- Always launch via `/Applications/CrossOver_Endfield_Patch.app`, **not** stock CrossOver.
- Check that the modules carry an ad-hoc signature: `codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app`.

### Start programs from the CrossOver window, not from per-program app stubs

**Cause:** CrossOver creates per-program app stubs in `~/Applications/CrossOver/` (also found by Spotlight/Launchpad). Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS reports them as damaged.

**Fix:** Always launch Endfield from the CrossOver GUI window or via `scripts/launch-endfield.sh`. Delete or ignore the stubs in `~/Applications/CrossOver/`.

### GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus — seen after installing the launcher from the command line.

**Fix:** Re-register them, then reopen the bottle's page:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## Graphics & Rendering Failures

### White / blank screen (very common after a game update)

**Cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**. Neither works well under CrossOver 26.3:
- DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`.
- Vulkan needs a newer MoltenVK than CrossOver ships.

**Fix:** Run the game in **DirectX 11**:
- In the Gryphline launcher: dropdown next to Start → **"Launch with DirectX 11"** (the plain Start button uses the default Vulkan renderer).
- Or launch Unity with `-force-d3d11`.

**Do not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Background:** [graphics-performance.md](graphics-performance.md).

### Vulkan mode: screen goes black after changing FPS or V-Sync

**Cause:** CrossOver's MoltenVK doesn't survive the game recreating its swapchain. The game keeps running but won't close normally.

**Fix:** Stop the game:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
Then install MoltenVK 1.4.2 or the patched one ([graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)), or play in DirectX 11.

### Vulkan mode: logged out with every app closed after teleporting to Snowy Forest

**Cause:** A GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).

**Fix:** The patched MoltenVK is meant to fix this; with stock MoltenVK, play that area in DirectX 11.

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** A DLL-init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher's working directory.

**Fix:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`.
2. Launch via the Gryphline launcher, not directly.

### High Resolution Mode renders a white screen

**Cause:** The bottle's Advanced Settings "High Resolution Mode" (192 DPI, disables pixel doubling) is incompatible.

**Fix:** Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### Black screen on later launches

**Cause:** Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was deleting the game's registry data.

**Fix:** Delete registry data via CrossOver → *Run Command* → `regedit`:
- `HKCU\Software\Gryphline\Endfield`
- `HKCU\Software\Gryphline\sdk_data\…`

This resets in-game settings and login cache.

---

## Anti-Cheat & Launch Failures

### Game launches but ACE force-quits after one frame

**Cause:** The anti-cheat environment detection or kernel-API surface is incomplete. This was the original launch blocker; the current patch set resolves it, but if you're on an older build or modified the swap, it can recur.

**Fix:**
1. Verify you're running the **patched** app (`CrossOver_Endfield_Patch.app`).
2. Verify all three modules are swapped and signed.
3. Capture the failure with `scripts/01-capture-failure.sh` and compare to the known signature in [10-milestone-1-results.md](10-milestone-1-results.md).

### "unimplemented function ntoskrnl.exe.<X>, aborting"

**Cause:** A kernel function ACE calls is not implemented in the patched Wine.

**Fix:**
- Ensure you applied **all** patches from `patches/stage1-macos/` and `patches/stage2-dwproton/`.
- The load-bearing functions are in [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md). If the specific function isn't in the em-backports list, it may need a new stub from `Etaash-mathamsetty/wine-ntoskrnl`.

---

## Runtime & Performance Problems

### Two copies of the game running

**Cause:** A direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`).

**Fix:** Quit both and start one.

### Freeze with sound still playing on a 16 GB Mac

**Cause:** Memory-pressure freeze. Unified memory means GPU VRAM allocations (5–6 GB) compete with the OS and game for the same 16 GB pool.

**Fix:** Force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured settings and early-warning signs (swap climbing past ~6 GB with free memory near zero).

### Thermal throttling / stuttering

**Cause:** MacBook Air has no active cooling; any Mac will hit ~90 °C under sustained Rosetta translation.

**Fix:**
- **MacBook Air is OFF-LIMITS** — use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).
- Close browsers, Discord, Creative Cloud before launching.
- Use DirectX 11 mode (lower GPU load than Vulkan on this stack).

### Low FPS

**Cause:** Performance is CPU + RAM bound, not GPU. Rosetta 2 JIT overhead + Unity IL2CPP single-threaded render thread peg one core at ~100%.

**Fix:**
- Medium settings, 100% render scale on M4 Pro / M3 Pro / M4 Max (24 GB+): ~60 FPS.
- Low/Very Low on base M1/M2/M3/M4 (16 GB): 30–45 FPS.
- Enable MSync in CrossOver bottle settings.
- Use `-force-d3d11`.

---

## Configuration & Environment Issues

### Wine exports not hidden (ACE environment detection)

**Cause:** Real Windows never exports `wine_get_version`, `wine_server_call`, etc. Their presence can betrays Wine to ACE.

**Fix (cheap, no rebuild):**
```bash

# Inside the bottle, via CrossOver's wine:

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y

# Or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y
```text
**Note:** dw-proton itself does not hide Wine exports for Endfield on Linux (ACE tolerates them), so this is a try-it lever, not a known requirement. See [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md).

### OS version spoofing

**Cause:** ACE may check the Windows build number.

**Fix:** Set winecfg → Windows 10 or Windows 11. This writes `CurrentVersion` keys that `RtlGetVersion` / `RtlGetNtVersionNumbers` read.

### Rosetta 2 fingerprint surface

**Cause:** Rosetta 2 reports CPUID vendor `GenuineIntel` but the brand string contains `VirtualApple`, and AVX-512 is unsupported.

**Fix:** No user-space fix exists for `VirtualApple` in the CPUID brand string. This is a modest fingerprint surface but **not** why the game fails to launch today. See [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md).

---

## Debugging Procedures

### Capture a failure log

```bash

# Full log (baked into the repo):

./scripts/01-capture-failure.sh

# Or manually with CX_LOG:

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+loaddll,+seh,+unwind" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```python

**Important:** CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` — an exported `WINEDEBUG` never reaches Wine. Use `--debugmsg` or `CX_LOG` instead.

### Debug logging levels

| Level | Command | Use Case |
|---|---|---|
| Light | `DEBUG=light ./scripts/launch-endfield.sh` | Wine errors only — cheap enough to leave on while playing |
| Full | `DEBUG=1 ./scripts/launch-endfield.sh` | Full CrossOver log — heavy, for bug reports |
| Custom | `--debugmsg err+all` | Specific channels; overrides CrossOver's default |

### Instrument the protector fault

For the `EndfieldBase.dll` exception-dispatch loop (stage 1), use:
```bash
RELAY=1 WINEDEBUG=+seh,+virtual scripts/01-capture-failure.sh
```bash
Targeted filtering via `HKCU\Software\Wine\Debug` `RelayInclude` is recommended (relay is huge unfiltered).

### Verify the swap

```bash

# Check swapped modules exist and are signed:

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app

# Verify the bundle seal:

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch
