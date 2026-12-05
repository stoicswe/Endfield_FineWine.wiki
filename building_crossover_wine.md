# Building CrossOver Wine from Source

> **Audience:** engineers and contributors who need to produce the patched Wine
> modules for the FineWine Patcher, or who want to audit exactly what goes into
> them. If you only want to run *Arknights: Endfield*, you do not need to build
> anything — use the
> [FineWine Patcher app](../../patcher-app/README.md) or the
> [installation guide](../user-guides/installation.md).

This page describes how the **x86_64 CrossOver Wine** used by the FineWine Patcher
is built from CodeWeavers' published source, which patches are applied, and how
the resulting modules are verified before they are swapped into a copy of
CrossOver.

The build exists to produce three (later five) surgical module replacements —
`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, and (for the ACE-CORE fix) `lsass.exe`
and `wineserver` — that carry the two Rosetta 2 signal-handling fixes and the
dw-proton anti-cheat patches. Everything else in CrossOver (graphics, audio,
fonts, TLS) stays stock CodeWeavers.

---

## 1. When you need to build

| You want to… | Build from source? |
|---|---|
| Play Endfield on your Mac | **No** — download the Patcher or a release. |
| Audit the exact bytes in the patched modules | **Yes** |
| Reproduce a fix on a new CrossOver point release | **Yes** |
| Port the patches to a newer Wine base | **Yes** |
| Contribute a patch | **Yes** |

> [!NOTE]
> There is a **separate** build for the standalone FineWine app: a native
> **ARM64** Wine (with FEX for x86-64) produced by
> `scripts/build-finewine-runtime.sh`. That is a different target and is covered
> in [FineWine runtime](../finewine-runtime-format.md) and
> [`20-finewine-runtime-spike.md`](../project-information/20-finewine-runtime-spike.md).
> This page is only about the **x86_64-under-Rosetta** CrossOver build.

---

## 2. Architecture primer (why the build looks like this)

Two facts drive every decision below.

**The build is x86_64, not arm64.** The whole 64-bit Wine process is translated
by Apple's **Rosetta 2**. This matters because the load-bearing dw-proton
`int3` dispatcher spoof is guarded by `#ifdef __x86_64__` — it only compiles into
an x86_64 Wine. The DIY build is exactly that. See
[`03-crossover-wine-architecture.md`](../project-information/03-crossover-wine-architecture.md).

**Only 3–5 modules are swapped, not the whole tree.** The build is intentionally
**minimal** (no bundled fonts, TLS, or graphics libraries). CrossOver already
ships those. We build a 64-bit-only Wine with the **standard toolchain** and lift
out just the patched modules.

```yaml
                 build-wine.sh  (arch -x86_64)
CrossOver 26.3 source ──► apply patches ──► configure (64-bit only) ──► make
                                                                     │
                       ┌─────────────────────────────────────────────┘
                       ▼
   ntdll.so   kernel32.dll   ntoskrnl.exe   (+ lsass.exe, wineserver)
                       │
                       ▼  swap-into-crossover.sh
        /Applications/CrossOver_Endfield_Patch.app  (re-sealed, verified)
```python

> [!IMPORTANT]
> **No `cx-llvm` / `win32on64` required.** Those exist only to run 32-bit guest
> code, and Endfield is 64-bit only. This sidesteps the (now-unavailable)
> patched CrossOver clang entirely.

---

## 3. Prerequisites

| Requirement | Notes |
|---|---|
| **Apple Silicon Mac** | Intel is not supported. |
| **macOS 15+** | Tested on macOS 26.5 and 27.0. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | Apple Silicon, `/opt/homebrew` |
| **CrossOver 26.3** | Installed and licensed — the swapped modules must match its Wine 11.0 ABI. |
| **Disk / time** | ~5 GB for the build tree; the build takes ~20–60 min. |

### The one non-obvious dependency: `bison`

Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on `PATH`**, or `configure` dies with *"Your bison version is too old"* — often after a long build.

```bash
brew install bison mingw-w64 meson pkg-config flex

# Put Homebrew's bison first for this shell:

export PATH="$(brew --prefix bison)/bin:$PATH"
which bison    # must NOT be /usr/bin/bison
```python

---

## 4. The build pipeline

### One-shot

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all    # deps → fetch → apply → configure → build
```bash

### Step by step

Running the stages individually is useful when something needs attention, and each
stage is idempotent:

```bash
./scripts/build-wine.sh deps       # Homebrew packages
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init
./scripts/build-wine.sh apply      # git apply the full patch series
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

| Stage | What happens | Where to look on failure |
|---|---|---|
| `deps` | Installs `bison`, `mingw-w64`, `meson`, `pkg-config`, … | `brew` output; verify `which bison` |
| `fetch` | Downloads `crossover-sources-26.3.0.tar.gz` from `media.codeweavers.com` and `git init`s `build/wine-src` | Network / 403 from the CodeWeavers mirror (use a browser to confirm the filename) |
| `apply` | `git apply` the patch series (verified to apply cleanly) | A reject means the base drifted — see §6 |
| `configure` | Configures a **64-bit-only** tree under `arch -x86_64` | Missing `distversion.h` or old `bison` |
| `build` | `make -j$(sysctl -n hw.ncpu)` | Standard compiler errors; the modules we need are listed in §5 |

> [!TIP]
> The build is deliberately minimal. `configure` uses `--without-*` for graphics,
> audio, and fonts because none of that is swapped — CrossOver provides it. This
> is what keeps the toolchain to stock clang + `mingw-w64`.

---

## 5. What the build produces

The `MODULES` list in `scripts/build-wine.sh` is the source of truth. After the
ACE-CORE regression fix (Oct 2026), it grew from three to five:

| Module | Path in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions + ACE-CORE imports |
| `lsass.exe` | *(new file)* | Stub required by ACE-CORE's `DriverInit` |
| `wineserver` | `bin/wineserver` **and** `CrossOver-Hosted Application/wineserver` | Token/directory kernel-object routing for ACE-CORE |

Build just the modules you need to check compilation:

```bash
make -j dlls/ntdll/all dlls/kernel32/all dlls/ntoskrnl.exe/all \
        programs/lsass/all server/wineserver/all
```bash

---

## 6. The patch set

The series lives under `patches/` and is applied in order by the `apply` stage.
The full inventory and provenance are in
[`patches/README.md`](../../patches/README.md).

