# Swapping Patched Wine into CrossOver

> **Engineering Reference** — This document details the process of deploying a custom-patched Wine build into a copy of CrossOver.app, including the surgical module swap, code-signing requirements, and verification steps. For the quick-start user guide, see [Installation](../installation.md#2-deploy-into-crossover--scripted-recommended).

---

## Overview

The Endfield_FineWine project builds a **minimal 64-bit-only Wine** containing only the three modules that require patching for Arknights: Endfield's anti-cheat compatibility. Rather than replacing the entire CrossOver application (which bundles proprietary components, graphics runtimes, and a custom Clang toolchain), we **surgically swap only the patched modules** into a copy of CrossOver.app.

### Modules Swapped

| Module | CrossOver Path | Responsibility |
|--------|----------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (NOP skip, privileged instruction), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (defeats tpshell/VMProtect probe) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (ACE driver requirements) |

All other libraries (graphics, audio, window management, fonts, TLS, D3DMetal/DXMT/DXVK) remain stock CodeWeavers binaries.

---

## Prerequisites

- **CrossOver 26.3** installed at `/Applications/CrossOver.app` (must match the Wine 11.0 ABI used for the build)
- **Patched Wine build** completed at `build/wine-build64` (see [Building CrossOver Wine](04-building-crossover-wine.md))
- **Xcode Command Line Tools** (`xcode-select --install`)
- **macOS 15+** (Sequoia or newer)

---

## Automated Deployment (Recommended)

The repository provides a script that handles the entire swap, code-signing, and verification process:

```bash
./scripts/swap-into-crossover.sh
```bash

### What the Script Does

1. **Copies** `/Applications/CrossOver.app` to a staging directory in `$TMPDIR`
2. **Backs up** the three original modules as `.cxorig` files
3. **Copies** the patched modules from `build/wine-build64` into the staging copy
4. **Injects** the required `LC_RPATH` into `ntdll.so` for `cxcompatdb.so` dependency resolution
5. **Ad-hoc signs** the swapped Mach-O binaries
6. **Re-seals** the outer bundle with an ad-hoc signature, preserving CodeWeavers' entitlements
7. **Verifies** the code signature (`codesign --verify --deep --strict`)
8. **Moves** the result to `/Applications/CrossOver_Endfield_Patch.app`

### Optional: GPTK4 / D3DMetal 4 Integration

If you have Apple's Game Porting Toolkit 4 DMG mounted, the script can integrate its D3DMetal payload:

```bash
GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Or copy the DMG's `redist/lib/external` folder to `~/Downloads/GPTK_4/redist/lib/external` (the script's default `GPTK_DIR`) for persistent access.

> **Note:** GPTK4 upgrades the **D3DMetal backend only**. It does not affect DXMT (`CX_GRAPHICS_BACKEND=dxmt`), which has its own D3D11→Metal implementation. See [Graphics & Performance](../graphics-performance.md).

---

## Manual Deployment (Auditable)

If you prefer to perform the swap manually (e.g., for auditability or customization):

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle ad-hoc (preserves nested CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

### Why Re-seal Instead of Strip the Signature?

On macOS 27 (and later), **stripping the signature fails** once the copy carries a `com.apple.provenance` extended attribute (attached by Gatekeeper after download). A bundle with a stripped seal but a provenance tag will have **every binary inside SIGKILLed** (exit 137) on launch, and macOS will report *"CrossOver_Endfield_Patch is damaged and can't be opened"*.

Re-sealing the **outer bundle only** with `--preserve-metadata=entitlements`:
- Keeps CodeWeavers' Developer ID signatures on nested binaries (`wineloader`, `wineserver`, Python.framework, Sparkle.framework)
- Preserves entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic)
- Allows the ad-hoc-signed `ntdll.so` to load (the main executable has `com.apple.security.cs.disable-library-validation`)
- Keeps Apple's signatures on GPTK's `D3DMetal.framework` / `libd3dshared.dylib` (copied with `ditto --noextattr`)

---

## The `LC_RPATH` Fix: Critical for D3DMetal

CrossOver applies the bottle's graphics backend (`CX_GRAPHICS_BACKEND=d3dmetal|dxmt|dxvk`) **per-process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` `dlopen`s at process start.

`cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves a `dlopen`'d library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`.

**CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64`**; our minimal Wine build's `ntdll.so` only had `@loader_path/`. Without the fix, `cxcompatdb.so` silently fails to load, no backend is applied, and D3D11 falls through to wined3d (which then fails with `80004005` — "failed to create device and context").

The `install_name_tool` command above bakes the correct rpath into the patched `ntdll.so`.

---

## Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier = com.codeweavers.CrossOver`, macOS Launch Services considers both the original `CrossOver.app` and `CrossOver_Endfield_Patch.app` interchangeable. Bottle-created program launchers (which launch via `Menu Helper` / `Bottle Helper`) will frequently delegate to the **original** CrossOver.app, bypassing the patched Wine modules and causing an instant crash.

The script (and Patcher.app) change the bundle identifier to **`com.codeweavers.CrossOvEF`** (25 characters, byte-identical length to stock) and patch the seed launcher templates (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) to target this identifier. Newly created launchers from the patched app will always route to it.

---

## Verification Checklist

After deployment, verify the patched app is correct:

```bash

# 1. Code signature verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app

# 2. Bundle identifier changed

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier

# → com.codeweavers.CrossOvEF

# 3. Patched modules present and signed

codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/kernel32.dll
codesign -dv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe

# 4. ntdll.so has the lib64 rpath

otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH

# Should show @loader_path/../../../lib64

```text

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened" / Binaries killed with exit 137

**Cause:** The bundle's signature seal is missing or broken, and the copy has a `com.apple.provenance` xattr.

**Fix:**
1. Click **Cancel** (not *Move to Trash*) on the dialog
2. Re-run `./scripts/swap-into-crossover.sh` (it moves any old copy macOS won't let it delete to the Trash)
3. If you edited files inside the patched app by hand, re-seal it:
   ```bash
   xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
   xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```python

### ACE "driver error 13" Returns

**Cause:** The patched `ntdll.so` / `ntoskrnl.exe` aren't loading.

**Check:**
- Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not the stock `CrossOver.app`
- Confirm the swap paths are correct (see verification checklist above)
- Check `WINEDEBUG=+ntoskrnl,+module` logs for `import_dll` warnings

### Clicking a Bottle's Program Opens the Stock CrossOver

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching stays bound to the stock app.

**Fix:**
1. Quit both CrossOver apps
2. Delete stubs under `~/Applications/CrossOver/…`
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically)

### Wine Program Returns Status 11 with Only `msync:` Lines in Error Dialog

**Cause:** The CrossOver error dialog truncates the useful part. The two `msync:` lines are normal wineserver startup output (they appear on successful runs too).

**Fix:** Run the same program through the patched app's wine from Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
Status `11` = macOS `SIGSEGV` (Wine-side crash). Include macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in reports.

---

## GUI Alternative: FineWine Patcher.app

The [FineWine Patcher.app](../patcher-app/README.md) provides a graphical interface that performs the same module swap, optional GPTK4 integration, code-signing, and verification without requiring developer tools. It also offers an **Automated Setup…** workflow that handles the entire fresh install (patched copy → bottle creation → Gryphline installer launch).

---

## Related Documentation

- [Building CrossOver Wine](04-building-crossover-wine.md) — Build the patched Wine from source
- [Installation Guide](../installation.md) — Full user-facing setup guide
- [Graphics & Performance](../graphics-performance.md) — Backend selection, GPTK4, DXMT
- [Troubleshooting](../troubleshooting.md) — Common failures and fixes
- [The Working Solution](13-working-solution.md) — End-to-end story including the rpath discovery
- [Patcher App README](../patcher-app/README.md) — GUI tool documentation

---

## License Note

The swapped modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are modifications to **Wine** and are **LGPL-2.1-or-later**. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](../patches/README.md) for details.

The deployment scripts and this documentation are **MIT-licensed**.
