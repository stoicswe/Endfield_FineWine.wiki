# 03 — CrossOver's Wine on macOS: Architecture & Bundle Layout

> Source area: `crossover-wine-arch` (research + adversarial verify). Overall reliability: **high**.
>
> This page covers the structural foundation everything else builds on: how CrossOver's Wine is built and laid out on Apple Silicon, what `win32on64` actually is, how Rosetta 2 fits in, and what the bundle looks like on disk. Understanding this architecture is a prerequisite for every later milestone — building, swapping, patching, and debugging all assume you know where things live and how they interact.

---

## What CrossOver is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published and is downloadable.

- **Source tarballs:** <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetchers — use a browser).
- **Git mirror:** `github.com/tbodt/crossover-wine` (LGPL-2.1).
- **Active community build fork:** **`Gcenx/winecx`** (branch `crossover-wine`) — the fork most community recipes target.

> ⚠️ **VERIFIER CAUTION:** The exact newest CrossOver source tarball filename/version is unverified (the directory listing 403s). The pattern is `crossover-sources-<VERSION>.tar.gz`; CrossOver 26.2.0 is confirmed at `crossover-sources-26.2.0.tar.gz`.

---

## `win32on64` — the central macOS innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run on modern macOS. CrossOver's answer is **`win32on64`**.

### How it works

- Runs **32-bit x86 Windows code inside a single 64-bit macOS process**. `[confidence: high — CONFIRMED]`
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`.
  - On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state.
  - macOS 10.15.4 added an entitlement removing that need. `[confidence: high — CONFIRMED via Gcenx/wine-on-mac]`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.** `[confidence: high — CONFIRMED]`
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader` — the `-preloader` suffix is `[confidence: medium]`, consistent with upstream naming but not directly confirmed).

### How it differs from Microsoft / upstream Wine WoW64

`win32on64` is **macOS-specific and compiler-dependent** — which is why upstream Wine never merged it. It is not the same thing as Windows WoW64 or Wine's own `--enable-archs=i386,x86_64` scheme.

| | `win32on64` (CrossOver/macOS) | Upstream WoW64 (Wine/Linux) |
|---|---|---|
| Mechanism | i386 LDT inside a 64-bit process | Separate 32-bit and 64-bit processes |
| Compiler | Custom-patched Clang/LLVM (thunks) | Stock compiler |
| Merged upstream? | **No** — macOS-only | Yes (Wine) |
| 32-bit guest | x86, inside 64-bit host process | x86, separate process |

---

## Apple Silicon: it's x86_64 under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and `win32on64`'s 32-bit guest code is x86-emulated on top of that.

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

> ⚠️ **VERIFIER CAUTION:** The phrase "32-bit guest code is x86-emulated on top of Rosetta 2" **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (see §The arm64 transition below).

### What this means in practice

- The `#ifdef __x86_64__` guard in dw-proton's int3 hack **is satisfied** by this build — the Wine binaries are x86_64, translated by Rosetta. A future **native arm64** CrossOver would **not** satisfy it.
- Building CrossOver's Wine from source on Apple Silicon produces **x86_64 binaries** (under `arch -x86_64`), **not** native arm64. This is the only known community build path and is exactly where the load-bearing patches compile.
- Rosetta 2 adds a **fingerprint surface** (CPUID brand string `VirtualApple`, missing AVX-512) that ACE *could* exploit — but the actual launch blocker turned out to be a Rosetta **exception-delivery** issue, not a fingerprint issue (see [12-stage1-protector-fault.md](12-stage1-protector-fault.md)).

### The arm64 transition (a strategic risk for this project)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**. `[confidence: high]`
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**. `[confidence: high — CONFIRMED, with the Intel-drop detail added by the verifier]`

**Why this matters:** the dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. See [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md), risk #2.

---

## How CrossOver's Wine differs from Proton's Wine

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |
| Build system | Custom clang/LLVM for `win32on64` | Standard GCC/Clang |

Key implications:

- **`winex11.drv` / `winewayland.drv` don't exist on macOS.** CrossOver uses `winemac.drv`. Any patch targeting those (like the historical wintrust bypass) is **macOS-irrelevant**.
- **MSync** replaces esync/fsync. Timing-sensitive code (like dw-proton's `NtDelayExecution` QPC busy-wait) may behave differently under MSync than under Linux futexes.
- **D3DMetal** is Apple's closed-source DirectX→Metal translator, bundled with CrossOver. It has no Linux equivalent.

---

## Bundle layout — the files you will edit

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
```text

### Runtime environment

```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```text

### Key directories explained

| Path | Purpose |
|---|---|
| `bin/wine` | The Wine loader wrapper (Perl script on CrossOver). Sets up `WINEDEBUG`, `CX_LOG`, and dispatches to `wineloader`. |
| `bin/wine64` | The 64-bit Wine process binary. **This is what gets swapped** with a custom-built `ntdll.so`/`kernel32.dll`/`ntoskrnl.exe`. |
| `bin/wineserver` | Per-prefix daemon. Also x86_64 on Apple Silicon, translated by Rosetta. |
| `lib/wine/` | 32-bit-side PE modules and `.so` libraries. Contains `x86_64-unix/` (Unix-side .so like `ntdll.so`) and `x86_64-windows/` (Windows-side DLLs like `kernel32.dll`, `ntoskrnl.exe`). |
| `lib64/wine/` | 64-bit-side equivalents. **This is where the swapped modules land** in the deployment. |
| `lib64/apple_gpt/` | Apple's Game Porting Toolkit payload — `D3DMetal.framework`, `libd3dshared.dylib`, etc. CXPatcher's `EXTERNAL_RESOURCES_ROOT`. |
| `lib64/libMoltenVK.dylib` | MoltenVK (Vulkan→Metal) — bundled by CrossOver. |
| `etc/CrossOver.conf` | Bottle-path override and environment variables. `[Bottle Defaults]` / `[EnvironmentVariables]` → `CX_BOTTLE_PATH`. |

### Bottle structure

Bottles (Wine prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with:

```json
<Bottle>/
├── cxbottle.conf          ← backend settings (CX_GRAPHICS_BACKEND, WINEMSYNC, etc.)
├── *.reg                  ← registry files (including HideWineExports, Windows version spoof)
├── drive_c/               ← the C: drive
├── dosdevices/            ← drive mappings
├── cxassoc.conf           ← file associations
├── cxmenu.conf            ← bottle menu entries
├── cxnsplugin.conf        ← NPAPI plugin config
├── desktopdata/           ← desktop integration
└── windata/               ← Windows data
```json

The user-space spoofs in [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) (winecfg version, `HideWineExports` registry value) are applied **per-bottle** in the `*.reg` files — you can try them with **no rebuild** (roadmap milestone 2).

---

## The swap: what actually gets replaced

When building and deploying the patched Wine for Endfield, **only 3 core modules** are swapped into the CrossOver bundle:

| Patched module | Source in build | Destination in bundle | Contains |
|---|---|---|---|
| `x86_64-unix/ntdll.so` | `dlls/ntdll/ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `x86_64-windows/kernel32.dll` | `dlls/kernel32/x86_64-windows/kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `x86_64-windows/ntoskrnl.exe` | `dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

Everything else — D3DMetal, fonts, TLS, graphics libs — is provided by the existing CrossOver bundle. This minimal approach is deliberate: the build produces a bare Wine with only the patched modules, and CrossOver supplies the rest.

> **Important:** `ntdll.so` needs CrossOver's `lib64` rpath so it can find `libgnutls.30.dylib` (required by `cxcompatdb
