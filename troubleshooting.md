# Endfield_FineWine Troubleshooting Documentation

## Table of Contents

1. [Quick Diagnostic Checklist](#quick-diagnostic-checklist)
2. [Common Error Messages & Solutions](#common-error-messages--solutions)
3. [Installation & Setup Issues](#installation--setup-issues)
4. [Runtime & Performance Problems](#runtime--performance-problems)
5. [Configuration & Environment Issues](#configuration--environment-issues)
6. [Debugging Procedures](#debugging-procedures)
7. [Log Analysis Guidance](#log-analysis-guidance)
8. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
9. [Integration & Compatibility Issues](#integration--compatibility-issues)
10. [Escalation & Support](#escalation--support)

---

## Quick Diagnostic Checklist

Before diving into specific issues, verify these basics:

| Check | Command / Action | Expected Result |
|-------|------------------|-----------------|
| macOS Version | `sw_vers` | macOS 15+ (Sequoia) for CrossOver; macOS 26+ for FineWine standalone |
| Apple Silicon | `uname -m` | `arm64` |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` | Installed (required for CrossOver path) |
| CrossOver Version | `defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString` | **26.3** exactly |
| Patched App Exists | `ls /Applications/CrossOver_Endfield_Patch.app` | Present |
| Bottle Exists | `ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/` | Present |
| Game Installed | Check bottle's `drive_c/Program Files/GRYPHLINK/` | Launcher + game files present |

---

## Common Error Messages & Solutions

### 1. "CrossOver_Endfield_Patch is damaged and can't be opened" / Binaries killed with exit 137

**Cause:** The patched bundle's code signature seal is missing or broken. macOS Gatekeeper kills all binaries in a bundle with a broken seal.

**Solution:**
```bash

# Re-run the swap script (it re-seals correctly)

./scripts/swap-into-crossover.sh

# Or manually re-seal:

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```text

**Key Insight:** Never edit files inside the patched app by hand after sealing. The swap script stages a fresh copy, modifies it, then seals and moves it into place.

---

### 2. ACE "driver error 13" / `KeBugCheckEx 0x65636157`

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading, or you're launching the **stock** CrossOver instead of the patched copy.

**Solution:**
1. Verify you're launching from `/Applications/CrossOver_Endfield_Patch.app`
2. Check the swap paths:
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   ls -la "$CXR/lib/wine/x86_64-unix/ntdll.so"
   ls -la "$CXR/lib/wine/x86_64-windows/kernel32.dll"
   ls -la "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash
3. All three should be your patched versions (check timestamps vs stock CrossOver)

---

### 3. White / Blank Screen (Very Common After Game Update)

**Cause:** Game update reset renderer to **DirectX 12**, which fails under CrossOver 26.3 (`vkd3d` can't compile DXIL/SM6 shaders → `Cannot load DXIL conversion library`).

**Solution:** Force DirectX 11:
- **Launcher:** Use **Launch with DirectX 11** from dropdown next to Start button
- **Direct launch:** Add `-force-d3d11` to launch arguments
- **Vulkan alternative:** Works through patched MoltenVK (bundled in FineWine Patcher)

> ⚠️ **Do NOT** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (Windows error 1114).

---

### 4. `unityplayer.dll` "missing or corrupt" (Error 1114)

**Cause:** DLL-init failure from swapping graphics DLLs or launching `Endfield.exe` directly without launcher's working directory.

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock CrossOver
2. Launch via Gryphline launcher (not direct `Endfield.exe`)

---

### 5. Launcher Opens Then Immediately Closes

**Cause:** Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on CrossOver GUI's Start path. **Not an ACE issue.**

**Workaround:** Launch via command line:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**Details:** See [project-information/15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) — instrumented Wine syscalls show **no failing call**; Chromium itself raises `0xe0000008` (OOM fatal) in compositor tile workers.

---

### 6. Clicking Bottle Program Opens Stock CrossOver

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates.

**Solution:**
1. Quit both CrossOver apps
2. Delete stubs: `rm -rf ~/Applications/CrossOver/Arknights\ Endfield*`
3. Recreate bottle & install launcher **from `CrossOver_Endfield_Patch.app`**
4. FineWine Patcher's **Automated Setup…** does this correctly

---

### 7. DXMT: Enabling DLSS Turns Scene Black

**Error:** `NGX: missing evaluation parameter Color`

**Cause:** CrossOver 26.3's bundled DXMT 0.80 has NGX resource-parameter bug.

**Solution:** Use **TAAU** or **AMD FSR3** instead of DLSS on stock DXMT 0.80.

**Fix Status:** DXMT PR [#235](https://github.com/3Shain/dxmt/pull/235) fixes this. FineWine 1.2.3 preserves source app's DXMT modules, so installing FineWine alone doesn't fix it.

---

### 8. Vulkan: Black Screen After Teleport to Snowy Forest

**Cause:** GPU hang kills WindowServer (macOS logs you out).

**Solution:** Use patched MoltenVK 1.4.2 (bundled in FineWine Patcher from 1.1.0+) or play that area in DirectX 11 mode.

---

### 9. Vulkan: Bushes/Grass Render as Stretched Polygons

**Cause:** Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`) after MoltenVK update.

**Fix:**
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
Let game rebuild cache on next launch.

---

### 10. Freeze with Sound Still Playing (16 GB Macs)

**Cause:** Memory-pressure freeze — swap climbs to several GB, free memory near zero.

**Symptoms:** Picture freezes, sound continues, `kernel_task` high CPU, GPU memory collapses.

**Solution:**
1. Force-quit `Endfield.exe` (progress saved server-side)
2. Free memory: quit browsers, Discord, heavy apps
3. Relaunch with lower settings (see [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md))

---

### 11. Game Stopped Launching After Late-2026 Update

**Log:** `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Cause:** New `ACE-CORE*.sys` driver aborts during `DriverEntry`.

**Fix:** Apply `ace-core/0001–0014` patches (included in FineWine). See [project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md).

---

### 12. `err:ntoskrnl:KeBugCheckEx 65636154` + ACE-CORE Services STOPPED (exit 1067)

**Status:** **Harmless for gameplay.** `65636154` = "Tace" — ACE-CORE arms callbacks (all stubs in Wine), watchdog waits 1s, then bug-checks its `winedevice` host. User-mode ACE stays connected.

**Details:** [project-information/14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md)

---

### 13. CN Launcher Never Shows Window with D3DMetal

**Cause:** D3DMetal 4.0b3 framework mixed with CrossOver's 3.0 DLLs — DLLs call into framework via jump table, 3.0 DLLs pass garbage.

**Fix:** FineWine Patcher shows **Repair D3DMetal**; Automated Setup repairs automatically. Or re-patch with GPTK DMG mounted.

---

## Installation & Setup Issues

### CrossOver Version Mismatch

**Error:** `"CrossOver.app is version X, expected 26.3"`

**Fix:** Install **CrossOver 26.3** specifically. The swapped modules must match the build's Wine 11.0 ABI.

```bash

# Verify version

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
```bash

---

### Rosetta 2 Not Installed

**Error:** x86_64 binaries fail to launch

**Fix:**
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

---

### Build Failures

#### `bison` version too old

```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison  # Must NOT be /usr/bin/bison
```bash

#### Missing dependencies

```bash
brew install mingw-w64 meson pkg-config
```bash

#### `cx-llvm` unavailable

**Status:** `gcenx/wine/cx-llvm` bottle removed (GabLeRoux issue #51). **Solution:** Build 64-bit-only Wine with standard toolchain (no `win32on64` needed — Endfield is 64-bit only).

```bash
./scripts/build-wine.sh all  # Handles this automatically
```bash

---

### Bottle Creation Issues

**Problem:** Bottle created in stock CrossOver, launchers open stock app.

**Fix:** Delete stock launchers, recreate from patched app:
```bash
rm -rf ~/Applications/CrossOver/Arknights\ Endfield*

# Then use FineWine Patcher → Automated Setup… or:

./scripts/create-bottle.sh
```text

---

### GPTK4 Installation Issues

**Error:** "Operation not permitted" when modifying patched app

**Cause:** App Management protects launched apps.

**Fix:** Use scripted path (builds fresh copy):
```bash
GPTK_DIR="/Volumes/<mounted GPTK>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual fallback:** Copy DMG's `redist/lib` to `~/Downloads/GPTK_4/redist/lib` for offline rebuilds.

---

## Runtime & Performance Problems

### Low FPS / Stuttering

| Mac Tier | Expected FPS (DXMT + `-force-d3d11` + TAAU) |
|----------|---------------------------------------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | ~120 FPS Max settings |
| Base M3 (8-core, 24 GB) | ~45–60 FPS Custom, cap 60 FPS |
| Base M1/M2/M3/M4 (16 GB) | ~45–60 FPS Medium/Low |
| MacBook Air (any) | ❌ **Not recommended** — no active cooling |

**Thermal:** Expect ~90°C on actively cooled machines. This is normal (Apple Silicon throttles at 100–105°C).

---

### Memory Pressure (16 GB Macs)

**Symptoms:** Swap > 6 GB, free memory ~80 MB, stuttering, freezes.

**Immediate Actions:**
1. Quit ALL background apps (Chrome, Discord, Creative Cloud, AI tools)
2. Lower Texture Quality first (main memory lever)
3. Drop resolution to 1080p-class or 70–80% render scale
4. Disable Volumetric Fog/Cloud
5. Cap FPS at 60 (`D3DM_MAX_FPS=60` or in-game)

**Diagnostics:**
```bash
sysctl vm.swapusage                    # Swap used
memory_pressure | tail -1              # System-wide free %
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"  # Per-thread CPU
```bash

**Permanent Freeze Sign:** Swap climbing, free memory near zero, picture freezes but sound plays → force-quit, free memory, relaunch.

---

### Shader Compilation Stutter

**Cause:** First-seen shaders compile synchronously. Worse under memory pressure (compressed/paged-out cache).

**Mitigations:**
- Play through areas once to warm cache
- DXMT uses ~half the RAM of D3DMetal → prefer DXMT on 16 GB
- Close background apps to reduce compressor pressure

---

### High CPU Usage

**Expected:** One core at ~100% sustained (Rosetta 2 JIT + Unity IL2CPP main thread). This is the bottleneck, not GPU.

**Not Fixable:** This is fundamental to x86_64 translation + Unity architecture.

---

## Configuration & Environment Issues

### Graphics Backend Selection

**CrossOver → Arknights Endfield bottle → Advanced Settings → Graphics:**

| Backend | Use Case | DLSS Support |
|---------|----------|--------------|
| **DXMT** (recommended) | Best performance, lowest RAM | TAAU/FSR3 on stock; DLSS with NGX fix |
| **D3DMetal** | Fallback, GPTK4 upgrades this | DLSS via MetalFX |
| **DXVK** | Not recommended | No DLSS, EFMI fails |

**Required:** Enable **MSync** (`WINEMSYNC=1`).

**Launch Flag:** Must use `-force-d3d11` (game defaults to DX12/Vulkan).

---

### Bottle Settings (`cxbottle.conf` Keys)

```ini
[EnvironmentVariables]
"CX_GRAPHICS_BACKEND" = "dxmt"      # or d3dmetal, dxvk, wined3d
"DXMT_ENABLE_NVEXT" = "1"           # DLSS on DXMT (needs NGX fix)
"D3DM_ENABLE_METALFX" = "1"         # DLSS on D3DMetal
"WINEMSYNC" = "1"                   # MSync (Mach semaphores)
```text

**Scripted:** `./scripts/create-bottle.sh` sets these. `UPDATE=1 ./scripts/create-bottle.sh` reapplies to existing bottle.

---

### Environment Variable Conflicts

**Problem:** CrossOver's `bin/wine` wrapper overwrites `WINEDEBUG`.

**Fix:** Use `--debugmsg` instead:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all" ...
```bash

**NotProton/Steam:** Do NOT add `%command%` or env vars in Steam Launch Options — only `-force-d3d11`. FineW
