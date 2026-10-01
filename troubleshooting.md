# Endfield_FineWine — Troubleshooting Guide

> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon via patched CrossOver Wine  
> **Status:** ✅ Working (verified M4 Pro/24 GB, M3, base M4/16 GB; macOS 26.5–27.0, CrossOver 26.2–26.3)  
> **Last updated:** 2026-09-28

This guide covers the failures users actually hit, in order of likelihood. Before starting any diagnostic, read the [known-failure taxonomy](docs/10-milestone-1-results.md) — the game fails in **three distinct ways**, and the cure depends on which one you see.

---

## Quick Triage

| Symptom | Stage | First thing to try |
|---|---|---|
| App won't launch, "damaged" / exit 137 | Bundle seal | Re-run `swap-into-crossover.sh`; don't delete the old copy |
| White/blank screen after update | Renderer reset | **Launch with DirectX 11** (dropdown next to Start) |
| Black screen on later launches | Registry/game state | Delete `HKCU\Software\Gryphline\Endfield` via regedit |
| Driver error 13 / ACE abort | Anti-cheat | Verify you launched the *patched* app, not stock CrossOver |
| Freeze + sound on 16 GB | Memory pressure | Quit browsers/Discord; check `vm.swapusage` |
| Vulkan black after FPS/V-Sync change | MoltenVK swapchain | Kill wineserver; upgrade MoltenVK or use DX11 |

---

## 1. Installation & Setup Failures

### 1.1 "CrossOver.app is version X, expected 26.3"

**Cause:** The swapped Wine modules must match CrossOver's bundled Wine ABI.  
**Fix:** Install CrossOver **26.3** from codeweavers.com. Other versions will not load the patched `ntdll.so`/`kernel32.dll`/`ntoskrnl.exe`.

### 1.2 "CrossOver_Endfield_Patch is damaged and can't be opened" (repeated) / binaries killed with exit 137

**Cause:** The ad-hoc code-signature seal on the patched bundle is broken or missing. macOS kills every binary inside a sealed-but-invalid bundle.  
**Fix:**
1. Click **Cancel** (not *Move to Trash*) when the dialog appears.
2. Re-run `./scripts/swap-into-crossover.sh` — it re-seals the bundle.
3. If you edited files by hand: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`.

⚠️ **Provenance trap (2026-09):** If the copy was ever launched, macOS attaches `com.apple.provenance`. Stripping the seal then **SIGKILLs every binary** on next exec. The fix is to re-seal the *outer* bundle ad-hoc with `--preserve-metadata=entitlements`, not strip it. See [05-swapping-into-crossover.md → Verified recipe](docs/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### 1.3 GRYPHLINK not listed in the bottle (only "Uninstall GRYPHLINK")

**Cause:** Launcher shortcuts weren't registered with CrossOver's menus (happens when installing from CLI).  
**Fix:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle page.

### 1.4 Build fails — "bison version too old"

**Cause:** Homebrew's `bison` must be ≥ 3.0 and **ahead** of macOS system bison (2.3) on PATH.  
**Fix:**
```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison   # must NOT be /usr/bin/bison
```bash

### 1.5 Build fails — `cx-llvm` unavailable

**Cause:** `gcenx/wine/cx-llvm` Homebrew tap was removed (GabLeRoux issue #51).  
**Fix:** Build the bundled clang/LLVM from the CrossOver source tarball, or — recommended — use the **64-bit-only path** which needs no `win32on64` compiler at all (see [04](docs/04-building-crossover-wine.md)).

### 1.6 Wine source tarball 403 / 404

**Cause:** CodeWeavers' source page blocks automated fetchers; 27.0.0 source isn't published at the v26 URL pattern.  
**Fix:** Download via browser from <https://www.codeweavers.com/crossover/source>. Use CrossOver 26.3 source (matches your install).

---

## 2. Runtime & Anti-Cheat Failures

### 2.1 ACE "driver error 13" keeps coming back

**Cause:** Patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock CrossOver app.  
**Fix:**
- Verify you launched **`CrossOver_Endfield_Patch.app`**, not `/Applications/CrossOver.app`.
- Verify the three swapped modules exist at the expected paths (see [installation.md](docs/installation.md#3-deploy-into-crossover--manual)).
- Check `WINEDEBUG=+module` log for "error loading" on `ntdll.so`.

### 2.2 Game never reaches login — protector loop (c0000005 × 273 → stack overflow)

**Cause:** Rosetta 2 faults on VMProtect's multi-byte `0F 1F` NOPs; the protector's SEH handler collides. This is the **stage-1 fault** documented in [12-stage1-protector-fault.md](docs/12-stage1-protector-fault.md).  
**Fix:** The `0F 1F` NOP-skip patch in `patches/stage1-macos/` resolves this. Ensure you applied the full patch set and rebuilt. If you're on a custom build without the patch, apply it to `dlls/ntdll/unix/signal_x86_64.c` and rebuild.

### 2.3 Two copies of the game running

**Cause:** Direct `launch-endfield.sh` start plus launcher instance fighting over `Player.log`.  
**Fix:** Quit both; start one. Use the Gryphline launcher or the script, not both.

### 2.4 "unimplemented function msimg32.dll.AlphaBlend" abort

**Cause:** Documented in GE-Proton #433; co-occurring missing-function issue, not the primary ACE blocker.  
**Fix:** Apply the full dw-proton patch set ([02](docs/02-dwproton-ace-patches.md)). If it persists after the full port, report with `WINEDEBUG=+relay` capture.

---

## 3. Graphics Failures

### 3.1 White / blank screen (very common after a game update)

**Cause:** Game update reset renderer to Vulkan or DX12. Neither works well under CrossOver 26.3: DX12 → `vkd3d` can't compile DXIL/SM6 shaders (`Cannot load DXIL conversion library`); Vulkan needs newer MoltenVK.  
**Fix:** **Launch in DirectX 11** — use the launcher dropdown next to Start → "Launch with DirectX 11", or `launch-endfield.sh` which appends `-force-d3d11`. Do **not** overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (error 1114).

### 3.2 Vulkan mode: black screen after FPS/V-Sync change

**Cause:** CrossOver's MoltenVK doesn't survive swapchain recreation.  
**Fix:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
Then install MoltenVK 1.4.2+ or play in DX11.

### 3.3 Vulkan mode: logged out after teleporting to Snowy Forest

**Cause:** GPU hang → macOS kills WindowServer ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/22)).  
**Fix:** Use the patched MoltenVK from `patches/moltenvk`, or play that area in DX11.

### 3.4 Vulkan: bushes/grass render as stretched polygons after MoltenVK update

**Cause:** Stale pipeline cache (`vulkan_pso_cache.bin`) compiled under the previous module build.  
**Fix:** Delete the cache manually:
```bash
rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
Next launch recompiles pipelines (slower first load). Only Vulkan is affected.

### 3.5 Vulkan: pipeline compile failures (`sampler attribute parameter out of bounds`)

**Cause:** MoltenVK binds push-descriptor sets individually; shader uses >16 combined image samplers, exceeding Metal's 16-slot limit.  
**Fix:** Usually unused material permutations; if a visible object is missing/black, this is the cause. Visible with `MVK_CONFIG_LOG_LEVEL=3`. Upstream MoltenVK limitation.

### 3.6 `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.  
**Fix:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher, not directly.

### 3.7 High Resolution Mode renders white screen

**Cause:** Known issue ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).  
**Fix:** Leave High Resolution Mode **off**.

### 3.8 Black screen on later launches

**Cause:** Corrupted registry/game state.  
**Fix:** Delete game registry data via CrossOver → Run Command → `regedit`: remove `HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`, then log in again (resets in-game settings).

---

## 4. Performance & Stability

### 4.1 Low FPS / CPU maxed

