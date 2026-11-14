# Known Issues

This page documents all known issues, limitations, and workarounds for running **Arknights: Endfield** on Apple Silicon macOS using the Endfield_FineWine patched CrossOver build. Issues are categorized by component and include status indicators.

---

## Status Legend

| Status | Meaning |
|--------|---------|
| 🟢 **Fixed** | Resolved in current release |
| 🟡 **Workaround** | Functional workaround exists |
| 🔴 **Open** | No fix yet; tracking in issues |
| 🟠 **Partial** | Partially resolved; limitations remain |
| ⚪ **Won't Fix** | By design or out of scope |

---

## 🎮 Game Launch & Anti-Cheat

### ACE "driver error 13" on launch

**Status:** 🟢 **Fixed** (FineWine 1.2.0+)

**Symptoms:** Game fails to launch with ACE reporting "driver error 13" or `KeBugCheckEx 0x65636157`.

**Root Cause:** Rosetta 2 mis-classifies the privileged instruction `mov rbx, cr3` (anti-VM probe) as an illegal instruction instead of a General Protection Fault (`#GP`). Wine then delivers `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, causing ACE's SEH handler to fail verification.

**Fix:** Patched `ntdll.so` (`signal_x86_64.c`) now detects privileged instructions via `is_privileged_instr()` and delivers the correct exception code. Also includes the `KiUser*Dispatcher` int3 spoof from dw-proton.

**Related:** [Technical Architecture → Rosetta 2 Bug Fixes](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes), [Issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

### ACE-CORE regression (late-2026 game update)

**Status:** 🟢 **Fixed** (FineWine 1.2.3+)

**Symptoms:** After a late-2026 game update, `Endfield.exe` crashes during `DriverEntry` of the new `ACE-CORE*.sys` driver with `KeBugCheckEx 0x65636157` ("Wace").

**Root Cause:** The new `ACE-CORE` driver validates the `DriverInit` return address (must be a kernel address) and scans for `lsass.exe` in the process list.

**Fix:**
- `ace-core/0003` (from `dwproton/0004`): Sets bits 48–63 of the `DriverInit` return address so ACE's kernel-address check passes
- `ace-core/0007` (from `macos/0007`): Adds `lsass.exe` stub started from `wineboot`
- Additional MDL/section-view implementations (`ace-core/0010`) and cross-process Ob callback routing

**Residual:** `KeBugCheckEx 0x65636154` ("Tace") still fires ~1s after driver load from a background watchdog thread. This is **cosmetic** — the user-mode ACE path keeps the game fully playable. The kernel component is non-functional but gameplay is unaffected.

**Related:** [Project Information → 14-ace-core-regression.md](project-information/14-ace-core-regression.md), [Issue #43](https://github.com/stoicswe/Endfield_FineWine/issues/43)

---

### Game stops launching after game update (white/blank screen)

**Status:** 🟡 **Workaround**

**Symptoms:** Game shows white/blank screen after a game update. Log shows `Cannot load DXIL conversion library` or `vkd3d` errors.

**Root Cause:** Game update resets renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` cannot compile the game's DXIL/SM6 shaders).

**Workaround:**
1. Start the game from the Gryphline launcher
2. Click the dropdown next to **Start** → select **Launch with DirectX 11**
3. This passes `-force-d3d11` to the game, selecting the working D3DMetal/DXMT path

**Do NOT** try to fix by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies — this breaks `unityplayer.dll` init (Windows error **1114**).

