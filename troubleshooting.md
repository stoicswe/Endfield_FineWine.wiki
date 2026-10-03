# Troubleshooting — Endfield_FineWine

Common failures when running **Arknights: Endfield** through the patched CrossOver build, and what to do about them. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in [installation.md](installation.md).

---

## Setup & deployment

- **"CrossOver.app is version X, expected 26.3"** — the swap needs a matching Wine ABI. Install CrossOver 26.3.
- **"CrossOver_Endfield_Patch is damaged and can't be opened" (over and over) / binaries killed with exit 137** — the patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`, which re-seals it (it moves an old copy macOS won't let it delete to the Trash). If you edited files inside the patched app by hand, re-seal it: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. Details: [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).
- **ACE "driver error 13" comes back** — the patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app.
- **Start programs from the CrossOver window**, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find). Those stubs' signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged.
- **GRYPHLINK isn't listed in the bottle** (CrossOver shows only "Uninstall GRYPHLINK") — the launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line). Re-register them, then reopen the bottle's page: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install`.

## In-game graphics

- **White / blank screen (very common after a game update)** — the game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3 (DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`; Vulkan needs a newer MoltenVK, see below). **Fix: run the game in DirectX 11** — start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`. DX11 uses the mature D3DMetal/DXMT path and renders correctly. Do **not** try to fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**); those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism. Background: [graphics-performance.md](graphics-performance.md).
- **Vulkan mode: the screen goes black after you change FPS or V-Sync** — CrossOver's MoltenVK doesn't survive the game recreating its swapchain. The game keeps running but won't close normally; stop it with:
  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```python
  Then install MoltenVK 1.4.2 or the patched one ([graphics-performance.md](graphics-performance.md#experimental-the-vulkan-renderer)), or play in DirectX 11.
- **Vulkan mode: logged out with every app closed after teleporting to Snowy Forest** — a GPU hang that makes macOS kill WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)). The patched MoltenVK is meant to fix this; with stock MoltenVK, play that area in DirectX 11.
- **Vulkan mode: bushes/grass render as odd, stretched polygons (or blocky lines) after updating the patched MoltenVK** — the game's Vulkan pipeline cache is stale. `…/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` holds the MSL/pipelines MoltenVK compiled under the *previous* module build; once the modules change (or `MVK_CONFIG_USE_METAL_ARGUMENT_BUFFERS` changes), the game can reuse entries that no longer match and draw meshes with wrong shader/descriptor data. **Fix (manual):** quit the game, delete the cache, and let it rebuild:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
  The next launch is slower while pipelines recompile (same cold-cache behaviour as the shader warm-up). Only the Vulkan renderer is affected — DirectX 11 is not. This project deliberately does **not** delete the cache automatically.
- **Vulkan mode: a few pipelines fail to compile (`VkShaderModule … 'sampler' attribute parameter is out of bounds: must be between 0 and 15`)** — MoltenVK binds descriptors for **push-descriptor** sets individually (Metal argument buffers are disabled for them), so a shader using more than 16 combined image samplers exceeds Metal's 16-slot limit and its pipeline isn't created. These are usually unused material permutations; if a visible object is missing or black, this is the cause. (Upstream MoltenVK limitation; visible with `MVK_CONFIG_LOG_LEVEL=3` in a `diagnose-vulkan.sh` capture.)
- **`unityplayer.dll` "missing or corrupt" (error 1114)** — a DLL-init failure, usually from swapping graphics DLLs (see above) or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch via the Gryphline launcher.
- **High Resolution Mode** (the bottle's Advanced Settings) renders a white screen — leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).
- **Black screen on later launches** — reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2); the reporter's workaround was to delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…` — settings and login cache, e.g. via CrossOver → *Run Command* → `regedit`) and log in again. That resets the in-game settings.

## General

- **Two copies of the game running** — e.g. a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`); quit both and start one.
- **Freeze with sound still playing on a 16 GB Mac** — the memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md); force-quit, free memory, relaunch.
- **Something else?** Capture a failure log with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) and open an issue. How the capture loop was used to find the original failure: [10-milestone-1-results.md](10-milestone-1-results.md).

---

## Diagnostic steps & tools

### Capturing logs

CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise — so an exported `WINEDEBUG` never reaches Wine. Use one of these instead:

```bash

# Full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends the `--debugmsg` channels to that list; `--wait-children` keeps the wrapper attached until the game's children exit.

Useful channels for the common failures above:
- `+loaddll` — every module load (the single most useful channel for mod/DLL issues).
- `+seh` / `+unwind` — exception dispatch and collided-unwind loops (stage-1 protector fault).
- `+ntoskrnl` — kernel-export calls (ACE stage 2).
- `+process` — backend selection (`set_graphics_backend using d3dmetal as the graphics backend`).

### Verifying the patched app

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"

# If it reports damage, re-seal (see Setup & deployment above).

