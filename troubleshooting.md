# Troubleshooting — Endfield_FineWine

Common failures when running **Arknights: Endfield** through the patched CrossOver Wine build, and what to do about them. For deeper engineering detail, follow the links into the research docs under `docs/` and `project-information/`.

> **Scope:** This document covers the patched CrossOver setup only. It does **not** cover issues with the game itself, your Apple ID, CrossOver licensing, or network connectivity to Gryphline servers.

---

## Quick Diagnostic Flow

Start here. Match the symptom, then jump to the indicated section.

| Symptom | Likely cause | Go to |
|---|---|---|
| Patched app won't open ("damaged", exit 137) | Code-signing seal broken | [Installation & setup](#installation--setup-issues) |
| Game launches to white/blank screen | Renderer reset to DX12 after update | [Runtime issues](#runtime--launch-issues) |
| `KeBugCheckEx 65636157` in log | ACE-CORE driver regression | [Anti-cheat / ACE issues](#anti-cheat--ace-issues) |
| `KeBugCheckEx 65636154` ("Tace") + services STOPPED | Harmless watchdog timeout | [Anti-cheat / ACE issues](#anti-cheat--ace-issues) |
| Launcher opens then immediately closes | QtWebEngine renderer crash | [Runtime issues](#runtime--launch-issues) |
| Black screen, `NGX: missing evaluation parameter Color` | DXMT 0.80 DLSS bug | [Graphics issues](#graphics--rendering-issues) |
| Game freezes, sound keeps playing (16 GB Mac) | Memory-pressure freeze | [Performance issues](#performance-issues) |
| Build fails on `bison` | System bison too old (2.3) | [Build & deployment](#build--deployment-issues) |
| `d3d11.dll is missing expected entry point` | Wine builtin vs native module collision | [Integration & compatibility](#integration--compatibility-issues) |

---

## System Requirements & Prerequisites

Verify these before troubleshooting anything else. Most "it doesn't work" reports trace back to an unmet prerequisite.

| Requirement | Detail | Check command |
|---|---|---|
| **Mac** | Apple Silicon (M-series). Intel is **not supported**. | `uname -m` → `arm64` |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 | `sw_vers` |
| **Rosetta 2** | Required. The patched Wine is x86_64. | `pgrep oahd` or `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed, from codeweavers.com | `defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString` |
| **Xcode CLT** | `xcode-select --install` | `xcode-select -p` |
| **Homebrew** | Apple Silicon (`/opt/homebrew`) | `brew --prefix` |
| **Disk** | ~5 GB for build tree | `df -h /` |

### Common prerequisite failures

**Problem:** `softwareupdate --install-rosetta` fails or Rosetta is missing.  
**Solution:**  
```bash
softwareupdate --install-rosetta --agree-to-license
```bash
Rebuild any x86_64-dependent components after installing Rosetta.

**Problem:** CrossOver version is not 26.3 (e.g. 26.2, 27-Preview, or a point build that reports `26.3` but ships different Wine modules).  
**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match the build's Wine 11.0 ABI. CrossOver point builds that all say `26.3` can ship different Wine modules — if a previous FineWine release worked and the current one doesn't, cross-check the exact build:
```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```bash

**Problem:** Build machine lacks Homebrew dependencies.  
**Solution:**  
```bash
brew install bison mingw-w64 meson pkg-config
```bash
> **Note:** macOS ships `bison 2.3`; the build requires **≥ 3.0**. Ensure Homebrew's `bison` is first on `PATH` (`which bison` must not return `/usr/bin/bison`).

---

## Installation & Setup Issues

### 1. "CrossOver.app is version X, expected 26.3"

**Cause:** The swap script requires a matching Wine ABI.  
**Fix:** Install CrossOver 26.3. Do not use 26.2 or 27-Preview for the swap target.

### 2. "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

**Cause:** The patched bundle's code-signing seal is missing or broken. macOS kills every binary inside a bundle with a broken seal.  
**Fix:**
1. Click **Cancel** (not *Move to Trash*) on the dialog.
2. Re-run the deploy script, which re-seals the bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you edited files inside the patched app by hand, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash
4. Remove quarantine attributes before first launch:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
```bash

> **Verified recipe (CrossOver 26.3 / macOS 27.0 / M4):** Staging the copy in `$TMPDIR`, moving it into place, then re-sealing only the outer bundle ad-hoc works reliably. Stripping the seal entirely (CXPatcher-style) causes `wineserver --version` to exit 137 on every binary, even unmodified ones.

### 3. Clicking a bottle program opens the *stock* CrossOver

**Cause:** CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it. A bottle or launcher made in the stock app keeps opening the stock app.  
**Fix:**
1. Quit both CrossOver apps.
2. Delete the stubs the stock app created under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically).

### 4. GRYPHLINK isn't listed in the bottle (only "Uninstall GRYPHLINK")

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after command-line installation).  
**Fix:**
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash
Then reopen the bottle's page in CrossOver.

### 5. ACE "driver error 13" comes back

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock app.  
**Fix:**
- Verify you launched `CrossOver_Endfield_Patch.app`, not `/Applications/CrossOver.app`.
- Verify the swap paths are correct and the three patched modules are present:
  - `lib/wine/x86_64-unix/ntdll.so`
  - `lib/wine/x86_64-windows/kernel32.dll`
  - `lib/wine/x86_64-windows/ntoskrnl.exe`

### 6. Windows program returns exit code 11 with only two `msync:` lines in the error dialog

**Cause:** Exit status `11` is macOS reporting a process killed by `SIGSEGV` — a Wine-side crash, not an installer error. The two `msync:` lines are normal wineserver startup output and appear on successful runs too; the dialog has truncated the useful error.  
**Fix:** Run the same program through the patched app's wine from Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
Include your macOS version and exact CrossOver build (`CFBundleVersion`) in any report.

### 7. The Gryphline launcher opens and immediately closes

**Cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the CrossOver GUI Start path. Unrelated to ACE fixes; no bottle setting fixes it (MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash).  
**Fix:** Start the launcher through the direct wine path instead:
```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
To start the game directly (bypassing the launcher once installed), use `scripts/launch-endfield.sh`.

---

## Build & Deployment Issues

### 8. Build fails: "Your bison version is too old"

**Cause:** macOS system `bison` is 2.3; the build requires ≥ 3.0.  
**Fix:**
```bash
brew install bison
export PATH="$(brew --prefix bison)/bin:$PATH"
which bison   # must NOT be /usr/bin/bison
```bash

### 9. `cx-llvm` unavailable from Homebrew tap

**Cause:** `gcenx/wine` now provides only casks, no `cx-llvm` formula.  
**Fix:** Endfield is 64-bit only, so you do **not** need `win32on64` or the custom CrossOver clang. Build a 64-bit-only Wine with the standard toolchain (Apple/Homebrew clang + `mingw-w64`):
```bash
./scripts/build-wine.sh all
```python

### 10. Build takes too long / CI runner is slow

**Cause:** Cold build on a 3-vCPU CI runner can take 1.5–2.5 hours.  
**Fix:** Expect ~10 min on a 10-core M4 locally. For piped output / CI, the build scripts render plain logs instead of the live dashboard. Force plain output:
```bash
NO_UI=1 ./scripts/build-wine.sh all
```python
Full output of every step is always written to `build/<step>.log`.

### 11. `swap-into-crossover.sh` fails with "Operation not permitted"

**Cause:** App Management protects apps that have been launched.  
**Fix:** Use the scripted path, which builds a fresh copy rather than modifying a launched app. Or quit CrossOver entirely before running the script.

---

## Runtime & Launch Issues

### 12. White / blank screen (very common after a game update)

**Cause:** The game shipped an update that reset its renderer to **DirectX 12**, which does not work under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`).  
**Fix:** Run the game in **DirectX 11**:
- Use the Gryphline launcher's **Launch with DirectX 11** (dropdown next to the Start button), or
- Launch with `-force-d3d11`:
  ```bash
  ./scripts/launch-endfield.sh

# or

  "$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights
