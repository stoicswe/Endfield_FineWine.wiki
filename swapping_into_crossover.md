# Swapping Modules into CrossOver

> **Engineering Reference** — how the FineWine Patcher gets a custom-built Wine into a copy of
> CrossOver without recompiling the whole application, why the surgical swap is used instead of a
> full replacement, and how the bundle is re-sealed so macOS will actually load it.

This page is the reference for `scripts/swap-into-crossover.sh` and the equivalent phase of
`patcher-app/` (`PatcherEngine.swift`). It documents the mechanism, the exact modules involved, the
code-signing and `rpath` requirements, and the failure modes that follow from getting any of those
wrong.

---

## Overview

Arknights: Endfield is blocked on macOS by three independent layers: the VMProtect/TenProtect
protector, the **ACE (Anti-Cheat Expert)** anti-cheat, and the graphics translation path. The fixes
for the first two live inside a handful of Wine modules. Rather than build and ship an entire
modified CrossOver — which bundles proprietary CodeWeavers components, a custom Clang, and graphics
runtimes — this project builds a **minimal, 64-bit-only Wine** and swaps **only the patched
modules** into a copy of CrossOver. Everything else (D3DMetal, fonts, TLS, window management) stays
as the stock CodeWeavers binaries.

The result is `/Applications/CrossOver_Endfield_Patch.app`. Your original `CrossOver.app` is never
modified.

```mermaid
flowchart LR
    SRC["/Applications/CrossOver.app<br/>(stock, licensed 26.3)"] -->|ditto copy| STAGE["Staging copy"]
    BUILD["build/wine-build64<br/>(minimal custom Wine)"] -->|swap 3–5 modules| STAGE
    GPTK["GPTK4 D3DMetal<br/>(optional)"] -->|replace payload| STAGE
    STAGE -->|ad-hoc re-seal + verify| DST["/Applications/CrossOver_Endfield_Patch.app"]
```html

---

## Why a surgical swap, not a full replacement

| Approach | What happens | Verdict |
|---|---|---|
| **Full custom-Wine tree** | Replace `bin/`, `lib/wine`, `lib64/wine` wholesale | ❌ Loses the CodeWeavers D3DMetal / GPTK payload, custom Clang thunks, and proprietary glue. Large, fragile, hard to keep signed. |
| **CXPatcher-style overlay** | Drop in newer graphics DLLs, strip the signature | ⚠️ Useful for the *graphics* layer only. **Cannot deliver the anti-cheat fixes** — its maintainer confirmed there is no supported path for injecting low-level components; it never replaces the `wine` binary. |
| **Surgical module swap** (this page) | Copy CrossOver, replace only the patched modules, re-seal | ✅ Keeps every stock component, changes only what the anti-cheat and Rosetta fixes require, and produces a verifiable bundle. |

The three load-bearing modules carry the two novel Rosetta 2 signal fixes, the `KiUser*Dispatcher`
spoof, the `NtDelayExecution` QPC timing change, and the `ntoskrnl.exe` backports. See
[Technical Architecture](technical.md) for what each fix does.

---

## The modules that get swapped

The base set is **three modules**. The later ACE-CORE regression work (October 2026) added a
**server binary and two more PE modules**, bringing the total to five for a fully current build.

| Module | Location inside CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (`0F 1F` NOP skip, `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3-stub spoof (defeats the tpshell dispatcher probe) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | Backported NT kernel functions ACE's driver calls |
| `wineboot.exe` | `lib/wine/x86_64-windows/wineboot.exe` | ACE-CORE: starts the `lsass.exe` stub ACE scans for |
| `lsass.exe` | `lib/wine/x86_64-windows/lsass.exe` | ACE-CORE: **new file** (stock CrossOver ships none) |
| `wineserver` | `bin/wineserver` **and** `CrossOver-Hosted Application/wineserver` | ACE-CORE: token/directory kernel-object routing (server-side, not a DLL) |

> [!NOTE]
> All modules except `lsass.exe` and `wineserver` are drop-in replacements of files CrossOver
> already ships (originals moved aside as `.cxorig`). `lsass.exe` is installed as a new file, and
> `wineserver` is replaced in **both** locations CrossOver uses.

The full patch inventory and provenance is in [patches/README.md](../patches/README.md).

---

## Prerequisites

| Requirement | Notes |
|---|---|
| **CrossOver 26.3** (licensed) | The swapped modules must match the build's Wine 11.0 ABI. A different point build can ship different modules even under the same `26.3` label. |
| **Apple Silicon Mac** | The custom Wine is x86_64 and runs under Rosetta 2. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **Built Wine** | `./scripts/build-wine.sh all` produces `build/wine-build64`. See [Building CrossOver Wine](04-building-crossover-wine.md). |
| **Xcode CLT** | `xcode-select --install` (for `codesign`, `install_name_tool`) |

---

## The swap, scripted (recommended)

The whole deploy is one command:

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules,
optionally installs GPTK4's D3DMetal (when `GPTK_DIR` points at it), re-seals the whole bundle with
an ad-hoc signature, verifies it, and moves it into place as
`/Applications/CrossOver_Endfield_Patch.app`.

To also install Apple's GPTK4 / D3DMetal 4 from a DMG you downloaded yourself:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

To rebuild with the stock D3DMetal 3.0 (skipping GPTK):

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

---

## The swap, manual (auditable)

If you prefer to do it by hand — to understand or audit each step — the equivalent is:

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then a signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and entitlements are kept),

# and verify BEFORE first launch — a broken seal gets flagged "damaged" and every binary killed.

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

For a current build that includes the ACE-CORE work, also install `wineboot.exe`, the new
`lsass.exe`, and replace `wineserver` in both locations, then re-seal. The script and
`PatcherEngine.swift` handle this automatically.

> [!TIP]
> The GUI equivalent is the FineWine Patcher's **Create Patched Copy…** (swap only) or
> **Automated Setup…** (swap + optional GPTK4 + bottle + installer). It performs the same module swap
> and re-seal without any developer tools.

---

## Code-signing: the part that breaks things

Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`). On Apple
Silicon every Mach-O must carry at least an ad-hoc signature to execute, so the bundle **must** be
re-sealed after the swap.

Two approaches exist, and only one is reliable on current macOS:

**(A) Strip the signature** (what CXPatcher does) — remove/disable `Contents/CodeResources` and
`Contents/_CodeSignature`. This **fails** once the copy carries a `com.apple.provenance` extended
attribute (macOS attaches it to files created by Gatekeeper-checked apps). With the seal stripped,
**every binary inside is SIGKILLed** (exit 137), even unmodified ones, and macOS shows "is damaged
and can't be opened" on every launch.

**(B) Re-seal only the outer bundle** — what `swap-into-crossover.sh` does and what works:

```text
