# Swapping Into CrossOver

> **Engineering Reference** · Endfield_FineWine
>
> How the patched Wine modules are deployed into a copy of `CrossOver.app`, why the swap is surgical rather than wholesale, and how the resulting bundle is re-sealed so macOS will run it.

---

## Overview

Endfield_FineWine does not ship a full Wine build. It builds a **minimal, 64-bit-only Wine** from CrossOver's own source, then copies **only the modules that carry the anti-cheat and Rosetta fixes** into a duplicate of the installed `CrossOver.app`. Everything else — graphics backends, audio, fonts, TLS, window management — stays as CodeWeavers shipped it.

The result is a second application bundle:

```bash
/Applications/CrossOver.app                  ← stock, untouched
/Applications/CrossOver_Endfield_Patch.app   ← patched copy
```bash

The patched copy is what you launch, and what must create the game's bottle (see [Bottle creation](#bottle-creation-and-launcher-routing)).

```mermaid
flowchart LR
    A["/Applications/CrossOver.app<br/>(stock, 26.3)"] -->|ditto| B["staging copy<br/>$TMPDIR/…"]
    C["build/wine-build64<br/>(patched modules)"] -->|cp| B
    B -->|install_name_tool<br/>+ codesign| D["re-sealed bundle"]
    D -->|mv| E["/Applications/<br/>CrossOver_Endfield_Patch.app"]
    E -->|launch| F["Arknights Endfield bottle"]
```bash

---

## Why a surgical swap

A full replacement of CrossOver's Wine tree is not practical:

| Constraint | Consequence |
|---|---|
| CrossOver bundles proprietary components (custom Clang, graphics runtimes, CodeWeavers patches) | A from-scratch build cannot reproduce them |
| `win32on64` needs CodeWeavers' patched LLVM | Not obtainable for current releases (see [04 — Building CrossOver Wine](04-building-crossover-wine.md)) |
| Endfield is **64-bit only** | A 64-bit-only build with the stock toolchain is sufficient |
| The anti-cheat fixes live in a handful of files | Only those files need replacing |

So the build is deliberately **minimal** (no bundled fonts, TLS, or graphics libraries), and the swap is limited to the modules listed below. CrossOver supplies everything the minimal build omits.

