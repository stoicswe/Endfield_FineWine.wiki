# Endfield_FineWine Troubleshooting Documentation

## Project Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables Arknights: Endfield to run on Apple Silicon macOS. This documentation compiles common failures, diagnostic procedures, and solutions for the patched CrossOver build.

> ⚠️ **Important:** This project modifies CrossOver's Wine to accommodate Arknights: Endfield's anti-cheat and graphics requirements. While the patches allow the anti-cheat to operate on macOS, usage carries risks associated with running unsupported configurations. Own a licensed copy of the game; this is compatibility work analogous to Valve's Proton on Linux.

---

## Common Error Messages and Solutions

### Setup & Deployment Errors

| Error | Cause | Solution |
|-------|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Swap script requires matching Wine ABI | Install CrossOver 26.3 specifically. The patched modules must match the build's Wine 11.0 ABI. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened" (repeated) / binaries killed with exit 137** | Patched bundle's signature seal is missing or broken | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13" comes back** | Patched `ntdll.so`/`ntoskrnl.exe` aren't loading | Verify the swap paths and that you launched the *patched* app, not stock CrossOver. |
| **Clicking a bottle's program opens the *stock* CrossOver** | CrossOver stamps launchers with the creating app's bundle identifier | Quit both apps, delete stubs under `~/Applications/CrossOver/...`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup...** does this). |
| **A Windows program in the *patched* CrossOver returns `11`** with only two `msync:` lines in error dialog | Those two lines are normal wineserver startup output | Run the program through the patched app's wine from Terminal to see the real error. Status `11` is what macOS reports for a process killed by `SIGSEGV`, so this is a Wine-side crash. Include macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in a report. |
| **The Gryphline launcher opens and then immediately closes** | Launcher's Chromium/QtWebEngine renderer crashes on GUI path | Start it through the direct `wine --cx-app` path instead: `"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Game stopped launching after a late-2026 update — log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`** | Game replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry` | **Fixed** by the `ace-core/0001–0014` patches; the game now launches and is playable. See [14-ace-core-regression.md](project-information/14-ace-core-regression.md) and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43). |
| **The game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`** | Harmless for gameplay — `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host | The user-mode ACE process is separate and stays connected, so the game plays normally. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md). |
| **The launcher opens inconsistently, then crashes and leaves `winedevice`/`.exe` processes behind** | On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal | Force-quit the leftover Wine processes, then re-apply the bottle with MSync disabled and retry: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |
| **Start programs from the CrossOver window, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`** | Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged | Always launch from the CrossOver app's bottle page or use direct `wine` commands. |
| **GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")** | The launcher's shortcuts weren't registered with CrossOver's menus | Re-register them, then reopen the bottle's page: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |

### In-Graphics Errors

| Error | Cause | Solution |
|-------|-------|----------|
| **DXMT: enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`** | CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers | Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. |
| **White / blank screen (very common after a game update)** | The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`) | **Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to Start button), or launch `Endfield.exe` with `-force-d3d11`. |
| **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest** | GPU hang that makes macOS kill WindowServer | The patched MoltenVK bundled by the Patcher fixes this. With an older/stock MoltenVK, play that area in DirectX 11. |
| **Vulkan mode: bushes/grass render as odd, stretched polygons after updating the patched MoltenVK** | The game's Vulkan pipeline cache is stale | Delete the cache manually and let it rebuild: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` |
| **Vulkan mode: a few pipelines fail to compile (`VkShaderModule ... 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)** | MoltenVK binds descriptors for push-descriptor sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit | These are usually unused material permutations. If a visible object is missing or black, this is the cause. Upstream MoltenVK limitation. |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher. |
| **High Resolution Mode (the bottle's Advanced Settings) renders a white screen** | White screen issue — leave it off | Leave High Resolution Mode off (reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). |
| **Black screen on later launches** | Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); reporter's workaround was to delete the game's registry data | Delete `HKCU\\Software\\Gryphline\\Endfield` and `…\\Gryphline\\sdk_data\\...` (settings and login cache) via CrossOver → *Run Command* → `regedit`, then log in again. |
| **Game runs, but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` and both ACE-CORE services report `STOPPED`, exit code `1067`** | Harmless for gameplay — `65636154` decodes to `"Tace"`; ACE-CORE arms its process/thread/image callbacks and a background watchdog waits 1 s for the event, then bug-checks `ExitProcess()`-ing its `winedevice` host | The user-mode ACE process is separate and stays connected, so the game plays normally. See [14-ace-core-regression.md §13.9](project-information/14-ace-core-regression.md). |

### General Issues

| Error | Cause | Solution |
|-------|-------|----------|
| **Two copies of the game running** — e.g. a direct `launch-endfield.sh` start plus one from the launcher | They fight over the same files ("The process cannot access the file…" in `Player.log`) | Quit both and start one. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Force-quit, free memory, relaunch. |
| **Something else?** | | Capture a failure log with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh) and open an issue. |

---

## Diagnostic Steps and Tools

### Capturing Failure Logs

#### Using `scripts/01-capture-failure.sh`

```bash

# Full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

**With `CX_LOG` set**, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list; `--wait-children` keeps the wrapper attached until the game's children exit.

#### Working Methods

- **Full log**: Use `CX_LOG` set with `--debugmsg "+process"` or similar — this captures CrossOver's default channels plus your requested channels.
- **Lightweight**: Only the channels you ask for, on stderr via `> wine.log 2>&1`.

#### macOS System Tracing

```bash

# Watch processes related to Wine/Endfield

log stream --predicate 'process CONTAINS "wine" OR process CONTAINS "Endfield" OR process CONTAINS "ACE"' --info

# File system tracing (definitive for §12.4)

sudo fs_usage -f filesys

# Network tracing

sudo fs_usage -f network
```bash

> **Note:** `WINEDEBUG=+file`, `+wininet`, `+ws2_32`, `+relay` produce **no output** in this build — only `ntoskrnl/seh/module/process/loaddll` emit. Use OS-level tracers instead.

### Key Log Channels

| Channel | What it Captures |
|---------|------------------|
| `+process` | Process creation/termination |
| `+module` | Module loads/unloads |
| `+loaddll` | DLL loading details (single most useful channel for this work) |
| `+seh` | Structured exception handling |
| `+ntoskrnl` | ntoskrnl.exe function calls |
| `+unwind` | Exception unwinding |
| `+threadname` | Thread naming |
| `+timestamp` | Timestamps for all events |
| `+pid` | Process IDs |

### Debugging with `WINEDEBUG`

CrossOver's `bin/wine` is a **Perl wrapper** that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. An exported `WINEDEBUG` never reaches Wine. That's why a plain `WINEDEBUG=… wine … > log 2>&1` captured almost nothing.

**Working approach:**
```bash
"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1
```bash

With `CX_LOG` set, CrossOver always enables its default channels and appends your requested channels.

---

## Installation and Setup Issues

### Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores
