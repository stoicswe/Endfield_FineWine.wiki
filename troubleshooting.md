```markdown

# Endfield_FineWine — Troubleshooting Guide

> **Project:** Arknights: Endfield on Apple Silicon macOS via custom-patched CrossOver Wine
> **Status:** ✅ Working (verified on M4 Pro / M3, macOS 26.5–27.0, CrossOver 26.3)
> **Latest info:** [installation.md](installation.md) · [working solution](13-working-solution.md) · [graphics](graphics-performance.md)

---

## Table of Contents

1. [Quick Reference — Common Errors](#1-quick-reference--common-errors)
2. [Installation & Setup Issues](#2-installation--setup-issues)
3. [Bundle & Code-Signing Problems](#3-bundle--code-signing-problems)
4. [Anti-Cheat (ACE) & Launch Failures](#4-anti-cheat-ace--launch-failures)
5. [Graphics & Rendering Problems](#5-graphics--rendering-problems)
6. [Runtime & Performance Problems](#6-runtime--performance-problems)
7. [Configuration & Environment Issues](#7-configuration--environment-issues)
8. [Debugging Procedures](#8-debugging-procedures)
9. [Log Analysis Guide](#9-log-analysis-guide)
10. [System Requirements Troubleshooting](#10-system-requirements-troubleshooting)
11. [Integration & Compatibility Issues](#11-integration--compatibility-issues)
12. [Escalation & Support](#12-escalation--support)

---

## 1. Quick Reference — Common Errors

| Error Symptom | Likely Cause | Fix |
|---|---|---|
| `"CrossOver_Endfield_Patch is damaged and can't be opened"` | Broken code-signing seal after module swap | Re-run `./scripts/swap-into-crossover.sh` or manually re-seal (see §3) |
| Binaries killed with **exit 137** | Signature seal missing; macOS SIGKILLs every binary | Re-seal the bundle (see §3) |
| **White / blank screen** after game update | Game reset renderer to Vulkan/DX12 | Launch with **DirectX 11** (see §5) |
| `unityplayer.dll` **"missing or corrupt" (error 1114)** | Swapped D3D DLLs or launched `Endfield.exe` directly without launcher working directory | Restore stock `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher (see §5) |
| **ACE "driver error 13"** | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify swap paths; confirm you launched the *patched* app (see §4) |
| `wine: Call from … to unimplemented function ntoskrnl.exe.<X>, aborting` | Missing kernel API (Linux/dw-proton class) | Apply dw-proton em-backports (see [02](02-dwproton-ace-patches.md)) |
| `unimplemented function msimg32.dll.AlphaBlend` | GE-Proton-specific regression | Apply dw-proton patches; see [01](01-ace-anticheat-and-endfield.md) |
| **Freeze with sound still playing** (16 GB Mac) | Memory-pressure freeze | Free memory, relaunch; see §6 |
| GRYPHLINK not listed in bottle | Launcher shortcuts not registered | `cxmenu --bottle "Arknights Endfield" --install` (see §11) |
| `CrossOver.app is version X, expected 26.3` | ABI mismatch | Install CrossOver **26.3** specifically (see §2) |
| `Cannot load DXIL conversion library` | DX12 → vkd3d can't compile game's DXIL/SM6 shaders | Switch to DirectX 11 (see §5) |
| `d3d11: failed to create device and context (80004005)` | `ntdll.so` missing `@loader_path/../../../lib64` rpath | `install_name_tool -add_rpath` (see §3, §13) |

---

## 2. Installation & Setup Issues

### 2.1 CrossOver Version Mismatch

**Problem:** The swap requires CrossOver **26.3** specifically. The patched Wine modules must match the build's Wine 11.0 ABI. Using a different version causes `CrossOver.app is version X, expected 26.3`.

**Diagnosis:**
```bash
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

**Solution:** Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover). The game fails identically on 26.3 and 27-Preview, so 26.3 is a safe build/swap target.

### 2.2 Rosetta 2 Not Installed

**Problem:** The patched Wine is x86_64 and requires Rosetta 2 translation on Apple Silicon.

**Solution:**
```bash
softwareupdate --install-rosetta --agree-to-license
```bash

### 2.3 Build Toolchain Missing

**Problem:** Build fails during configure or make due to missing dependencies.

**Common toolchain gaps:**
| Tool | Issue | Fix |
|---|---|---|
| `bison` | Homebrew version < 3.0 or system bison (2.3) on PATH | `brew install bison`; ensure `$(brew --prefix bison)/bin/bison` is **first** on PATH |
| `mingw-w64` | Missing | `brew install mingw-w64` |
| `meson` | Missing | `brew install meson` |
| `cx-llvm` | No longer available from `gcenx/wine` tap | Use standard toolchain — Endfield is 64-bit only, no `win32on64` needed |

**Verify:**
```bash
which bison          # must NOT be /usr/bin/bison
bison --version      # must be ≥ 3.0
brew list mingw-w64 meson pkg-config
```bash

### 2.4 Disk Space / Build Time

**Problem:** Build fails or takes excessively long.

**Requirements:**
- ~5 GB for the build tree
- ~10–60 min on a 10-core M-series; 1.5–2.5 h cold on a 3-vCPU CI runner
- The build is intentionally minimal (no bundled fonts/TLS/graphics libs) — this is fine; we swap only 3 core modules

### 2.5 Bottle Creation Fails

**Problem:** `./scripts/create-bottle.sh` errors or the bottle isn't configured correctly.

**Solution:**
```bash

# Recreate with settings applied

UPDATE=1 ./scripts/create-bottle.sh

# Or manually: create a Windows 11 64-bit bottle named "Arknights Endfield"

# Set Graphics → D3DMetal, DLSS → on, MSync → on

