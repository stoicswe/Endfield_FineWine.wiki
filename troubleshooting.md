# Endfield_FineWine Troubleshooting Documentation

## Table of Contents

1. [Installation & Setup Issues](#installation--setup-issues)
2. [Common Error Messages & Solutions](#common-error-messages--solutions)
3. [Runtime & Performance Problems](#runtime--performance-problems)
4. [Configuration & Environment Issues](#configuration--environment-issues)
5. [Debugging Procedures & Log Analysis](#debugging-procedures--log-analysis)
6. [System Requirements Troubleshooting](#system-requirements-troubleshooting)
7. [Integration & Compatibility Issues](#integration--compatibility-issues)
8. [ARM-specific Troubleshooting](#arm-specific-troubleshooting)
9. [Graphics Backend Issues](#graphics-backend-issues)
10. [Anti-Cheat & Launch Issues](#anti-cheat--launch-issues)
11. [Escalation & Support](#escalation--support)

---

## Installation & Setup Issues

### CrossOver Version Mismatch

**Problem:** "CrossOver.app is version X, expected 26.3" or swap fails due to Wine ABI mismatch.

**Solution:**
- Install **CrossOver 26.3** specifically (the swapped modules must match the build's Wine 11.0 ABI)
- Verify version: `/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version`
- If using a newer CrossOver, rebuild the patched Wine from source using `./scripts/build-wine.sh all`

### Damaged Patched App Bundle

**Problem:** "CrossOver_Endfield_Patch is damaged and can't be opened" or binaries killed with exit 137.

**Solution:**
- Click **Cancel** (not *Move to Trash*)
- Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle
- If you edited files inside the patched app by hand, re-seal it:
```text
  codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```text
- Remove quarantine: `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`

### Bottle/Launcher Created in Stock CrossOver

**Problem:** Clicking a bottle's program opens the *stock* CrossOver instead of the patched version.

**Solution:**
- Delete stock app launchers from `~/Applications/CrossOver/...`
- Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**
- The Patcher's **Automated Setup…** handles this automatically
- Use `CFBundleIdentifier` change to `com.codeweavers.CrossOvEF` to isolate the patched environment

### GPTK4/D3DMetal Installation Issues

**Problem:** GPTK4 not installed or D3DMetal 4.0b3+ without matching DLLs.

**Solution:**
- Mount Apple's "Evaluation environment for Windows games …" DMG
- Use Patcher app's optional **GPTK4 / D3DMetal** step or run:
```html
  GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```html
- For 4.0b3+, ensure matching DLLs are installed from the DMG's `redist/lib/wine/`
- Keep `/old` backups and be ready to revert with `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh`

---

## Common Error Messages & Solutions

### White/Blank Screen After Game Update

**Problem:** Game stopped launching after a late-2026 update — white/blank screen.

**Solution:**
- **Reset renderer to DirectX 11:** Use launcher's **Launch with DirectX 11** dropdown or add `-force-d3d11` flag
- **Do NOT overwrite CrossOver's `d3d11/d3d12/dxgi.dll`** with `apple_gptk` copies — this breaks `unityplayer.dll` init (error 1114)
- **Vulkan alternative:** Launch with `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (requires patched MoltenVK)

### Black Screen on Recent Game Builds

**Problem:** Starting `Endfield.exe` directly results in black window.

**Solution:**
- **Use Gryphline launcher only** — direct `Endfield.exe` launches are not supported
- **Launch via:** `./scripts/launch-endfield.sh` or through the Gryphline launcher's **Launch with DirectX 11**
- **Debug:** `DEBUG=1 ./scripts/launch-endfield.sh` for lightweight logging

### ACE "driver error 13"

**Problem:** ACE initialization fault with "driver error 13".

**Solution:**
- Verify patched modules are loaded: `./scripts/notproton-register.sh`
- Ensure all three modules are swapped: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`
- Check you launched the **patched** app, not stock CrossOver
- For new ACE-CORE driver: apply `ace-core/0001-0014` patches from `patches/x64/stage2-dwproton/`

### DLSS Black Screen with DXMT

**Problem:** Enabling DLSS turns scene black with `NGX: missing evaluation parameter Color`.

**Solution:**
- **Stock CrossOver 26.3 / DXMT 0.80:** Use **TAAU** or **AMD FSR3** instead of DLSS
- **DXMT with NGX fix:** Apply fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) — enables DLSS via MetalFX
- **FineWine 1.2.3 alone does not fix** this — DXMT build with the fix is required
- **Alternative:** Enable TAAU or FSR3 in game settings

### Game Runs but ACE Services Report STOPPED

**Problem:** Game runs but log shows `err:ntoskrnl:KeBugCheckEx 65636154` and ACE-CORE services `STOPPED`.

**Solution:**
- **This is often harmless for gameplay** — `65636154` decodes to `"Tace"`; ACE-CORE arms callbacks and a background watchdog times out
- **User-mode ACE process stays connected** — gameplay continues normally
- **Experimental fix:** `ace-core/0015` implements real `ObRegisterCallbacks` dispatch

### Launcher Crashes Immediately (QtWebEngine)

**Problem:** Gryphline launcher opens then immediately closes.

**Solution:**
- **Workaround:** Launch `Launcher.exe` directly via Terminal:
```bash
  "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
    --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
- **Do NOT use** the CrossOver bottle's **Start** button — the QtWebEngine renderer crashes on that path
- **Issue is unrelated to ACE** — it's a Chromium-under-Wine renderer failure (`0xe0000008`)

### Game Stops at Black Window After ACE Fix

**Problem:** After anti-cheat fixes, game still stops at black window.

**Solution:**
- **Set renderer to DirectX 11:** Use `-force-d3d11` launch flag
- **Set bottle backend:** `CX_GRAPHICS_BACKEND=dxmt` or `d3dmetal`
- **Delete pipeline cache:** Remove `vulkan_pso_cache.bin` if using Vulkan after MoltenVK update
- **Check launch options:** Ensure `-force-d3d11` is in launch options

---

## Runtime & Performance Problems

### Memory-Pressure Freeze (16 GB Macs)

**Problem:** Game freezes while sound keeps playing; swap climbing past ~6 GB with free memory near zero.

**Solution:**
- **Quit background apps** before launching (browsers, Discord, Creative Cloud, AI assistants)
- **Cap frame rate:** Set in-game **60 FPS** or export `D3DM_MAX_FPS=60`
- **Lower render load:** Drop to **1080p-class resolution** or 70-80% render scale
- **Lower texture quality:** Use **Medium** or **Low** on 16 GB Macs
- **Disable volumetric effects:** Set Volumetric Fog/Cloud to **Very Low** or **Off**
- **Watch for early warning:** `sysctl vm.swapusage` — if swap climbs past ~6 GB, force-quit and relaunch

### Thermal Throttling

**Problem:** Chip reaches ~90 °C under sustained play; MacBook Air severely thermal-throttles.

**Solution:**
- **Use actively cooled machines only:** MacBook Pro, Mac Studio, or Mac mini required
- **MacBook Air is OFF-LIMITS** — no active cooling fans
- **Quit background applications** to reduce thermal load
- **Expect ~90 °C** on actively cooled machines — normal for this workload (Apple Silicon designed for 100-105 °C)

### FPS Drops and Shader Stutters

**Problem:** Occasional shader compilation stutters during first encounters with new effects/areas.

**Solution:**
- **Let shader cache warm up** — stutters diminish over time
- **Pre-load mods:** When using EFMI/3DMigoto character mods, view the character/scene first to trigger shader compilation
- **Cap frame rate** to reduce heat and memory-bandwidth contention
- **Use DXMT backend** for ~50% lower RAM usage vs D3DMetal

### Vulkan Renderer Black Screen After FPS Change

**Problem:** Changing FPS or V-Sync in Vulkan mode turns window black.

**Solution:**
- **Use patched MoltenVK 1.4.2** (included by default via `scripts/create-bottle.sh`)
- **Delete pipeline cache:** Remove `vulkan_pso_cache.bin` and let game rebuild
- **Alternative:** Use DirectX 11 mode instead of Vulkan for stability

### High Resolution Mode White Screen

**Problem:** Bottle's Advanced Settings → High Resolution Mode renders white screen.

**Solution:**
- **Leave High Resolution Mode OFF** — known issue (white screen, issue #2)
- **Use "More Space" (1800×1169)** or **Default** resolution instead

---

## Configuration & Environment Issues

### Graphics Backend Selection

**Problem:** Uncertain which backend to use (D3DMetal, DXMT, DXVK).

**Solution:**
| Backend | Flag | When to Use |
|---------|------|-------------|
| **D3DMetal** | `-force-metal` or D3DMetal setting | Default; works with GPTK4; slower than DXMT |
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` | **Recommended** for best performance (120 FPS on M4 Pro); lower RAM usage |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | Fallback; works with Vulkan; no DLSS |
| **Auto** | No flag | Default; tries D3DMetal first |

**Key settings:**
- **MSync:** Enable in bottle settings (already configured by `create-bottle.sh`)
- **DLSS:** Only works with DXMT + NGX fix; with stock DXMT use TAAU/FSR3
- **GPTK4:** Highly recommended for 120 FPS and ~50% RAM reduction; optional on macOS 26

### Rosetta 2 Detection

**Problem:** ACE or game detecting Rosetta environment.

**Solution:**
- **Set Windows 11 in winecfg** — `HKCU\Software\Wine\CurrentVersion\CurrentVersion` = `10.0 build 22000`
- **Hide Wine exports** (optional): `reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f`
- **Advertise AVX:** CrossOver's `wine` wrapper already exports `ROSETTA_ADVERTISE_AVX=1` — no setting needed

### DLSS/MetalFX Configuration

**Problem:** DLSS not working or turning scene black.

**Solution:**
- **Stock DXMT 0.80:** Use TAAU or FSR3 — DLSS broken until NGX fix
- **DXMT with NGX fix:** Enable `DXMT_ENABLE_NVEXT=1` and select DLSS in game settings
- **D3DMetal + GPTK4:** DLSS works through MetalFX when GPTK4 is installed
- **ARM bottles:** No DLSS support — use TAAU or FSR3

### Bottle Backend Not Applying

**Problem:** `CX_GRAPHICS_BACKEND` setting not taking effect.

**Solution:**
- **Check `cxbottle.conf`:** Verify `CX_GRAPHICS_BACKEND` and `CX_ACTIVE_GRAPHICS_BACKEND` keys
- **Ensure rpath on ntdll.so:** `install_name_tool -add_rpath "@loader_path/../../../lib64" .../ntdll.so`
- **Re-seal app:** `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`
- **Delete quarantine:** `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`

### ARM Bottle Specific Issues

**Problem:** ARM-specific configuration and performance issues.

**Solution:**
- **Graphics backend:** Auto (no `CX_GRAPHICS_BACKEND`) — D3DMetal not available on ARM
- **MSync:** Off (`WINEMSYNC = "0"`) — with DXMT, cutting MSync stalls ~3x
- **Renderer:** Launcher's plain **Start** (Vulkan) — don't use **Launch with DirectX 11**
- **Upscaling:** TAAU or AMD FSR3 — no DLSS under Vulkan
- **First launch:** May look frozen for several minutes while pipelines compile

---

## Debugging Procedures & Log Analysis

### Capturing Debug Logs

#### Full CrossOver Log

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"
```bash
- With `CX_LOG` set, CrossOver enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll` plus requested channels
- `--wait-children` keeps wrapper attached until game children exit

#### Lightweight Error Log

```bash
"$CXBIN/wine" --bottle "$B
