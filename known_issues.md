# Known Issues

> **Quick-reference catalog of known issues** when running Arknights: Endfield through the patched CrossOver build. For detailed troubleshooting steps, debug logging, and root-cause analysis, see the full **[Troubleshooting Guide](troubleshooting.md)**.

---

## 📋 Issue Categories

| Category | Count | Status |
|----------|-------|--------|
| [Setup & Deployment](#setup--deployment) | 6 | 🟡 Workarounds available |
| [In-Game Graphics](#in-game-graphics) | 8 | 🟡 Workarounds available |
| [Performance & Memory](#performance--memory) | 3 | 🟡 Mitigations documented |
| [Anti-Cheat / ACE](#anti-cheat--ace) | 2 | 🟢 Resolved in patched build |
| [Modding (XXMI/EFMI)](#modding-xxmiefmi) | 4 | 🔴 Experimental / Research phase |

---

## Setup & Deployment

### 1. "CrossOver.app is version X, expected 26.3"

**Symptom:** Swap script refuses to run because installed CrossOver version doesn't match.
**Cause:** The patched Wine modules must match CrossOver's Wine ABI exactly.
**Fix:** Install **CrossOver 26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover).

---

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" / Exit code 137

**Symptom:** macOS reports the patched app as damaged repeatedly; binaries killed with `SIGKILL` (exit 137).
**Cause:** The bundle's code signature seal is missing or broken (often due to `com.apple.provenance` xattr on macOS 27+).
**Fix:**
```bash

# Click "Cancel" (not "Move to Trash"), then re-run the swap script:

./scripts/swap-into-crossover.sh

# Or manually re-seal:

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text
**Details:** [Verified recipe (2026-09)](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 3. ACE "driver error 13" returns after game update

**Symptom:** Anti-cheat fails with "driver error 13" after a game patch.
**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify swap paths and that you launched the **patched** app (`CrossOver_Endfield_Patch.app`, not stock `CrossOver.app`).

---

### 4. Launching from Spotlight/Launchpad stubs fails

**Symptom:** Game won't start when launched from per-program stubs in `~/Applications/CrossOver/`.
**Cause:** Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present").
**Fix:** Always start programs **from the CrossOver window** (the patched app), not from stubs.

---

### 5. GRYPHLINK not listed in bottle (only "Uninstall GRYPHLINK" shows)

**Symptom:** CrossOver bottle shows only uninstall option for the launcher.
**Cause:** Launcher shortcuts weren't registered with CrossOver's menus (common after CLI install).
**Fix:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

---

### 6. Bottle creation fails on non-Apple-Silicon Macs

**Symptom:** Scripts fail or build errors on Intel Macs.
**Cause:** This project **only supports Apple Silicon (M-series)**. Intel Macs are not supported due to Rosetta 2 dependency and `win32on64` architecture.

---

## In-Game Graphics

### 7. White/blank screen after game update (VERY COMMON)

**Symptom:** Game launches but shows white/blank screen.
**Cause:** Game update reset renderer to **Vulkan or DirectX 12**, which don't work well under CrossOver 26.3:
- DX12 → `vkd3d` can't compile DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Vulkan needs newer MoltenVK than CrossOver ships

**Fix:** Force **DirectX 11**:
- **Launcher:** Dropdown next to Start → **"Launch with DirectX 11"** (passes `-force-d3d11`)
- **Direct launch:** Add `-force-d3d11` flag
- **Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114)

---

### 8. Vulkan: Black screen after changing FPS or V-Sync

**Symptom:** Screen goes black after changing graphics settings in Vulkan mode; game keeps running but won't close normally.
**Cause:** CrossOver's bundled MoltenVK 1.2.10 doesn't survive swapchain recreation ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).
**Fix:** Force-close via wineserver:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
Then use **DirectX 11** mode or install MoltenVK 1.4.2+ ([graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)).

---

### 9. Vulkan: Logged out after teleporting to Snowy Forest

**Symptom:** macOS kills WindowServer (logs you out) when entering Snowy Forest area in Vulkan mode.
**Cause:** GPU hang ([Issue #22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).
**Fix:** Play that area in **DirectX 11** mode. Patched MoltenVK (in `patches/moltenvk/`) aims to fix this.

---

### 10. Vulkan: Bushes/grass render as stretched polygons after MoltenVK update

**Symptom:** Vegetation renders as odd stretched polygons or blocky lines.
**Cause:** Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`) compiled with previous MoltenVK build.
**Fix:** Delete cache and let it rebuild:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
*Next launch will be slower while pipelines recompile. Only affects Vulkan renderer.*

---

### 11. Vulkan: Pipeline compilation failures (`sampler attribute parameter out of bounds`)

**Symptom:** Some pipelines fail to compile; visible objects may be missing or black.
**Cause:** MoltenVK binds push-descriptor sets individually (Metal argument buffers disabled), hitting Metal's 16-slot limit for combined image samplers.
**Status:** Upstream MoltenVK limitation. Usually affects unused material permutations. Visible with `MVK_CONFIG_LOG_LEVEL=3`.

---

### 12. `unityplayer.dll` "missing or corrupt" (Error 1114)

**Symptom:** DLL initialization failure on launch.
**Cause:** Swapping graphics DLLs with `apple_gptk` copies, or launching `Endfield.exe` directly without launcher's working directory.
**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch via Gryphline launcher.

---

### 13. High Resolution Mode causes white screen

**Symptom:** Enabling "High Resolution Mode" in bottle Advanced Settings → white screen.
**Fix:** Leave it **off** ([Issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

---

### 14. Black screen on subsequent launches

**Symptom:** Game works once, then black screens on later launches.
**Fix:** Delete game's registry data and log in again (resets in-game settings):
```bash

# Via CrossOver → Run Command → regedit

# Delete: HKCU\Software\Gryphline\Endfield

# Delete: HKCU\Software\Gryphline\sdk_data\...

```html
([Issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2))

---

## Performance & Memory

### 15. Memory-pressure freeze on 16 GB Macs

**Symptom:** Game freezes (sound continues) after teleporting to large areas; swap >6 GB, free memory near zero.
**Cause:** Unified memory pressure — GPU VRAM (5–6 GB) competes with system RAM.
**Mitigation:**
- Quit browsers, Discord, heavy apps before launching
- Lower **Texture Quality** first (main memory lever)
- Use **DLAA** or **FSR3 Native AA** instead of DLSS
- See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for measured settings

---

### 16. MacBook Air — Not supported

**Symptom:** Severe thermal throttling, stuttering, freezes within minutes.
**Cause:** No active cooling; sustained Rosetta 2 JIT translation generates continuous heat.
**Status:** **Actively cooled Mac required** (MacBook Pro, Mac Studio, Mac mini).

---

### 17. Two game instances running simultaneously

**Symptom:** "The process cannot access the file…" in `Player.log`; conflicts over game files.
**Cause:** Direct `launch-endfield.sh` start + launcher start both running.
**Fix:** Quit both, start only one.

---

## Anti-Cheat / ACE

### 18. ACE driver error 13 (RESOLVED)

**Symptom:** "Driver error 13" on launch — ACE kernel driver probe fails.
**Root Cause:** Rosetta 2 mis-classifies `mov rbx, cr3` (privileged instruction) as illegal opcode instead of `#GP`.
**Fix:** Patched in `ntdll.so` — delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
**Status:** ✅ **Fixed in patched build** (stage 2 dw-proton patches).

---

### 19. VMProtect/TenProtect infinite SEH loop (RESOLVED)

**Symptom:** Stack overflow from collided unwind loop at `0x6CD268` in `EndfieldBase.dll`.
**Root Cause:** Rosetta 2 faults on multi-byte `0F 1F` NOPs (VMProtect emits 100k+).
**Fix:** Patched in `ntdll.so` — decodes and skips `0F 1F` NOPs in signal handler.
**Status:** ✅ **Fixed in patched build** (stage 1 Rosetta fixes).

---

## Modding (XXMI/EFMI) — Experimental

> ⚠️ **Research phase only** — not yet integrated into main build. See [mod-injection/README.md](../mod-injection/README.md).

### 20. XXMI Launcher fails to start under Wine

**Symptom:** Launcher crashes immediately.
**Cause:** XXMI portable requires **Wine 9.22+** ([Issue #76](https://github.com/SpectrumQT/XXMI-Launcher/issues/76)).
**Fix:** Our build uses Wine 11.0 — satisfies requirement.

---

### 21. "d3d11.dll is missing expected entry point" (Error 300)

**Symptom:** Injection fails with entry point error.
**Cause:** Wine serves builtin `d3d11.dll` instead of XXMI's mod DLL (module-name collision).
**Fix:** Use `WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b"` or configure `[System] proxy_d3d11` in `d3dx.ini` to chain to CrossOver's backend. See [07-load-ordering-and-chaining.md](../mod-injection/07-load-ordering-and-chaining.md).

---

### 22. Mods load but game crashes (ACE detection)

**Symptom:** Game crashes with `0x80000003` in `UnityPlayer.dll` after injection ([Issue #343](https://github.com/SpectrumQT/XXMI-Launcher/issues/343)).
**Cause:** ACE may perform integrity checks that detect injected DLLs.
**Status:** Under investigation — separate from mod-loading work.

---

### 23. EFMI `d3dx.ini` clobbered on update

**Symptom:** Manual `proxy_d3d11` edits lost after EFMI update.
**Cause:** XXMI's `model_importer.py` defaults to `overwrite_ini: true`.
**Mitigation:** Disable "overwrite ini" in XXMI settings, or re-apply chain config after updates. Integration plan includes marker+state file for auto-reapply ([08-patcher-integration-plan.md](../mod-injection/08-patcher-integration-plan.md)).

---

## Version-Specific Notes

| CrossOver Version | Status | Notes |
|-------------------|--------|-------|
| **26.3** | ✅ **Supported** | Primary target; Wine 11.0 ABI |
| 26.2 | ✅ Works | Same ABI; 26.3 recommended |
| 27 Preview | ⚠️ Untested | May need rebuild; drops 32-bit/Intel |
| < 26.2 | ❌ Unsupported | ABI mismatch; missing fixes |

| macOS Version | Status | Notes |
|---------------|--------|-------|
| **27.0 (beta)** | ✅ Tested | GPTK4 supported; best performance |
| **26.5 (Sequoia)** | ✅ Tested | Baseline; D3DMetal 3.0 bundled |
| 15 (Sequoia) | ✅ Minimum | Rosetta 2 AVX2 support |
| < 15 | ❌ Unsupported | No AVX2; Rosetta limitations |

---

## Quick Diagnostic Commands

```bash

# Capture failure log for bug reports

DEBUG=1 ./scripts/launch-endfield.sh

# Output: ~/endfield-debug/<timestamp>/cxlog.txt

# Check swap/memory pressure

sysctl vm.swapusage
memory_pressure | tail -1

# Verify patched app signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# Check bottle backend

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf | grep CX_GRAPHICS_BACKEND
```text

---

## Reporting New Issues

Before opening an issue:

1. **Check this list** — your issue may be documented above
2. **Capture a debug log** — `DEBUG=1 ./scripts/launch-endfield.sh`
3. **Note your environment:**
  - Mac model / chip / RAM
  - macOS version
  - CrossOver version
  - Game version (from launcher)
4. **Describe steps to reproduce** and expected vs actual behavior

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [Troubleshooting Guide](troubleshooting.md) | Detailed steps, root causes, debug logging |
| [Installation Guide](installation.md) | Full setup, build, deploy, bottle creation |
| [Graphics & Performance](graphics-performance.md) | Backend selection, GPTK4, upscaling |
| [16 GB Mac Performance](14-performance-on-16gb-macs.md) | Memory-constrained tuning, freeze analysis |
| [Technical Architecture](technical.md) | Rosetta fixes, ACE patches, module swap |
| [Mod Injection Research](../mod-injection/README
