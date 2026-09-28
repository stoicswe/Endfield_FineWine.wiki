# Endfield_FineWine — Troubleshooting Guide

> **Project:** Endfield_FineWine — Arknights: Endfield on Apple Silicon via patched CrossOver Wine  
> **Scope:** Common failures, diagnostics, log analysis, escalation path  
> **Related docs:** [installation.md](installation.md) · [graphics-performance.md](graphics-performance.md) · [13-working-solution.md](13-working-solution.md) · [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

## 1. Quick-Reference: Error → Fix

| Symptom | Likely cause | Fix |
|---|---|---|
| "CrossOver_Endfield_Patch is damaged" / exit 137 | Broken ad-hoc signature | Re-run `swap-into-crossover.sh`; never click *Move to Trash* |
| ACE "driver error 13" | Wrong app launched / modules not swapped | Launch via `CrossOver_Endfield_Patch.app`, not stock CrossOver |
| White/blank screen after update | Renderer reset to Vulkan/DX12 | Use **Launch with DirectX 11** or `-force-d3d11` |
| Vulkan black screen after FPS/V-Sync change | MoltenVK swapchain bug | Kill wineserver; upgrade MoltenVK or play in DX11 |
| GPU hang → logout on Snowy Forest | MoltenVK crash (stock) | Use patched MoltenVK or DX11 |
| `unityplayer.dll` error 1114 | DLL-init failure / wrong working dir | Restore stock d3d11/d3d12/dxgi.dll; launch via launcher |
| High Resolution Mode white screen | Known renderer bug | Leave High Resolution Mode **off** |
| Black screen on later launches | Registry/game cache corruption | Delete `HKCU\Software\Gryphline\Endfield` + `sdk_data` |
| Two copies running, file lock | Launcher + direct launch conflict | Quit both; start one |
| Freeze with sound on 16 GB | Memory pressure | Force-quit, free RAM, relaunch |
| "CrossOver.app is version X, expected 26.3" | ABI mismatch | Install CrossOver 26.3 |
| GRYPHLINK not in bottle menu | Shortcuts not registered | `cxmenu --bottle "Arknights Endfield" --install` |
| Build fails on bison | System bison 2.3 too old | `brew install bison`, put it first on PATH |
| `cx-llvm` unavailable | Homebrew tap removed it | Build bundled clang from CrossOver tarball |

---

## 2. Installation & Setup Failures

### 2.1 CrossOver version mismatch

**Message:** *"CrossOver.app is version X, expected 26.3"*  
The swapped Wine modules must match the build's Wine 11.0 ABI.

**Fix:** Install CrossOver **26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). Verify:
```bash
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

### 2.2 Build: bison too old

**Symptom:** `configure` dies with *"Your bison version is too old"* — often after hours of compilation.  
**Fix:**
```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison   # must NOT be /usr/bin/bison
```bash

### 2.3 Build: `cx-llvm` unavailable

**Symptom:** `brew install gcenx/wine/cx-llvm` fails.  
**Fix:** Compile the bundled `clang/llvm` + `clang/clang` from the CrossOver 26.3 source tarball (~142 MB at `media.codeweavers.com/pub/crossover/source/`), or use the 64-bit-only path that sidesteps `win32on64` entirely ([04](04-building-crossover-wine.md)).

### 2.4 Bundle "damaged" loop

**Symptom:** *"CrossOver_Endfield_Patch is damaged and can't be opened"* on every launch; binaries killed with exit 137.  
**Cause:** The ad-hoc signature seal is broken (provenance xattr from first failed launch).  
**Fix:**
1. Click **Cancel** (not *Move to Trash*).
2. Re-run `./scripts/swap-into-crossover.sh` (it rebuilds from a fresh copy).
3. If you edited files by hand, re-seal:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements \
     /Applications/CrossOver_Endfield_Patch.app
```bash

> ⚠️ **Never strip the seal and launch** — a broken seal causes macOS to SIGKILL every binary in the bundle.

### 2.5 GRYPHLINK missing from bottle

**Symptom:** CrossOver shows only "Uninstall GRYPHLINK."  
**Cause:** Launcher shortcuts weren't registered (common when installing from CLI).  
**Fix:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

### 2.6 Stock CrossOver binaries in PATH

**Symptom:** Game launches but ACE still fails.  
**Cause:** Spotlight/LaunchPad/`~/Applications/CrossOver/` stubs point to the **unpatched** CrossOver.  
**Fix:** Always launch via `/Applications/CrossOver_Endfield_Patch.app`. Delete per-program stubs in `~/Applications/CrossOver/`.

---

## 3. Runtime Failures

### 3.1 ACE "driver error 13"

**Symptom:** Game exits with ACE driver error after launcher.  
**Checks:**
- You launched the **patched** app (`CrossOver_Endfield_Patch`), not stock CrossOver.
- The three modules are swapped: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`.
- No manual overwrite of `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (causes error 1114).

### 3.2 White / blank screen (very common after game update)

**Cause:** Game update reset renderer to Vulkan or DX12. Neither works under CrossOver 26.3 stock.  
**Fix:** Launch in **DirectX 11**:
- Gryphline launcher → dropdown next to Start → **"Launch with DirectX 11"**, or
- `launch-endfield.sh` (appends `-force-d3d11`), or
- `wine --bottle "Arknights Endfield" ... Endfield.exe -force-d3d11`

