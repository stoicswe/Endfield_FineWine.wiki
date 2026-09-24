# Swapping Into CrossOver

## Overview

This page documents the process of getting a custom-patched Wine into `CrossOver.app` on Apple Silicon macOS. It covers the mechanisms used by CXPatcher, the actual binary swapping technique, code-signing requirements, and the verified recipe that works with CrossOver 26.2 on macOS 27.

> **Related docs:** [Building CrossOver's Wine from source](04-building-crossover-wine.md) · [Troubleshooting](troubleshooting.md) · [Graphics & performance](graphics-performance.md)

## The Headline

**SIP does not protect `CrossOver.app`, so you do not need `csrutil disable` to patch it.** SIP filesystem protection in `/Applications` covers only Apple's *preinstalled* apps (Safari, Terminal, Console, App Store, Notes, …). User-installed apps like CrossOver are freely modifiable with normal permissions.

The real barriers are:

1. **Code-signing integrity** of the bundle
2. **Gatekeeper/quarantine**

## What CXPatcher Does (and Does Not Do)

**CXPatcher** (`italomandara/CXPatcher`) is a SwiftUI drag-and-drop app that upgrades a *copy* of CrossOver with newer **graphics dependencies** — DXVK, D3DMetal/GPTK, MoltenVK, optionally DXMT.

### Mechanism

CXPatcher copies bundled replacement resources into the CrossOver tree via `safeResCopy` / `safeFileCopy`, renaming any pre-existing target to `<name>_orig` first. It disables files by renaming to `<name>_disabled`. It **strips the bundle's code signature by default** (`var removeSignaure = true`): it moves/disables `Contents/CodeResources` and `Contents/_CodeSignature` rather than re-signing. There is **no `codesign`/`xattr`/`spctl` call anywhere** in its source.

CXPatcher also overrides the bottle path to a `CXP`-prefixed folder (default `/Users/${USER}/CXPBottles`) by editing the embedded `CrossOver.conf`, and outputs **`CrossOver_patched.app`**, leaving the original untouched.

### Relevant Constants

```bash
SUPPORTED_CROSSOVER_VERSION = "23.7"
DEFAULT_CX_BOTTLES_PATH     = /Users/${USER}/CXPBottles
EXTERNAL_RESOURCES_ROOT     = /lib64/apple_gpt        # the GPTK / D3DMetal payload
WINE_RESOURCES_ROOT         = Crossover
```bash

### Target Paths

CXPatcher touches: `Contents/SharedSupport/CrossOver`, `/lib/wine/dxvk`, `/lib64/wine/dxvk`, `/lib64/libMoltenVK.dylib`, `/lib64/libMoltenVK-latest.dylib`, `/lib64/apple_gpt`, gstreamer dirs. Patched DLL names referenced: `d3d11`, `d3d12`, `dxgi`, `atidxx64`, plus wine core `ntdll.dll`, `kernelbase.dll`, `winegstreamer.dll`, `wineboot.exe`, `winecfg.exe`.

### ⚠️ CXPatcher Alone Is Insufficient for This Project

CXPatcher **does not replace the wine binary** or inject custom low-level components. Its maintainer confirmed (Discussion #239) there is **no supported path for injecting low-level components like ntsync**; a custom sync/kernel implementation requires **building a hybrid Wine**, not dropping in a DLL.

**Implication:** the ACE fixes we need — custom `ntoskrnl.exe` functions, the int3 `kernel32` hack, Wine-hiding — **cannot** be delivered via CXPatcher. You must build a custom `win32on64` Wine and swap the actual binaries/libraries.

CXPatcher is still useful as:

- A proven *pattern* for editing the bundle and stripping the signature
- The tool for the *graphics* layer (D3DMetal/DXMT/DXVK) once the game launches

## Swapping the Real Wine Binaries

This is a known community technique. Replace executables in `CrossOver.app/Contents/SharedSupport/CrossOver/bin` (e.g. `Gcenx/CrossOver-fixes` documents copying a rebuilt `wine64-preloader` in, "replace when prompted," as a Sonoma 14 fix). Also swap the `lib/wine` and `lib64/wine` PE + `.so` libraries for the custom build's equivalents.

⚠️ **Open question:** the exact filename manifest under `lib/wine` that must be replaced for a full swap (vs. just `bin/` preloaders) is not definitively documented. And whether swapping the whole Wine tree preserves D3DMetal/GPTK integration (which ships as a CrossOver-specific payload at `/lib64/apple_gpt`) is unverified — you may need to swap Wine but **keep** the `apple_gpt` payload.

## Code-Signing After Modification (Apple Silicon Specifics)

Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`). Under **hardened runtime + library validation**, replacement dylibs not signed by Apple or the **same Team ID** won't load.

Two approaches:

### (A) Strip the Signature

Remove/disable `Contents/CodeResources` + `Contents/_CodeSignature` so the loader falls back to unsigned-load behavior. This is what CXPatcher does.

### (B) Ad-hoc Re-sign the Whole Bundle

```bash
codesign --force --deep --sign - CrossOver_patched.app     # '-' = ad-hoc, no certificate
```bash

On **Apple Silicon every Mach-O must carry at least an ad-hoc signature to execute**, so (B) is the more robust route for swapped x86_64/arm64 binaries. If library validation blocks a swapped lib, the relevant entitlement is `com.apple.security.cs.disable-library-validation`.

Verify & de-quarantine:

```bash
codesign -dv --entitlements :- CrossOver_patched.app   # inspect signature + entitlements
spctl -a -vv CrossOver_patched.app                     # Gatekeeper assessment
xattr -drs com.apple.quarantine CrossOver_patched.app  # remove quarantine (or: xattr -cr)
```bash

## Verified Recipe (2026-09, CrossOver 26.2.0 / macOS 27.0 / M4)

### Approach (A) — Strip Only

**Fails** once the copy carries a `com.apple.provenance` xattr. macOS attaches it to files created by apps that were Gatekeeper-checked after download — observed here with a shell spawned by an AI coding agent; terminals such as iTerm2 or VS Code's should behave the same, while Terminal.app (an Apple app) isn't provenance-tracked, which is likely why (A) worked originally — and a provenance-tagged bundle has its signature checked at first exec. With the seal stripped, **every binary inside is SIGKILLed** (`wineserver --version` exits 137, even unmodified ones) and a *"CrossOver_Endfield_Patch" is damaged and can't be opened* dialog appears on every attempt. After that first failure macOS also tags the bundle with `com.apple.macl` and blocks further edits inside it (moving the whole bundle to the Trash still works).

### Approach (B) — Re-seal the Outer Bundle Ad-hoc

What works cleanly — and what `scripts/swap-into-crossover.sh` now does — is re-sealing **only the outer bundle**:

```bash

# on a fresh copy that has never been launched (the script stages it in $TMPDIR, then mv's it into place)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app   # else: "resource fork, Finder information, or similar detritus not allowed"
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```python

- Nested binaries keep CodeWeavers' Developer ID signatures. `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- The main executable keeps its entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic) but loses the hardened runtime: with runtime + an ad-hoc signature, library validation would reject the CodeWeavers-signed `Python.framework`/`Sparkle.framework`. No restricted entitlements are involved, so an ad-hoc signature is allowed to carry them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature ("Software Signing") when copied with `ditto --noextattr`.
- Replace swapped files with `mv`+`cp` rather than overwriting in place, and don't launch the bundle before it verifies — a failed first launch leaves it tagged and read-only.

## Scripted Swap (Recommended)

The `./scripts/swap-into-crossover.sh` script automates the entire process:

1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

Then run the game through `CrossOver_Endfield_Patch.app` (step 5 of the installation guide).

## Manual Swap Procedure

If you prefer to do it by hand (e.g. to understand or audit it):

```bash

# Copy CrossOver (must be 26.2) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are

# kept) and verify it BEFORE the first launch — a bundle with a broken seal gets flagged as

# "damaged" and every binary in it is killed. Don't just delete the seal.

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Patched Module Summary

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

Prefer a GUI? The [FineWine Patcher.app](../patcher-app/README.md) does the same module swap + re-seal without any developer tools.

## Bottle Structure (for Reference)

- Default: `~/Library/Application Support/CrossOver/Bottles/<name>/`
- Per-bottle files: `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`
- Bottle-path override: `Contents/SharedSupport/CrossOver/etc/CrossOver.conf` → `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`

The user-space spoofs (winecfg version, `HideWineExports` registry value) are applied **per-bottle** in the `*.reg` files — you can try them with **no rebuild**.

## Open Questions

- ~~Whether current CrossOver (25/26) requires ad-hoc re-sign after a binary swap, or whether signature-stripping still suffices on Sequoia/Tahoe Apple Silicon.~~ **Answered (2026-09):** stripping only works while the copy has no `com.apple.provenance` xattr; re-sealing the outer bundle ad-hoc works either way — see [Verified recipe](#verified-recipe-2026-09-crossover-2620--macos-270--m4).
- The definitive `lib/wine` swap manifest for a full custom-Wine swap.
- Whether a full Wine-tree swap preserves the `/lib64/apple_gpt` D3DMetal integration.
- Whether CrossOver ships hardened runtime + library validation on current versions (affects whether unsigned swapped libs load).

## Primary Sources

- CXPatcher — <https://github.com/italomandara/CXPatcher> (README, `Utils.swift`, `Config.swift`)
- CXPatcher Discussion #239 (ntsync / can't inject low-level components) — <https://github.com/italomandara/CXPatcher/discussions/239>
- Gcenx/CrossOver-fixes — <https://github.com/Gcenx/CrossOver-fixes>
- CodeWeavers: change the bottle directory — <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac>
- CodeWeavers: advanced config — <https://support.codeweavers.com/advanced-crossover-mac-configuration>
- Wikipedia: System Integrity Protection — <https://en.wikipedia.org/wiki/System_Integrity_Protection>
- Apple: About SIP — <https://support.apple.com/en-us/102149>
- HackTricks: dangerous entitlements — <https://book.hacktricks.wiki/en/macos-hardening/macos-security-and-privilege-escalation/macos-security-protections/macos-dangerous-entitlements.html>

## See Also

- [Building CrossOver's Wine from source](04-building-crossover-wine.md) — how to build the patched Wine
- [Troubleshooting](troubleshooting.md) — damaged bundle errors and fixes
- [Graphics & performance](graphics-performance.md) — D3DMetal, GPTK4, and backend selection
- [The working solution](13-working-solution.md) — the full story of what actually works
- [scripts/README.md](../scripts/README.md) — the swap script and other automation