**Related:** [Troubleshooting → In-game graphics](troubleshooting.md#in-game-graphics), [Graphics & Performance](graphics-performance.md#renderer-directx-11-recommended-or-vulkan)

---

### Launcher opens then immediately closes (QtWebEngine renderer crash)

**Status:** 🟠 **Partial** (Workaround exists; root cause unresolved)

**Symptoms:** Clicking the GRYPHLINK/Endfield link in CrossOver opens the launcher window, which disappears within ~1–2 seconds. Error: `wine: Unhandled exception 0xe0000008` in `QtWebEngineProcess.exe` (Chromium renderer OOM fatal).

**Root Cause:** Chromium's compositor tile workers fail shared-memory allocation under Wine. No Wine syscall fails — the "OOM" is decided inside Chromium.

**Workaround:** Launch the launcher directly via `wine` command instead of CrossOver GUI's Start button:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

**Status:** Instrumented Wine syscalls show **zero failures** — not a targeted patch candidate. See [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md).

---

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed (exit 137)

**Status:** 🟢 **Fixed** (proper re-sealing procedure)

**Symptoms:** macOS reports the patched app as damaged; binaries killed with `SIGKILL` (exit 137).

**Root Cause:** The patched bundle's code signature seal is broken. On macOS 27+, a provenance-tagged bundle with a stripped seal gets every binary `SIGKILL`ed on first exec.

**Fix:** The `swap-into-crossover.sh` script now **re-seals the outer bundle ad-hoc** while preserving nested CodeWeavers signatures and entitlements:
```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP"
```bash

**Do not** just strip the signature (CXPatcher style) — it fails on modern macOS.

**Related:** [Installation → Deploy into CrossOver](installation.md#2-deploy-into-crossover--scripted-recommended), [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### Clicking bottle program opens stock CrossOver instead of patched

**Status:** 🟡 **Workaround**

**Symptoms:** Launching the game from `~/Applications/CrossOver/Arknights Endfield.app` or Spotlight opens the **stock** CrossOver, bypassing anti-cheat patches.

**Root Cause:** CrossOver bakes the creating app's bundle identifier into every program launcher it generates.

**Workaround:**
1. Quit both CrossOver apps
2. Delete stock launchers: `rm -rf ~/Applications/CrossOver/Arknights\ Endfield*`
3. Create bottle and install launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically)

**Related:** [Installation → Create the bottle](installation.md#4-create-the-bottle-and-install-the-game)

---

## 🎨 Graphics & Rendering

### DXMT: DLSS causes black screen ("NGX: missing evaluation parameter Color")

**Status:** 🟡 **Workaround** (Upstream fix pending)

**Symptoms:** Enabling DLSS in game settings with DXMT backend turns the scene black. Log shows `NGX: missing evaluation parameter Color`.

**Root Cause:** CrossOver 26.3's bundled DXMT 0.80 has a resource-parameter bug: the game stores input textures via `SetVoidPointer`, but `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource*`. The missing conversion in `castable()` makes the lookup fail.

**Workaround:** Use **TAAU** or **AMD FSR3** upscaling instead of DLSS on stock DXMT 0.80.

**Upstream Fix:** [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) adds the resource-pointer conversions. When included in a CrossOver release, DLSS via MetalFX will work.

**FineWine 1.2.3** does not ship this DXMT fix (it preserves the source CrossOver app's DXMT modules).

**Related:** [Technical → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds), [Graphics & Performance](graphics-performance.md#dlss-under-dxmt-stock-and-patched-builds)

---

### DXMT: White screen after resolution/V-Sync change or focus loss

**Status:** 🟡 **Workaround**

**Symptoms:** Changing resolution, display mode, V-Sync, or returning from focus loss causes DXMT to show a white screen.

**Root Cause:** CrossOver 26.3's Wine 11.0 can leave an older macOS client surface behind when Endfield recreates its swapchain.

**Fix (in patches):** `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` keeps and reuses the surface.

**Workaround (until rebuild):** Use **Fullscreen Window** mode and avoid changing V-Sync. If saved in broken state, restore via registry:
```bash
wine reg add "HKCU\\Software\\Hypergryph\\Endfield" \
  /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f
```bash

**Related:** [Troubleshooting → In-game graphics](troubleshooting.md#in-game-graphics)

---

### Vulkan: GPU hang on teleport to Snowy Forest (logs out user)

**Status:** 🟢 **Fixed** (patched MoltenVK)

**Symptoms:** Teleporting to Snowy Forest area causes GPU hang → macOS kills WindowServer → user logged out with all apps closed.

**Fix:** Patched MoltenVK 1.4.2 (bundled in FineWine Patcher from 1.1.0+) includes the fix for [KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722).

**Workaround (if using older MoltenVK):** Play that area in DirectX 11 mode instead.

**Related:**
