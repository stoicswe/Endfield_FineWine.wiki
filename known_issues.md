# Known Issues — Endfield_FineWine Troubleshooting

> **Status:** This page documents known issues, workarounds, and their current resolution status for the Endfield_FineWine project. For active failure debugging, see the [Troubleshooting](troubleshooting.md) page and capture logs with `scripts/01-capture-failure.sh`.

## Overview

This page catalogs **known issues** encountered when running Arknights: Endfield through the patched CrossOver Wine build. Issues are categorized by subsystem and include workarounds, resolution status, and links to related documentation.

> **⚠️ Verifier Caution:** Many claims in this document are derived from Linux/Proton evidence. macOS-specific behavior is explicitly called out. The project's risk register ([08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)) should be consulted before committing effort to any fix.

---

## 📦 Setup & Deployment Issues

### 1. "CrossOver.app is version X, expected 26.3"

**Symptoms:** The swap script reports a Wine ABI mismatch, or the patched app fails to launch.

**Root Cause:** The patched modules (ntdll.so, kernel32.dll, ntoskrnl.exe) are built against Wine 11.0 (CrossOver 26.3). Using a different CrossOver version causes module loading failures.

**Workaround:**
```bash

# Install CrossOver 26.3 from codeweavers.com

# Verify: /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should report "wine-26.3.0" or similar

```text

**Related:** [05-swapping-into-crossover.md](05-swapping-into-crossover.md) §1

### 2. Patched bundle "damaged and can't be opened"

**Symptoms:** macOS shows "CrossOver_Endfield_Patch is damaged and can't be opened" on every launch.

**Root Cause:** The bundle's code signature is broken after module swapping. macOS refuses to execute unsigned or incorrectly signed Mach-O binaries.

**Workflow (verified 2026-09):**
```bash

# On a fresh copy never launched before:

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app

# Re-seal with ad-hoc signature (preserves CodeWeavers entitlements):

codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app

# Verify before first launch:

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && \
  echo "patched app verifies"
```html

> **Note:** If the bundle already carries `com.apple.provenance` xattr (from prior launches), stripping quarantine alone may fail. In that case, move the app to Trash and restore from the original CrossOver.app, then re-run the swap script.

**Related:** [05-swapping-into-crossover.md](05-swapping-into-crossover.md) §4

### 3. ACE "driver error 13" returns after swap

**Symptoms:** Game launches but ACE reports `driver error 13`; or the game crashes immediately.

**Root Cause:** The patched `ntdll.so`/`ntoskrnl.exe` modules aren't loading correctly, or the bottle wasn't created from the patched app.

**Verification:**
```bash

# Confirm you launched the patched app, not stock:

/Applications/CrossOver_Endfield_Patch.app/Contents/MacOS/CrossOver_Endfield_Patch

# Check bottle was created from patched app:

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/
```text

**Workaround:** Delete any stock-CrossOver-created launchers (`~/Applications/CrossOver/…`) and re-create the bottle + install the Gryphline launcher **from `CrossOver_Endfield_Patch.app`**.

**Related:** [troubleshooting.md](troubleshooting.md) §Setup & deployment

---

## 🖥️ Graphics & Renderer Issues

### 4. White/blank screen after game update

**Symptoms:** Game was running fine, then an update reset the renderer to DirectX 12, resulting in a white/blank screen.

**Root Cause:** Endfield defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 because `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`.

**Solution — Force DirectX 11:**
```bash

# Via Gryphline launcher: select "Launch with DirectX 11" (dropdown next to Start)

# Or pass launch flag:

./scripts/launch-endfield.sh    # appends -force-d3d11

# Or manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **⚠️ Do NOT** overwrite `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies — this breaks `unityplayer.dll` init (Windows error 1114).

**Related:** [graphics-performance.md](graphics-performance.md) §Renderer selection; [troubleshooting.md](troubleshooting.md) §In-game graphics

### 5. Vulkan mode: black screen after FPS/V-Sync change

**Symptoms:** Vulkan mode works initially, but changing FPS or V-Sync causes the window to go black.

**Root Cause:** CrossOver 26.2's bundled MoltenVK 1.2.10 has a swapchain recreation bug. Upgraded builds use MoltenVK 1.4.2 (default in `swap-into-crossover.sh`).

**Resolution:** Ensure you're using at least MoltenVK 1.4.2. The Patcher and `swap-into-crossover.sh` install this by default (`MVK_VER` can be overridden).

**Related:** [graphics-performance.md](graphics-performance.md) §The Vulkan renderer

### 6. Vulkan mode: stretched/polygon artifacts after MoltenVK update

**Symptoms:** After changing the patched MoltenVK module, bushes/grass render as odd, stretched polygons.

**Root Cause:** The game's Vulkan pipeline cache (`vulkan_pso_cache.bin`) was compiled under the previous module build. Stale entries reference wrong shader/descriptor data.

