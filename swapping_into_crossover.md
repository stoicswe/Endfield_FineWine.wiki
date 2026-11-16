# Swapping into CrossOver — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Page:** `swapping_into_crossover`
>
> This page documents how to deploy a custom-patched Wine build into a copy of CodeWeavers CrossOver on Apple Silicon macOS. It covers the scripted and manual swap procedures, code-signing and bundle sealing, bundle-identifier isolation, and verification steps required to run Arknights: Endfield under FineWine.

---

## 1. Overview

FineWine does not replace CrossOver wholesale. Instead, it builds a **minimal 64-bit-only Wine** and surgically swaps only the patched core modules into a copy of `CrossOver.app`. CrossOver continues to provide everything else — graphics backends (D3DMetal, DXMT, DXVK), fonts, TLS, window management, and the bottle infrastructure.

### Modules swapped

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (dw-proton port) |

> **Scope note:** This page covers the *deployment* of already-built patched modules. Building the patched Wine itself is documented in [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md). The full patch inventory is in [patches/README.md](../patches/README.md).

---

## 2. Prerequisites

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | Intel is not supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon, `/opt/homebrew` |
| **Patched Wine build** | `build/wine-build64/` | Produced by `scripts/build-wine.sh all` |
| **Disk / time** | ~5 GB build tree | Build ~10 min on a 10-core M4 |

---

## 3. Method A: Scripted Swap (Recommended)

The [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) script automates the entire deployment:

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Optionally installs Apple's GPTK4 / D3DMetal if `GPTK_DIR` points at a mounted DMG
4. Adds the `@loader_path/../../../lib64` rpath to `ntdll.so` so `cxcompatdb.so` loads
5. Re-seals the bundle with an ad-hoc signature
6. Verifies the bundle before first launch
7. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Basic usage

```bash
./scripts/swap-into-crossover.sh
```bash

### With GPTK4 / D3DMetal 4

Mount Apple's *"Evaluation environment for Windows games …"* DMG first, then point the script at its `redist/lib/external`:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python

> **Important:** GPTK is Apple's evaluation software — download it yourself from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). It is never bundled or redistributed by this project.

### Output

The script produces:

```text
/Applications/CrossOver_Endfield_Patch.app
```text

This is the app you must launch — **not** the stock `/Applications/CrossOver.app`.

---

## 4. Method B: Manual Swap (Auditable)

If you prefer to perform the swap by hand (for auditing, debugging, or custom workflows), follow these steps exactly.

### 4.1 Copy CrossOver

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Copy CrossOver (must be 26.3) so the original stays intact

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
```bash

### 4.2 Swap the three patched modules

Move the originals aside as backups (`.cxorig`), then copy the patched builds in:

```bash
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 4.3 Fix the `LC_RPATH` on `ntdll.so`

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal Wine build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Add the rpath so D3DMetal initializes correctly:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### 4.4 Re-seal the outer bundle

Editing binaries inside a signed `.app` invalidates the bundle seal. Under hardened runtime + library validation, macOS will kill binaries with exit 137 and report the app as "damaged."

```bash

# Remove quarantine and Finder metadata

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"

# Re-seal the outer bundle ad-hoc (keeps nested CodeWeavers signatures and entitlements)

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE the first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Do not just delete the seal.** A bundle with a broken seal gets flagged as damaged and every binary in it is killed.

---

## 5. Bundle Identifier Separation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both `CrossOver.app` and `CrossOver_Endfield_Patch.app` interchangeable. Bottle-created app launchers may delegate to the original `CrossOver.app`, bypassing the anti-cheat wine modules and causing an instant crash.

### Change the bundle identifier

In `Contents/Info.plist`, change:

```xml
<key>CFBundleIdentifier</key>
<string>com.codeweavers.CrossOvEF</string>
```html

This is 25 characters — byte-identical length to the stock `com.codeweavers.CrossOver`.

### Seed launcher templates

The seed launcher templates (`Contents/Resources/Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) must be unpacked, their internal `Contents/Info.plist` and `Contents/MacOS/Bottle Helper` binary patched to target `com.codeweavers.CrossOvEF`, re-signed ad-hoc, and repacked.

Newly created app launchers from the patched CrossOver automatically target `com.codeweavers.CrossOvEF`, ensuring they always launch with the patched build.

---

## 6. Verification Checklist

Before launching the game, confirm:

| Check | Command | Expected |
|-------|---------|----------|
| Bundle signature | `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app` | `satisfies its designated requirement` |
| Patched modules present | `ls /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so ...` | Files exist, not `.cxorig` backups |
| rpath on ntdll.so | `otool -l .../ntdll.so \| grep -A2 LC_RPATH` | `@loader_path/../../../lib64` |
| Bundle identifier | `defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info CFBundleIdentifier` | `com.codeweavers.CrossOvEF` |

---

## 7. Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Cause:** The patched bundle's signature seal is missing or broken. macOS attaches a `com.apple.provenance` xattr to files created by apps that were Gatekeeper-checked after download. With the seal stripped, every binary inside is SIGKILLed (exit 137).

**Fix:** Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. If you edited files inside the patched app by hand:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

Click **Cancel** (not *Move to Trash*) on the damaged dialog, then re-seal.

### ACE "driver error 13" returns

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock app instead of the patched one.

**Fix:** Verify the swap paths and confirm you launched `CrossOver_Endfield_Patch.app`.

### Bottle program opens the stock CrossOver

**Cause:** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created before patching stays bound to the stock app.

**Fix:** Quit both apps, delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher from `CrossOver_Endfield_Patch.app`.

### `d3d11: failed to create device and context (80004005)`

**Cause:** `cxcompatdb.so` failed to load because `ntdll.so` lacks the `lib64` rpath. The game falls back to wined3d, which can't provide the feature levels Unity asks for.

**Fix:** Add the rpath (see §4.3) and re-seal:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### Windows program returns exit code 11

Status `11` is what macOS reports for a process killed by `SIGSEGV` — a Wine-side crash, not an installer error. Run the same program through the patched app's wine from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

Include your macOS version and exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`) in any bug report.

---

## 8. Related Documentation

| Document | Relevance |
|----------|-----------|
| [installation.md](installation.md) | Full end-to-end setup: build, swap, bottle, install, launch |
| [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) | Building the patched Wine that gets swapped in |
| [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) | CrossOver Wine architecture, bundle layout, win32on64 |
| [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) | Source research document for this page |
| [13-working-solution.md](project-information/13-working-solution.md) | The complete working solution and deploy summary |
| [patches/README.md](../patches/README.md) | Wine patch inventory and licensing |
| [scripts/README.md](../scripts/README.md) | All build/swap/bottle/launch scripts |

---

## 9. References

- CXPatcher — <https://github.com/italomandara/CXPatcher> (proven pattern for editing the bundle and stripping the signature)
- CXPatcher Discussion #239 — <https://github.com/italomandara/CXPatcher/discussions/239> (no supported path for injecting low-level components)
- Gcenx/CrossOver-fixes — <https://github.com/Gcenx/CrossOver-fixes>
- Apple: About SIP — <https://support.apple.com/en-us/102149>
- CodeWeavers: change the bottle directory — <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac>
- CodeWeavers: advanced configuration — <https://support.codeweavers.com/advanced-crossover-mac-configuration>

---

> **Tip:** Prefer a GUI? The [FineWine Patcher.app](../patcher-app/README.md) does the same module swap + re-seal without any developer tools. The scripted path above is the reference implementation that the app mirrors.
