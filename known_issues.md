# Known Issues — Endfield_FineWine Troubleshooting

A catalog of known issues when running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine build, with workarounds, status, and links to deeper documentation.

> **Scope:** This page covers issues specific to the Endfield_FineWine patched CrossOver setup. For general setup steps, see [installation.md](installation.md). For graphics backend tuning, see [graphics-performance.md](graphics-performance.md). For the engineering deep-dive, see [technical.md](technical.md).

---

## Status Legend

| Tag | Meaning |
|-----|---------|
| ✅ **Fixed** | Resolved in the current patched build; no action needed. |
| 🛠️ **Workaround** | Usable with a workaround or configuration change. |
| ⚠️ **Open** | Known issue without a complete fix; mitigations documented. |
| 🔍 **Investigating** | Root cause under active research; no reliable workaround yet. |

---

## Quick Reference

| Issue | Area | Status | Quick Fix |
|-------|------|--------|-----------|
| ACE "driver error 13" | Anti-cheat | ✅ Fixed | Patched `ntdll.so` / `ntoskrnl.exe` (Rosetta privileged-instruction fix) |
| `KeBugCheckEx 0x65636157` / `0x65636154` | ACE-CORE driver | 🛠️ Workaround | `ace-core` patches ported; kernel component may still abort but gameplay is unaffected |
| Gryphline launcher closes immediately | Launcher | ⚠️ Open | Launch `Launcher.exe` directly via `wine --cx-app` instead of the GUI Start button |
| White/blank screen after game update | Graphics | 🛠️ Workaround | Force DirectX 11 (`-force-d3d11`); avoid DirectX 12 |
| DLSS turns scene black (DXMT) | Graphics | 🛠️ Workaround | Use TAAU or AMD FSR3 on stock DXMT 0.80; DLSS needs the NGX fix |
| Vulkan black screen after FPS/V-Sync change | Graphics | ✅ Fixed | Upgrade MoltenVK to 1.4.2+ (bundled in patched app) |
| Stale Vulkan pipeline cache (stretched geometry) | Graphics | 🛠️ Workaround | Delete `vulkan_pso_cache.bin` after MoltenVK changes |
| `unityplayer.dll` error 1114 | Graphics | 🛠️ Workaround | Restore stock `d3d11`/`d3d12`/`dxgi.dll`; launch via Gryphline launcher |
| High Resolution Mode white screen | Graphics | ⚠️ Open | Leave High Resolution Mode off |
| Memory-pressure freeze (16 GB Macs) | Performance | ⚠️ Open | Quit background apps; lower Texture Quality; force-quit and relaunch if frozen |
| MacBook Air thermal throttling | Hardware | ⚠️ Open | Not supported; use actively cooled Mac (MacBook Pro, Mac mini, Mac Studio) |
| Patched bundle flagged "damaged" | Setup | 🛠️ Workaround | Re-run `swap-into-crossover.sh` to re-seal; do not strip the signature |
| Old bottle launchers open stock CrossOver | Setup | 🛠️ Workaround | Delete stubs in `~/Applications/CrossOver/`; recreate from patched app |

---

## 1. Anti-Cheat & Launch Issues

### ACE "driver error 13"

**Symptom:** The game aborts during ACE initialization with `driver error 13`. Logs show `EXCEPTION_ILLEGAL_INSTRUCTION` where ACE expected `EXCEPTION_PRIV_INSTRUCTION`.

**Cause:** Rosetta 2 translates the ACE driver's `mov rbx, cr3` probe as an invalid-opcode fault instead of a General Protection Fault. Wine reports the wrong exception code, and ACE's internal verification fails.

**Status:** ✅ **Fixed**