| Group | Path | Origin | Purpose |
|---|---|---|---|
| **Stage 1 — Rosetta fixes** | `patches/x64/stage1-macos/` | FineWine (new) | `0F 1F` multi-byte NOP skip + privileged-instruction (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION` |
| **Stage 2 — dw-proton** | `patches/x64/stage2-dwproton/` | dw-proton (ported) | `KiUser*Dispatcher` int3 spoof, `NtDelayExecution` QPC, 17 `ntoskrnl.exe` em-backports |
| **ACE-CORE** | `patches/x64/stage2-dwproton/ace-core/` | dw-proton / mary-ext (ported) | ACE-CORE `DriverInit` return-address fix, `lsass.exe`, MDL/section-view, notify routines |

The two Stage-1 fixes are the novel discoveries and are described fully in
[`13-working-solution.md`](../project-information/13-working-solution.md) and
[`12-stage1-protector-fault.md`](../project-information/12-stage1-protector-fault.md).
Both are general CrossOver-on-Apple-Silicon bugs (cf. WineHQ Bug 45083) and are
worth reporting to CodeWeavers.

> [!WARNING]
> **Do not upstream Endfield-specific work to dw-proton.** Their `AGENTS.md` is
> explicit that anti-cheat research belongs to this project. Keep all of it in
> FineWine's `patches/`.

### If a patch fails to apply

A reject means the CrossOver source base drifted from what the patch expects.
Confirm the base with:

```bash
cat build/wine-src/VERSION    # e.g. "Wine version 11.0"
```bash

Then rebase the offending patch against the new source, or pin to the CrossOver
point release the patch was written for. CrossOver point builds that all report
`26.3` can ship different Wine modules, so always confirm the exact base.

---

## 7. Deploying the modules

The build output is not run in place — it is swapped into a **copy** of CrossOver
and the bundle is re-sealed. This is automated:

```bash
./scripts/swap-into-crossover.sh
```bash

which copies `/Applications/CrossOver.app` to a staging folder, swaps in the
patched modules, adds the `LC_RPATH` fix (below), re-seals the outer bundle with
an ad-hoc signature, verifies it, and moves it into place as
`/Applications/CrossOver_Endfield_Patch.app`.

The full manual (auditable) recipe, the code-signing rationale, and the
`LC_RPATH` / `cxcompatdb.so` dependency are in
[`05-swapping-into-crossover.md`](../project-information/05-swapping-into-crossover.md).

> [!IMPORTANT]
> **`ntdll.so` needs CrossOver's `lib64` rpath.** CrossOver's `ntdll.so` dlopens
> `cxcompatdb.so` at process start to select the graphics backend; that library
> depends on `@rpath/libgnutls.30.dylib` in `lib64/`. A minimal build's `ntdll.so`
> lacks the rpath, so `cxcompatdb.so` silently fails and the game falls back to
> WineD3D (DirectX device error `80004005`). The swap script fixes it with:
>
> ```bash
> install_name_tool -add_rpath "@loader_path/../../../lib64" \
>   "$CXR/lib/wine/x86_64-unix/ntdll.so"
> codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
> ```

---

## 8. Verification

Before the first launch, and again after any hand-edit inside the bundle:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app \
  && echo "patched app verifies"
```bash

A bundle with a broken seal is flagged *"damaged and can't be opened"* and every
binary inside it is `SIGKILL`ed (exit 137). If that happens, click **Cancel** (not
*Move to Trash*) and re-run `swap-into-crossover.sh`, which re-seals a fresh copy.

To confirm the runtime actually loads the patched modules and reaches the game,
capture a log while launching through the **patched** app:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg "+ntoskrnl,+module,+loaddll" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```python

A healthy run shows no `import_dll` warnings for the ACE-CORE exports and no
`KeBugCheckEx 0x65636157`. See
[`14-ace-core-regression.md`](../project-information/14-ace-core-regression.md)
for the exact signatures.

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `configure` fails: *"Your bison version is too old"* | System `bison` 2.3 first on `PATH` | `export PATH="$(brew --prefix bison)/bin:$PATH"` |
| `git apply` rejects a patch | Source base drifted from the patch's expected Wine version | Confirm `build/wine-src/VERSION`; rebase the patch or pin the CrossOver release |
| Build produces `wine64` but no `ntdll.so` where expected | Configure picked the wrong arch | Ensure the `configure` stage ran under `arch -x86_64` |
| Patched app: *"damaged and can't be opened"*, exit 137 | Broken/missing signature seal (often a `com.apple.provenance` xattr) | Re-run `swap-into-crossover.sh`; re-seal with `codesign --force --sign - --preserve-metadata=entitlements` |
| Game launches but ACE *"driver error 13"* returns | Patched `ntdll.so`/`ntoskrnl.exe` not loading, or launched the **stock** app | Verify swap paths; launch `CrossOver_Endfield_Patch.app`, not `CrossOver.app` |
| DX11 device error `80004005`, falls back to wined3d | `ntdll.so` missing the `lib64` rpath → `cxcompatdb.so` didn't load | Apply the `install_name_tool` rpath fix (§7) |
| `KeBugCheckEx 65636157` at launch | ACE-CORE `DriverInit` check; `lsass.exe`/`wineserver` not deployed | Confirm all five modules shipped; re-run `wineboot` so `ls
