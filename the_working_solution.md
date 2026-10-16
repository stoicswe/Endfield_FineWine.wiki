# the_working_solution

> **The working solution** – a custom‑patched CrossOver Wine build that lets **Arknights: Endfield** run on Apple Silicon macOS, past the VMProtect/TenProtect protector, past the ACE anti‑cheat, and through Apple’s D3DMetal graphics stack.

---

## Overview

Arknights: Endfield was originally marked *“Installs, Will Not Run”* on macOS because the **ACE (Anti‑Cheat Expert)** kernel driver could not be loaded and the game’s VMProtect/TenProtect protector (`EndfieldBase.dll`) caused an exception‑handling loop that prevented the game from launching.  

The solution is a **two‑stage patch set**:

1. **Stage 1** – Rosetta 2‑specific fixes to the exception‑handling code in `dlls/ntdll/unix/signal_x86_64.c` (skip plain NOP instructions and correctly classify privileged instructions).  
2. **Stage 2** – dw‑proton’s anti‑cheat patches (int3‑stub `KiUser*Dispatcher`, em‑backported `ntoskrnl.exe` functions, QPC‑based `NtDelayExecution`, etc.) applied to a **minimal 64‑bit‑only Wine build** that is swapped into a copy of `CrossOver.app`.

The patched Wine is then **deployed into a copy of CrossOver**, re‑signed, and launched via the provided scripts. The result is a fully playable Endfield session on macOS.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series) – Rosetta 2 must be available. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0). |
| **CrossOver** | **26.3** (the exact version used for the patched Wine). A licensed copy from <https://www.codeweavers.com/crossover>. |
| **Rosetta 2** | Required for the x86_64 Wine build. Enable with `softwareupdate --install-rosetta --agree-to-license`. |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon). |
| **Disk space** | ~5 GB for the build tree; additional ~5 GB for the patched CrossOver bundle. |
| **Time** | Build ≈ 10 min on an M4 (10‑core) – longer on fewer cores. |

> **Note:** Intel Macs are **not supported**. The solution relies on the `win32on64` scheme (x86_64 Wine under Rosetta 2).

---

## The Core Problem

1. **Protector loop** – `EndfieldBase.dll` (VMProtect/TenProtect) raises an illegal‑instruction fault on plain NOP (`0F 1F`) instructions, causing a *collided unwind* and stack overflow.  
2. **ACE anti‑cheat** – the kernel driver `ACE‑BASE.sys` cannot be loaded under Wine; the user‑mode ACE component aborts with *“driver error 13”* because the required `ntoskrnl.exe` kernel exports are missing.  

Both issues are **user‑space‑fixable**; the kernel driver wall is not the blocker.

---

## High‑Level Solution Summary

| Step | What happens | Where it lives |
|--------|--------------|----------------|
| **1. Build patched Wine** | Compile a minimal 64‑bit‑only Wine with the Stage 1 Rosetta fixes and Stage 2 dw‑proton patches. | `scripts/build-wine.sh` |
| **2. Deploy into CrossOver** | Copy the patched Wine binaries into `CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/`, re‑sign the bundle, and remove quarantine. | `scripts/swap-into-crossover.sh` |
| **3. Create the bottle** | The bottle is configured for **DirectX 11** (`-force-d3d11`) and the **DXMT** graphics backend. | `scripts/create-bottle.sh` |
| **4. Launch** | Use `scripts/launch-endfield.sh` (or the double‑clickable `Arknights Endfield.app`) to start the game. | `scripts/launch-endfield.sh` |

All steps are **scripted** – no manual DLL swapping or manual code signing is required.

---

## Detailed Architecture

### 3.1. CrossOver Wine on macOS (Rosetta 2 + win32on64)

- CrossOver ships an **x86_64** Wine binary that runs under **Rosetta 2** on Apple Silicon.  
- The `win32on64` scheme allows 32‑bit Windows code to execute inside a 64‑bit process, but the **game itself is 64‑bit only**, so the build is **64‑bit‑only** (no `win32on64` needed).  
- The Wine build is **minimal** – no graphics libraries, no bundled fonts, no TLS – because the graphics stack is provided by CrossOver’s D3DMetal/DXMT/DXVK layers.

### 3.2. Patched Wine modules

| Module | Patched file | Purpose |
|--------|--------------|---------|
| `ntdll.so` | `dlls/ntdll/unix/signal_x86_64.c` | Rosetta 2 NOP‑skip (`0F 1F`) and privileged‑instruction (`mov cr3`) classification. |
| `kernel32.dll` | `dlls/kernel32/module.c` | Int3 stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` (defeats ACE’s tpshell probe). |
| `ntoskrnl.exe` | `dlls/ntoskrnl/ntoskrnl.c` + `dlls/ntoskrnl/ntoskrnl.spec` | 17 em‑backported kernel functions required by ACE (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, …). |
| `wineboot.exe` | `scripts/build-wine.sh` (adds `lsass.exe` stub) | Needed for ACE‑CORE driver handshake (see §14). |

All other Wine modules remain stock CodeWeavers binaries.

### 3.3. Graphics backend

Endfield must run in **DirectX 11** mode (`-force-d3d11`). The recommended backend is **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`), which provides a native D3D11→Metal translation layer.  