**Fix:** The patched `ntdll.so` (`signal_x86_64.c`) inspects privileged opcodes before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION` and delivers `EXCEPTION_PRIV_INSTRUCTION` to match Linux/Windows behavior. This is part of the stage-1 Rosetta fix set.

**Related:** [technical.md — Bug 2: Rosetta mis-classifies privileged instructions](technical.md#bug-2-rosetta-mis-classifies-privileged-instructions-mov-reg-cr3)

---

### ACE-CORE regression (`KeBugCheckEx 0x65636157` / `0x65636154`)

**Symptom:** After a late-2026 Endfield update, the game stops launching. Logs end with:

```html
err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0
```html

or both `ACE-CORE*.sys` services report `STOPPED` with exit code `1067` (`ERROR_PROCESS_ABORTED`), while the game itself still runs.

**Cause:** Endfield replaced `ACE-BASE.sys` with a hardened `ACE-CORE<build>.sys` driver. The new driver validates the kernel image itself (anti-emulator checks) and inspects the `DriverInit` return address. Wine's `ntoskrnl.exe` does not satisfy these checks.

**Status:** 🛠️ **Workaround**

**Current state:**
- The `0x65636157` entry bug check is fixed by setting bits 48–63 of the `DriverInit` return address so ACE's "invoked by the kernel?" check passes (`ace-core/0003`, ported from `dwproton/0004`).
- A stub `lsass.exe` is required because ACE-CORE scans the process list and fails without it (`ace-core/0007`, ported from `macos/0007`).
- The `0x65636154` ("Tace") watchdog bug check still fires ~1 second after init on a background thread. It is **harmless for gameplay**: the user-mode ACE path runs in its own process and stays connected, but the kernel component is not actually running.

**Workaround:** Apply the `ace-core` patch series (`patches/stage2-dwproton/ace-core/`), rebuild, redeploy, and ensure `wineboot` re-runs so the `lsass.exe` stub starts. The game remains playable despite the service reporting `STOPPED`.

**Related:** [14-ace-core-regression.md](project-information/14-ace-core-regression.md), [technical.md — dw-proton anti-cheat port](technical.md#3-the-anti-cheat-port-from-linux-dw-proton)

---

### Missing `ntoskrnl.exe` exports

**Symptom:** Logs show `warn:module:import_dll No implementation for ntoskrnl.exe.<function>` for functions such as `PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, etc.

**Status:** 🛠️ **Workaround (partial)**

The `ace-core/0001` patch implements the seven ACE-CORE imports (`PsGetCurrentThreadTeb`, `KeIpiGenericCall`, `KeTryToAcquireGuardedMutex`, `KeSetSystemGroupAffinityThread`, `KeRevertToUserGroupAffinityThread`, `KeGetProcessorNumberFromIndex`, `ObDereferenceObjectDeferDelete`) plus `KeGetCurrentIrql`. However, missing exports alone are **not** sufficient to satisfy the new CORE driver's integrity checks.

