# CrossOver Wine Architecture — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Stable
>
> This page documents the architectural internals of CodeWeavers CrossOver Wine on macOS, with emphasis on the components relevant to **Arknights: Endfield**: the `win32on64` scheme, Rosetta 2 translation, the bundle layout, and the runtime environment. It is intended for engineers porting, patching, or debugging Wine-based compatibility layers on Apple Silicon.

---

## 1. Overview

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** carrying CodeWeavers patches, and the Wine portions remain governed by **LGPL-2.1** (`COPYING.LIB`) — which is why CrossOver must publish its source.

| Property | Detail |
|---|---|
| **Upstream base** | Wine (forked by CodeWeavers) |
| **License (Wine portions)** | LGPL-2.1-or-later |
| **Source tarballs** | `https://media.codeweavers.com/pub/crossover/source/` (HTTP 403 to automated fetchers) |
| **Community build fork** | `Gcenx/winecx` (branch `crossover-wine`) |
| **Git mirror** | `github.com/tbodt/crossover-wine` |

For Endfield_FineWine, the architectural details matter because the project **surgically swaps three Wine modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into a copy of CrossOver rather than replacing the entire application. Understanding where those modules live, how they are signed, and how the runtime locates them is prerequisite to a working deployment.

> [!TIP]
> For the end-user installation flow (build → swap → bottle → launch), see **[installation.md](../installation.md)**. For the deep-dive on the patches themselves, see **[technical.md](../technical.md)**.

---

## 2. Core Architecture

### 2.1 `win32on64` — Running 32-bit Windows on 64-bit macOS

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — there is no 32-bit dyld and no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run natively.

CrossOver's answer is **`win32on64`**:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.
- Relies on a Catalina-era kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (Local Descriptor Table)** / `i386_set_ldt`.
- On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang **cannot** build `--enable-win32on64`.
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

> [!WARNING]
> `win32on64` is architecturally different from Microsoft/Wine WoW64: it is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

### 2.2 Apple Silicon: x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```json
Windows API
    │
    ▼
Wine (x86_64)
    │
    ▼
Rosetta 2 (x86_64 → arm64)
    │
    ▼
arm64 CPU
    │
    ├─ Graphics:  D3DMetal / DXMT / DXVK + MoltenVK → Metal
    └─ Sync:      MSync (kqueue / Mach semaphores)
```html

> [!VERIFIER CAUTION]
> The phrase "32-bit guest code is x86 emulated on top of Rosetta 2" oversimplifies. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a fragile custom hack, not routine Rosetta translation. That difficulty is exactly why 32-bit bottles are being dropped (see §2.3).

### 2.3 The arm64 Transition (Strategic Risk)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since November 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

> [!IMPORTANT]
> This matters for Endfield_FineWine because the dw-proton int3 dispatcher spoof that makes Endfield launch is **`#ifdef __x86_64__`** — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. See **[08-risks-unknowns-open-questions.md](../project-information/08-risks-unknowns-open-questions.md)**, risk #2.

---

## 3. CrossOver Wine vs Proton Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI driver** | Mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Synchronization** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine. See **[02-dwproton-ace-patches.md](../project-information/02-dwproton-ace-patches.md)** for the patch-level inventory.

---

## 4. Bundle Layout — The Files You Will Edit

