# Known Issues — Endfield_FineWine Wiki

> **This page catalogs all known issues, their current status, and available workarounds for the Endfield_FineWine project.** Issues are categorized by subsystem (setup, graphics, anti-cheat, performance, etc.) and tracked from initial discovery through resolution.

## Overview

The Endfield_FineWine project enables running **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. While the project has achieved a working solution (verified on M4 Pro, M3, and base M4 configurations), several known issues persist that users should be aware of.

This page serves as the definitive reference for:
- Current known issues and their resolution status
- Recommended workarounds for each issue
- Links to detailed documentation and troubleshooting guides
- Priority ordering for troubleshooting

---

## 🔧 Setup & Deployment Issues

### 1. Patched CrossOver Bundle Signature Invalid

**Description:** After swapping Wine modules into CrossOver, the bundle may report as "damaged" and fail to launch, showing "CrossOver_Endfield_Patch is damaged and can't be opened" repeatedly.

**Status:** ✅ **Resolved** (see verified recipe below)

**Workaround:**
```bash

# Remove quarantine flag

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app

# Remove Finder info

xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app

# Re-sign with ad-hoc signature (preserving entitlements)

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app

# Verify the bundle

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```text

**Note:** If macOS refuses modification ("Operation not permitted"), use the scripted path via `./scripts/swap-into-crossover.sh` which builds a fresh copy.