```text

---

## 3. Bundle & Code-Signing Problems

### 3.1 "Damaged and Can't Be Opened" (Most Common)

**Problem:** After swapping Wine modules into CrossOver, macOS reports the app is damaged and refuses to launch. Every binary inside is killed (exit 137).

**Root cause:** The patched bundle's signature seal is missing or broken. macOS requires every Mach-O to carry at least an ad-hoc signature. A bundle with a broken seal gets flagged as "damaged."

**Solution — Re-seal the bundle:**

**Option A: Re-run the swap script (recommended)**
```bash
./scripts/swap-into-crossover.sh
```python
This rebuilds the patched copy from scratch and re-seals it.

**Option B: Manual re-seal**
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```python

**⚠️ Important:** Click **Cancel** (not *Move to Trash*) when the damaged dialog appears. macOS moves the old copy to Trash and won't let you delete it otherwise.

**If you edited files inside the patched app by hand**, re-seal with:
```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```python

### 3.2 `com.apple.provenance` Xattr Issue

**Problem:** A fresh copy of CrossOver carries a `com.apple.provenance` xattr (attached by Gatekeeper-checked downloads). With the signature stripped, **every binary inside is SIGKILLed** (`wineserver --version` exits 137), and a "damaged" dialog appears on every attempt.

**Diagnosis:**
```bash
xattr /Applications/CrossOver_Endfield_Patch.app

# Look for com.apple.provenance

```bash

**Solution:** The script-based swap handles this. For manual swaps, ensure you re-seal the **outer bundle** (not just strip the signature):
```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 3.3 `ntdll.so` Rpath → Missing `libgnutls.30.dylib`

**Problem:** After a clean rebuild, the game fails with `d3d11: failed to create device and context (80004005)` and falls back to Vulkan (which doesn't render). The log shows:
```bash
warn:module:start_main_thread error loading cxcompatdb.so: …
Library not loaded: @rpath/libgnutls.30.dylib
```bash

**Root cause:** The minimal Wine build's `ntdll.so` only had `@loader_path/` as its rpath. CrossOver's `cxcompatdb.so` dlopens at process start, and dyld resolves `@rpath` dependencies through the **calling image's** `LC_RPATH`. Without `@loader_path/../../../lib64`, `libgnutls.30.dylib` can't be found, so no graphics backend is ever applied.

**Solution:**
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - "$NTDLL_SO"
```bash
This is now automated in `scripts/swap-into-crossover.sh`.

**Verification:** Every process should log `set_graphics_backend using d3dmetal as the graphics backend`.

### 3.4 SIP and Permissions

**Good news:** SIP does **not** protect `CrossOver.app`. SIP filesystem protection in `/Applications` covers only Apple's preinstalled apps. User-installed apps like CrossOver are freely modifiable.

**The real barriers** are (1) code-signing integrity and (2) Gatekeeper/quarantine — see §3 above.

---

## 4. Anti-Cheat (ACE) & Launch Failures

### 4.1 ACE "Driver Error 13" Returns

**Problem:** The game fails with ACE driver error 13, meaning the patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Diagnosis steps:**
1. Confirm you launched the **patched** `CrossOver_Endfield_Patch.app`, not the stock `CrossOver`
2. Verify the swap paths are correct:
```bash
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
```bash
3. Check that the swapped files have valid ad-hoc signatures:
```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### 4.2 Stage-1 Protector Fault (EndfieldBase.dll Loop)

**Problem:** On stock CrossOver (no patches), the game loops with repeated `c0000005` execute-faults at constant address `0x6CD268`, followed by `collided unwind` and `stack overflow`. The process relaunches repeatedly.

**Root cause:** Rosetta 2 raises an illegal-instruction fault on a plain `0F 1F` NOP. VMProtect/TenProtect emits these NOPs pervasively (23,000+ per launch). CrossOver's `handle_cet_nop` has a case for `0F 1E` (RDSSP) NOPs but **not** `0F 1F`.

**Solution:** Apply the `0F 1F` NOP-skip patch from `patches/stage1-macos/` (see [12-stage1-protector-fault.md](12-stage1-protector-fault.md) and [13-working-solution.md](13-working-solution.md)). This is included in the project's patch set and applied during `./scripts/build-wine.sh apply`.

### 4.3 Two Copies of the Game Running

**Problem:** A direct `launch-endfield.sh` start plus one from the launcher fight over the same files ("The process cannot access the file…" in `Player.log`).

**Solution:** Quit both instances, then start only one.

### 4.4 ACE Progresses Further But Still Fails

**Problem:** After applying spoofs or patches, ACE gets further but still aborts.

**Diagnostic approach:**
1. Capture the failure with `scripts/01-capture-failure.sh`
2. Check whether the abort is a missing-function error (`unimplemented function ntoskrnl.exe.<X>`) or a categorical force-quit
3. If missing function → apply the corresponding dw-proton em-backport (see [02](02-dwproton-ace-patches.md))
4. If force-quit → the blocker may be environmental detection; try the free spoofs in §7

---

## 5. Graphics & Rendering Problems

### 5.1 White / Blank Screen (Very Common After Game Update)

**Problem:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.3.

| Renderer | Failure mode |
|---|---|
| **DX12** | `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library` |
| **Vulkan** | MoltenVK also fails to render |

**Solution — Run in DirectX 11:**
- **Via Gryphline launcher:** Use the **dropdown next to the Start button → "Launch with DirectX 11"** (the plain Start button uses the default Vulkan renderer)
- **Via command line:** Launch with `-force-d3d11`
- **Via `scripts/launch-endfield.sh`:** Already appends `-force-d3d11` by default

**⚠️ Critical:** A game update can reset the renderer back to
