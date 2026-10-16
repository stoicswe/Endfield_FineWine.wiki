# Swapping into CrossOver — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable (verified on CrossOver 26.3 / macOS 27.0 / Apple Silicon M-series)
>
> This page documents the **surgical module swap** that deploys the patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver, producing `/Applications/CrossOver_Endfield_Patch.app`. It covers both the scripted (recommended) and manual deployment paths, code-signing/bundle sealing requirements, GPTK4 integration, verification, and troubleshooting.

---

## 1. Overview

Arknights: Endfield cannot run on stock CrossOver because three independent layers block it:

1. **VMProtect / TenProtect ("tpshell") protector** — emits multi-byte `0F 1F` NOPs that Rosetta 2 mis-handles, causing an SEH collision loop and stack overflow.
2. **ACE (Anti-Cheat Expert)** — its kernel driver probes `CR3` (`mov rbx, cr3`), which Rosetta 2 reports as an illegal instruction instead of a privileged-instruction fault, triggering "driver error 13".
3. **Missing `ntoskrnl.exe` exports** — ACE calls ~17 kernel routines that stock Wine does not implement.

The fix builds a **minimal 64-bit-only Wine** with these patches applied, then **swaps only three core modules** into a copy of CrossOver. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries. This keeps the bundle small, auditable, and compatible with CrossOver's existing D3DMetal / DXMT graphics stack.

> **Scope & ethics:** This repository contains **patches to Wine (LGPL)**, plus scripts and documentation. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You bring your own licensed copies of each. See the [project README](../README.md) for the full ethics and licensing statement.

---

## 2. Prerequisites

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). Intel is **not supported**. |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this Wine 11.0 ABI. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10–60 min depending on hardware. |
| **Patched Wine build** | Produced by `./scripts/build-wine.sh all` (see [04-building-crossover-wine.md](../project-information/04-building-crossover-wine.md)). |

---

## 3. Architecture: What Gets Swapped

Instead of replacing the entire CrossOver application, the project performs a **surgical three-module swap**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta 2 signal-handling fixes (`0F 1F` NOP skip + `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (dw-proton em-backports) |

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to select the graphics backend (`CX_GRAPHICS_BACKEND=d3dmetal`, `dxmt`, etc.). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves `@rpath` through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`. The minimal Wine build's `ntdll.so` only carries `@loader_path/`, so `cxcompatdb.so` silently fails to load, the backend is never applied, and D3D11 device creation fails with `0x80004005`.

**Fix:** The swap scripts inject `@loader_path/../../../lib64` into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, then re-sign the module.

---

## 4. Method A: Scripted Swap (Recommended)

The scripted path copies CrossOver, swaps the modules, injects the rpath, re-seals the bundle, verifies it, and places it at `/Applications/CrossOver_Endfield_Patch.app`. It also creates the double-clickable `Arknights Endfield.app` launcher.

### 4.1 Basic Usage

```bash

# From the repository root

./scripts/swap-into-crossover.sh
```bash

**What it does:**
1. Copies `/Applications/CrossOver.app` into a staging folder (original left untouched).
2. Swaps in the three patched Wine modules from `build/wine-build64/`.
3. Moves originals aside as `.cxorig` backups.
4. Adds `@loader_path/../../../lib64` rpath to `ntdll.so`.
5. Ad-hoc signs the swapped module and re-seals the outer bundle with `--preserve-metadata=entitlements`.
6. Removes quarantine attributes and verifies with `codesign --verify --deep --strict`.
7. Moves the verified bundle to `/Applications/CrossOver_Endfield_Patch.app`.
8. Creates `Arknights Endfield.app` next to it (direct `wine --cx-app` launcher path).

### 4.2 With GPTK4 / D3DMetal 4

If you have mounted Apple's *"Evaluation environment for Windows games …"* DMG (GPTK4), point the script at its `redist/lib/external` folder to upgrade the bundled D3DMetal 3.0 → 4:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```python

> **Important:** GPTK4 is Apple evaluation software — download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). It is never bundled or redistributed by this project. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version; GPTK4 is optional and targets macOS 27-era systems.

