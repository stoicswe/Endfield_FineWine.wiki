# Crossover Wine Architecture

> **Engineering Reference** — How CrossOver's Wine is built, laid out, and differs from upstream/Proton. This page is the architectural map; for the build recipe see [04 — Building CrossOver's Wine from Source](04-building-crossover-wine.md), and for getting a custom Wine into the app see [05 — Swapping Modules into CrossOver](05-swapping-into-crossover.md).

---

## 1. What CrossOver Is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

| Property | Detail |
|---|---|
| License | Wine portions: LGPL-2.1-or-later |
| Source | [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) |
| Git mirror | [github.com/tbodt/crossover-wine](https://github.com/tbodt/crossover-wine) |
| Community build fork | [Gcenx/winecx](https://github.com/Gcenx/winecx) (branch `crossover-wine`) |

CrossOver is not a black box: its source tarballs are published at
`https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
(direct directory listing returns HTTP 403 to automated fetches — use a browser).

---

## 2. `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How it works

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table) / `i386_set_ldt`.
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader`).

This is **architecturally different from Microsoft/Wine WoW64**: win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

> ⚠️ **Architecture note:** Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon. Running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (see §7).

---

## 3. Apple Silicon: It's x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

This fact is **load-bearing for this project**: the dw-proton `KiUser*Dispatcher` int3 spoof that makes Arknights: Endfield launch is guarded by `#ifdef __x86_64__`. It exists **only in an x86_64 Wine build**. An x86_64 CrossOver under Rosetta 2 satisfies that guard; a native arm64 build would not.

### Verifying your build's architecture

```bash
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# Expected on Apple Silicon: Mach-O x86_64 executable

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Expected on Apple Silicon: Mach-O x86_64 executable

```text

---

## 4. How CrossOver's Wine Differs from Proton's Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. Rebase conflicts with CrossOver's `win32on64` fork are expected and are the core engineering challenge of [06 — Porting the dw-proton Patches](06-experiment-plan.md).

---

## 5. Bundle Layout — The Files You Will Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader         (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```bash

### Runtime environment (confirmed from CodeWeavers forum output)

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```text

### The three modules this project swaps

When deploying the patched Wine, only **three core modules** are replaced into a copy of `CrossOver.app`:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries. This surgical approach is documented in detail in [13 — The Working Solution](13-working-solution.md).

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because a minimal build does not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

The swap scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This is **not optional** — without it, every process silently falls back to wined3d. See [13 — The Working Solution §"The 2026-07-16 regression"] for the full diagnosis chain.

---

## 6. Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, `cxassoc.conf`, `cxmenu.conf`, `cxnsplugin.conf`, `desktopdata`, `windata`.

### Bottle-path override

```sql
Contents/SharedSupport/CrossOver/etc/CrossOver.conf
  → [Bottle Defaults] / [EnvironmentVariables]
  → CX_BOTTLE_PATH
```sql

### Graphics backend selection

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`. The GUI stores these in the bottle's `[EnvironmentVariables] section (`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`):

| GUI setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

Sources: the GUI's settings code (`lib/python/bottlewrapper.pyc`) and `lib/wine/x86_64-unix/cxcompatdb.so`, which applies the backend per process and logs `set_graphics_backend using <backend> as the graphics backend` (visible with `--debugmsg +process`). The older `WINED3DMETAL=1` / `WINEDXVK=1` / `WINEESYNC=1` keys are legacy: the bottle templates' `upgrade_graphics_settings()` (`share/crossover/bottle_templates/*/CXBT_*.pm`) migrates them to `CX_GRAPHICS_BACKEND` / `WINEMSYNC`.

`ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless you set it to `0`.

Full backend details: [06 — Graphics: GPTK4 / D3DMetal / DXMT / DXVK](06-graphics-and-gptk.md) and [graphics-performance.md](graphics-performance.md).

---

## 7. The arm64 Transition — A Strategic Risk

CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.

- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

**Why this matters:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish.

**Current recommendation:** pin to an x86_64 CrossOver base (26.3) for this project. The DIY FOSS build path ([04 — Building CrossOver's Wine from Source](04-building-crossover-wine.md)) produces an **x86_64 Wine under Rosetta 2** — exactly where the `#ifdef __x86_64__` hack *does* compile. The risk is future-facing (native arm64) and rebase-conflict-facing (winecx vs Proton).

See [08 — Risks, Unknowns, and Contradictions](08-risks-unknowns-open-questions.md), risk #2.

---

## 8. Open Questions

- Exact newest CrossOver source tarball filename/version (directory listing is 403).
- Whether modern CrossOver (26/27) still ships `wine32on64` or has fully moved to WoW64-style 32-on-64, and the exact version where `win32on64` was removed.
- The upstream Wine base version each CrossOver release forks from (needed to reason about patch rebasing — see [02 — The dw-proton ACE Patches](02-dwproton-ace-patches.md)).
- Whether CrossOver v20.0.0 shipped the modified LLVM/Clang in-tarball and v20.0.1+ removed them (**UNVERIFIABLE** from primary sources).

---

## Primary Sources

- Gcenx/wine-on-mac README — <https://github.com/Gcenx/wine-on-mac>
- Gcenx/winecx `configure.ac` — <https://github.com/Gcenx/winecx/blob/crossover-wine/configure.ac>
- sarimarton compile gist — <https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647>
- carette.xyz CrossOver deep-dive — <https://carette.xyz/posts/deep_dive_into_crossover/>
- CodeWeavers "What's in and out for CrossOver 27" — <https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27>
- CrossOver source — <https://www.codeweavers.com/crossover/source>

---

## See Also

| Doc | What it covers |
|---|---|
| [04 — Building CrossOver's Wine from Source](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source |
| [05 — Swapping Modules into CrossOver](05-swapping-into-crossover.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine |
| [13 — The Working Solution](13-working-solution.md) | The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned |
| [06 — Graphics: GPTK4 / D3DMetal / DXMT / DXVK](06-graphics-and-gptk.md) | The macOS graphics stack and backend selection |
| [08 — Risks, Unknowns, and Contradictions](08-risks-unknowns-open-questions.md) | The ranked risk register, including the arm64 transition risk |
| [09 — Implementation Roadmap](09-implementation-roadmap.md) | The ordered, de
