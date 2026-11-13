# Endfield_FineWine — Troubleshooting Guide

Comprehensive troubleshooting documentation for running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine build.

> **Project:** Endfield_FineWine  
> **Supported configuration:** Apple Silicon (M-series), macOS 15 (Sequoia) or newer, CrossOver 26.3, Rosetta 2  
> **Patcher releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)  
> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## Quick Diagnostic Flow

Start here when something goes wrong. Follow the steps in order; most issues are resolved by steps 1–3.

| Step | Action | Command / Location |
|------|--------|-------------------|
| **1** | Verify you are launching the **patched** app, not stock CrossOver | `/Applications/CrossOver_Endfield_Patch.app` |
| **2** | Verify the patched bundle's code signature is intact | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` |
| **3** | Capture a failure log | `./scripts/01-capture-failure.sh` |
| **4** | Check system requirements (RAM, Rosetta 2, CrossOver version) | See [Section 1](#section-1-system-requirements) |
| **5** | Search this guide for the exact error message | Use your editor's find on this document |
| **6** | Escalate with logs | See [Section 12](#section-12-escalation-and-support) |

---

## Section 1 — System Requirements & Pre-Installation Troubleshooting

### 1.1 Hardware Requirements

| Component | Minimum | Recommended | Notes |
|-----------|---------|-------------|-------|
| **CPU** | Apple Silicon M-series | M3 Pro / M4 Pro or better | Intel is **not supported** |
| **RAM** | 16 GB unified memory | 24 GB+ | 16 GB is memory-constrained; see [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) |
| **Cooling** | Active cooling required | MacBook Pro / Mac Studio / Mac mini | **MacBook Air is OFF-LIMITS** — no active cooling, severe thermal throttling |
| **Storage** | ~5 GB free (build tree) | ~20 GB free | Game + bottle + build artifacts |
| **macOS** | 15 (Sequoia) | 26 / 27 | Tested on macOS 26.5 and 27.0 |

### 1.2 Rosetta 2 Checks

Rosetta 2 is mandatory. The patched Wine is x86_64 and runs under Rosetta translation.

**Verify Rosetta 2 is installed:**
```bash
/usr/bin/pgrep oahd >/dev/null && echo "Rosetta daemon running" || echo "Rosetta NOT running"
```bash

**Install or repair Rosetta 2:**
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

**Verify architecture of CrossOver binaries:**
```bash
file /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected: Mach-O executable x86_64

```bash

### 1.3 CrossOver Version Check

The patched modules must match CrossOver 26.3's Wine 11.0 ABI. Using a different CrossOver version will cause ABI mismatches, crashes, or silent failures.

**Check installed CrossOver version:**
```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString
defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleShortVersionString
```bash

**Expected:** `26.2` or `26.3`. If you see `27` or a preview build, the patches may not apply cleanly.

---

## Section 2 — Installation & Setup Issues

### 2.1 "CrossOver.app is version X, expected 26.3"

**Cause:** The swap script detected a CrossOver version whose Wine ABI does not match the patched modules.

**Solution:**
1. Install CrossOver **26.3** specifically from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Do not use CrossOver 27 or preview builds unless you have rebuilt the patches against that source tree.
3. Re-run `./scripts/swap-into-crossover.sh` against the 26.3 installation.

### 2.2 "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** The bundle's code-signing seal is missing or broken. macOS Gatekeeper kills binaries inside a damaged bundle (exit code 137).

**Solution:**
1. Click **Cancel** (not *Move to Trash*) on the dialog.
2. Re-run the swap script, which re-seals the bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you manually edited files inside the patched app, re-seal it:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "verified"
```bash
4. **Never** strip the seal entirely. A stripped seal causes every binary in the bundle to be SIGKILLed on first launch.

### 2.3 Bottle or launcher opens stock CrossOver instead of patched app

**Cause:** CrossOver stamps every program launcher with the bundle identifier of the CrossOver copy that created it. Bottles/launchers created before patching remain bound to the stock app.

**Solution:**
1. Quit both CrossOver apps.
2. Delete old launchers created by the stock app under `~/Applications/CrossOver/…`.
3. Create the bottle and install the Gryphline launcher **from `CrossOver_Endfield_Patch.app`**.
4. Alternatively, use the Patcher app's **Automated Setup…**, which handles this ordering automatically.

### 2.4 GRYPHLINK not listed in bottle (only "Uninstall GRYPHLINK")

**Cause:** The launcher's shortcuts were not registered with CrossOver's menus (common after command-line installation).

**Solution:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

### 2.5 Launcher window closes immediately (QtWebEngine crash)

**Cause:** The Gryphline launcher's Chromium/QtWebEngine renderer crashes when started from CrossOver's GUI *Start* button. This is unrelated to ACE patches.

**Solution:** Use the direct `wine` path instead of the GUI Start button:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
See [docs/15-launcher-qtwebengine-crash.md](docs/project-information/15-launcher-qtwebengine-crash.md) for the full investigation.

---

## Section 3 — Configuration & Environment Issues

### 3.1 Graphics Backend Selection

CrossOver bottle settings are stored in `cxbottle.conf` under `[EnvironmentVariables]`.

**Recommended configuration (October 2026):**

| Setting | Value | Notes |
|---------|-------|-------|
| `CX_GRAPHICS_BACKEND` | `dxmt` | Recommended for Endfield; thinner D3D11→Metal layer |
| Launch flag | `-force-d3d11` | Select DirectX 11 in the Gryphline launcher dropdown |
| `WINEMSYNC` | `1` | Enable MSync |
| `DXMT_ENABLE_NVEXT` | `1` | Enables DLSS via MetalFX (requires DXMT NGX fix) |
| `D3DM_ENABLE_METALFX` | `1` | DLSS for D3DMetal backend |

**Apply via script:**
```bash
./scripts/create-bottle.sh    # Creates bottle with recommended defaults
UPDATE=1 ./scripts/create-bottle.sh  # Re-apply settings to existing bottle
```bash

**Disable MSync (troubleshooting launcher crashes):**
```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

**Enable Metal Performance HUD:**
```bash
METAL_HUD=1 ./scripts/create-bottle.sh

# Or via Patcher app: Tools → Metal HUD…

```bash

### 3.2 GPTK4 / D3DMetal 4 Installation (Optional)

GPTK4 is **not bundled** and must be downloaded from Apple. It is highly recommended for best performance but optional for DXMT.

**Mount the GPTK DMG first**, then apply:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Known GPTK4 issues:**
- GPTK4 requires macOS 27 (beta) + Metal 4. On macOS 26, stay on bundled D3DMetal 3.0.
- D3DMetal 4.0b3+ **must** be installed with its matching DLLs. Mixing 4.0b3 framework with CrossOver 26.3's 3.0 DLLs causes every DirectX 11 program to crash inside `d3d11.dll`. The patcher refuses this mix and offers a **Repair D3DMetal** option.
- CrossOver 27 ships matched 4.0b3 DLLs and can be used as a source.

### 3.3 DirectX 12 White Screen

**Symptom:** Game shows a white/blank screen; log shows `Cannot load DXIL conversion library`.

**Cause:** Endfield defaulted to DirectX 12 after an update. DX12 does not work under CrossOver 26.3.

**Solution:** Force DirectX 11:
1. Start from the Gryphline launcher → dropdown next to Start → **Launch with DirectX 11** (passes `-force-d3d11`).
2. Or launch directly: `Endfield.exe -force-d3d11`.
3. Vulkan also works through the patched MoltenVK.

> **Do not** fix this by overwriting `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies. That breaks `unityplayer.dll` initialization with Windows error **1114**.

### 3.4 High Resolution Mode

**Symptom:** White screen when High Resolution Mode is enabled in bottle Advanced Settings.

**Solution:** Leave High Resolution Mode **off**. See issue [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

---

## Section 4 — Common Error Messages & Solutions

### 4.1 ACE Anti-Cheat Errors

#### 4.1.1 ACE "driver error 13"

**Cause:** The ACE kernel driver's `mov rbx, cr3` anti-VM probe received the wrong exception code under Rosetta 2. Rosetta generates an invalid-opcode fault instead of `#GP`, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`.

**Solution:** This is fixed by the Rosetta 2 privileged-instruction fix in `ntdll.so`. Verify the patched modules are loaded:
1. Confirm you launched `CrossOver_Endfield_Patch.app`, not stock CrossOver.
2. Verify the swap: `ntoskrnl.exe` should be the patched build.
3. Capture a log with `WINEDEBUG=+ntoskrnl,+module,+loaddll` and check for the privilege-instruction fix.

#### 4.1.2 `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`

**Cause:** Late-2026 `ACE-CORE*.sys` driver bugchecks during `DriverEntry` because the `DriverInit` return address is not a kernel address (bits 48–63 clear = user space).

**Solution:** Apply the `ace-core/0003` patch (sets bits 48–63 of the return address) and `ace-core/0007` (lsass.exe stub). These are included in FineWine 1.2.3+ and the downstream `mary-ext/crossover-wine-endfield` fork.

**Verification:** After applying, the import warnings for the seven new `ntoskrnl` exports should disappear, and `KeBugCheckEx 0x65636157` should no longer appear.

#### 4.1.3 `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0` + services STOPPED / exit 1067

**Cause:** `65636154` decodes to ASCII "Tace". ACE-CORE arms process/thread/image callbacks (all stubs in Wine) and a background watchdog waits ~1 s for an event, then bugchecks. The SCM reports `STOPPED` / `1067` (`ERROR_PROCESS_ABORTED`).

**Impact:** **Harmless for gameplay.** The user-mode ACE process stays connected and the game plays normally; only the kernel component is not actually running