```bash

### Checking the bottle backend

```bash
B="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
grep -E 'CX_GRAPHICS_BACKEND|CX_ACTIVE_GRAPHICS_BACKEND|WINEMSYNC|DXMT_ENABLE_NVEXT|D3DM_ENABLE_METALFX' "$B/cxbottle.conf"
```bash

Expected for the recommended config: `CX_GRAPHICS_BACKEND = d3dmetal`, `WINEMSYNC = 1`.

### Checking swap pressure (16 GB Macs)

```bash
sysctl vm.swapusage
memory_pressure | tail -1
top -l 1 -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"   # per-thread CPU of the game
```bash

---

## System requirements troubleshooting

| Requirement | Problem if missing | Check / fix |
|---|---|---|
| **Apple Silicon (M-series)** | Intel Macs are unsupported; the build is x86_64 under Rosetta 2. | `uname -m` → must be `arm64`. |
| **macOS 15+ (Sequoia)** | Older macOS lacks AVX support under Rosetta 2 and the D3DMetal path the patches target. | `sw_vers`. |
| **Rosetta 2** | The patched Wine is x86_64 and won't run without translation. | `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver 26.3** | The swapped modules must match the build's Wine 11.0 ABI. | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString`. |
| **Xcode CLT / Homebrew** | Build scripts need `clang`, `bison`, `meson`, `mingw-w64`, `pkg-config`. | `xcode-select --install`; [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4. | `df -h`. |
| **Active cooling** | MacBook Air has no fans; sustained Rosetta translation thermally throttles into stutter/freeze. | Use a MacBook Pro / Mac Studio / Mac mini. |

---

## Configuration & environment issues

- **Renderer keeps resetting to Vulkan/DX12 after a game update** — the game's update overwrote the in-game graphics setting. Re-select **DirectX 11** (launcher dropdown → *Launch with DirectX 11*, or `-force-d3d11`).
- **DLSS toggle missing / grayed out** — D3DMetal presents the GPU as an NVIDIA adapter; if the backend isn't `d3dmetal`, the spoof isn't active. Check `cxbottle.conf` (above) and ensure the game is in DX11 mode.
- **MSync off** — `WINEMSYNC` must be `1` in `cxbottle.conf`; `create-bottle.sh` sets it. If you hand-edited the bottle, re-run `UPDATE=1 ./scripts/create-bottle.sh`.
- **`HideWineExports` / OS version** — these are *not* required for Endfield (dw-proton does not hide Wine exports, and the macOS failure is a protector exception loop, not an environment-detection abort). Don't chase them unless a future game update changes the failure mode.

---

## Integration & compatibility issues

- **Overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies** → `unityplayer.dll` fails to init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism. Restore the defaults from a stock `CrossOver.app`.
- **Installing GPTK4 on macOS 26** — GPTK4 is macOS 27-era software. On macOS 26, stay on the bundled D3DMetal 3.0. See [graphics-performance.md → Installing GPTK4](graphics-performance.md#installing-gptk4-optional).
- **CXPatcher / Procyon** patch *graphics only*; you still need this project's Wine-module swap for the anti-cheat. Apply both to the same CrossOver copy (e.g. run `swap-into-crossover.sh` on the CXPatcher/Procyon output).
- **Mod loaders (XXMI / EFMI)** — these are DX11-only and require a separate chain-load configuration (`[System] proxy_d3d11` in `d3dx.ini`). See [mod-injection/README.md](../mod-injection/README.md). This is research-stage; the base game path above is the supported one.

---

## Log analysis guidance

### Stage-1 protector fault (the `0x6CD268` loop)

Look for this signature in `cxlog.txt`:
```text
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow
```javascript
This is the VMProtect/TenProtect anti-tamper in `EndfieldBase.dll` not surviving Wine's exception dispatch. It is fixed by the `0F 1F` NOP-skip in `patches/stage1-macos/`. If you see it, the patched `ntdll.so` is not loaded — verify the swap and that you launched `CrossOver_Endfield_Patch.app`.

### ACE driver error 13

Look for:
```javascript
wine: Call from 00006FFFFFBFD887 to unimplemented function ntoskrnl.exe.<X>, aborting
```javascript
This is the stage-2 `ntoskrnl.exe` em-backports gap. If you see it, the patched `ntoskrnl.exe` is not loaded — verify the swap.

### Backend not applying (white screen / wined3d fallback)

Look for:
```text
warn:module:start_main_thread error loading cxcompatdb.so: Library not loaded: @rpath/libgnutls.30.dylib
err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications
```text
This means `ntdll.so` is missing the `@loader_path/../../../lib64` rpath. Re-run `swap-into-crossover.sh` (it adds the rpath and re-signs).

### DX12 / Vulkan white screen

```text
Cannot load DXIL conversion library
```html
The game is in DX12/Vulkan mode. Switch to DirectX 11.

---

## Escalation & support

1. **Search first** — read this file and the linked research docs; most failures are the renderer resetting to Vulkan/DX12 after an update, or a broken bundle seal.
2. **Capture a failure log** with [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) (it sets `CX_LOG` + `--wait-children` correctly — a plain `WINEDEBUG=… wine …` captures nothing because CrossOver's wrapper overwrites it).
3. **Open an issue** at <https://github.com/stoicswe/Endfield_FineWine/issues> with:
  - the `cxlog.txt` from the capture,
  - your Mac model, macOS version, CrossOver version,
  - whether you used the Patcher.app or the manual build,
  - the exact failure (white screen, error 1114, driver error 13, etc.).
4. **Community** — the `#endfield-finewine` channel on the project Discord (link in the repo README) for real-time help. This is a community project, not CodeWeavers/Gryphline/Hypergryph/Tencent/
