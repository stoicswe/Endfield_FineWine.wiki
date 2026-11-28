# Known Issues

> **Last Updated:** 2026-11-28  
> **Applies to:** FineWine Patcher (CrossOver 26.3) and FineWine Standalone  
> **Related:** [Troubleshooting Guide](troubleshooting.md) · [Installation Guide](installation.md) · [Graphics & Performance](graphics-performance.md)

---

## Overview

This page provides a quick-reference catalog of known issues when running **Arknights: Endfield** on Apple Silicon via the FineWine-patched CrossOver. Each entry includes the symptom, root cause, and resolution or workaround. For detailed debugging steps and log capture, see the [Troubleshooting Guide](troubleshooting.md).

> [!NOTE]
> Issues marked **🔧 Fixed** have been resolved in the latest FineWine release. Check the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) for your version.

---

## Quick Index

| Category | Issues |
|---|---|
| [Setup & Deployment](#setup--deployment) | 6 |
| [Anti-Cheat (ACE)](#anti-cheat-ace) | 4 |
| [Launcher (Gryphline)](#launcher-gryphline) | 5 |
| [In-Game Graphics](#in-game-graphics) | 8 |
| [Performance & Memory](#performance--memory) | 4 |
| [CrossOver ARM (Experimental)](#crossover-arm-experimental) | 5 |
| [Input & Text](#input--text) | 2 |
| [Steam / NotProton](#steam--notproton) | 3 |

---

## Setup & Deployment

### 1. "CrossOver.app is version X, expected 26.3" 🔧 Fixed
| | |
|---|---|
| **Symptom** | Build/swap script aborts with version mismatch |
| **Cause** | Patched Wine modules must match CrossOver 26.3's Wine 11.0 ABI exactly |
| **Resolution** | Install **CrossOver 26.3** specifically from [CodeWeavers](https://www.codeweavers.com/crossover). Do not use 26.2, 27.x, or Preview builds for the x64 patcher workflow. |

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" / Exit 137 🔧 Fixed
| | |
|---|---|
| **Symptom** | macOS reports the patched app as damaged; binaries killed with `SIGKILL` (exit 137) |
| **Cause** | Bundle code signature seal broken after module swap; `com.apple.provenance` xattr triggers Gatekeeper enforcement |
| **Resolution** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. Manual re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Details** | [05-swapping-into-crossover.md → Verified Recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4) |

### 3. ACE "driver error 13" returns after patching
| | |
|---|---|
| **Symptom** | Game shows ACE "driver error 13" despite using patched CrossOver |
| **Cause** | Patched `ntdll.so`/`ntoskrnl.exe` not loading; launched stock CrossOver instead of patched copy |
| **Resolution** | Verify you're launching **`CrossOver_Endfield_Patch.app`**, not the original. Check bottle launchers point to patched app (see issue #4 below). |

### 4. Bottle/launcher opens stock CrossOver instead of patched copy 🔧 Fixed
| | |
|---|---|
| **Symptom** | Clicking a program in the bottle or an old `Arknights Endfield.app` shortcut opens the unpatched CrossOver |
| **Cause** | CrossOver bakes the creating app's bundle ID into every launcher stub. Pre-patch stubs remain bound to stock app. |
| **Resolution** | 1. Quit both CrossOver apps<br>2. Delete stubs: `rm -rf ~/Applications/CrossOver/Arknights*`<br>3. Re-create bottle & install launcher **from `CrossOver_Endfield_Patch.app`** (Patcher's **Automated Setup…** does this automatically) |

### 5. Installer returns status 11 with only `msync:` lines in error dialog
| | |
|---|---|
| **Symptom** | CrossOver error dialog shows only two `msync:` lines and status `11` |
| **Cause** | Dialog truncated the real error; status 11 = `SIGSEGV` (Wine-side crash) |
| **Resolution** | Run installer via Terminal to see full output:<br>`CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe` |
| **Report** | Include macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) |

### 6. Gryphline launcher not listed in bottle (only "Uninstall GRYPHLINK")
| | |
|---|---|
| **Symptom** | CrossOver bottle shows only uninstall entry, no launch button for launcher |
| **Cause** | Launcher shortcuts not registered with CrossOver's menu system (common after CLI install) |
| **Resolution** | Re-register: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |

---

## Anti-Cheat (ACE)

### 7. Game stops launching after late-2026 update — `KeBugCheckEx 65636157` 🔧 Fixed
| | |
|---|---|
| **Symptom** | Log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`; game won't start |
| **Cause** | Game replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry` when return address isn't a kernel address |
| **Resolution** | Update to FineWine with `ace-core/0001–0014` patches (included in FineWine Patcher 1.1.0+). The fix sets bits 48–63 of `DriverInit` return address so ACE's kernel check passes. |
| **Details** | [14-ace-core-regression.md](project-information/14-ace-core-regression.md) · Issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43) |

### 8. `KeBugCheckEx 65636154` ("Tace") — ACE-CORE services report STOPPED/exit 1067
| | |
|---|---|
| **Symptom** | Log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0`; both ACE-CORE services `STOPPED`, exit code `1067` |
| **Cause** | ACE-CORE arms kernel callbacks (process/thread/image) and a watchdog waits 1s for an event that never fires in Wine. The driver host (`winedevice.exe`) is killed, but **user-mode ACE stays connected**. |
| **Impact** | **Harmless for gameplay** — game plays normally. Kernel component is not actually running. |
| **Status** | Cosmetic; no fix required for play. Experimental `ace-core/0015–0019` patches implement notify routines but watchdog waits on cross-process Ob callbacks Wine cannot route. |
| **Details** | [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake-new-2026-10-15) |

### 9. Launcher opens inconsistently, crashes, leaves `wineserver`/`winedevice` processes
| | |
|---|---|
| **Symptom** | Launcher sometimes fails to open; leftover Wine processes remain after crash |
| **Cause** | Rosetta/ACE timing interaction with MSync, especially under D3DMetal |
| **Workaround** | Force-quit leftovers, then re-apply bottle with MSync disabled:<br>`MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| **If persistent** | Capture failure log with `scripts/01-capture-failure.sh` before reporting |

### 10. Start programs from CrossOver window, not `~/Applications/CrossOver/` stubs
| | |
|---|---|
| **Symptom** | Spotlight/Launchpad/Dock shortcuts report "damaged" or open wrong CrossOver |
| **Cause** | CrossOver-generated app stubs have invalid signatures (`codesign`: "code has no resources but signature indicates they must be present") |
| **Resolution** | Always launch from **CrossOver bottle page → Start**. Delete `~/Applications/CrossOver/` stubs if created. |

---

## Launcher (Gryphline)

### 11. Launcher opens then immediately closes (QtWebEngine renderer crash) 🔧 Workaround
| | |
|---|---|
| **Symptom** | Gryphline launcher window appears for 1–2 seconds then vanishes |
| **Cause** | `QtWebEngineProcess.exe` (Chromium renderer) crashes with `0xe0000008` (OOM in shared memory) on GUI launch path. **Not ACE-related.** |
| **Workaround** | Launch via `wine` command instead of CrossOver GUI:<br>`CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Details** | [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md) — UNRESOLVED; no Wine syscall fails, Chromium decides internally |

### 12. Black margin around launcher window 🔧 Fixed
| | |
|---|---|
| **Symptom** | Launcher's rounded window sits inside a square black box |
| **Cause** | `winemac.drv` forced opaque layer background; `DwmEnableBlurBehindWindow` stubbed |
| **Resolution** | Fixed in `patches/x64/stage1-macos/0009–0010` (x64) and `patches/ARM/winemac-shim` (ARM). Included in FineWine Patcher 1.1.0+. |
| **Details** | [16-launcher-black-margin.md](project-information/16-launcher-black-margin.md) |

### 13. Launcher never shows window with D3DMetal, works with DXMT (CN Hypergryph launcher) 🔧 Fixed
| | |
|---|---|
| **Symptom** | CN launcher (`Hypergryph Launcher\Games.exe`) shows no window under D3DMetal |
| **Cause** | D3DMetal 4.0b3 framework mixed with CrossOver 3.0 DLLs → `d3d11.dll` crashes in `DllMain` holding loader lock |
| **Resolution** | FineWine Patcher shows **Repair D3DMetal** for affected copies. Automated Setup repairs automatically. Re-patch with GPTK DMG mounted or without GPTK step. |
| **Details** | [18-d3dmetal-glue-mismatch.md](project-information/18-d3dmetal-glue-mismatch.md) |

### 14. Direct `Endfield.exe` launch stops at black window
| | |
|---|---|
| **Symptom** | Running `scripts/launch-endfield.sh` or direct `wine Endfield.exe` shows black window |
| **Cause** | Direct launch bypasses launcher's working directory setup and session init. **Not supported.** |
| **Resolution** | Always start game **from Gryphline launcher** → **Launch with DirectX 11**. |

### 15. Two game instances running simultaneously
| | |
|---|---|
| **Symptom** | "The process cannot access the file…" in `Player.log`; game conflicts |
| **Cause** | Unsupported direct launch + launcher launch both running |
| **Resolution** | Quit both, start **one** via launcher. |

---

## In-Game Graphics

### 16. White/blank screen after game update (very common) 🔧 Fixed
| | |
|---|---|
| **Symptom** | Game shows white screen; log shows `Cannot load DXIL conversion library` |
| **Cause** | Game update reset renderer to **DirectX 12**, which fails under CrossOver 26.3 (`vkd3d` can't compile DXIL/SM6 shaders) |
| **Resolution** | **Run in DirectX 11**: Use launcher's **Launch with DirectX 11** dropdown, or add `-force-d3d11` launch flag. **Vulkan also works** via patched MoltenVK. |
| **⚠️ Don't** | Overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — breaks `unityplayer.dll` init (error 1114) |

### 17. DXMT: DLSS turns scene black (`NGX: missing evaluation parameter Color`)
| | |
|---|---|
| **Symptom** | Enabling DLSS in DXMT backend produces black screen with NGX error |
| **Cause** | CrossOver 26.3's bundled DXMT 0.80 cannot convert textures stored via `SetVoidPointer` to `ID3D11Resource*` for NGX evaluation |
| **Workaround** | Use **TAAU** or **AMD FSR3** with stock DXMT 0.80. DLSS works with DXMT build containing [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) fix. |
| **Details** | [technical.md#dlss-under-dxmt-stock-and-patched-builds](technical.md#dlss-under-dxmt-stock-and-patched-builds) |

### 18. DXMT turns white after resolution/V-Sync/focus change
| | |
|---|---|
| **Symptom** | Screen goes white after changing display settings or alt-tabbing |
| **Cause** | CrossOver 26.3's Wine 11.0 leaves old macOS client surface behind on swapchain recreation |
| **Fix** | Wine backport `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` keeps/reuses surface. Rebuild & reapply patched Wine. |
| **Workaround** | Use **Fullscreen Window** mode; avoid changing V-Sync. Restore V-Sync via registry if stuck:<br>`wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h1194426206 /t REG_DWORD /d 1 /f` |

### 19. Vulkan: Logged out on teleport to Snowy Forest (GPU hang)
| | |
|---|---|
| **Symptom** | Teleporting to Snowy Forest kills WindowServer → logged out |
| **