**Manual Fix:**
```bash

# Delete stale pipeline cache (DirectX 11 unaffected):

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

> The next launch is slower while pipelines recompile — expected cold-cache behavior.

**Related:** [troubleshooting.md](troubleshooting.md) §In-game graphics → Vulkan mode

### 7. DLSS turns scene black on DXMT 0.80

**Symptoms:** Enabling DLSS in-game results in a completely black scene.

**Root Cause:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing `castable()` conversion causes lookup failure.

**Workarounds:**
- Use **TAAU** or **AMD FSR3** with DXMT 0.80 (stock CrossOver 26.3)
- Apply the [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix to DXMT (not included in FineWine 1.2.3)
- Enable DLSS only with a DXMT build containing the NGX fix

**Related:** [technical.md](technical.md) §DLSS under DXMT; [performance.md](performance.md) §DLSS under DXMT

### 8. GPTK4 not loaded by DXMT

**Symptoms:** User installs GPTK4 but sees no performance benefit when using DXMT backend.

**Root Cause:** GPTK4 upgrades the separate D3DMetal 3.0 → 4.0 backend. DXMT has its own D3D11→Metal path and does not load D3DMetal.

> **⚠️ GPTK4 note:** GPTK4 is highly recommended for D3DMetal users (120 FPS, ~50% less RAM). It is **not** a DXMT dependency. See [technical.md](technical.md) for details.

**Related:** [graphics-performance.md](graphics-performance.md) §GPTK4 note

---

## 🛡️ Anti-Cheat Issues

### 9. ACE "driver error 13" after late-2026 update

**Symptoms:** Game no longer launches; log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`.

**Root Cause:** A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver. The driver's `DriverEntry` calls `KeBugCheckEx 0x65636157` because ACE-CORE validates the `DriverInit` return address — it must appear to be a kernel address, but Wine's emulated `ntoskrnl.exe` return address is user-space.

**Status:** **FIXED** via downstream port (`mary-ext/crossover-wine-endfield`):
- Patch `ace-core/0003`: sets bits 48–63 of the `DriverInit` return address so ACE's check passes
- Patch `ace-core/0007`: adds `lsass.exe` stub and starts it from `wineboot`

**Deployed in:** `patches/stage2-dwproton/ace-core/` (see [14-ace-core-regression.md](14-ace-core-regression.md))

**Related:** [14-ace-core-regression.md](14-ace-core-regression.md); [patches/README.md](../patches/README.md)

### 10. ACE-CORE "Tace" bug check (cosmetic, gameplay unaffected)

**Symptoms:** After past ACE fixes, the game launches but `KeBugCheckEx 0x65636154` ("Tace") fires from a background thread ~1 s after ACE init. The SCM reports both ACE-CORE services `STOPPED` with exit code 1067.

**Root Cause:** ACE-CORE registers kernel-object watchdog events (`BBD0`/`BC10`) that Wine never signals. The watchdog times out and bug-checks — but the user-mode ACE path remains connected, so gameplay continues unaffected.

**Status:** **Cosmetic only** — confirmed on hardware (M3/M4) with deployed `ace-core` series. Game is playable; the kernel component is non-functional but not required.

**Related:** [14-ace-core-regression.md](14-ace-core-regression.md) §13.9

### 11. Launcher Chromium renderer crash (QtWebEngine)

**Symptoms:** Clicking the Gryphline launcher's **Start** button causes the launcher window to close immediately. The game itself launches fine via direct `wine` path.

**Root Cause:** The launcher's Chromium renderer (`QtWebEngineProcess.exe`) dies with `0xe0000008` (Chromium OOM fatal) during compositor initialization. Instrumented Wine syscalls show **no failing calls** — the crash is internal to Chromium, not a targeted Wine issue.

**Workaround (verified):**
```bash

# Direct launcher path — bypasses GUI Start button:

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# Or skip launcher entirely; launch game directly:

./scripts/launch-endfield.sh
```html

> **Note:** This is unresolved as of Oct 2026. A targeted Wine patch is unlikely given the Chromium-in-Wine nature of the bug.

**Related:** [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)

### 12. Two copies of the game running

**Symptoms:** "The process cannot access the file…" in `Player.log`; or ACE reports conflicts.

**Root Cause:** A direct `launch-endfield.sh` start plus one from the Gryphline launcher both fight over the same files.

**Resolution:** Quit both instances and start **one** — preferably via `scripts/launch-endfield.sh` (which uses `-force-d3d11` and handles wineserver cleanup).

**Related:** [troubleshooting.md](troubleshooting.md) §General

---

## ⚡ Performance Issues

### 13. Memory-pressure freeze on 16 GB Macs

**Symptoms:** Teleporting into a large area freezes the picture while sound keeps playing. The game thread spins at ~100% CPU, GPU memory collapses, and the freeze does not recover.

**Root Cause:** Unified memory means the game's 5–6 GB GPU allocations share the same pool as the OS and other apps. When swap climbs past ~6 GB with free memory near zero, macOS cannot reclaim memory fast enough.

**Mitigations (from [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)):**
- Quit other apps (browsers, Discord, Creative Cloud) before playing
- Set Texture Quality to **Medium** or **Low** (main memory lever)
- Cap frame rate at 60 FPS or use `D3DM_MAX_FPS=60`
- Use DXMT backend (uses ~8–12 GB RAM vs D3DMetal's ~16 GB)
- Set Resolution to 1080p-class or 70–80% render scale
- Disable Volumetric Fog/Cloud or set to Very Low
- Set Shadow Quality to Very Low, Scene/Ambient Details to Low

**Diagnostic commands:**
```bash
sysctl vm.swapusage                           # swap used
memory_pressure | tail -1                     # system-wide free %
top -l 1 -o mem -n 10 -stats command,