**Expected:** Rosetta 2 JIT overhead + Unity IL2CPP single-threaded render thread pegs one core at ~100%. Gameplay is **CPU + RAM bound, not GPU**.  
**Mitigation:**
- Close browsers, Discord, Creative Cloud, AI assistants.
- Use `-force-d3d11` (DX11 path).
- Set in-game resolution to 1080p or use 70–80% render scale.
- Enable MSync in bottle settings.

### 4.2 Thermal throttling / ~90 °C

**Expected on actively cooled Macs.** Apple Silicon operates to 100–105 °C before hard throttling.  
**⚠️ MacBook Air is OFF-LIMITS** — no active cooling → severe thermal throttle, stutter, freeze. Use a MacBook Pro / Mac Studio / Mac mini.

### 4.3 Freeze with sound still playing (16 GB Macs)

**Cause:** Memory-pressure freeze — swap climbs past 6 GB, free memory near zero, Unity main thread spins waiting for assets that never arrive.  
**Fix:** Force-quit, free memory, relaunch. Early warning: swap > 6 GB + free memory < 5%.  
See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) for measured sessions and safe settings.

### 4.4 Swap pressure

**Cause:** Unified memory — GPU VRAM (5–6 GB) competes with OS + game for the same pool.  
**Check:** `sysctl vm.swapusage`, `memory_pressure`.  
**Fix:** Quit background apps; lower texture quality first (main memory lever); reduce resolution (GPU work, GPU has headroom).

---

## 5. Configuration & Environment Issues

### 5.1 Graphics backend not applying

**Cause:** `CX_GRAPHICS_BACKEND` is applied per-process by `cxcompatdb.so`, which `ntdll.so` must dlopen successfully. If `ntdll.so` lacks the `@loader_path/../../../lib64` rpath, `cxcompatdb.so` silently fails (no `libgnutls.30.dylib`) and d3d11 falls through to wined3d → error `80004005`.  
**Fix:** Ensure `install_name_tool -add_rpath "@loader_path/../../../lib64"` was applied to `ntdll.so` (automated in `swap-into-crossover.sh`). Verify with `otool -L` on the swapped `ntdll.so`.

### 5.2 Setting D3DMetal backend doesn't fix DX12 white screen

**Cause:** The game's own renderer choice overrides the bottle backend. Setting `CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal` does **not** reroute the game's DX12 off `vkd3d`.  
**Fix:** Set the game's renderer to **DirectX 11** in launcher/in-game settings. The backend setting helps DX11 go to D3DMetal, but won't save you from DX12.

### 5.3 Direct `Endfield.exe` launch ignores DX11 setting

**Cause:** The launcher passes `-force-d3d11` at spawn; direct launch doesn't.  
**Fix:** Use `launch-endfield.sh` (appends `-force-d3d11`, override with `GFXARGS`), or pass `-force-d3d11` yourself.

### 5.4 Start menu stubs show "damaged"

**Cause:** Per-program app stubs in `~/Applications/CrossOver/` have broken signatures (`codesign`: "code has no resources but signature indicates they must be present").  
**Fix:** Start programs from the CrossOver window, not the stubs/Spotlight/Launchpad.

### 5.5 Bottle settings not persisting

**Cause:** `create-bottle.sh` writes `cxbottle.conf` keys; manual GUI changes may conflict.  
**Fix:** `UPDATE=1 ./scripts/create-bottle.sh` re-applies settings to an existing bottle. Keys: `CX_GRAPHICS_BACKEND`, `D3DM_ENABLE_METALFX`, `DXMT_ENABLE_NVEXT`, `WINEMSYNC`.

---

## 6. Diagnostic Steps & Tools

### 6.1 Capture a failure log

```bash

# Full log (baked into the script):

./scripts/01-capture-failure.sh

# Lightweight (Wine errors only):

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy):

DEBUG=1 ./scripts/launch-endfield.sh
```text
If calling `bin/wine` directly, use `--debugmsg` (e.g. `--debugmsg err+all`), **not** `WINEDEBUG` — CrossOver's wrapper overwrites that variable.

### 6.2 Check the failure signature

Look for one of three patterns in the log:
1. **Protector loop:** `c0000005` × 273 → `collided unwind` → `stack overflow