CrossOver is distributed as a macOS `.app` bundle. The Wine runtime lives under `Contents/SharedSupport/CrossOver`, which is exposed at runtime as `CX_ROOT`.

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT
            ├── bin/                        ← added to PATH by CrossOver
            │   ├── wine                    (wineloader)
            │   ├── wine64
            │   ├── wine64-preloader        (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver              (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                   ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                 ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/              ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf          ← [Bottle Defaults] / [EnvironmentVariables], CX_BOTTLE_PATH
```text

### 4.1 Modules Swapped by Endfield_FineWine

The project swaps exactly **three core modules** into a copy of CrossOver:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 4.2 Runtime Environment

Confirmed from CodeWeavers forum output:

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

---

## 5. Bottles (Wine Prefixes)

Bottles are CrossOver's name for Wine prefixes. They live at:

```yaml
~/Library/Application Support/CrossOver/Bottles/<name>/
```yaml

### 5.1 Per-Bottle Files

| File | Purpose |
|---|---|
| `cxbottle.conf` | Bottle configuration (backend, environment variables, DXMT/D3DMetal toggles) |
| `*.reg` | Registry hives (user.reg, system.reg, etc.) |
| `drive_c/` | The virtual C: drive |
| `dosdevices/` | Drive mappings (e.g. `z: -> /`) |
| `cxassoc.conf` | File associations |
| `cxmenu.conf` | Menu entries |
| `desktopdata/` | Desktop integration data |
| `windata/` | Windows data |

### 5.2 Bottle-Path Override

The bottle path can be overridden via:

```html
Contents/SharedSupport/CrossOver/etc/CrossOver.conf
  [Bottle Defaults]
  [EnvironmentVariables]
    CX_BOTTLE_PATH = <custom path>
```html

### 5.3 User-Space Spoofs (No Rebuild)

The Wine-hiding and OS-spoofing levers in **[07-rosetta-and-windows-spoofing.md](../project-information/07-rosetta-and-windows-spoofing.md)** are applied **per-bottle** in the `*.reg` files — you can try them with **no rebuild** (roadmap milestone 2):

- `winecfg` → set Windows version to Windows 10/11 (writes `CurrentVersion` keys)
- `reg add "HKCU\Software\Wine" /v HideWineExports /d Y` (inside the bottle, via `wine reg`)

---

## 6. Graphics & Synchronization Stack

CrossOver 26.x ships with the following graphics stack:

```sql
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan) · DXMT v0.72 · D3DMetal 3.0
```sql

### 6.1 Backend Selection

CrossOver 26's Advanced Settings expose **five per-bottle backends**: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

Enabling D3DMetal or DXVK applies to **all apps in the bottle**. Extra toggles:

| GUI Setting | `cxbottle.conf` Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

The older `WINED3DMETAL=1` / `WINEDXVK=1` / `WINEESYNC=1` keys are legacy; bottle templates' `upgrade_graphics_settings()` migrates them to `CX_GRAPHICS_BACKEND` / `WINEMSYNC`. `ROSETTA_ADVERTISE_AVX` needs no key — CrossOver's `bin/wine` wrapper sets it to `1` unless you set it to `0`.

### 6.2 Backend Selector: `cxcompatdb.so`

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. Strings from the patched app's copy:

```sql
CX_ACTIVE_GRAPHICS_BACKEND
CX_GRAPHICS_BACKEND
d3dmetal
dxmt
dxvk
lib/dxmt
lib/dxvk
lib/vkd3d-proton
redirect_nvngx_to_d3dmetal
HACK: redirecting nvngx.dll to D3DMetal original
D3DMetal nvngx.dll cannot be accessed at %s
set_graphics_backend
using %s as the graphics backend
%s was set as the graphics backend but it is unusable
```sql

Key facts:

- The backend is chosen **per process** from the bottle's `CX_GRAPHICS_BACKEND`, applied by `cxcompatdb.so`, which the patched `ntdll.so` dlopens.
- The bottle's `system32/d3d11.dll` is **not rewritten** — hash comparison shows it remains stock wined3d. The backend is applied by redirecting the *load*, not by copying files into the prefix.
- A missing `lib64` rpath on `ntdll.so` silently breaks `cxcompatdb.so` loading and silently falls back to wined3d. The swap script adds `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` via `install_name_tool`.

> [!TIP]
> For backend selection details and the DXMT/D3DMetal comparison, see **[graphics-performance.md](../graphics-performance.md)** and **[06-graphics-and-gptk.md](../project-information/06-graphics-and-gptk.md)**.

---

## 7. Code Signing & Security Considerations

Editing bin