*Alternative backends*  

| Backend | Flag | When to use |
|---------|------|-------------|
| **D3DMetal** | `-force-metal` | If you want to use Apple’s GPTK4 (D3DMetal 4) – optional, not required for Endfield. |
| **DXVK** | `-force-d3d11` + `DXVK` backend | Experimental; works only with newer MoltenVK (1.4.2+). |
| **DXMT** (default) | `CX_GRAPHICS_BACKEND=dxmt` | Recommended – full D3D11→Metal path, supports TAAU/FSR3 and DLSS via MetalFX when the NGX fix is present. |

### 3.4. ACE anti‑cheat integration

- The **int3‑stub** (`KiUser*Dispatcher`) and the **ntoskrnl em‑backports** make the ACE driver think it is running on a native Windows kernel.  
- The **QPC‑based `NtDelayExecution`** patch satisfies timing‑sensitive checks.  
- The **`lsass.exe` stub** (added in `scripts/build-wine.sh`) provides the `lsass.exe` process that ACE‑CORE expects, eliminating the “no `lsass.exe`” abort.

---

## Step‑by‑step deployment

### 3.5. Build the patched Wine

```bash

# 1️⃣ Clone the repo (your fork is recommended)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install build dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig \
               freetype gnutls molten-vk sdl2

# 3️⃣ Build the Wine tree (64‑bit only)

./scripts/build-wine.sh all
```bash

*The script forces an x86_64 build (`arch -x86_64`), applies all Stage 1 and Stage 2 patches, and produces `wine64` and `wine32on64` binaries.*

### 3.6. Deploy into CrossOver

```bash

# 1️⃣ Make a copy of the installed CrossOver (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Run the deployment script (it does the module swap, re‑signs, and removes quarantine)

./scripts/swap-into-crossover.sh
```html

The script:

- Copies the patched `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` into the appropriate `lib/wine` directories.  
- Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so` so `cxcompatdb.so` can find `libgnutls.30.dylib`.  
- Re‑signs the entire bundle ad‑hoc (`codesign --force --sign -`) and removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  

> **Why re‑sign?** macOS will otherwise flag the bundle as “damaged” and kill every binary inside it.

### 3.6. Create the bottle

```bash

# Create a new bottle named "Arknights Endfield" (win64, DXMT backend)

./scripts/create-bottle.sh
```bash

The script sets:

```ini
CX_GRAPHICS_BACKEND = dxmt
CX_ACTIVE_GRAPHICS_BACKEND = dxmt
CX_GRAPHICS_BACKEND = dxmt
WINEMSYNC = 0
```bash

You can later change the backend with the CrossOver GUI (Advanced → Graphics) or by editing `cxbottle.conf`.

### 3.7. Launch the game

#### 3.7.1. Using the provided launcher script

```bash

# From the bottle directory

./scripts/launch-endfield.sh
```bash

The script:

- Starts `wineserver` with the correct bottle.  
- Passes `-force-d3d11` to the game.  
- Enables debug logging (`DEBUG=light` or `DEBUG=1` for full CrossOver logs).  

#### 3.7.2. Direct wine command (advanced)

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11
```bash

> **Why the direct path?** The Gryphline launcher’s Chromium renderer crashes when started from the CrossOver GUI’s *Start* button. Launching via the direct `wine --cx-app` path bypasses that crash.

---

## Running the game

### 3.8. Graphics configuration

