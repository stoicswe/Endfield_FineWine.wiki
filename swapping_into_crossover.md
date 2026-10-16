# Swapping Modules into CrossOver

> **Engineering Reference** · Endfield_FineWiki
>
> This page documents the **surgical module swap** that deploys the patched Wine build into a copy of CodeWeavers CrossOver, producing `/Applications/CrossOver_Endfield_Patch.app`. It covers the architecture, the scripted and manual deployment methods, code-signing / bundle re-sealing, GPTK4 integration, and verification.

---

## 1. Overview

Arknights: Endfield cannot run on stock CrossOver because three independent layers block it: the VMProtect/TenProtect protector, the ACE anti-cheat, and Rosetta 2 signal-handling bugs on Apple Silicon. The fix lives in **only three Wine modules**:

| Patched module | Location in CrossOver bundle | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (`0F 1F` NOP skip, `mov cr3` privileged-instruction classification), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions from dw-proton |

Instead of replacing the entire CrossOver application (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap just these three core modules into a copy of `CrossOver.app`. All other libraries—graphics, audio, window management, fonts, TLS—remain stock CodeWeavers binaries.

> **Why only three modules?** The patched Wine build is intentionally minimal (no bundled fonts/TLS/graphics libs). CrossOver already provides everything else, so swapping the full tree is unnecessary and risks breaking the D3DMetal/GPTK integration.

---

## 2. Architecture: The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the **calling image** (`ntdll.so`). Because the minimal Wine build did not carry CrossOver's custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing DirectX device creation failure (`0x80004005`).

The fix: bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

```text
ntdll.so (patched)
  └─ dlopen cxcompatdb.so
       └─ needs @rpath/libgnutls.30.dylib
            └─ resolved via ntdll.so's LC_RPATH: @loader_path/../../../lib64
```text

---

## 3. Prerequisites

| Requirement | Details |
|---|---|
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Hardware** | Apple Silicon (M-series). Intel is not supported. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this Wine 11.0 ABI. |
| **Build tree** | Patched Wine built via `./scripts/build-wine.sh all` (~5 GB, ~10–60 min depending on hardware) |
| **Disk space** | ~5 GB for the build tree plus the CrossOver copy |

---

## 4. Method 1: Scripted Deployment (Recommended)

The `scripts/swap-into-crossover.sh` script automates the entire process:

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` is set)
3. Adds the `lib64` rpath to `ntdll.so`
4. Re-seals the bundle with an ad-hoc signature
5. Verifies the bundle before first launch
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`
7. Creates a double-clickable `Arknights Endfield.app` launcher beside it

### Basic usage

```bash
./scripts/swap-into-crossover.sh
```bash

### With GPTK4 / D3DMetal

Mount Apple's *"Evaluation environment for Windows games …"* DMG first, then point the script at its `redist/lib/external` folder:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

> GPTK4 is **optional** for DXMT (`-force-d3d11`). It upgrades the separate D3DMetal backend (3.0 → 4.0) and is macOS 27-era software. See [graphics-performance.md](../graphics-performance.md#installing-gptk4-optional).

### Script options

| Option / Env var | Meaning |
|---|---|
| `GPTK_DIR` | Path to GPTK's `redist/lib/external` for D3DMetal replacement |
| `SKIP_GPTK=1` | Rebuild with stock D3DMetal 3.0 (revert GPTK4) |
| `MOD_CHAIN=1` | Optional mod-chain (EFMI) phase — see [mod-injection/08](../mod-injection/08-patcher-integration-plan.md) |

---

## 5. Method 2: Manual Deployment (Auditable)

If you prefer to perform the swap by hand (e.g. to understand or audit it), follow these steps exactly.

### 5.1 Copy CrossOver

```bash

# Must be CrossOver 26.3; the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### 5.2 Swap the three patched modules

Move the originals aside as backups (`.cxorig`), then copy the patched builds in:

```bash
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 5.3 Fix the `ntdll.so` rpath and re-sign the module

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### 5.4 Re-seal the outer bundle

Editing the bundle breaks its code-signature seal. A bundle with a broken seal is flagged as "damaged" and every binary inside is killed (exit 137). **Do not just delete the seal** — re-seal it:

```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> `--preserve-metadata=entitlements` keeps CodeWeavers' entitlements (e.g. `disable-library-validation`, camera/mic) while applying a fresh ad-hoc signature to the outer bundle.

---

## 6. Bundle Identifier Isolation (Important)

If the patched app keeps `CFBundleIdentifier = com.codeweavers.CrossOver`, macOS Launch Services treats the original and patched copies as interchangeable. Bottle-created app launchers may delegate to the original `CrossOver.app`, bypassing the patched anti-cheat modules and causing an instant crash.

To isolate the environment:

1. Change `CFBundleIdentifier` in `Contents/Info.plist` to `com.codeweavers.CrossOvEF` (same byte length as stock).
2. Unpack the seed launcher templates (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`), patch their internal `Info.plist` and Mach-O binaries to target `com.codeweavers.CrossOvEF`, re-sign ad-hoc, and repack.
3. Newly created app launchers from the patched CrossOver will then always route to the patched build.

---

## 7. Verification

Before launching the game, verify the patched bundle:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

Expected output: no errors, exit code 0. You should also see every process log:

```text
set_graphics_backend using d3dmetal as the graphics backend
```text

If you see `error loading cxcompatdb.so: Library not loaded: @rpath/libgnutls.30.dylib`, the rpath fix on `ntdll.so` was not applied correctly.

---

## 8. Code-Signing Deep Dive

### Why re-seal instead of stripping?

CrossOver's bundle carries CodeWeavers' Developer ID signatures. Simply stripping `Contents/CodeResources` and `Contents/_CodeSignature` (what CXPatcher does by default) works **only while the copy has no `com.apple.provenance` extended attribute**. macOS attaches `com.apple.provenance` to files created by Gatekeeper-checked apps. Once present, a stripped bundle has **every binary SIGKILLed on exec** (`wineserver --version` exits 137), and macOS shows *"CrossOver_Endfield_Patch is damaged and can't be opened"* on every attempt. After the first failure, macOS also tags the bundle with `com.apple.macl` and blocks further edits inside it.

### Verified recipe (CrossOver 26.3 / macOS 27.0 / M4)

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

Key behaviors:
- Nested binaries keep CodeWeavers' Developer ID signatures.
- `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- Swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver PE files have none; the bundle seal covers them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.
- Replace swapped files with `mv` + `cp` rather than overwriting in place, and don't launch the bundle before it verifies.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** (repeatedly) | Broken bundle seal or `com.apple.provenance` xattr present | Re-run `./scripts/swap-into-crossover.sh`, which re-seals. If you hand-edited files inside the app, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| Binaries killed with exit 137 | Seal stripped while `com.apple.provenance` xattr is present | Re-seal the outer bundle ad-hoc (see §8) |
| `d3d11: failed to create device and context (80004005)` | `cxcompatdb.so` failed to load → no D3DMetal backend | Verify `install_name_tool -add_rpath "@loader_path/../../../lib64"` was applied to `ntdll.so` |
| ACE "driver error 13" | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify swap paths and that you launched the *patched* app, not stock CrossOver |
| `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0` | Late-2026 ACE-CORE driver regression | Apply `ace-core/0001–0014` patches; see [14-ace-core-regression.md](../project-information/14-ace-core-regression.md) |
| Launcher crashes from CrossOver GUI Start button | QtWebEngine/Chromium renderer failure on that path | Use the generated `Arknights Endfield.app` (direct `wine --cx-app` path) or `scripts/launch-endfield.sh` |

For deeper engineering detail, see [troubleshooting.md](../troubleshooting.md) and [12-stage1-protector-fault.md](../project-information/12-stage1-protector-fault.md).

---

## 10. Related Documentation

| Doc | Relevance |
|---|---|
| [installation.md](../installation.md) | Full end-to
