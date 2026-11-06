# Swapping into CrossOver — Engineering Reference

## Page: `swapping_into_crossover`

> **Engineering Reference** — Endfield_FineWine wiki

This document provides comprehensive engineering guidance for swapping a custom-patched Wine build into CrossOver.app on Apple Silicon macOS. It covers the full deployment pipeline, code-signing requirements, bundle identifier management, and troubleshooting for the Endfield_FineWine project.

---

## 1. Overview

The **swapping_into_crossover** process replaces CrossOver's native Wine modules with patched equivalents that enable Arknights: Endfield to run on Apple Silicon macOS. This involves:

- Building a minimal 64-bit-only Wine from CrossOver source
- Swapping three core modules into a CrossOver copy:
  - `ntdll.so` — Rosetta 2 signal handling fixes, NOP skip, QPC timing
  - `kernel32.dll` — `KiUser*Dispatcher` int3 spoof
  - `ntoskrnl.exe` — 17 `ntoskrnl.exe` em-backports for ACE anti-cheat
- Code-signing the modified bundle for macOS execution
- Managing bundle identifiers to isolate patched and stock CrossOver environments
- Creating and configuring the game bottle

> **⚠️ Critical:** The patched CrossOver must be **26.3** (matching the build's Wine 11.0 ABI). CrossOver 27+ may have different module expectations.

---

## 2. Prerequisites

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |

### Dependencies (Homebrew)

```bash
brew install bison gnutls mingw-w64 pkg-config

# Verify bison version

which bison    # Must NOT be /usr/bin/bison
```bash

---

## 3. Build the Patched Wine

Build a minimal 64-bit-only Wine under Rosetta 2 host:

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

### Build Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

---

## 4. Deploy into CrossOver — Scripted (Recommended)

The script automates the full deployment pipeline:

```bash
./scripts/swap-into-crossover.sh
```python

### What This Script Does

1. **Copies** `/Applications/CrossOver.app` into a staging folder
2. **Swaps in the patched modules** (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. **Re-seals** the whole bundle with an ad-hoc signature
4. **Verifies** the bundle before moving it into place
5. **Moves** it into place as `/Applications/CrossOver_Endfield_Patch.app`

### Customizing the Script

```bash

# Point to a specific GPTK directory (for D3DMetal 4 upgrade)

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Skip the app patch phase (if app already exists)

MOD_CHAIN=1 SKIP_APP_PATCH=1 ./scripts/swap-into-crossover.sh

# Run only the mod chain phase

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```python

### Script Environment Variables

| Variable | Default | Description |
|---|---|---|
| `MOD_CHAIN` | `0` | Opt-in for mod-chain (EFMI) support |
| `MOD_BOTTLE` | `Arknights Endfield` | Bottle name |
| `MOD_APP` | `$DEST_APP` | The patched app just created |
| `MOD_IMPORTER` | `` | Optional explicit EFMI folder override |
| `MOD_CHAIN_MODE` | `path` | `"path"` (Z:\\ absolute) \| `"copy"` (stage next to EFMI) |
| `SKIP_APP_PATCH` | `0` | Skip app repatching if already done |

---

## 5. Deploy into CrossOver — Manual

For auditability or custom workflows:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal),

# then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's

# entitlements are kept) and verify it BEFORE the first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why Re-Seal Instead of Stripping the Seal

A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed. Re-sealing preserves CodeWeavers' nested signatures and the app's entitlements.

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

### Manual Mod Chain (EFMI) Support

If applying mod-chain support alongside the swap:

```bash

# After the app is fully assembled and signed

MOD_CHAIN=1 ./scripts/swap-into-crossover.sh
```bash

This optional phase (env-gated) edits EFMI's `d3dx.ini` to add `[System] proxy_d3d11` pointing at CrossOver's backend `d3d11.dll`, enabling 3DMigoto mod chaining.

---

## 6. Code-Signing & SIP Considerations

### SIP Does Not Protect `CrossOver.app`

> **✅ Confirmed:** SIP filesystem protection in `/Applications` covers only Apple's *preinstalled* apps. User-installed apps like CrossOver are freely modifiable with normal permissions.

### Two Approaches for Code-Signing

#### Approach A: Strip the Signature (CXPatcher Pattern)

```bash

# Remove quarantine and Finder info

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app

# Strip code signature (moves CodeResources and _CodeSignature)

# This is what CXPatcher does by default

```bash

**⚠️ Failure Mode:** If the copy carries a `com.apple.provenance` xattr (attached by macOS after Gatekeeper-checks post-download), stripping only works while the copy has no provenance xattr. After the first launch, macOS tags the bundle with `com.apple.macl` and blocks further edits.

#### Approach B: Ad-Hoc Re-Sign the Whole Bundle

```bash

# On a fresh copy that has never been launched (script stages in $TMPDIR, then mv's it into place)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app

# Ad-hoc re-sign the outer bundle only (preserves nested CodeWeavers signatures)

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app

# Verify before first launch

codesign --verify --deep --strict CrossOver_Endfield_Patch.app && echo "patched app verifies"
```bash

**Why This Works:** Nested binaries keep CodeWeavers' Developer ID signatures. The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them. GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.

### Verified Recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4)

```bash

# Fresh copy (never launched)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd com.apple.FinderInfo CrossOver_Endfield_Patch.app

# Ad-hoc re-sign outer bundle only

codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app

# Verify

codesign --verify --deep --strict CrossOver_Endfield_Patch.app && echo "patched app verifies"
```text

---

## 7. Bundle Identifier Separation & Launcher Seed Templates

### Changing the Bundle Identifier

To isolate the patched environment from stock CrossOver:

1. Change `CFBundleIdentifier` in `Contents/Info.plist` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length to stock `com.codeweavers.CrossOver`)

