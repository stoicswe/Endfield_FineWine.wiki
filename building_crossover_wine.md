# Building CrossOver Wine — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable · **Last verified:** CrossOver 26.3 / Wine 11.0 on Apple Silicon macOS 26–27

This page documents how to build the custom Wine used by Endfield_FineWine. The build produces a **64-bit-only x86_64 Wine** that runs under Rosetta 2 on Apple Silicon. Only three core modules are patched and swapped into a licensed copy of CrossOver 26.3; everything else (graphics, audio, windowing, fonts, TLS) remains stock CodeWeavers binaries.

If you are looking for the end-user installation flow, see [Installation & setup](../installation.md). If you are looking for the patch inventory, see [patches/README.md](../patches/README.md).

---

## 1. Overview

Arknights: Endfield requires Wine modifications that stock CrossOver does not ship:

| Component | What it fixes | Origin |
|---|---|---|
| `ntdll.so` | Rosetta 2 signal handling: multi-byte `0F 1F` NOP skip + privileged-instruction (`mov cr3`) exception classification | Endfield_FineWine (novel discovery) |
| `kernel32.dll` | `KiUserApcDispatcher` / `KiUserCallbackDispatcher` int3 stub spoof (tpshell / VMProtect workaround) | dw-proton |
| `ntoskrnl.exe` | 17 backported NT kernel routines ACE’s driver calls | dw-proton (Etaash Mathamsetty et al.) |