> [!NOTE]
> The minimal build's `ntdll.so` does **not** carry CrossOver's `LC_RPATH`. That is not cosmetic — it silently disables the graphics backend. See [The `LC_RPATH` fix](#the-lc_rpath-fix).

---

## What gets swapped

### Core modules (the anti-cheat set)

| Module | Destination inside the bundle | Carries |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes (`0F 1F` NOP skip, `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`) and the `NtDelayExecution` QPC timing loop |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` `int3` spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | The `ntoskrnl.exe` em-backports, ACE-CORE imports, MDL implementations, and notify routines |

### ACE-CORE additions

The late-2026 `ACE-CORE*.sys` driver required three more modules. These are installed by the same swap:

| Module | Destination | Why |
|---|---|---|
| `lsass.exe` | `lib/wine/x86_64-windows/lsass.exe` | ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one. **New file** — stock CrossOver has none |
| `wineboot.exe` | `lib/wine/x86_64-windows/wineboot.exe` | Starts the `lsass.exe` stub at bottle boot |
| `wineserver` | `bin/wineserver` **and** `CrossOver-Hosted Application/wineserver` | Kernel-object constructors for `Token` and `Directory` types. This is a **server** change, so the binary must be replaced, not just a DLL |

> [!IMPORTANT]
> The `wineserver` replacement is the one module whose effect is invisible unless the binary is actually swapped. CrossOver ships the same binary at two paths; both must be replaced and ad-hoc signed.

### Source paths in the build tree

```python
build/wine-build64/dlls/ntdll/ntdll.so
build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
build/wine-build64/programs/lsass/x86_64-windows/lsass.exe
build/wine-build64/programs/wineboot/x86_64-windows/wineboot.exe
build/wine-build64/server/wineserver
```text

---

## Prerequisites

| Requirement | Detail |
|---|---|
| **CrossOver 26.3** | The swapped modules must match the build's Wine 11.0 ABI. The script refuses other versions |
| **A completed build** | `./scripts/build-wine.sh all` must have produced `build/wine-build64/` |
| **Apple Silicon + Rosetta 2** | The patched Wine is x86_64 |
| **macOS 15+** | Tested on 26.5 and 27.0 |
| **No SIP changes needed** | SIP protects only Apple's preinstalled apps in `/Applications`; user-installed apps like CrossOver are freely modifiable |

---

## Deployment — scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

The script performs the whole sequence:

1. Copies `/Applications/CrossOver.app` into a staging directory under `$TMPDIR`.
2. Moves the stock modules aside as `*.cxorig` backups.
3. Copies the patched modules in.
4. Adds the `lib64` rpath to `ntdll.so` and ad-hoc signs it.
5. Optionally installs GPTK4 / D3DMetal if `GPTK_DIR` points at a mounted DMG.
6. Strips quarantine and FinderInfo xattrs.
7. Re-seals the outer bundle ad-hoc, preserving entitlements.
8. Verifies with `codesign --verify --deep --strict`.
9. Moves the finished bundle into `/Applications/CrossOver_Endfield_Patch.app`.

### Useful environment variables

| Variable | Effect |
|---|---|
| `GPTK_DIR` | Path to a mounted GPTK DMG's `redist/lib/external`; installs D3DMetal 4 |
| `SKIP_GPTK=1` | Rebuild with the stock D3DMetal 3.0 instead |
| `MVK_VER` | Pin a specific MoltenVK release (default 1.4.2) |
| `MOD_CHAIN=1` | Also apply the EFMI mod-chain `d3dx.ini` edit (see [mod-injection/08](mod-injection/08-patcher-integration-plan.md)) |
| `SKIP_APP_PATCH=1` | Run only the mod-chain step, skipping the app rebuild |

### GUI equivalent

The **FineWine Patcher.app** performs the same module swap and re-seal without developer tools. Its **Create Patched Copy…** button produces the patched app on its own; **Automated Setup…** additionally creates the bottle and starts the installer. See [patcher-app/README.md](../patcher-app/README.md).

---

## Deployment — manual (auditable)

Use this when you want to see exactly what changes, or when the script's staging behaviour is inconvenient.

### 1. Copy the app

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"
```bash

`ditto --noextattr --noqtn` preserves Apple's signatures on nested frameworks (notably `D3DMetal.framework`) while dropping extended attributes that would break re-sealing.

### 2. Swap the modules

```bash

# Back up the originals

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe \
         x86_64-windows/wineboot.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy the patched modules in

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
cp "$B/programs/wineboot/x86_64-windows/wineboot.exe" "$CXR/lib/wine/x86_64-windows/wineboot.exe"

# lsass.exe is a NEW file — stock CrossOver has none

cp "$B/programs/lsass/x86_64-windows/lsass.exe"       "$CXR/lib/wine/x86_64-windows/lsass.exe"

# wineserver lives at two paths

cp "$B/server/wineserver" "$CXR/bin/wineserver"
cp "$B/server/wineserver" "$CXR/CrossOver-Hosted Application/wineserver"
```bash

> [!TIP]
> Use `mv` + `cp` rather than overwriting in place. Overwriting a signed Mach-O in place leaves the kernel's cached signature stale, and the process is killed with `Code Signature Invalid` when the library loads.

### 3. Fix the rpath and sign `ntdll.so`

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### 4. Re-seal the outer bundle

```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo  "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> **Verify before the first launch.** A bundle with a broken seal is reported as *"damaged and can't be opened"*, and every binary inside it is killed with exit 137. Once that happens macOS also tags the bundle with `com.apple.macl` and blocks further edits inside it — you must move the whole bundle to the Trash and start over.

---

## The `LC_RPATH` fix

This is the single most easily-missed step, and its failure mode is misleading.

### What happens without it

CrossOver applies the bottle's graphics backend **per process** through `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` `dlopen`s at process start. `cxcompatdb.so` depends on `@rpath
