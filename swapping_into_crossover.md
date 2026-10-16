# Swapping into CrossOver

> **Engineering Reference** · Endfield_FineWine · Apple Silicon macOS
>
> This page documents the **surgical module swap** that deploys the patched Wine build into a copy of CodeWeavers CrossOver, producing `CrossOver_Endfield_Patch.app`. It is the bridge between [building the patched Wine](04-building-crossover-wine.md) and [running the game](installation.md#5-run-the-game).

---

## 1. Overview

### What the swap does

CrossOver ships a monolithic, code-signed bundle containing CodeWeavers' fork of Wine 11.0, plus proprietary graphics payloads (D3DMetal/GPTK, DXMT, DXVK, MoltenVK). Rebuilding the entire bundle from source is impractical — it would require CrossOver's custom clang/LLVM toolchain, proprietary components, and re-signing everything.

Instead, Endfield_FineWine builds a **minimal 64-bit-only Wine** containing only the compatibility fixes, then swaps **three core modules** into a copy of the user's licensed CrossOver 26.3 installation:

| Module | CrossOver location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal-handling fixes, `0F 1F` NOP skip, privileged-instruction (`mov cr3`) classification, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell/ACE dispatcher probe workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions required by the ACE driver |

All other libraries — graphics, audio, window management, fonts, TLS — remain stock CodeWeavers binaries. This keeps the patch surface small, auditable, and LGPL-compliant.

### Why not replace the whole Wine tree?

- CrossOver's Wine is a **fork** with CodeWeavers-specific patches (`win32on64`, `cxcompatdb.so`, D3DMetal glue, etc.).
- The full source tarball (~142 MB) does **not** include the custom clang/LLVM needed for `win32on64` builds.
- Endfield is **64-bit only**, so a minimal 64-bit build with the standard toolchain suffices.
- Swapping 3 modules is ~10 MB of files vs. ~1 GB for a full tree.

---

## 2. Prerequisites

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this Wine 11.0 ABI. |
| **Patched Wine build** | Produced by `./scripts/build-wine.sh all` (see [04-building-crossover-wine.md](04-building-crossover-wine.md)). |
| **Disk space** | ~5 GB for the build tree; the patched app is ~1–2 GB. |
| **Time** | Build ~10–60 min depending on hardware; swap ~1–2 min. |

> **Important:** You must bring your own licensed CrossOver. This project does not contain or redistribute CrossOver, Wine, Apple's GPTK, or the game.

---

## 3. Method 1: Scripted Swap (Recommended)

The script automates the entire process: copying CrossOver, swapping modules, injecting the `LC_RPATH`, re-sealing the bundle, verifying it, and creating the double-clickable launcher.

### Basic usage

```bash
cd Endfield_FineWine
./scripts/swap-into-crossover.sh
```bash

### With GPTK4 (optional, recommended for best performance)

If you have mounted Apple's *"Evaluation environment for Windows games …"* DMG:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash

This replaces the bundled D3DMetal 3.0 with GPTK4's D3DMetal 4 inside the patched copy, then re-seals it.

### What the script does (step by step)

1. **Stages a fresh copy** of `/Applications/CrossOver.app` into a temporary directory (never modifies the original).
2. **Swaps the 3 patched modules** into `Contents/SharedSupport/CrossOver/lib/wine/`, moving originals aside as `.cxorig` backups.
3. **Injects `@loader_path/../../../lib64`** into `ntdll.so`'s `LC_RPATH` via `install_name_tool` — required so `cxcompatdb.so` can load `libgnutls.30.dylib` and select the D3DMetal backend.
4. **Ad-hoc re-signs** the swapped Mach-O files and the outer bundle with `--preserve-metadata=entitlements`.
5. **Removes quarantine attributes** (`com.apple.quarantine`, `com.apple.FinderInfo`).
6. **Verifies** the bundle with `codesign --verify --deep --strict`.
7. **Moves** the verified app to `/Applications/CrossOver_Endfield_Patch.app`.
8. **Creates** the double-clickable `Arknights Endfield.app` launcher next to it.

### Script options

| Option | Env var | Description |
|--------|---------|-------------|
| `--gptk-dir <path>` | `GPTK_DIR` | Path to GPTK `redist/lib/external` for D3DMetal upgrade |
| `--skip-gptk` | `SKIP_GPTK=1` | Skip GPTK integration; use stock D3DMetal 3.0 |
| `--help` | — | Show full usage |

---

## 4. Method 2: Manual Swap (Audit / Advanced)

Use this if you want to understand or audit every step, or if the script needs adaptation.

### Step 1: Copy CrossOver

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### Step 2: Swap the patched modules

Move the originals aside as backups, then copy in the patched builds:

```bash
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3: Inject the rpath into `ntdll.so`

CrossOver's `ntdll.so` dlopens `cxcompatdb.so` at process startup, which depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the **calling image** (`ntdll.so`). The minimal Wine build lacks the custom rpath, so `cxcompatdb.so` silently fails to load, falling back to wined3d and producing `80004005` (DirectX device creation failure).

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4: Re-seal the outer bundle

Editing the bundle breaks its code signature seal. macOS will flag it as "damaged" and SIGKILL every binary inside (exit 137) on first launch. Re-seal the **outer bundle only** — nested CodeWeavers signatures and entitlements are preserved:

```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

> **Do not** strip the seal entirely. Without `--preserve-metadata=entitlements`, library validation would reject CodeWeavers-signed frameworks (e.g. `Python.framework`, `Sparkle.framework`).

---

## 5. Code Signing, SIP, and Quarantine

### SIP does not protect CrossOver

System Integrity Protection (SIP) filesystem protection in `/Applications` covers only Apple's preinstalled apps. User-installed apps like CrossOver are freely modifiable with normal permissions — **no `csrutil disable` required**.

### The real barriers

1. **Code-signing integrity:** Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`).
2. **Gatekeeper / quarantine:** A bundle with a broken seal gets flagged as "damaged"; every binary inside is SIGKILLed (`exit 137`).

### Verified recipe (CrossOver 26.3 / macOS 27.0 / M4)

```bash

# On a fresh copy that has never been launched:

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

### What gets signed

| Item | Signature | Notes |
|------|-----------|-------|
| Outer bundle | Ad-hoc (`-`) | Re-sealed by the swap; entitlements preserved |
| `ntdll.so` | Ad-hoc | Re-signed after rpath injection |
| Nested PE modules (`kernel32.dll`, `ntoskrnl.exe`) | None | Stock CrossOver PE files have no signature; bundle seal covers them |
| `D3DMetal.framework`, `libd3dshared.dylib` | Apple "Software Signing" | Preserved when copied with `ditto --noextattr` |

### Bundle identifier isolation

If the patched app keeps `CFBundleIdentifier = com.codeweavers.CrossOver`, macOS Launch Services treats it as interchangeable with the original `CrossOver.app`. Bottle-created app launchers may delegate to the original, bypassing the patched modules.

The swap changes the identifier to `com.codeweavers.CrossOvEF` (same byte length) and patches the seed launcher templates (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) to target it, ensuring launchers always route to the patched build.

---

## 6. The `LC_RPATH` / `cxcompatdb.so` Dependency

This is the most common manual-swap pitfall.

### The problem

CrossOver applies the bottle's `CX_GRAPHICS_BACKEND` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process startup. `cxcompatdb.so` links against `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH`. The caller is `ntdll.so`:

- **Stock CrossOver `ntdll.so`:** carries `@loader_path/../../../lib64` → `cxcompatdb.so` loads → D3DMetal backend applies.
- **Minimal Wine build `ntdll.so`:** only has `@loader_path/` → `cxcompatdb.so` fails to load → no backend applied → d3d11 falls through to wined3d → `err:ntoskrnl:KeBugCheckEx` or `80004005` device creation failure.

### The symptom

```bash
warn:module:start_main_thread error loading cxcompatdb.so: …
  Library not loaded: @rpath/libgnutls.30.dylib
err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications
d3d11: failed to create device and context (80004005)
```bash

### The fix

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - <same path>
```bash

Verify after first launch:

```bash

# Should appear in the game's process log:

set_graphics_backend using d3dmetal as the graphics backend
```bash

---

## 7. Verification

Before launching the game, confirm the patched app is intact:

```bash

# 1. Code signature verification

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Check the swapped modules are present

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# 3. Verify rpath on ntdll.so

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# 4. Launch the patched app (not stock CrossOver)

open /Applications/CrossOver_Endfield_Patch.app
```text

If verification fails or macOS reports the app as "damaged," re-run the swap script — it stages a fresh copy and re-seals it.

---

## 8. Troubles