Instead of rebuilding all of CrossOver (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit Wine** and swap only these three modules into a copy of CrossOver 26.3.

> **Architecture note:** On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Rosetta 2**. The dw-proton int3 hack is `#ifdef __x86_64__`, so it only compiles into an x86_64 Wine — exactly what this build produces. See [03 — CrossOver Wine Architecture](../project-information/03-crossover-wine-architecture.md) and [07 — Rosetta 2 & Windows Spoofing](../project-information/07-rosetta-and-windows-spoofing.md).

---

## 2. Prerequisites

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** specifically. The swapped modules must match this build’s Wine 11.0 ABI. A licensed install from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree. |
| **Build time** | ~20–60 minutes depending on machine. |

### Homebrew dependencies

```bash
brew install bison mingw-w64 meson pkg-config
```python

> **Important:** Homebrew’s `bison` must be **≥ 3.0** and must come **before** macOS’s system bison (2.3) on `PATH`. Verify with `which bison` — it must not be `/usr/bin/bison`. Configure fails with “Your bison version is too old” otherwise, often after a long build.

---

## 3. Build Environment

The build runs under `arch -x86_64` (Rosetta 2 host) and uses the **standard toolchain** (Apple/Homebrew clang + mingw-w64). You do **not** need CodeWeavers’ patched `cx-llvm` or `win32on64`, because Endfield is 64-bit only.

### Why no `win32on64` / `cx-llvm`?

- `win32on64` exists only to run 32-bit Windows code inside a 64-bit macOS process. Endfield (`Endfield.exe`, `EndfieldBase.dll`, and all game DLLs) is 64-bit only.
- The prebuilt `cx-llvm` Homebrew bottle is no longer available (see [GabLeRoux issue #51](https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder/issues/51)), and the CrossOver 26.3 source tarball does not bundle clang/LLVM.
- A 64-bit-only Wine configures and builds with stock clang, sidestepping the unavailable patched compiler entirely.

---

## 4. Step-by-Step Build

From the repository root:

### One-shot build (recommended)

```bash
./scripts/build-wine.sh all
```bash

This runs, in order: `deps` → `fetch` → `apply` → `configure` → `build`.

### Step-by-step (for debugging or iteration)

```bash

# 1. Install Homebrew dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# 3. Apply all 24 patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure: 64-bit-only, under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```yaml

### What the build produces

The build tree is intentionally minimal — no bundled fonts, TLS, or graphics libraries. The relevant outputs live under `build/wine-build64/`:

| Artifact | Purpose |
|---|---|
| `dlls/ntdll/ntdll.so` | Patched Unix-side ntdll (Rosetta fixes + QPC timing) |
| `dlls/kernel32/x86_64-windows/kernel32.dll` | Patched kernel32 (int3 dispatcher spoof) |
| `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | Patched ntoskrnl (17 em-backports) |

---

## 5. Applying Patches

The patch set lives in `patches/x64/`. The build script applies them automatically, but you can inspect or re-apply manually:

```bash

# List the patch series

ls patches/x64/stage1-macos/
ls patches/x64/stage2-dwproton/

# Re-apply all patches to a fresh source tree

cd build/wine-src
git apply ../patches/x64/stage1-macos/*.patch
git apply ../patches/x64/stage2-dwproton/*.patch
```text

### Patch groups

| Group | Contents |
|---|---|
| `stage1-macos/` | The two Rosetta 2 signal-handling fixes in `signal_x86_64.c` (NOP skip, privileged-instruction classification). |
| `stage2-dwproton/` | The dw-proton port: `kernel32` int3 spoof, `ntdll` QPC `NtDelayExecution`, and the 17 `ntoskrnl.exe` em-backports. |
| `ace-core/` | (Optional, staged) Fixes for the Oct-2026 `ACE-CORE` regression — `DriverInit` return-address kernel-bit check, `lsass.exe` stub, MDL/section-view implementations, and kernel object constructors. See [14 — The ACE-CORE regression](../project-information/14-ace-core-regression.md). |

For a full inventory with provenance and licensing, see [patches/README.md](../patches/README.md).

---

## 6. Deploying into CrossOver

The built Wine is not used standalone. It is swapped into a copy of CrossOver 26.3 so the game runs under CrossOver’s bottles, D3DMetal, and graphics stack.

### Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This:

1. Copies `/Applications/CrossOver.app` into a staging folder (never touches the original).
2. Swaps in the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), moving originals aside as `.cxorig` backups.
3. Optionally installs GPTK4 / D3DMetal 4 if `GPTK_DIR` points at a mounted Apple Game Porting Toolkit DMG.
4. Fixes `ntdll.so`’s `LC_RPATH` so `cxcompatdb.so` can load `libgnutls.30.dylib` from CrossOver’s `lib64/`.
5. Re-seals the bundle with an ad-hoc code signature (`--preserve-metadata=entitlements`).
6. Verifies the signature deeply before first launch.
7. Moves the result to `/Applications/CrossOver_Endfield_Patch.app`.

### Manual deployment (for auditing)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver (26.3 only) so the original stays intact

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap the three patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix LC_RPATH so cxcompatdb -> libgnutls resolves

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle and verify BEFORE first launch

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo  "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the signature:** Stripping the seal only works while the copy has no `com.apple.provenance` extended attribute. Once macOS tags the bundle, every binary inside is SIGKILLed on launch (exit 137). Re-sealing the outer bundle ad-hoc works either way and keeps CodeWeavers’ nested signatures intact. See [05 — Swapping into CrossOver](../project-information/05-swapping-into-crossover.md).

---

## 7. The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver’s `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves `@rpath` through the **calling image** — in this case, `ntdll.so`. Because the minimal build did not carry CrossOver’s custom rpath, `cxcompatdb.so` silently failed to load, falling back to WineD3D and producing error `0x80004005` (DirectX device creation failure).

The fix (automated in `swap-into-crossover.sh`):

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

After this, every process logs:

```text
set_graphics_backend using d3dmetal as the graphics backend
```bash

---

## 8. Verification

### Verify the build compiled

```bash

# Check the patched modules exist and are non-empty

ls -lh build/wine-build64/dlls/ntdll/ntdll.so
ls -lh build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll
ls -lh build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe

# Verify Wine version strings (optional)

build/wine-build64/wine --version
```bash

### Verify the patched CrossOver bundle

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
spctl -a -vv /Applications/CrossOver_Endfield_Patch.app
```bash

### Verify the swap took effect

Launch the patched app and check that the bottle’s backend is applied:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --debugmsg +process --version
```bash

Look for `set_graphics_backend using d3dmetal as the graphics backend` in the log.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `configure` fails: “Your bison version is too old” | System bison (2.3) is ahead of Homebrew bison on `PATH` | Put `/opt/homebrew/bin` first: `export PATH="/opt/homebrew/bin:$PATH"` |
| `make` fails on `clang` assembler errors | `x86_64_CC` not set for ARM64EC objects | Set `x86_64_CC=clang` when configuring
