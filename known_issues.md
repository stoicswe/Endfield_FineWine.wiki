# Known Issues

> **Status:** This page tracks all known issues with running Arknights: Endfield via Endfield_FineWine. Issues are categorized by component and include workarounds, fix status, and links to relevant documentation or GitHub issues.
>
> **Last Updated:** 2026-09-23 | **Tested Versions:** CrossOver 26.3.0, macOS 27.0, Endfield 1.5.x

---

## Quick Reference Table

| ID | Category | Issue | Status | Workaround | Severity |
|---|---|---|---|---|---|
| [KI-001](#ki-001-white--blank-screen-after-game-update) | Graphics | White/blank screen after game update | **Workaround** | Force DirectX 11 | High |
| [KI-002](#ki-002-vulkan-black-screen-on-swapchain-recreation) | Graphics | Vulkan: black screen after FPS/V-Sync change | **Workaround** | Use MoltenVK 1.4.2+ or DX11 | Medium |
| [KI-003](#ki-003-vulkan-gpu-hang-in-snowy-forest) | Graphics | Vulkan: GPU hang → WindowServer kill in Snowy Forest | **Patched** | Use patched MoltenVK or DX11 | High |
| [KI-004](#ki-004-unityplayerdll-error-1114) | Graphics | `unityplayer.dll` error 1114 (missing/corrupt) | **Workaround** | Restore stock D3DMetal DLLs, launch via launcher | High |
| [KI-005](#ki-005-high-resolution-mode-white-screen) | Graphics | High Resolution Mode renders white screen | **Won't Fix** | Keep disabled | Low |
| [KI-006](#ki-006-black-screen-on-subsequent-launches) | Graphics | Black screen on later launches | **Workaround** | Reset game registry settings | Medium |
| [KI-007](#ki-007-crossover_damaged-app) | Deployment | "CrossOver_Endfield_Patch is damaged" / exit 137 | **Fixed** | Re-run swap script (re-seals bundle) | High |
| [KI-008](#ki-008-ace-driver-error-13-returns) | Anti-Cheat | ACE "driver error 13" reappears | **Workaround** | Verify patched modules loaded, use patched app | High |
| [KI-009](#ki-009-gryphlink-not-listed-in-bottle) | Deployment | GRYPHLINK not listed in bottle (only "Uninstall") | **Workaround** | Re-register shortcuts via `cxmenu` | Low |
| [KI-010](#ki-010-duplicate-game-instances) | General | Two game instances running simultaneously | **Workaround** | Quit both, start one | Medium |
| [KI-011](#ki-011-memory-pressure-freeze-16gb) | Performance | Freeze with sound playing on 16 GB Macs | **Workaround** | Close background apps, lower texture quality | High |
| [KI-012](#ki-012-dx12-vkd3d-dxil-compilation-failure) | Graphics | DX12: `Cannot load DXIL conversion library` | **Workaround** | Force DirectX 11 | High |
| [KI-013](#ki-013-ntdllso-rpath-missing-d3dmetal-fallback) | Deployment | `ntdll.so` missing rpath → D3DMetal not applied | **Fixed** | `swap-into-crossover.sh` adds rpath automatically | High |
| [KI-014](#ki-014-launcher-directx11-setting-not-inherited) | General | Direct `Endfield.exe` launch ignores launcher's DX11 setting | **Workaround** | Use `-force-d3d11` or launch via launcher | Medium |
| [KI-015](#ki-015-crossOver-version-mismatch) | Deployment | "CrossOver.app is version X, expected 26.3" | **Fixed** | Install CrossOver 26.3 exactly | High |

---

## Detailed Issues

### Graphics Issues

#### KI-001: White / Blank Screen After Game Update {#ki-001-white--blank-screen-after-game-update}

**Status:** 🟡 **Workaround Available**  
**Severity:** High  
**Affects:** All configurations after game updates  
**GitHub Issue:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

**Description:**  
After a game update, Endfield often resets its renderer to **Vulkan** or **DirectX 12**, neither of which works correctly under CrossOver 26.3. The result is a white/blank screen on launch.

**Root Cause:**  
- **DirectX 12** → `vkd3d` cannot compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Vulkan** → Requires newer MoltenVK than CrossOver ships (see KI-002, KI-003)

**Workaround:**  
**Force DirectX 11 mode** — this uses the mature D3DMetal/DXMT path and renders correctly.

1. **Via Gryphline Launcher (recommended):**  
   Open the launcher → click the **dropdown next to the Start button** → select **"Launch with DirectX 11"**

2. **Via command line:**  
   ```bash
   ./scripts/launch-endfield.sh  # automatically adds -force-d3d11

# Or manually:

   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" \
     --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

3. **Persist in-game:**  
   Once in-game, go to **Settings → Graphics → Renderer → DirectX 11** and apply. This persists in the game's registry (`HKCU\Software\Gryphline\Endfield`).

**⚠️ Do NOT attempt to fix by overwriting CrossOver's `d3d11.dll`, `d3d12.dll`, or `dxgi.dll` with the `apple_gptk` (D3DMetal) copies.** Those DLLs are only meant to load through CrossOver's backend mechanism; dropping them in as defaults breaks `unityplayer.dll` initialization (Windows error **1114** — see KI-004).

**Related Docs:** [graphics-performance.md](graphics-performance.md) | [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

#### KI-002: Vulkan Black Screen on Swapchain Recreation {#ki-002-vulkan-black-screen-on-swapchain-recreation}

**Status:** 🟡 **Workaround Available**  
**Severity:** Medium  
**Affects:** Vulkan renderer (CrossOver's bundled MoltenVK 1.2.10)  
**GitHub Issue:** Related to [KhronosGroup/MoltenVK#2722](https://github.com/KhronosGroup/MoltenVK/pull/2722)

**Description:**  
When running Endfield in Vulkan mode (via MoltenVK), changing FPS cap or V-Sync settings causes the game to recreate its swapchain. CrossOver's bundled MoltenVK 1.2.10 fails to handle this — the window stays black and the game won't close normally.

**Workaround:**  
**Option A — Use MoltenVK 1.4.2+** (fixes the swapchain bug):  
```bash

# swap-into-crossover.sh now downloads MoltenVK 1.4.1 by default

# For 1.4.2+, manually replace libMoltenVK.dylib in the patched app

```bash

**Option B — Play in DirectX 11** (recommended, most stable):  
Force DX11 as described in KI-001.

**Option C — Force-close the game:**  
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" \
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

**Related Docs:** [graphics-performance.md#experimental-the-vulkan-renderer](graphics-performance.md#experimental-the-vulkan-renderer) | [14-performance-on-16gb-macs.md#vulkan-renderer-experimental](14-performance-on-16gb-macs.md#vulkan-renderer-experimental)

---

#### KI-003: Vulkan GPU Hang in Snowy Forest Area {#ki-003-vulkan-gpu-hang-in-snowy-forest}

**Status:** 🟢 **Patched (Experimental)**  
**Severity:** High  
**Affects:** Vulkan renderer with stock MoltenVK  
**GitHub Issue:** [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)

**Description:**  
Teleporting to the **Snowy Forest** area triggers a GPU hang that causes macOS to kill WindowServer, logging the user out entirely.

**Root Cause:**  
MoltenVK driver bug triggered by specific shader workloads in that area.

**Fix:**  
This repository includes a **patched MoltenVK** (`patches/moltenvk`, ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) targeting this and two other issues (TAAU/FSR3 artifacts, stutter until pipeline cache builds).

**To use the patched MoltenVK:**  
```bash

# Build patched MoltenVK (requires full Xcode)

./scripts/build-moltenvk.sh

# Package and apply

./scripts/package.sh
./scripts/apply-modules.sh
```text

**Workaround:** Play the Snowy Forest area in **DirectX 11 mode** (see KI-001).

**Related Docs:** [graphics-performance.md#experimental-the-vulkan-renderer](graphics-performance.md#experimental-the-vulkan-renderer) | [patches/moltenvk/README.md](../patches/moltenvk/README.md)

---

#### KI-004: `unityplayer.dll` Error 1114 (Missing or Corrupt) {#ki-004-unityplayerdll-error-1114}

**Status:** 🟡 **Workaround Available**  
**Severity:** High  
**Affects:** Direct `Endfield.exe` launch or after manual DLL replacement

**Description:**  
`unityplayer.dll` fails to initialize with Windows error **1114** ("A dynamic link library (DLL) initialization routine failed"). This typically happens when:
- CrossOver's default `d3d11.dll`/`d3d12.dll`/`dxgi.dll` have been replaced with `apple_gptk` copies (see KI-001 ⚠️)
- Launching `Endfield.exe` directly without the launcher's working directory setup

**Workaround:**  
1. **Restore CrossOver's default graphics DLLs:**  
   Copy `d3d11.dll`, `d3d12.dll`, `dxgi.dll` from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`) back into the patched app.

2. **Launch via the Gryphline launcher** (sets up working directory and session):  
   Use the launcher's "Launch with DirectX 11" option.

3. **If launching directly, always use `-force-d3d11`:**  
   ```bash
   ./scripts/launch-endfield.sh  # handles this automatically
```bash

**Related Docs:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics) | [13-working-solution.md#operational-notes](13-working-solution.md#operational-notes-graphics-renderer--game-updates-learned-2026-07-15)

---

#### KI-005: High Resolution Mode Renders White Screen {#ki-005-high-resolution-mode-white-screen}

**Status:** 🔴 **Won't Fix (Upstream Limitation)**  
**Severity:** Low  
**Affects:** Bottle Advanced Settings → High Resolution Mode  
**GitHub Issue:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

**Description:**  
Enabling **High Resolution Mode** (192 DPI, disables pixel doubling) in the bottle's Advanced Settings causes a white screen.

**Workaround:**  
**Leave High Resolution Mode OFF.** The game renders correctly at the default "looks like" resolution with pixel doubling.

**Note:** This is a CrossOver/D3DMetal limitation, not something this project can fix.

---

#### KI-006: Black Screen on Subsequent Launches {#ki-006-black-screen-on-subsequent-launches}

**Status:** 🟡 **Workaround Available**  
**Severity:** Medium  
**Affects:** Some configurations after first successful launch  
**GitHub Issue:** [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)

**Description:**  
After a successful first launch, subsequent launches show a black screen.

**Workaround:**  
Delete the game's registry data and log in again (resets in-game settings):

1. Open CrossOver → **Arknights Endfield** bottle → **Run Command** → `regedit`
2. Delete these keys:
  - `HKCU\Software\Gryphline\Endfield`
  - `HKCU\Software\Gryphline\sdk_data\...` (login cache)
3. Restart the launcher and log in again.

**Related Docs:** [troubleshooting.md#in-game-graphics](troubleshooting.md#in-game-graphics)

---

#### KI-012: DX12 `vkd3d` DXIL Compilation Failure {#ki-012-dx12-vkd3d-dxil-compilation-failure}

**Status:** 🟡 **Workaround Available**  
**Severity:** High  
**Affects:** DirectX 12 renderer

**Description:**  
When Endfield runs in DirectX 12 mode, `vkd3d` fails to compile the game's DXIL/SM6 shaders:
```text
err:vkd3d:Cannot load DXIL conversion library
```text

**Workaround:**  
**Force DirectX 11** (see KI-001). The DX11 → D3DMetal path handles the game's shaders correctly.

**Note:** This is a `vkd3d` limitation with complex SM6 shaders. Not fixable without upstream `vkd3d` improvements.

---

### Deployment & Setup Issues

#### KI-007: "CrossOver_Endfield_Patch is Damaged" / Binaries Killed (Exit 137) {#ki-007-crossOver_damaged-app}

**Status:** 🟢 **Fixed (Scripted)**  
**Severity:** High  
**Affects:** First launch of patched CrossOver bundle  
**GitHub Issue:** Related to [#22](https://github.com/stoicswe/Endfield_FineWine/issues/22)

**Description:**  
After running `swap-into-crossover.sh`, launching `CrossOver_Endfield_Patch.app` shows:
> "CrossOver_Endfield_Patch is damaged and can't be opened. You should move it to the Trash."

Or binaries exit with code **137** (SIGKILL).

**Root Cause:**  
The patched bundle's code signature seal is broken. On macOS 27+, if the copy carries a `com.apple.provenance` extended attribute (added when created by non-Apple apps like AI coding agents), stripping the signature causes **every binary inside to be SIGKILLed** on first exec.

**Fix (Automated):**  
Re-run the swap script — it now **re-seals the outer bundle ad-hoc** while preserving CodeWeavers' nested signatures and entitlements:
```bash
./scripts/swap-into-crossover.sh
```bash

**Manual Fix:**
