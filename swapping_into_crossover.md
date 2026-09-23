# 05 — Swapping into CrossOver

> Source area: `swapping-wine` (research + adversarial verify). Overall reliability: **high**.
>
> **What this page covers:** how the custom-built, patched Wine gets *deployed into* a copy of CrossOver.app — the automated script, the manual equivalent, code-signing, SIP, quarantine, and the verified recipe that works on CrossOver 26.2 / macOS 27 / Apple Silicon.

---

## The headline

**SIP does not protect `CrossOver.app`, so you do not need `csrutil disable` to patch it.** SIP filesystem protection in `/Applications` covers only Apple's *preinstalled* apps (Safari, Terminal, Console, App Store, Notes, …). User-installed apps like CrossOver are freely modifiable with normal permissions. `[confidence: high — CONFIRMED]`

The real barriers are **(1) code-signing integrity** of the bundle and **(2) Gatekeeper/quarantine**.

---

## Why "swap" and not "replace"

CrossOver is a commercial product with its own Wine build, bundled libraries (D3DMetal, DXVK, MoltenVK), and a complex bundle signature. We cannot simply overwrite its Wine binaries in place — we need a **separate copy** that carries our patches while keeping CrossOver's own graphics stack, fonts, TLS, and bottle infrastructure intact.

The strategy:

1. **Copy** `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app` (a full clone).
2. **Swap** only the 3 patched Wine modules into the clone's `lib/wine/` tree, moving the originals aside as `.cxorig` backups.
3. **Re-seal** the bundle so macOS will launch it.
4. **Run the game** through `CrossOver_Endfield_Patch.app` — never the stock CrossOver.

This keeps CrossOver's `/lib64/apple_gpt` (D3DMetal), `libMoltenVK.dylib`, bottle config, and GUI completely untouched — we only touch the three modules that carry our anti-cheat fixes.

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## Method A — Automated (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This single command does everything:

1. Copies `/Applications/CrossOver.app` into a staging folder.
2. Moves the three original modules to `.cxorig` backups.
3. Copies the three patched modules from the build tree (`build/wine-build64/`) into `Contents/SharedSupport/CrossOver/lib/wine/`.
4. If `GPTK_DIR` points at a mounted GPTK DMG's `redist/lib/external`, drops D3DMetal 4 into the clone (see [graphics-performance.md](graphics-performance.md)).
5. Adds the `@loader_path/../../../lib64` rpath to `ntdll.so` (so `cxcompatdb.so` can find `libgnutls.30.dylib` and D3DMetal actually activates).
6. Codesigns each swapped file ad-hoc, strips the outer bundle's signature, removes quarantine, and re-seals the whole app with `--preserve-metadata=entitlements`.
7. Verifies the signature before moving the result into `/Applications/CrossOver_Endfield_Patch.app`.

```bash

# Optional: point at GPTK4 for the D3DMetal upgrade

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Rebuild from scratch without GPTK (if you previously applied it)

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```python

> **Important:** the script stages everything in `$TMPDIR` and only moves the finished app into `/Applications` *after* `codesign --verify --deep --strict` passes. A failed first launch tags the bundle with `com.apple.provenance`, which makes subsequent edits impossible — so **never launch the bundle before it verifies**.

---

## Method B — Manual (for understanding or auditing)

If you prefer to do it by hand:

```bash

# 1. Copy CrossOver (must be 26.2) so the original stays intact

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

# 3. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's

# entitlements are kept) and verify BEFORE the first launch.

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Why re-seal instead of stripping the seal

Stripping the bundle signature (deleting `Contents/_CodeSignature` + `Contents/CodeResources`) **works only while the copy has never been launched**. If macOS attaches a `com.apple.provenance` xattr (it does this to files created by apps that passed Gatekeeper after download — observed with shells spawned by AI coding agents; Terminal.app, an Apple app, is not provenance-tracked), the stripped bundle has its signature checked at first exec and **every binary inside is SIGKILLed** (`wineserver --version` exits 137). You get the "CrossOver_Endfield_Patch is damaged and can't be opened" dialog on every attempt, and macOS tags the bundle with `com.apple.macl`, blocking further edits.

Re-sealing the outer bundle ad-hoc (keeping nested CodeWeavers signatures) avoids this entirely. See the [Verified recipe](#verified-recipe-2026-09-crossover-2620--macos-270--m4) below.

---

## Code-signing deep dive

### What happens when you edit a signed `.app`

Editing binaries inside a signed `.app` invalidates the bundle seal (`Contents/CodeResources`). Under **hardened runtime + library validation**, replacement dylibs not signed by Apple or the **same Team ID** won't load. `[confidence: medium — PLAUSIBLE; not verified against a live current-macOS CrossOver bundle]`

Two approaches exist:

| Approach | What it does | When it works |
|---|---|---|
| **(A) Strip the signature** | Remove/disable `Contents/CodeResources` + `Contents/_CodeSignature` | Only if the copy has **no** `com.apple.provenance` xattr |
| **(B) Ad-hoc re-sign** | `codesign --force --deep --sign -` the whole bundle | Always — but `--deep` re-signs *every* nested binary, throwing away CodeWeavers' signatures and (without `--preserve-metadata`) their entitlements |

On Apple Silicon **every Mach-O must carry at least an ad-hoc signature to execute**, so (B) is the more robust route for swapped x86_64/arm64 binaries. If library validation blocks a swapped lib, the relevant entitlement is `com.apple.security.cs.disable-library-validation`.

### The verified recipe (2026-09, CrossOver 26.2.0 / macOS 27.0 / M4)

What actually works — and what [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) now does — is **re-sealing only the outer bundle**:

```bash