1. Open the **Arknights Endfield** bottle in CrossOver → **Advanced Settings → Graphics**.  
2. Set **Graphics** → **DXMT** (or **D3DMetal** if you have GPTK4 installed).  
3. Enable **DLSS (MetalFX)** only if you are using a DXMT build that includes the NGX resource‑parameter fix (see [DLSS compatibility](#dlss-compatibility)).  
4. Turn **MSync** on (default) to keep the bottle’s memory‑pressure stable.  

### 3.8.1. GPTK4 (optional)

If you want the performance boost of Apple’s Game Porting Toolkit 4:

1. Download the **“Evaluation environment for Windows games …”** DMG from Apple’s developer site.  
2. Mount the DMG and note its path (e.g. `/Volumes/EndfieldGPTK`).  
3. Run the patcher or the swap script with `GPTK_DIR` pointing at the DMG’s `redist/lib/external` folder:

```bash
GPTK_DIR="/Volumes/EndfieldGPTK/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

GPTK4 upgrades the bundled D3DMetal payload to **D3DMetal 4**, giving higher frame rates and lower RAM usage on supported hardware.

### 3.8.2. DLSS compatibility

- **Stock CrossOver 26.3** ships DXMT 0.80, which lacks the NGX fix → DLSS results in a black screen (`NGX: missing evaluation parameter Color`).  
- Use **TAAU** or **AMD FSR3** with that build, or upgrade to a DXMT build containing the fix from <https://github.com/3Shain/dxmt/pull/235>.  
- FineWine 1.2.3 does **not** include the DXMT fix; you must apply it manually or use a patched DXMT binary.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|-----------|--------------|-----|
| **CrossOver_Endfield_Patch.app is damaged and can’t be opened** | Bundle seal is broken (missing ad‑hoc signature) | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) or manually: `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app && codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` |
| **ACE “driver error 13” persists** | Patched `ntoskrnl.exe` or `lsass.exe` not loading | Verify the bottle’s `cxbottle.conf` shows `CX_GRAPHICS_BACKEND=dxmt`; ensure the patched `ntoskrnl.exe` is present in `lib/wine/x86_64-windows/`. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12; CrossOver still uses D3DMetal. | Force DirectX 11 (`-force-d3d11` or “Launch with DirectX 11” in the launcher). |
| **Game crashes after a late‑2026 update (log ends in `err:ntoskrnl:KeBugCheckEx 65636157 …`)** | New ACE‑CORE driver (`ACE-CORE*.sys`) bug‑checks on `DriverInit` return‑address check. | Apply the **downstream fix** from `mary-ext/crossover-wine-endfield` (patches `0004` and `0007`) and ensure `lsass.exe` is present (the script creates it automatically). |
| **Launcher crashes repeatedly** | QtWebEngine renderer (`QtWebEngineProcess.exe`) OOM under Wine. | Use the direct‑wine launch (`scripts/launch-endfield.sh`) or the double‑clickable `Arknights Endfield.app`. |
| **High RAM usage / freeze on 16 GB Macs** | Memory‑pressure freeze (swap > 6 GB). | Close browsers, Discord, Creative Cloud, and other heavy apps before launching. Reduce in‑game texture quality or render scale. |
| **Game stops after a game update (white screen)** | Renderer reset to Vulkan/DX12. | Re‑select **DirectX 11** in the launcher or add `-force-d3d11` to the launch command. |

### Debug logging

- **Light debug** (default): `DEBUG=light ./scripts/launch-endfield.sh` – shows only Wine errors.  
- **Full CrossOver log**: `DEBUG=1 ./scripts/launch-endfield.sh` – very heavy; useful for deep diagnostics.  
- **Process‑only**: `WINEDEBUG=+process ./scripts/launch-endfield.sh` – captures only process‑related messages.  

Logs are written to `~/endfield-debug/<timestamp>/` (e.g. `cxlog.txt`).

---

## References & Further Reading

- **How It Works** – the full architectural deep‑dive: **[13-working-solution.md](#13-working-solution)**  
- **Stage 1 protector fault** – detailed analysis of the `0x6CD268` loop: **[12-stage1-protector-fault.md](#12-stage1-protector-fault)**  
- **ACE‑CORE regression** – why the new driver bugchecks (`0x65636157`) and how the fix was ported: **[14-ace-core-regression.md](#14-ace-core-regression)**  
- **Linux vs. macOS comparison** – why dw‑proton patches are necessary but not sufficient: **[11-linux-vs-macos-comparison.md](#11-linux-vs-macos-comparison)**  
- **Performance on 16 GB Macs** – measured memory/CPU/GPU behaviour: **[14-performance-on-16gb-macs.md](#14-performance-on-16gb-macs)**  
- **Graphics & GPTK** – backend selection, optional GPTK4 upgrade: **[06-graphics-and-gptk.md](#06-graphics-and-gptk)**  
- **Rosetta 2 & Windows spoofing** – environment detection surface: **[07-rosetta-and-windows-spoofing.md](#07-rosetta-and-windows-spoofing)**  
- **Risk register** – what could still kill the project: **[08-risks-unknowns-open-questions.md](#08-risks-unknowns-open-questions)**  
- **Implementation roadmap** – milestones 0‑13 and the ordered plan: **[09-implementation-roadmap.md](#09-implementation-roadmap)**  
- **Milestone 1 results** – the exact failure signature captured on stock CrossOver: **[10-milestone-1-results.md](#10-milestone-1-results)**  
- **Graphics performance** – per‑chip FPS targets, thermal behaviour, swap pressure: **[14-performance-on-16gb-macs.md](#14-performance-on-16gb-macs)**  
- **Launcher QtWebEngine crash** – why the GUI fails and the direct‑wine workaround: **[15-launcher-qtwebengine-crash.md](#15-launcher-qtwebengine-crash)**  

---

## Verification Checklist

- [ ] `CrossOver_Endfield_Patch.app` launches without “damaged” warnings.  
- `WINEDEBUG=+loaddll,+module,+ntoskrnl ./scripts/launch-endfield.sh` shows **no** `err:ntoskrnl:KeBugCheckEx 65636157`.  
- The game reaches the **login screen** and you can log in.  
- `lsass.exe` (the stub created by `scripts/build-wine.sh`) is running in the bottle.  
- The **DXMT** backend reports `set_graphics_backend using d3dmetal as the graphics backend` in the log.  

If all of the above hold, the solution is confirmed working.

---

*Document generated 2026‑09‑23. For the latest updates, see the project’s GitHub repository.*
