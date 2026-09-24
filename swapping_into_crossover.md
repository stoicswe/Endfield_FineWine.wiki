# Swapping Into CrossOver — Engineering Reference

> **Page:** `swapping_into_crossover`  
> **Section:** Engineering Reference  
> **Related:** [installation.md](installation.md) · [troubleshooting.md](troubleshooting.md) · [04-building-crossover-wine.md](04-building-crossover-wine.md) · [13-working-solution.md](13-working-solution.md)

## Overview

Swapping is the process of taking the custom-patched Wine modules built from source and inserting them into a copy of CrossOver so the game can launch. This is **not** a simple file copy — macOS code-signing, Gatekeeper quarantine, and CrossOver's bundle seal must all be preserved or correctly re-applied, or the entire app is killed on launch.

There are two distinct operations often conflated:

| Operation | What it touches | Purpose |
|---|---|---|
| **Wine module swap** | `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, `lib/wine/x86_64-windows/ntoskrnl.exe` | Anti-cheat / protector compatibility |
| **Graphics payload swap** | `lib64/apple_gpt/external/D3DMetal.framework`, `libd3dshared.dylib` | DX11/DX12 → Metal translation |

This page covers the **Wine module swap**. Graphics payload integration is covered in [graphics-performance.md](graphics-performance.md). The scripted path (`scripts/swap-into-crossover.sh`) automates both; the manual path below is for audit and understanding.

---

## Prerequisites

- **CrossOver 26.3** — the Wine ABI must match the build (Wine 11.0). Other versions will segfault or refuse to load.
- **Built Wine tree** — `build/wine-build64/` from [04-building-crossover-wine.md](04-building-crossover-wine.md).
- **macOS 15+** — SIP does *not* protect `/Applications` for user-installed apps, but hardened runtime and library validation do apply to the bundle.
- **Codesigning tools** — `codesign`, `install_name_tool`, `xattr` (all in Xcode CLT).

---

## Step-by-Step: Manual Swap

### 1. Copy CrossOver to a fresh bundle

Never modify the stock `CrossOver.app`. Work on a copy:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
```bash

- `--noextattr` — avoids copying quarantine metadata that triggers Gatekeeper.
- `--noqtn` — same, cleaner.

### 2. Back up and replace the three patched modules

```bash
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```javascript

**What each module carries:**

| Module | Contents |
|---|---|
| `ntdll.so` | Two Rosetta signal fixes (`0F 1F` NOP-skip, `mov cr3` → `PRIV_INSTRUCTION`) + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 ACE kernel-function em-backports |

### 3. Fix `ntdll.so` rpath (critical)

CrossOver's `cxcompatdb.so` dlopen's at process start and resolves its `libgnutls.30.dylib` dependency through the calling image's `LC_RPATH`. Stock `ntdll.so` carries `@loader_path/../../../lib64`; the minimal DIY build does not. Without this, the graphics backend never activates and DX11 falls through to wined3d.

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

Verify:

```bash
otool -L "$CXR/lib/wine/x86_64-unix/ntdll.so" | grep lib64

# should show: @loader_path/../../../lib64/libgnutls.30.dylib

```bash

### 4. Sign the swapped files

Each Mach-O that was replaced needs an ad-hoc signature so macOS library validation accepts it:

```bash
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

The PE files (`kernel32.dll`, `ntoskrnl.exe`) do not need individual signatures — stock CrossOver's PE files are unsigned, and the bundle seal covers them.

### 5. Re-seal the outer bundle

**Do not strip the signature.** Strip-and-leave-unsigned fails on modern macOS because the bundle seal (`CodeResources`) is what macOS validates. Instead, re-sign the outer bundle ad-hoc while preserving CodeWeavers' nested signatures and entitlements:

```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"   # prevents "resource fork" errors
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**⚠️ Provenance caveat (2026-09):** If the copy was ever launched before re-sealing, macOS attaches `com.apple.provenance`. With that xattr present, stripping the seal causes **every binary** inside to be SIGKILLed (exit 137) and the app is reported as "damaged." The fix is the re-seal above, not a second strip. Always re-seal *before* first launch.