**Related:** [14-ace-core-regression.md §8 — Patch plan](project-information/14-ace-core-regression.md#8-patch-plan)

---

## 2. Graphics & Rendering Issues

### White or blank screen after a game update

**Symptom:** The game shows a white or blank screen, often after an Endfield update.

**Cause:** Endfield defaults to Vulkan/DirectX 12. DirectX 12 fails under CrossOver 26.3 because `vkd3d` cannot compile the game's DXIL/SM6 shaders (`Cannot load DXIL conversion library`).

**Status:** 🛠️ **Workaround**

**Fix:** Run the game in **DirectX 11**:
- Start it with the Gryphline launcher's **Launch with DirectX 11** (dropdown next to the Start button), or
- Launch `Endfield.exe` with `-force-d3d11` (see [`scripts/launch-endfield.sh`](scripts/launch-endfield.sh)).

**Do not** fix this by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` initialization with Windows error **1114**.

**Related:** [troubleshooting.md — White / blank screen](troubleshooting.md#white--blank-screen-very-common-after-a-game-update), [graphics-performance.md — Renderer](graphics-performance.md#renderer-directx-11-recommended-or-vulkan)

---

### DLSS turns the scene black (DXMT)

**Symptom:** Enabling DLSS in Endfield with DXMT produces a black scene with `NGX: missing evaluation parameter Color` in the log.

**Cause:** CrossOver 26.3's bundled DXMT 0.80 has a resource-pointer conversion bug: the game stores input textures through NGX's `SetVoidPointer`, but `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` causes the lookup to fail.

**Status:** 🛠️ **Workaround**

**Fix:** Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. DLSS upscaling works through MetalFX only with a DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). FineWine 1.2.3 does not ship that DXMT fix.

**Related:** [technical.md — DLSS under DXMT: stock and patched builds](technical.md#dlss-under-dxmt-stock-and-patched-builds), [troubleshooting.md — DXMT DLSS black screen](troubleshooting.md#dxmt-enabling-dlss-turns-the-scene-black)

---

### Vulkan: black screen after FPS or V-Sync change

**Symptom:** In Vulkan mode, changing FPS or V-Sync causes the window to stay black; the game must be force-closed.

**Cause:** CrossOver's stock MoltenVK 1.2.10 has a swapchain recreation bug ([KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)).

**Status:** ✅ **Fixed**

**Fix:** The patched app bundles MoltenVK 1.4.2+, which includes the fix. `scripts/swap-into-crossover.sh` downloads 1.4.2 by default (`MVK_VER` can pin another release).

**Related:** [graphics-performance.md — The Vulkan renderer](graphics-performance.md#the-vulkan-renderer)

---

### Vulkan: stretched polygons / blocky lines after MoltenVK update

**Symptom:** Bushes, grass, or other geometry render as odd, stretched polygons after updating the patched MoltenVK.

**Cause:** The game's Vulkan pipeline cache (`vulkan_pso_cache.bin`) was compiled under the previous module build and is reused after the change, drawing meshes with wrong shader/descriptor data.

**Status:** 🛠️ **Workaround**

**Fix:** Quit the game, delete the stale cache, and let it rebuild:

```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

The next launch is slower while pipelines recompile. Only the Vulkan renderer is affected; DirectX 11 is not.

**Related:** [troubleshooting.md — Vulkan stretched polygons](troubleshooting.md#vulkan-mode-bushesgrass-render-as-odd-stretched-polygons)

---

### `unityplayer.dll` missing or corrupt (error 1114)

**Symptom:** `unityplayer.dll` reports "missing or corrupt" (error 1114) at launch.

**Cause:** Usually from swapping graphics DLLs (overwriting stock `d3d11`/`d3d12`/`dxgi.dll` with `apple_gptk` copies) or launching `Endfield.exe` directly without the launcher's working directory.

**Status:** 🛠️ **Workaround**

**Fix:** Restore CrossOver's default `d3d11`/`d3d12`/`dxgi.dll`, and launch via the Gryphline launcher (which sets the correct working directory).

**Related:** [troubleshooting.md — unityplayer.dll error 1114](troubleshooting.md#unityplayerdll-missing-or-corrupt-error-1114)

---

### High Resolution Mode renders a white screen

**Symptom:** Enabling High Resolution Mode in the bottle's Advanced Settings produces a white screen.

**Status:** ⚠️ **Open**

**Workaround:** Leave High Resolution Mode **off**. It would also quadruple the pixel count and is known to break rendering ([issue #2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

**Related:** [troubleshooting.md — High Resolution Mode](troubleshooting.md#high-resolution-mode)

---

### Black screen on later launches

**Symptom:** The game previously worked but now shows a black screen on launch.

**Cause:** Corrupted registry data or login cache (`HKCU\Software\Gryphline\Endfield` and `...\Gryphline\sdk_data\...`).

**Status:** 🛠️ **Workaround**

**Fix:** Delete the game's registry data via CrossOver → **Run Command** → `regedit` (`HKCU\Software\