# On a fresh copy that has never been launched

# (the script stages it in $TMPDIR, then mv's it into place)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app  # else: "resource fork, Finder information, or similar detritus not allowed"
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```python

What's preserved and what changes:

- **Nested binaries keep CodeWeavers' Developer ID signatures.** `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- **The swapped PE modules** (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- **The main executable** keeps its entitlements (`apple-events`, `allow-unsigned-executable-memory`, camera/mic) but loses the hardened runtime: with runtime + an ad-hoc signature, library validation would reject the CodeWeavers-signed `Python.framework`/`Sparkle.framework`. No restricted entitlements are involved, so an ad-hoc signature is allowed to carry them.
- **GPTK's `D3DMetal.framework` / `libd3dshared.dylib`** keep Apple's signature ("Software Signing") when copied with `ditto --noextattr`.

### Practical gotchas

- **Replace with `mv` + `cp`, not in-place overwrite.** A failed first launch leaves the bundle tagged and read-only.
- **Don't launch before verifying.** Once the bundle is tagged with `com.apple.provenance`, you can't edit it anymore — you'd have to rebuild from scratch.
- **If macOS refuses to modify the app** ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

---

## CXPatcher — the alternative for the graphics layer

**CXPatcher** (`italomandara/CXPatcher`) is a SwiftUI drag-and-drop app that upgrades a *copy* of CrossOver with newer **graphics dependencies** — DXVK, D3DMetal/GPTK, MoltenVK, optionally DXMT. It is **not** a substitute for this project's Wine-module swap.

### What CXPatcher does

- Copies bundled replacement resources into the CrossOver tree via `safeResCopy` / `safeFileCopy`, **renaming any pre-existing target to `<name>_orig`** first.
- Disables files by renaming to `<name>_disabled` (`disable()` helper; `restoreFile`/`enable` revert).
- **Strips the bundle's code signature by default** (`var removeSignaure = true`): it moves/disables `Contents/CodeResources` and `Contents/_CodeSignature` rather than re-signing. There is **no `codesign`/`xattr`/`spctl` call anywhere** in its source.
  - ⚠️ Line-number nit from verifier: those two paths are at `Config.swift` **L112–113**, not L212–213 as the research first stated. Mechanism is correct.
- Overrides the bottle path to a `CXP`-prefixed folder (default `/Users/${USER}/CXPBottles`) by editing the embedded `CrossOver.conf`.
- Outputs **`CrossOver_patched.app`**, leaving the original untouched.

Relevant constants (verified verbatim in `Config.swift`):
```bash
SUPPORTED_CROSSOVER_VERSION = "23.7"
DEFAULT_CX_BOTTLES_PATH     = /Users/${USER}/CXPBottles
EXTERNAL_RESOURCES_ROOT     = /lib64/apple_gpt        # the GPTK / D3DMetal payload
WINE_RESOURCES_ROOT         = Crossover
```javascript

### ⚠️ CXPatcher alone is INSUFFICIENT for this project

CXPatcher **does not replace the wine binary** or inject custom low-level components. Its maintainer confirmed (Discussion #239) there is **no supported path for injecting low-level components like ntsync**; a custom sync/kernel implementation requires **building a hybrid Wine**, not dropping in a DLL. `[confidence: high — CONFIRMED]`

**Implication:** the ACE fixes we need — custom `ntoskrnl.exe` functions, the int3 `kernel32` hack, Wine-hiding — **cannot** be delivered via CXPatcher. You must build a custom Wine and swap the actual binaries/libraries. CXPatcher is still useful as (a) a proven *pattern* for editing the bundle and stripping the signature, and (b) the tool for the *graphics* layer (D3DMetal/DXMT/DXVK) once the game launches.

### Using both together

Apply CXPatcher/Procyon for graphics **and** this project's Wine-module swap to the **same** CrossOver copy:

```bash

# 1. CXPatcher/Procyon handles graphics (D3DMetal/DXMT/DXVK)

# 2. Then run this project's swap on the CXPatcher output:

./scripts/swap-into-crossover.sh
```html

Or the reverse order — run `swap-into-crossover.sh` first, then apply CXPatcher to the result. Either way, **both** the anti-cheat patches and the graphics payload must be present in the final app.

---

## Bottle structure (for reference)

- Default: `~/Library/Application Support/CrossOver/Bottles/<name>/`
- Per-bottle files: `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`.
- Bottle-path override: `Contents/SharedSupport/CrossOver/etc/CrossOver.conf` → `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`.
- The user-space spoofs in [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) (winecfg version, `HideWineExports` registry value) are applied **per-bottle** in the `*.reg` files — you can try them with **no rebuild** (roadmap milestone 2).

---

## Troubleshooting

### "CrossOver.app