**Related:** [05-swapping-into-crossover.md](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### 2. Bottle/Launcher Created in Stock CrossOver Won't Open Patched App

**Description:** CrossOver stamps program launchers with the creating app's bundle identifier. A bottle or launcher created in the stock CrossOver keeps opening the stock app instead of the patched version.

**Status:** ✅ **Resolved** — always create bottles/launchers from the patched app

**Workaround:**
1. Delete any stock CrossOver launchers from `~/Applications/CrossOver/...`
2. Re-create the bottle and install the Gryphline launcher **from `CrossOver_Endfield_Patch.app`**
3. Use the Patcher's **Automated Setup…** which handles this automatically

**Related:** [installation.md](installation.md#3-deploy-into-crossover---scripted-recommended)

### 3. GPTK4 Installation Fails on macOS 26

**Description:** Attempting to install Apple's Game Porting Toolkit 4 on macOS 26 fails because GPTK4 requires macOS 27 (beta).

**Status:** ⚠️ **Known limitation** — GPTK4 is macOS 27+ only

**Workaround:**
- On macOS 26: Stay on the bundled D3DMetal 3.0 (included with CrossOver 26)
- On macOS 27: Use the FineWine Patcher's optional GPTK4 step or `swap-into-crossover.sh` with `GPTK_DIR` pointing at the mounted DMG
- GPTK4 provides ~50% RAM reduction and 120 FPS on M4 Pro, but is not required for basic functionality

**Related:** [graphics-performance.md](graphics-performance.md#installing-gptk4-optional)

---

## 🖼️ Graphics & Renderer Issues

### 4. White/Blank Screen After Game Update (DX12 Reset)

**Description:** A game update can reset the renderer to DirectX 12, which fails under CrossOver 26.3 (`vkd3d` can't compile DXIL shaders → white screen).

**Status:** ✅ **Resolved** — re-select DirectX 11

**Workaround:**
- Use the Gryphline launcher's **Launch with DirectX 11** dropdown next to the Start button
- Or launch with `-force-d3d11` flag
- Vulkan also works through the patched MoltenVK bundled by the project

**Related:** [troubleshooting.md](troubleshooting.md#white-blank-screen-very-common-after-a-game-update)

### 5. DLSS Black Screen on Stock DXMT 0.80

**Description:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black scene when DLSS is enabled. The game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`.

**Status:** ⚠️ **Known issue** — DLSS broken on stock DXMT 0.80

**Workaround:**
- Use **TAAU** or **AMD FSR3** with CrossOver 26.3's stock DXMT
- DLSS works only with a DXMT build containing the [NGX fix](https://github.com/3Shain/dxmt/pull/235)
- FineWine 1.2.3 alone does not replace DXMT with a fixed build

**Related:** [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds) • [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md#dlss-under-dxmt-stock-and-patched-builds)

### 6. Vulkan Black Screen After Swapchain Recreation

**Description:** Using Vulkan renderer with CrossOver's stock MoltenVK 1.2.10 causes a black window after changing FPS or V-Sync (swapchain recreation).

**Status:** ✅ **Resolved** — upgrade to MoltenVK 1.4.2

**Workaround:**
- The `swap-into-crossover.sh` script downloads MoltenVK 1.4.2 by default
- Or manually build/patch MoltenVK and delete the game's `vulkan_pso_cache.bin`
- The patched MoltenVK from `patches/x64/moltenvk` fixes this issue

**Related:** [graphics-performance.md](graphics-performance.md#the-vulkan-renderer)

### 7. D3DMetal 4.0b3 + CrossOver 26.3 DLL Mismatch

**Description:** Mixing D3DMetal 4.0b3 framework with CrossOver 26.3's 3.0 DLLs causes crashes inside `d3d11.dll`'s `DllMain` during Qt5Gui loading.

**Status:** ✅ **Resolved** — install matching DLLs with framework

**Workaround:**
- Install GPTK with the DMG mounted: `GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh`
- Or use the FineWine Patcher which handles this automatically
- The patcher refuses the bad mix and offers repair options

**Related:** [18-d3dmetal-glue-mismatch.md](18-d3dmetal-glue-mismatch.md)

### 8. Launcher Chromium/QtWebEngine Crash

**Description:** Clicking the Gryphline launcher's Start button in CrossOver GUI causes the launcher window to close immediately. The Chromium renderer process (`QtWebEngineProcess.exe`) dies with `0xe0000008` (OOM fatal).

**Status:** ⚠️ **Known issue** — unresolved (Oct 2026)

**Workaround:**
- Launch the launcher directly via Terminal:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
- Or use the `scripts/launch-endfield.sh` script (unsupported, may stop at black window on recent builds)

**Related:** [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) • [troubleshooting.md](troubleshooting.md#the-gryphline-launcher-opens-and-then-immediately-closes-when-started-from-the-crossover-apps-start-button)

### 9. Black Margin Around Gryphline Launcher

**Description:** The launcher's rounded window sits inside a square black box instead of having real transparent corners and soft shadow.

**Status:** ✅ **Resolved** (Nov 2026)

**Workaround:** Already patched in the project — the `patches/x64/stage1-macos/0009` and `0010` fixes apply the alpha change.

**Related:** [16-launcher-black-margin.md](16-launcher-black-margin.md)

---

## ⚙️ Anti-Cheat Issues

### 10. ACE "Driver Error 13" on Launch

**Description:** ACE anti-cheat reports "driver error 13" during initialization, preventing game launch.

**Status:** ✅ **Resolved** (stage-1 protector fix + dw-proton patches)

**How it was fixed:**
1. **Rosetta 2 NOP-skip:** Added `0F 1F` NOP decoding in `signal_x86_64.c` to skip multi-byte NOPs that Rosetta wrongly faults on
2. **Privileged instruction fix:** Modified `segv_handler` to deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` for `mov cr3` instructions
3. **Int3 dispatcher spoof:** Spoofed `KiUserApcDispatcher`/`KiUserCallbackDispatcher` GetProcAddress returns to return `int3` stubs
4. **NtDelayExecution QPC reimplementation:** Used high-resolution QPC spin loops instead of relative waits

**Related:** [13-working-solution.md](13-working-solution.md) • [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) • [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)

### 11. ACE-CORE Regression (Oct 2026)

**Description:** A late-2026 Endfield update replaced `ACE-BASE.sys` with new `ACE-CORE<version>.sys` driver that bugchecks during `DriverEntry` when the return address isn't a kernel address.

**Status:** ✅ **Partially resolved** — game launches and is playable, but ACE-CORE drivers still report errors

**Fixes applied:**
- `dwproton/0004`: Sets bits 48-63 of DriverInit return address so ACE's "invoked by kernel?" check passes
- `macos/0007`: Adds `lsass.exe` stub and starts it from `wineboot`
- MDL/section-view implementations ported as `ace-core/0010`
- `ObRegisterCallbacks` and `IoThreadToProcess` exports added

**Remaining issue:** ACE-CORE still raises `KeBugCheckEx 0x65636154` ("Tace") from a background watchdog thread ~1s after init, but gameplay is unaffected since user-mode ACE path runs independently.

**Related:** [14-ace-core-regression.md](14-ace-core-regression.md) • [project-information/14-ace-core-regression.md](project-information/14-ace-core-regression.md)

### 12. ACE Helper Missing (ACE Center Dialog)

**Description:** After past the ACE-CORE driver issues, the game shows ACE's own dialog: "An exception occurred when the game security component was running, please close unnecessary software or other games, or restart the machine and try again." `(1-1812-1020)`

**Status:** ⚠️ **Known issue** — ACE-Helper.exe not created by Wine

**Root cause:** The game calls `CreateProcessInternalW` for `ACE-Helper.exe 5000 3`, but no `.exe` is created anywhere in the bottle. The file exists nowhere during launch.

**Related:** [14-ace-core-regression.md §12.4](project-information/14-ace-core-regression.md#124-ace-helper-exe-is-missing-and-nothing-creates-it)

---

## 📊 Performance Issues

### 13. Memory-Pressure Freeze on 16 GB Macs

**Description:** On 16 GB Macs, teleporting into large areas can freeze the picture while sound keeps playing. The game thread spins at ~100% CPU, GPU memory collapses, and the freeze never recovers.

**Status:** ✅ **Documented and mitigable**

**Mitigations (ordered by impact):**
- Quit background apps (browsers, Discord, Creative Cloud) before launching
- Cap frame rate at 60 FPS or use `D3DM_MAX_FPS=60`
- Lower render scale to 70-80% or resolution to 1080p-class
- Set Texture Quality to Medium or Low (main memory lever)
- Set Volumetric Fog/Cloud to Very Low or Off
- Prefer DXMT backend (uses ~8-12 GB RAM vs D3DMetal's ~16 GB)
- Set in-game FPS to 60 with V-Sync off

**Related:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) • [graphics-performance.md](graphics-performance.md)

### 14. Thermal Throttling on MacBook Air

**Description:** MacBook Air has no active cooling; sustained Rosetta 2 translation generates intense heat, causing severe thermal throttling, freezes, and stalls quickly.

**Status:** ❌ **Not supported** — MacBook Air is off-limits

**Workaround:** Use only actively cooled Macs (MacBook Pro, Mac Studio, Mac mini)

**Related:** [14-performance-on-16gb-macs.md §⚠️ MacBook Air — OFF LIMITS](14-performance-on-16gb-macs.md#macbook-air---off-limits)

### 15. Shader Compilation Stutters (First Encounter)

**Description:** First-time encounters with new effects or areas may show occasional shader compilation stutters as DXMT warms up its shader cache.

**Status:** ✅ **Normal behavior** — diminishes over time

**Workaround:**
- Let the shader cache warm up (stutters decrease after first few encounters)
- Pre-warm by visiting new areas multiple times
- Cap FPS to reduce thermal pressure during warm-up

**Related:** [graphics-performance.md](graphics-performance.md#measured-performance-october-2026)

---

## 🌐 Compatibility & Platform Issues

### 16. ARM64 CrossOver Not Fully Supported

**Description:** The project's DIY FOSS build produces x86_64 Wine under Rosetta 2. Native arm64 CrossOver would lose the int3 dispatcher spoof (`#ifdef __x86_64__` guard), which is essential for ACE.

**Status:** ⚠️ **Known limitation**
