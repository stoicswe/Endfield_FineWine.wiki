# Swapping into CrossOver — Engineering Reference

> **Part of:** [Engineering Reference](../README.md#subsystem-research--engineering-reference) · **Status:** Verified on CrossOver 26.3.0 / macOS 27.0 / Apple M4 (2026-09)

---

## Overview

This document describes the **complete, verified procedure** for taking a custom-built Wine (the minimal 64-bit-only build produced by `scripts/build-wine.sh`) and deploying it into a copy of `CrossOver.app` so that the patched modules replace CrossOver's stock ones while preserving the D3DMetal/GPTK graphics stack, code-signing integrity, and bottle compatibility.

The result is **`/Applications/CrossOver_Endfield_Patch.app`** — a standalone CrossOver bundle that runs the Endfield bottle with the anti-cheat fixes applied.

> **Why not just use CXPatcher?** CXPatcher (`italomandara/CXPatcher`) swaps *graphics* payloads (DXVK, D3DMetal, MoltenVK) but **does not replace the Wine binaries** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, `wineserver`, `wineloader`). Its maintainer confirmed there is **no supported path for injecting low-level components** like a custom `ntoskrnl.exe` — that requires building and swapping the actual Wine tree. See [CXPatcher Discussion #239](https://github.com/italomandara/CXPatcher/discussions/239).

---

## What Gets Swapped (and What Doesn't)

| Component | Source | Destination in Patched App | Notes |
|-----------|--------|---------------------------|-------|
| `ntdll.so` | `build/wine-build64/dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Contains both Rosetta fixes + QPC timing |
| `kernel32.dll` | `build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Contains `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backported kernel functions |
| **D3DMetal / GPTK** | *Preserved from stock CrossOver* | `lib64/apple_gptk/` | **Never overwritten** — our build has no graphics libs |
| `wineserver`, `wineloader`, fonts, TLS, etc. | *Preserved from stock CrossOver* | `bin/`, `lib/wine/`, `share/wine/` | Our minimal build intentionally omits these |

> **Key principle:** We build a **minimal 64-bit-only Wine** (no graphics, no fonts, no 32-bit support) and surgically replace **only the three modules** that carry the anti-cheat fixes. Everything else — especially the D3DMetal/GPTK stack at `lib64/apple_gptk/` — stays exactly as CodeWeavers shipped it.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **CrossOver version** | **26.3.0** exactly (the swapped modules must match the Wine 11.0 ABI) |
| **Built Wine** | Output of `./scripts/build-wine.sh all` (or the step-by-step equivalent) at `build/wine-build64/` |
| **macOS** | 15 (Sequoia) or newer; verified on 27.0 |
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **Tools** | `codesign`, `install_name_tool`, `ditto`, `xattr` (all system-provided) |

---

## The Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

This is the **exact sequence** used by `scripts/swap-into-crossover.sh`. It has been validated end-to-end: the resulting app passes `codesign --verify --deep --strict`, launches without "damaged" dialogs, and runs Endfield to the login screen.

> ⚠️ **Critical:** Do **not** launch the patched app before `codesign --verify` passes. A failed first launch on a bundle with a broken seal causes macOS to tag it with `com.apple.macl` and `com.apple.provenance`, after which **every binary inside is SIGKILLed (exit 137)** and the "damaged and can't be opened" dialog appears on every attempt. The only recovery is to delete the bundle and re-run the swap script (which stages a fresh copy in `$TMPDIR` and moves it into place atomically).

```bash

# !/usr/bin/env bash

set -euo pipefail

# ─── Configuration ──────────────────────────────────────────────────────

SRC_APP="/Applications/CrossOver.app"                    # Must be 26.3.0
DEST_APP="/Applications/CrossOver_Endfield_Patch.app"    # Output
BUILD_ROOT="build/wine-build64"                          # From build-wine.sh
CXR="$DEST_APP/Contents/SharedSupport/CrossOver"

# ─── 1. Stage a fresh copy (never edit the installed CrossOver directly) ─

# ditto preserves resource forks, ACLs, and extended attributes; --noextattr

# and --noqtn strip quarantine/translocation attrs that would interfere.

ditto --noextattr --noqtn "$SRC_APP" "$DEST_APP"

# ─── 2. Back up the three stock modules we're replacing ─────────────────

for f in \
  x86_64-unix/ntdll.so \
  x86_64-windows/kernel32.dll \
  x86_64-windows/ntoskrnl.exe
do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# ─── 3. Copy in the patched modules ─────────────────────────────────────

cp "$BUILD_ROOT/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ─── 4. Fix ntdll.so's rpath so it can load cxcompatdb.so → libgnutls → D3DMetal ─

# CrossOver's cxcompatdb.so (the per-process backend selector) lives in lib64/ and

# depends on @rpath/libgnutls.30.dylib. dyld resolves @rpath through the *calling*

# image's LC_RPATH — the caller is ntdll.so. CodeWeavers' ntdll.so carries

# @loader_path/../../../lib64; our minimal build only had @loader_path/.

# Without this, cxcompatdb.so silently fails to load, no backend is applied,

# and d3d11 falls through to wined3d → 80004005 device creation failure.

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# ─── 5. Ad-hoc sign the swapped binaries ────────────────────────────────

# The PE modules (kernel32.dll, ntoskrnl.exe) need no signature of their own —

# stock CrossOver's PE files are unsigned; the outer bundle seal covers them.

# ntdll.so is a Mach-O dylib and must carry at least an ad-hoc signature to

# load under hardened runtime (the wineloader/wineserver binaries have

# com.apple.security.cs.disable-library-validation).

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-windows/kernel32.dll"
codesign --force --sign - "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ─── 6. Re-seal the OUTER BUNDLE ONLY (preserve CodeWeavers' nested sigs) ─

# Strip quarantine and FinderInfo first (FinderInfo causes "resource fork...

# not allowed" during codesign on some macOS versions).

xattr -drs com.apple.quarantine "$DEST_APP"
xattr -rd  com.apple.FinderInfo  "$DEST_APP"

# Re-sign the bundle ad-hoc, preserving CodeWeavers' entitlements

# (apple-events, allow-unsigned-executable-memory, camera/mic, etc.).

# --preserve-metadata=entitlements keeps the nested entitlements intact.

codesign --force --sign - --preserve-metadata=entitlements "$DEST_APP"

# ─── 7. Verify BEFORE first launch ──────────────────────────────────────

codesign --verify --deep --strict "$DEST_APP" && echo "✅ Patched app verifies cleanly"

# ─── 8. Optional: install GPTK4 / D3DMetal 4 (if you have the DMG mounted) ─

# The script supports GPTK_DIR=/Volumes/<GPTK>/redist/lib/external to swap

# lib64/apple_gptk/external/{D3DMetal.framework,libd3dshared.dylib} and

# re-seal. See [Graphics & Performance → Installing GPTK4](../graphics-performance.md#installing-gptk4-optional).

```text

---

## Why This Works (and What Failed Before)

### The rpath Problem (Solved 2026-07-16)

After a clean rebuild, the game (set to DX11) failed with:
```text
d3d11: failed to create device and context (80004005)
```text
and fell back to Vulkan (which doesn't render). The Vulkan fallback was the *symptom*; the DX11 device-create failure was the disease.

**Root cause:** CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` `dlopen`s at process start. The log showed:
```text
warn:module:start_main_thread error loading cxcompatdb.so: …
  Library not loaded: @rpath/libgnutls.30.dylib
```bash
dyld resolves a `dlopen`'d library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`. CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal build's `ntdll.so` only had `@loader_path/`**. So `cxcompatdb.so` silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" …/ntdll.so` — now every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

### Code-Signing Evolution

| Approach | Result |
|----------|--------|
| **Strip signature only** (CXPatcher style: remove `CodeResources` + `_CodeSignature`) | Works **only while the copy has no `com.apple.provenance` xattr**. Once provenance is attached (e.g., created by a non-Terminal.app shell), a stripped bundle gets SIGKILL on every binary at first exec. |
| **`codesign --force --deep --sign -`** (re-sign everything ad-hoc) | Throws away CodeWeavers' Developer ID signatures and entitlements. With hardened runtime + ad-hoc signature, library validation rejects CodeWeavers-signed `Python.framework`/`Sparkle.framework`. |
| **Re-seal outer bundle only** (`codesign --force --sign - --preserve-metadata=entitlements`) | ✅ **Verified working.** Nested binaries keep CodeWeavers' signatures. Main executable keeps entitlements but loses hardened runtime (allowed because no restricted entitlements). GPTK's `D3DMetal.framework`/`libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`. |

---

## SIP, Gatekeeper, and Quarantine — What You Actually Need to Know

| Myth | Reality |
|------|---------|
| "You need `csrutil disable` to patch CrossOver" | **False.** SIP filesystem protection in `/Applications` covers only Apple's *preinstalled* apps (Safari, Terminal, Console, App Store, Notes, …). User-installed apps like CrossOver are freely modifiable with normal permissions. |
| "You need a paid Apple Developer certificate to re-sign" | **False.** Ad-hoc signing (`codesign --sign -`) is sufficient. No certificate, no Team ID, no notarization required for local use. |
| "Quarantine is the same as the code signature" | **False.** Quarantine (`com.apple.quarantine` xattr) is a Gatekeeper tracking attribute. The code signature (`CodeResources` + `_CodeSignature`) is cryptographic integrity. Both must be handled: strip quarantine (`xattr -drs com.apple.quarantine`), then re-seal the bundle. |

---

## Bottle Structure (Reference)

The patched app uses the **same bottle location** as stock CrossOver:
```html
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/
├── cxbottle.conf          # Backend, DLSS, MSync settings
├── *.reg                  # Registry (including HideWineExports, Windows version)
├── drive_c/               # C: drive (game install, Windows system)
├── dosdevices/            # z: -> /, c: -> drive_c, etc.
└── …
```html

The swap script **does not modify the bottle**. The bottle created by `scripts/create-bottle.sh` (Windows 11 64-bit, `CX_GRAPHICS_BACKEND=d3dmetal`, `DXMT_ENABLE_NVEXT=1`, `WINEMSYNC=1`) works with both the stock and patched CrossOver — the patched app simply loads the fixed modules when the game process starts.

---

## Optional: Installing GPTK4 / D3DMetal 4

CrossOver 26.3 bundles **D3DMetal 3.0** (= GPTK 3.0). Apple's **Game Porting Toolkit 4** (released June 2026) provides **D3DMetal 4** (DirectX 12 → Metal 4, MetalFX frame generation, HDR). This is an **optional, advanced upgrade** — the game runs well on the bundled 3.0, but GPTK4 delivers the documented 120 FPS / ~50% RAM reduction.

The swap script supports this via `GPTK_DIR`:

```bash

# Mount Apple's "Evaluation environment for Windows games 4.x.dmg"

# It appears under /Volumes/…; find it with: ls /Volumes/

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**What the script does with GPTK_DIR:**
1. Backs up `lib64/apple_gptk/external/{D3DMetal.framework,libd3dshared.dylib}` to `.old`
2. `ditto --noextattr --noqtn` the GPTK `redist/lib/external/` contents into place
3. Re-seals the outer bundle (editing the app breaks its seal)
4. Verifies the signature

> **Manual equivalent** (if you prefer to do it by hand):
> ```bash
> APP="/Applications/CrossOver_Endfield_Patch.app"
> cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_g
