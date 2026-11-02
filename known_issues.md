# Known Issues

This page documents known issues, their causes, and workarounds for **Endfield_FineWine** — the custom-patched CrossOver Wine that enables **Arknights: Endfield** to run on Apple Silicon macOS.

> **Status:** ✅ Most issues have workarounds or fixes. The game is playable on supported hardware (M-series MacBook Pro, Mac Studio, Mac mini with active cooling). MacBook Air is **not supported** due to thermal constraints.

---

## Table of Contents

- [Anti-Cheat & Launch Issues](#anti-cheat--launch-issues)
- [Graphics & Rendering Issues](#graphics--rendering-issues)
- [Launcher Issues](#launcher-issues)
- [Performance & Memory Issues](#performance--memory-issues)
- [Installation & Setup Issues](#installation--setup-issues)
- [Modding (EFMI/XXMI) Issues](#modding-efmixxmi-issues)
- [ARM64 / CrossOver ARM Issues](#arm64--crossover-arm-issues)

---

## Anti-Cheat & Launch Issues

### ACE "Driver Error 13" on Launch

| | |
|---|---|
| **Symptom** | Game fails to launch; logs show `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` or "driver error 13" |
| **Cause** | The ACE anti-cheat kernel driver (`ACE-BASE.sys` / `ACE-CORE*.sys`) performs environment checks that fail under Wine. Two Rosetta 2 bugs cause incorrect exception delivery: multi-byte `0F 1F` NOP faults and mis-classified `mov cr3` privileged instructions. |
| **Fix** | **Fixed in FineWine 1.2.0+** — the patched `ntdll.so` includes both Rosetta fixes. Ensure you're using the latest patched CrossOver (`CrossOver_Endfield_Patch.app`). |
| **Verification** | Launch game → should reach login screen. Check logs for `set_graphics_backend using d3dmetal as the graphics backend`. |

---

### Game Stopped Launching After Late-2026 Update (ACE-CORE Regression)

| | |
|---|---|
| **Symptom** | After a game update (~Oct 2026), game fails at launch with `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`. Log shows 7 new unimplemented `ntoskrnl.exe` imports. |
| **Cause** | Game switched from `ACE-BASE.sys` to new `ACE-CORE<version>.sys` driver. The new driver: (1) validates the `DriverInit` return address has kernel bits (48–63) set, (2) requires a running `lsass.exe` process. |
| **Fix** | **Fixed in FineWine 1.2.3+** — includes `ace-core/` patches: `dwproton/0004` (sets kernel return-address bits) and `macos/0007` (adds `lsass.exe` stub started from `wineboot`). |
| **Workaround (if on older version)** | Update to latest FineWine release. Recreate bottle to ensure `wineboot` runs and starts `lsass.exe`. |

---

### ACE-CORE Services Show "STOPPED" / Exit Code 1067 (Harmless)

| | |
|---|---|
| **Symptom** | Log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` ("Tace") ~1 s after driver load. Both `ACE-CORE` services report `STOPPED`, exit code `1067` (`ERROR_PROCESS_ABORTED`). |
| **Cause** | ACE-CORE arms kernel callbacks (process/thread/image notify, `ObRegisterCallbacks`), spawns a watchdog thread that waits 1 s for an event, then bug-checks `ExitProcess()` when the timeout expires. Wine's notify routines are stubs — the event never fires. |
| **Impact** | **Cosmetic only** — user-mode ACE (`ACE-Base64.dll`, `ACE-Service64.exe`) stays connected. Gameplay is unaffected. The kernel component is not actually running. |
| **Status** | Known limitation. Experimental fix (`ace-core/0017` — real notify routines) tested; does not satisfy watchdog. Cross-process `ObRegisterCallbacks` routing (`ace-core/0018`) implemented; also does not satisfy watchdog. Root cause is likely a VMProtect-virtualized internal consistency check. |

---

### `wine: Call from ... to unimplemented function ntoskrnl.exe.<X>, aborting`

| | |
|---|---|
| **Symptom** | Game aborts with "unimplemented function" for `ntoskrnl.exe` exports (e.g., `PsGetProcessImageFileName`, `KeAcquireGuardedMutex`, `KeIpiGenericCall`, etc.) |
| **Cause** | ACE kernel driver calls Windows kernel APIs that Wine doesn't implement. |
| **Fix** | **Fixed** — FineWine includes 17 `ntoskrnl.exe` backports from dw-proton (em-backports) + 7 ACE-CORE imports. Ensure patched `ntoskrnl.exe` is deployed. |
| **Verification** | Run with `WINEDEBUG=+ntoskrnl,+module,+loaddll` — import warnings should be gone. |

---

## Graphics & Rendering Issues

### White / Blank Screen After Game Update

| | |
|---|---|
| **Symptom** | Game launches but shows white/blank screen. Log shows `vkd3d` errors: `Cannot load DXIL conversion library`. |
| **Cause** | Game update reset renderer to **DirectX 12** (default). CrossOver 26.3's `vkd3d` cannot compile the game's DXIL/SM6 shaders. |
| **Fix** | **Force DirectX 11**: In Gryphline launcher, click dropdown next to **Start** → **Launch with DirectX 11** (passes `-force-d3d11`). |
| **Alternative** | Use Vulkan renderer (works with patched MoltenVK 1.4.2+): `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (unsupported direct launch). |
| **⚠️ Do NOT** | Overwrite `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114). |

---

### DXMT: Enabling DLSS Turns Scene Black

| | |
|---|---|
| **Symptom** | With `CX_GRAPHICS_BACKEND=dxmt` and DLSS enabled in-game, scene renders black. Log: `NGX: missing evaluation parameter Color`. |
| **Cause** | CrossOver 26.3 bundles DXMT 0.80 with a bug in `nvngx.dll`: game stores textures via `SetVoidPointer`, but `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource*`. Missing conversion in `castable()` fails the lookup. |
| **Workaround** | Use **TAAU** or **AMD FSR3** upscaling instead of DLSS on stock DXMT 0.80. |
| **Fix** | DXMT with [NGX resource-parameter fix](https://github.com/3Shain/dxmt/pull/235) (not in FineWine 1.2.3). Follow upstream PR / CrossOver release notes. |
| **Note** | GPTK4 does not affect DXMT — it upgrades the separate D3DMetal backend only. |

---

### Vulkan: Logged Out / WindowServer Killed After Teleporting to Snowy Forest

| | |
|---|---|
| **Symptom** | Teleporting to Snowy Forest area causes GPU hang → macOS kills WindowServer → user logged out, all apps closed. |
| **Cause** | MoltenVK bug triggered by specific shader workload in that area. |
| **Fix** | **Fixed in patched MoltenVK** (bundled in FineWine Patcher 1.1.0+). Play that area in DirectX 11 mode if using older MoltenVK. |
| **Workaround** | Use DirectX 11 (`-force-d3d11`) for Snowy Forest. |

---

### Vulkan: Bushes/Grass Render as Stretched Polygons After MoltenVK Update

| | |
|---|---|
| **Symptom** | After updating MoltenVK, vegetation renders as odd stretched polygons or blocky lines. |
| **Cause** | Stale Vulkan pipeline cache (`vulkan_pso_cache.bin`) compiled with previous MoltenVK build. Shader/descriptor data no longer matches. |
| **Fix** | Delete pipeline cache and let game rebuild: |
| | ```bash |
| | rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin" |
| | ``` |
| **Note** | Only affects Vulkan renderer. DirectX 11 unaffected. Not auto-cleared (deliberate). |

---

### `unityplayer.dll` "Missing or Corrupt" (Error 1114)

| | |
|---|---|
| **Symptom** | Game fails to start with Windows error 1114: `unityplayer.dll` missing or corrupt. |
| **Cause** | Usually from swapping graphics DLLs (`d3d11`, `d3d12`, `dxgi`) with `apple_gptk` copies, or launching `Endfield.exe` directly without launcher's working directory. |
| **Fix** | Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock `CrossOver.app`. Launch via Gryphline launcher. |

---

### High Resolution Mode Renders White Screen

| | |
|---|---|
| **Symptom** | Enabling "High Resolution Mode" in bottle Advanced Settings → white screen. |
| **Cause** | Known incompatibility with Endfield's renderer. |
| **Fix** | **Leave High Resolution Mode OFF** (default). See [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2). |

---

### Black Screen on Later Launches

| | |
|---|---|
| **Symptom** | Game launches to black screen on second/third attempt. |
| **Cause** | Corrupted game registry/settings cache. |
| **Workaround** | Delete game registry data and log in again: |
| | ```bash |
| | # Via CrossOver → Run Command → regedit |
| | # Delete: HKCU\Software\Gryphline\Endfield |
| | # Delete: HKCU\Software\Gryphline\sdk_data\... |
| | ``` |
| **Note** | Resets in-game settings. Reported in [issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2). |

---

## Launcher Issues

### Gryphline Launcher Opens Then Immediately Closes (QtWebEngine Crash)

| | |
|---|---|
| **Symptom** | Clicking **Start** in CrossOver bottle opens launcher window for ~1–2 s, then closes. Game can be started directly. |
| **Cause** | Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes with `0xe0000008` (shared-memory OOM) in compositor tile workers. **Not an ACE issue** — no failing Wine syscalls observed. |
| **Workaround** | Launch launcher via `wine` command instead of CrossOver GUI: |
| | ```bash |
| | CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver" |
| | "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \ |
| |   --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" |
| | ``` |
| **Status** | **Unresolved** — Chromium-on-Wine renderer incompatibility. No targeted Wine patch available. See [docs/15](project-information/15-launcher-qtwebengine-crash.md). |
| **Note** | Direct game launch (`scripts/launch-endfield.sh`) is **not supported** and can stop at black window on recent builds. |

---

### Launcher Opens Inconsistently, Leaves `winedevice`/`.exe` Processes Behind

| | |
|---|---|
| **Symptom** | Launcher sometimes opens, sometimes crashes; leftover Wine processes remain. |
| **Cause** | Rosetta/ACE timing path interacting with MSync, especially with D3DMetal backend. |
| **Workaround** | Force-quit leftover processes, disable MSync for the bottle: |
| | ```bash |
| | MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh |
| | ``` |
| **Alternative** | Use known-stable fallback: D3DMetal backend + Vulkan renderer (no DXMT). |

---

### Clicking Bottle Program Opens Stock CrossOver Instead of Patched

| | |
|---|---|
| **Symptom** | Clicking "Arknights Endfield" in `~/Applications/CrossOver/` or Spotlight opens stock `CrossOver.app`, not the patched version. |
| **Cause** | CrossOver bakes the creating app's bundle identifier into every program launcher it generates. Bottles/launchers created before patching stay bound to stock app. |
| **Fix** | Delete stock launchers and recreate from patched app: |
| | ```bash |
| | rm -rf ~/Applications/CrossOver/Arknights\ Endfield* |
| | # Then create bottle & install launcher from CrossOver_Endfield_Patch.app |
| | ``` |
| **Prevention** | Always create bottle and install launcher **after** patching, using `CrossOver_Endfield_Patch.app`. Patcher's **Automated Setup…** does this correctly. |

---

### GRYPHLINK Not Listed in Bottle (Only "Uninstall GRYPHLINK")

| | |
|---|---|
| **Symptom** | CrossOver bottle shows only "Uninstall GRYPHLINK", no launch