> ⚠️ Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (error 1114). Those DLLs are only loaded through CrossOver's own backend mechanism.

### 3.3 Vulkan black screen after FPS/V-Sync change

**Cause:** CrossOver's MoltenVK doesn't survive swapchain recreation.  
**Immediate recovery:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
  CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash
**Permanent:** Install MoltenVK 1.4.2+ or the repo's patched MoltenVK, or switch to DX11.

### 3.4 GPU hang on Snowy Forest → logout

**Cause:** Stock MoltenVK GPU hang kills WindowServer ([#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)).  
**Fix:** Patched MoltenVK or play that area in DX11.

### 3.5 `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** DLL-init failure, usually from swapped graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.  
**Fix:** Restore stock `d3d11/d3d12/dxgi.dll` from a fresh CrossOver 26.3; always launch via Gryphline launcher.

### 3.6 High Resolution Mode white screen

**Fix:** Leave High Resolution Mode **off** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### 3.7 Black screen on later launches

**Fix:** Delete game registry data via CrossOver → *Run Command* → `regedit`:
- `HKCU\Software\Gryphline\Endfield`
- `HKCU\Software\Gryphline\sdk_data\...`  
Then log in again (resets in-game settings).

### 3.8 Two copies running / file lock

**Symptom:** *"The process cannot access the file…"* in `Player.log`.  
**Fix:** Quit both the direct launch and the launcher instance; start one.

### 3.9 Freeze with sound still playing (16 GB Macs)

**Cause:** Memory-pressure freeze ([14](14-performance-on-16gb-macs.md)).  
**Fix:** Force-quit Endfield, free memory (close browsers/Discord/Creative Cloud), relaunch. Early warning: swap > 6 GB with free memory near zero.

---

## 4. Performance & Thermal

### 4.1 Expected behaviour

- CPU **maxed** (Rosetta 2 JIT + Unity IL2CPP main thread).
- Chip reaches **~90 °C** under sustained play — normal, throttles at 100–105 °C.
- Performance is **CPU + RAM bound**, not GPU.

### 4.2 MacBook Air — OFF LIMITS

No active cooling → severe thermal throttling, stuttering, freezes. Use a MacBook Pro / Mac Studio / Mac mini.

### 4.3 16 GB Mac tips

- Quit all background apps before launching.
- Use **Low / Very Low** presets, texture quality **Medium**.
- DLSS → DLAA (sharper) or Quality (more frames).
- Try Vulkan with stock MoltenVK 1.4.2 (uses ~half GPU memory, smoother pacing).
- macOS Display → **Default** size (1512×982) reduces pixel count ~30% vs "More Space."
- Keep **High Resolution Mode OFF**.

### 4.4 Monitoring commands

```bash
sysctl vm.swapusage                              # swap usage
memory_pressure | tail -1                        # free memory %
top -l 1 -o mem -n 10 -stats command,mem         # top consumers
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)" # per-thread CPU
```bash

---

## 5. Configuration & Environment

### 5.1 Graphics backend selection

CrossOver → bottle → Advanced Settings → Graphics:
- **D3DMetal** (recommended) — DX11/12 → Metal directly.
- **DXMT** — good for DX11, supports MetalFX DLSS toggle.
- **DXVK** — fallback (extra hop, no DLSS).

Also enable **DLSS (MetalFX)** and **MSync**.  
Keys written to `cxbottle.conf`: `CX_GRAPHICS_BACKEND`, `D3DM_ENABLE_METALFX`, `DXMT_ENABLE_NVEXT`, `WINEMSYNC`.

### 5.2 GPTK4 (optional upgrade)

- Requires **macOS 27** (beta). On macOS 26, stay on bundled D3DMetal 3.0.
- Download "Evaluation environment for Windows games 4.x" from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
- Apply to the **patched** copy:
  ```bash
  GPTK_DIR="/Volumes/<GPTK>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash
  or manually replace `lib64/apple_gptk/external/{D3DMetal.framework,libd3dshared.dylib}` and re-seal.
- Keep `-old` backups; revert with `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`.

### 5.3 Wine environment spoofs (no rebuild)

```bash

# Windows version

winecfg → Windows 10 / Windows 11

# Hide Wine exports

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y

# or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y
```text

### 5.4 Rosetta 2

Required: `softwareupdate --install-rosetta --agree-to-license`.  
The patched Wine is x86_64 and runs under Rosetta 2 on Apple Silicon.

---

## 6. Debugging Procedures

### 6.1 Capture a failure log

```bash

# Full log (baked into the repo):

./scripts/01-capture-failure.sh

# Lightweight (Wine errors only):

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log:

DEBUG=1 ./scripts/launch-endfield.sh
```bash

If calling `bin/wine` directly, use `--debugmsg` (not `WINEDEBUG` — CrossOver's wrapper overwrites it):
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg "+seh,+virtual,+process,+module,+loaddll" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe"
```javascript

### 6.2 Log analysis guide

Key signatures to grep for:

| Pattern | Meaning |
|---|---|
| `unimplemented function ntoskrnl.exe.<name>` | Missing kernel export (stage 2) |
| `unimplemented function msimg32.dll.AlphaBlend` | Known GE-Proton abort (#433) |
| `c0000005` + `rip=00000000006CD268` | Protector execute-fault (stage 1) |
| `collided unwind` + `stack overflow` | Protector SEH loop |
| `error loading cxcompatdb.so` + `libgnutls` |