2. Patch the seed launcher templates:
  - Unpack `Contents/Resources/Menu Helper.cpbz2` and `Bottle Helper.cpbz2`
  - Patch their internal `Contents/Info.plist` and `Contents/MacOS/Bottle Helper` binary to target `com.codeweavers.CrossOvEF`
  - Re-sign ad-hoc and repack

3. Newly created app launchers from the patched CrossOver automatically target `com.codeweavers.CrossOvEF`, ensuring they always launch with the patched build.

### Menu Helper Replacement

The `Menu Helper` binaries are replaced rather than patched. Each is now a short script (`scripts/lib/menu-helper.sh`) that runs the launcher's `CrossOverHelperCommand`, for three reasons:

- CrossOver refreshes every bottle's launchers from whichever copy ran last, so a hardcoded bundle ID sends all bottles to that copy. The `.lnk` a launcher runs already names the right copy for its bottle.
- CrossOver ARM's `Menu Helper arm64` is laid out like Wine's loader, with a custom `__PAGEZERO` and a `WINE_TOP_DOWN` segment. macOS kills it at exec unless it keeps CodeWeavers' signature and `com.apple.developer.cross-architecture-support` entitlement, and an ad-hoc signature fails even on the unmodified bytes.
- The x86_64 `Menu Helper` would otherwise need Rosetta on a Mac using the ARM copy.

### Bottle Helper

`Bottle Helper` opens CrossOver itself, so it stays a patched binary.

---

## 8. Bottle Structure (for Reference)

### Default Location

`~/Library/Application Support/CrossOver/Bottles/<name>/`

### Per-Bottle Files

- `cxbottle.conf` — bottle configuration
- `*.reg` — Windows registry hives
- `drive_c` — Windows drive emulation
- `dosdevices` — DOS device mappings (e.g., `z:` → `/`)
- `cxassoc.conf` — application associations
- `cxmenu.conf` — menu configuration
- `cxnsplugin.conf` — NSPlugin configuration
- `desktopdata` — desktop settings
- `windata` — window data

### Bottle-Path Override

`Contents/SharedSupport/CrossOver/etc/CrossOver.conf` → `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`.

### User-Space Spoofs

Applied per-bottle in the `*.reg