### 4.3 Environment Variables & Flags

| Variable / Flag | Purpose |
|-----------------|---------|
| `GPTK_DIR` | Path to GPTK `redist/lib/external` for D3DMetal upgrade |
| `SKIP_GPTK=1` | Rebuild with stock D3DMetal 3.0 (revert GPTK4) |
| `CXR` | Override CrossOver root path (advanced) |

---

## 5. Method B: Manual Swap (Audit / Learning)

Use the manual steps if you want to understand or audit exactly what the script does. Each step is shown with the equivalent command.

### 5.1 Copy CrossOver

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### 5.2 Swap the Three Modules

```bash
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 5.3 Inject the rpath into `ntdll.so`

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### 5.4 Re-seal the Bundle

Editing the bundle breaks its code signature. macOS will flag it as "damaged" and SIGKILL every binary inside (exit 137) on first launch. Re-seal the **outer bundle only** — nested CodeWeavers signatures and entitlements are preserved:

```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Do not** simply strip the seal or delete `CodeResources`. A bundle with a broken seal gets flagged as damaged and every binary in it is killed. If you edited files inside the patched app by hand, re-seal it with the `codesign` command above.

---

## 6. Verification

Before launching the game, confirm the patched app is intact:

```bash

# 1. Code signature verification

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Confirm the rpath is present on ntdll.so

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# 3. Confirm the swapped modules are present (not .cxorig backups)

ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# 4. Smoke test: launch wineserver from the patched root

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wineserver" --version
```bash

Expected output: `codesign --verify` passes silently (exit 0), `otool` shows `@loader_path/../../../lib64`, and `wineserver --version` reports the patched Wine build.

---

## 7. Bundle Identifier Isolation

If the patched app keeps the stock `CFBundleIdentifier` (`com.codeweavers.CrossOver`), macOS Launch Services treats the original and patched copies as interchangeable. Bottle-created app launchers may delegate to the original `CrossOver.app`, bypassing the patched modules and causing an instant crash.

The swap process changes the identifier to `com.codeweavers.CrossOvEF` (same byte length as stock) and patches the seed launcher templates (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) to target the new identifier. Newly created app launchers from the patched CrossOver always route to the patched build.

---

## 8. GPTK4 / D3DMetal Integration (Optional)

CrossOver 26.3 bundles **D3DMetal 3.0**. Apple's **Game Porting Toolkit 4** upgrades this to D3DMetal 4 (DirectX 12 → Metal 4, MetalFX frame generation, HDR). GPTK4 is macOS 27-era software and is **optional** — DXMT (`-force-d3d11`) does not use it.

### Applying GPTK4 via the Swap Script

```bash

# Mount the GPTK DMG first, then:

GPTK_DIR="/Volumes/Game Porting Toolkit 4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

### Applying GPTK4 Manually

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume>"
APP="/Applications/CrossOver_Endfield_Patch.app"
cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .
cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Do not** copy the DMG's `redist/lib/wine/` DLLs — CrossOver has its own D3DMetal glue in `apple_gpt/wine/` with native `.so` halves, and Apple's standalone-Wine DLLs are not interchangeable.

---

## 9. Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken bundle seal / missing ad-hoc signature | Re-run `./scripts/swap-into-crossover.sh` (re-seals). If you hand-edited files: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Binaries killed with exit 137** | Quarantine attribute or broken seal after first failed launch | `xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app`, then re-seal and verify |
| **`d3d11: failed to create device and context (80004005)`** | `cxcompatdb.so` failed to load → missing rpath on `ntdll.so` | Re-run swap script (injects `@loader_path/../../../lib64` rpath) |
| **ACE "driver error 13"** | Patched `ntdll.so`/`ntoskrnl.exe` not loading; launched stock app instead of patched app | Verify you launched `CrossOver_Endfield_Patch.app`, not stock `CrossOver.app` |
| **Launcher crashes from CrossOver GUI Start button** | QtWebEngine/Chromium renderer crash on GUI path | Use the double-clickable `