### 6. Verify the bundle

```bash
codesign -dv --entitlements :- "$APP"
spctl -a -vv "$APP"
```bash

Expected: `accepted` from `spctl`, and `adhoc` signature type with CodeWeavers' Team ID present in the nested binaries.

---

## Scripted Path

For routine use, `scripts/swap-into-crossover.sh` automates all of the above:

```bash

# Optional: point at GPTK4 D3DMetal if you want graphics swapped too

GPTK_DIR="$HOME/Downloads/GPTK_4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

The script:
1. Copies CrossOver 26.3 to a staging folder.
2. Swaps the three modules (plus GPTK4 if `GPTK_DIR` is set).
3. Fixes `ntdll.so` rpath.
4. Ad-hoc re-signs the outer bundle with `--preserve-metadata=entitlements`.
5. Verifies with `codesign --verify --deep --strict`.
6. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.

---

## What Can Go Wrong

| Symptom | Cause | Fix |
|---|---|---|
| "CrossOver_Endfield_Patch is damaged and can't be opened" — repeated | Bundle seal stripped or broken; macOS kills every binary | Re-run `swap-into-crossover.sh` or manually re-seal with `codesign --force --sign - --preserve-metadata=entitlements` |
| Binaries killed with exit 137 | `com.apple.provenance` xattr present on a stripped-seal bundle | Re-seal the outer bundle (do not strip again) |
| `wined3d` renderer instead of D3DMetal | `ntdll.so` missing the `lib64` rpath | `install_name_tool -add_rpath "@loader_path/../../../lib64" …/ntdll.so` then re-sign |
| ACE "driver error 13" returns | Patched `ntdll.so`/`ntoskrnl.exe` not loading | Verify swap paths; confirm you launched the *patched* app, not stock CrossOver |
| `unityplayer.dll` error 1114 | Wrong graphics DLLs injected, or launching `Endfield.exe` directly without launcher working directory | Restore stock `d3d11/d3d12/dxgi.dll`; launch via Gryphline launcher |
| Spotlight/Launchpad stubs fail | Per-program stubs in `~/Applications/CrossOver/` have invalid signatures | Start from `CrossOver_Endfield_Patch.app` directly |

---

## Why Re-Sign Instead of Strip

CodeWeavers signs the bundle with a Developer ID certificate. Stripping removes that signature entirely, leaving the app in a state macOS considers unverified. Ad-hoc re-signing (`codesign --sign -`) adds a new signature layer while `--preserve-metadata=entitlements` keeps CodeWeavers' nested signatures and the app's entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic). The loader checks the outermost signature first, so the ad-hoc seal satisfies macOS while the inner CodeWeavers signatures remain intact for the libraries they signed.

---

## Architecture Notes

- The swap is **x86_64 Wine under Rosetta 2**. The dw-proton int3 hack is `#ifdef __x86_64__`, so it compiles into this build. A future native arm64 CrossOver would not include it — see [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md), risk #2.
- The build is intentionally minimal (no fonts/TLS/graphics libs). We swap only 3 core modules; CrossOver provides everything else including D3DMetal.
- The `win32on64` compiler is **not** needed for this project — Endfield is 64-bit only. See [04-building-crossover-wine.md](04-building-crossover-wine.md).

---

## Related Documentation

- **[installation.md](installation.md)** — full setup from zero, including bottle creation and game installation.
- **[13-working-solution.md](13-working-solution.md)** — the complete working solution, including the rpath lesson learned.
- **[troubleshooting.md](troubleshooting.md)** — when something goes wrong after the swap.
- **[04-building-crossover-wine.md](04-building-crossover-wine.md)** — how to build the patched Wine that gets swapped in.
- **[graphics-performance.md](graphics-performance.md)** — GPTK4 integration and backend selection.
- **[patcher-app/README.md](../patcher-app/README.md)** — FineWine Patcher.app, a GUI alternative to the manual swap.
