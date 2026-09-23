# Endfield_FineWine — Troubleshooting Guide

This guide covers common failures when running **Arknights: Endfield** through the patched CrossOver Wine build, diagnostic procedures, and escalation paths. For deeper engineering context, see the [research documentation](references.md).

## Quick Diagnostic Checklist

Before deep-diving, verify these fundamentals:

| Check | Command/Action | Expected |
|---|---|---|
| CrossOver version | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString` | **26.2.x** |
| Wine architecture | `file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver` | **Mach-O x86_64** |
| macOS version | `sw_vers` | **15 (Sequoia) or newer** |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` | Installed |
| Patch app signature | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | "verified" |

---

## 1. Setup & Deployment Failures

### 1.1 "CrossOver.app is version X, expected 26.2"

**Cause:** The swap script requires CrossOver 26.2 specifically — the patched modules must match the build's Wine 11.0 ABI.

**Solution:**
1. Install CrossOver **26.2** from [codeweavers.com](https://www.codeweavers.com/crossover)
2. Re-run `./scripts/swap-into-crossover.sh`

> ⚠️ CrossOver 27+ drops `win32on64` and 32-bit bottles — the current patch set targets 26.2.

### 1.2 "CrossOver_Endfield_Patch is damaged and can't be opened" (repeated) / binaries killed with exit 137

**Cause:** The patched bundle's signature seal is missing or broken. macOS kills every binary inside a damaged-signed app.

**Solution:**
1. Click **Cancel** (not *Move to Trash*)
2. Re-run the swap script: `./scripts/swap-into-crossover.sh`
3. If you edited files inside the patched app by hand, re-seal manually:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

**Prevention:** Never launch the app before `codesign --verify` passes. Never overwrite files inside the bundle — use `mv`+`cp` and re-seal.

See: [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

### 1.3 ACE "driver error 13" returns

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock CrossOver instead of the patched app.

**Diagnostic:**
```bash

# Verify you're running the patched app

ps aux | grep CrossOver_Endfield_Patch

# Check the swapped modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
```text

**Solution:**
- Ensure you launched **`CrossOver_Endfield_Patch.app`**, not stock `CrossOver.app`
- Verify the swap paths: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe` must be in `lib/wine/x86_64-unix/` and `lib/wine/x86_64-windows/`
- Re-run `./scripts/swap-into-crossover.sh` if unsure

### 1.4 Start programs from CrossOver window fail / "code has no resources but signature indicates they must be present"

**Cause:** You're using per-program app stubs CrossOver creates in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find). Those stubs' signatures don't verify.

**Solution:** Always start programs from the **CrossOver window** (the patched app), not from the stubs.

### 1.5 GRYPHLINK isn't listed in the bottle (only "Uninstall GRYPHLINK")

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (happens after installing the launcher from the command line).

**Solution:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page.

---

## 2. In-Game Graphics Failures

### 2.1 White / blank screen (very common after a game update)

**Cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**. Under CrossOver 26.2:
- DX12 → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- Native Vulkan → MoltenVK also fails

**Solution: Force DirectX 11**
- In the Gryphline launcher: dropdown next to **Start** → **"Launch with DirectX 11"**
- Or launch Unity with `-force-d3d11`

DX11 uses the mature D3DMetal/DXMT path and renders correctly.

> ⚠️ **Do NOT** fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

### 2.2 `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** DLL-init failure, usually from:
- Swapping graphics DLLs incorrectly (see above)
- Launching `Endfield.exe` directly without the launcher's working directory

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`
2. Launch via the Gryphline launcher (not directly)

### 2.3 High Resolution Mode renders white screen

**Cause:** Known issue with the bottle's Advanced Settings.

**Solution:** Leave High Resolution Mode **off** ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)).

### 2.4 Black screen on later launches

**Cause:** Registry corruption in game settings/login cache.

**Solution:** Delete the game's registry data and log in again:
- `HKCU\Software\Gryphline\Endfield`
- `HKCU\Software\Gryphline\sdk_data\…`

Use CrossOver → **Run Command** → `regedit` to delete these keys. This resets in-game settings.

---

## 3. Runtime & Performance Problems

### 3.1 Two copies of the game running

**Symptoms:** "The process cannot access the file…" in `Player.log`.

**Cause:** A direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files.

**Solution:** Quit both and start one.

### 3.2 Freeze with sound still playing on a 16 GB Mac

**Cause:** Memory-pressure freeze. Unified memory means the game's 5–6 GB of GPU allocations compete with everything else.

**Symptoms during freeze:**
- One game thread at ~99–100% CPU for 5+ minutes
- GPU memory collapses from ~5 GB to ~0.4 GB
- No GPU hang in system log
- Disk paging calms to a few MB/s (stall persists after swapping)

**Solution:**
1. Force-quit `Endfield.exe` (progress is saved server-side)
2. Free memory (close browsers, chat, Creative Cloud, AI assistants)
3. Relaunch

**Prevention:**
- Quit other apps before playing
- Use **Texture Quality: Medium or Low**
- Keep **High Resolution Mode off**
- Monitor swap: `sysctl vm.swapusage`
- Monitor free memory: `memory_pressure | tail -1`

See full measurements: [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

### 3.3 Stuttering / low frame rate

**Likely causes:**
- **Unity main thread under Rosetta** (~100% of one core) — the GPU sits at 55–65% busy
- Settings that add draw calls or memory: Shadows, Scene Details, Vegetation Density
- Resolution/AA is GPU work — GPU has headroom, so DLSS/MetalFX helps

**Tuning:**
- **Texture Quality** is the main memory lever — Low/Medium on 16 GB
- **DLSS → DLAA** for sharpness, or Quality for frames
- **Chromatic Aberration** off (free sharpness), slight **Sharpening** (0.3–0.5)
- **Frame cap:** 120 if it holds, 60 for steadier pacing
- **Resolution:** macOS Default size (1512×982 on 14") is ~30% fewer pixels than "More Space"

---

## 4. Build & Installation Issues

### 4.1 `bison` version too old

**Symptoms:** Configure dies with "Your bison version is too old" — often after a multi-hour build.

**Cause:** Homebrew's `bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on PATH.

**Solution:**
```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison  # must NOT be /usr/bin/bison
```bash

### 4.2 `cx-llvm` unavailable

**Symptoms:** `brew install gcenx/wine/cx-llvm` fails.

**Cause:** `gcenx/wine` tap now provides only casks, no `cx-llvm` formula (GabLeRoux issue #51).

**Solution:** Build the bundled clang/LLVM from the CrossOver source tarball, or use the **64-bit-only path** (no `win32on64` needed — Endfield is 64-bit only). See [04-building-crossover-wine.md](04-building-crossover-wine.md).

### 4.3 Build fails with `distversion.h` missing

**Solution:** Create it by hand (exact macro body not captured — check the gist comments). `[confidence: medium]`

### 4.4 `win32on64` compiler requirement

**Note:** You almost certainly don't need `win32on64` at all. Arknights: Endfield is **64-bit only** — `Endfield.exe` loads at `0x140000000`. A 64-bit-only Wine builds with the standard toolchain (Apple/Homebrew clang + `mingw-w64`), no custom compiler.

---

## 5. Configuration & Environment Issues

### 5.1 Rosetta 2 detection surface

**Issue:** ACE could detect Rosetta 2 via:
- CPUID brand string contains `VirtualApple` (CPUID leaves `0x80000002`–`0x80000004`)
- AVX-512 unsupported (SIGILL on probing)

**Status:** These are real tells but **not** why the game fails to launch today. The actual blocker is the protector exception loop.

### 5.2 Wine fingerprints & OS spoofing

**Cheap spoofs to try (no rebuild):**
```bash

# 1. Set Windows version

winecfg  # → Windows Version → Windows 10 or 11

# 2. Hide Wine exports

wine reg add "HKCU\Software\Wine" /v HideWineExports /d Y

# or per-app:

wine reg add "HKCU\Software\Wine\AppDefaults\Endfield.exe" /v HideWineExports /d Y
```sql

**Note:** dw-proton itself does **not** hide Wine exports for Endfield — on Linux, ACE tolerates the telltale exports. So export-hiding is **not proven necessary**; it's a cheap thing to try, not a known requirement.

### 5.3 Graphics backend selection

CrossOver 26's Advanced Settings expose five per-bottle backends:
- **D3DMetal** (recommended) — DirectX 11/12 → Metal
- **DXMT** — good for DirectX 11 titles
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback)
- **Wine (wined3d)** — software fallback

**Keys in `cxbottle.conf`:**
| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = Auto |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

> ⚠️ Setting the CrossOver backend to D3DMetal does **NOT** reroute the game's DX12 off `vkd3d`. The game itself must run in DirectX 11 mode.

### 5.4 GPTK4 integration

**Issue:** CrossOver 26 bundles D3DMetal 3.0, not GPTK4. GPTK4 (June 2026) postdates CrossOver 26.

**Solution:** Manually integrate GPTK4:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or use [Procyon](https://github.com/italomandara/Procyon) (successor to CXPatcher) for the graphics layer.

**Caveat:** GPTK4 wants macOS 27 (beta) + Metal 4. On macOS 26, stay on bundled D3DMetal 3.0.

---

## 6. Debugging Procedures

### 6.1 Capture failure logs

**Critical:** CrossOver's `bin/wine` is a Perl wrapper that sets `WINEDEBUG` for the real `wineloader` itself — to `-all` unless `CX_LOG` or `--debugmsg` says otherwise. A plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing.

**Working methods:**

```bash

# Full log: the wrapper's own log + CrossOver's default channels + yours

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXR/bin/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight: only the channels you ask for, on stderr

"$CXR/bin/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

**Use the capture script:**
```bash
./scripts/01-capture-failure.sh
```bash

**Debug logging levels:**
- `DEBUG=light ./scripts/launch-endfield.sh` — Wine errors only (cheap enough to leave
