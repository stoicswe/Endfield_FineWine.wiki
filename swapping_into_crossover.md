# Swapping into CrossOver

> **Engineering Reference** · Endfield_FineWiki
>
> This page documents how to deploy a custom-built, patched Wine into a copy of CodeWeavers CrossOver so that **Arknights: Endfield** can run under the patched modules on Apple Silicon macOS. It covers both the scripted (recommended) and manual deployment methods, code-signing and bundle sealing requirements, bundle-identifier isolation, and troubleshooting.

---

## 1. Overview

CrossOver is a commercial Wine distribution from CodeWeavers. Its Wine portions are governed by **LGPL-2.1**, which is why the source must be published, but the application bundle itself is proprietary and code-signed. To run Endfield, we cannot simply replace the whole CrossOver app — we build a **minimal 64-bit-only Wine** with the Endfield patches applied, then **surgically swap only the three patched core modules** into a copy of `CrossOver.app`. CrossOver continues to provide everything else (graphics backends, fonts, TLS, window management, D3DMetal/GPTK).

### The headline

> **SIP does not protect `CrossOver.app`, so you do not need `csrutil disable` to patch it.** SIP filesystem protection in `/Applications` covers only Apple's preinstalled apps (Safari, Terminal, Console, App Store, Notes, …). User-installed apps like CrossOver are freely modifiable with normal permissions.
>
> The real barriers are **(1) code-signing integrity** of the bundle and **(2) Gatekeeper/quarantine**. Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`), and macOS will refuse to launch or will SIGKILL binaries inside a bundle whose seal is broken.

---

## 2. What gets swapped

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a minimal Wine and swap **only three core modules**:

| Patched module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, `0F 1F` NOP skip, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions (ACE driver support) |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal Wine build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 3. Prerequisites

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). The swapped modules must match this build's Wine 11.0 ABI. |
| **Patched Wine build** | Output of `./scripts/build-wine.sh all` (see [04 — Building CrossOver Wine from Source](04-building-crossover-wine.md)). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10–60 min depending on hardware. |

---

## 4. Method 1 — Scripted deployment (recommended)

The [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) script automates the entire process:

1. Copies `/Applications/CrossOver.app` into a staging folder (must be **26.3**, matching the build).
2. Swaps in the 3 patched modules (moving originals aside as `.cxorig` backups).
3. Injects the `@loader_path/../../../lib64` rpath into `ntdll.so`.
4. Optionally replaces D3DMetal with Apple's GPTK4 payload if `GPTK_DIR` is set.
5. Changes `CFBundleIdentifier` to `com.codeweavers.CrossOvEF` so bottle launchers route to the patched app.
6. Re-seals the bundle with an ad-hoc signature (`--preserve-metadata=entitlements`).
7. Removes quarantine and FinderInfo attributes.
8. Verifies the bundle with `codesign --verify --deep --strict`.
9. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Basic usage

```bash

# From the repository root, after building patched Wine:

./scripts/swap-into-crossover.sh
```bash

### With GPTK4 (optional, recommended for best performance)

Mount Apple's *"Evaluation environment for Windows games …"* DMG first, then point the script at its `redist/lib/external` folder:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

> Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it. The script reads the DMG you supply and never bundles it.

### Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `GPTK_DIR` | Path to GPTK `redist/lib/external` for D3DMetal replacement | `~/Downloads/GPTK_4/redist/lib/external` |
| `SKIP_GPTK` | Set to `1` to skip GPTK and use stock D3DMetal 3.0 | unset |
| `NO_UI` | Force plain log output instead of the terminal dashboard | unset |

Full output of every step is always written to `build/<step>.log`.

---

## 5. Method 2 — Manual deployment

Use the manual method if you want to audit each step, or if the scripted path fails for environment-specific reasons.

### Step 1 — Copy CrossOver

```bash

# Must be CrossOver 26.3; the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

### Step 2 — Swap the 3 patched modules

Move the originals aside as backups, then copy in the patched builds:

```bash
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### Step 3 — Fix the rpath in `ntdll.so`

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 4 — Ad-hoc sign the swapped module

```bash
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### Step 5 — Re-seal the outer bundle

Editing the app broke its seal. Re-seal the **outer bundle only** (nested CodeWeavers signatures and entitlements are preserved):

```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE the first launch — a bundle with a broken seal gets flagged

# as "damaged" and every binary in it is killed.

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Do not** just delete the seal or strip signatures entirely (the CXPatcher approach). On current macOS, a stripped bundle with a `com.apple.provenance` xattr will have every binary inside SIGKILLed (exit 137) on first exec.

---

## 6. Code-signing & bundle sealing deep dive

### Why re-seal instead of stripping

CXPatcher strips the bundle signature by default (moves/disables `Contents/CodeResources` and `Contents/_CodeSignature`) and does **not** re-sign. That works only while the copy has no `com.apple.provenance` extended attribute. Once macOS attaches provenance (observed with shells spawned by non-Apple terminal agents), a stripped bundle fails at first exec:

- `wineserver --version` exits `137` (SIGKILL), even for unmodified binaries.
- A *"CrossOver_Endfield_Patch is damaged and can't be opened"* dialog appears on every attempt.
- After the first failure, macOS tags the bundle with `com.apple.macl` and blocks further edits inside it.

### Verified recipe (CrossOver 26.3.0 / macOS 27.0 / M4)

```bash

# On a fresh copy that has never been launched:

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app
```text

Key behaviors:

- Nested binaries keep CodeWeavers' Developer ID signatures. `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- Swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver PE files have none; the bundle seal covers them.
- The main executable keeps its entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic) but loses the hardened runtime: with runtime + an ad-hoc signature, library validation would reject CodeWeavers-signed frameworks. No restricted entitlements are involved, so an ad-hoc signature is allowed to carry them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.

---

## 7. Bundle identifier & launcher isolation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both `CrossOver.app` and `CrossOver_Endfield_Patch.app` interchangeable. Bottle-created app launchers (via `Menu Helper` or `Bottle Helper`) frequently delegate to the **original** `CrossOver.app`, bypassing the anti-cheat Wine modules and causing an instant crash.

### Isolation steps (performed by `swap-into-crossover.sh`)

1. **Change `CFBundleIdentifier`** in `Contents/Info.plist` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length to stock `com.codeweavers.CrossOver`).
2. **Patch the seed launcher templates** (`Contents/Resources/Menu Helper.cpbz2` and `Bottle Helper.cpbz2`): unpack, patch their internal `Info.plist` and `Contents/MacOS/Bottle Helper` binary to target `com.codeweavers.CrossOvEF`, re-sign ad-hoc, repack.
3. **Replace `Contents/MacOS/Menu Helper`** with a short wrapper script ([`scripts/lib/menu-helper.sh`](../../scripts/lib/menu-helper.sh)) that runs the launcher's `Cross
