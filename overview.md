# Overview

**Endfield_FineWine** is a community‑maintained compatibility layer that enables **Arknights: Endfield** to run on Apple Silicon macOS via a custom‑patched **CrossOver** Wine build.  

> **Status (2026‑09‑23):** ✅ Working – verified on an M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0) and on M3 / macOS 26.5.  

---  

## Quick Start

### 1. Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 and 26.5. |
| **Rosetta 2** | Required for the x86_64 Wine build. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (the exact Wine ABI used by the patched build). A licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command‑Line Tools** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon `/opt/homebrew`). |
| **The game** | A licensed copy of **Arknights: Endfield** (installed via the Gryphline launcher). |
| **Disk / time** | ~5 GB for the build tree; ~20–60 min to build on an M4. |

### 2. Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

If you prefer a step‑by‑step approach:

```bash
./scripts/build-wine.sh deps      # install Homebrew deps (bison, mingw‑w64, meson, …)
./scripts/build-wine.sh fetch     # download CrossOver 26.3 Wine source (~142 MiB)
./scripts/build-wine.sh apply     # apply all 24 patches (verified clean)
./scripts/build-wine.sh configure # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build     # make -j (≈20‑60 min on an M4)
```javascript

> **Note:** The build produces a **64‑bit‑only** Wine (no `win32on64` needed).  

### 3. Deploy the patched Wine into CrossOver

The recommended way is to let the script handle the swap:

```bash
./scripts/swap-into-crossover.sh
```javascript

This script:

1. Copies the installed `CrossOver.app` into a staging folder.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
4. Verifies the signature and moves the result to `/Applications/CrossOver_Endfield_Patch.app`.  

If you prefer a manual approach, see **[05‑swapping-into-crossover.md](05-swapping-into-crossover.md)** for a detailed walkthrough.

### 4. Create the game bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with:

- **Graphics backend:** `d3dmetal` (CrossOver’s bundled D3DMetal)  
- **MSync** enabled (required for stable memory handling)  
- **DLSS** support (via MetalFX) – see the DLSS note in **[graphics-performance.md](graphics-performance.md)**.  

You can also create a bottle manually or re‑configure an existing one; see **[05‑swapping-into-crossover.md](05-swapping-into-crossover.md)**.

### 5. Install the game

1. Open the newly created bottle in CrossOver.  
2. Choose **Install Application into Bottle** → point to the Windows launcher you downloaded from <https://endfield.gryphline.com>.  
3. Follow the launcher’s UI (login, download the game, let it install).  

> **Why an alias?** The Gryphline launcher’s Chromium/QtWebEngine renderer crashes when started from CrossOver’s *Start* button. The double‑clickable **`Arknights Endfield.app`** that the installer creates launches the launcher via the **direct `wine --cx-app`** path, bypassing the crash.  

### 6. Launch the game

- **Double‑click `Arknights Endfield.app`.** This opens the Gryphline launcher (the Chromium UI) and lets you install, update, and play.  
- **Direct launch (once installed):**  

```bash
./scripts/launch-endfield.sh

# or, manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Tip:** The `-force-d3d11` flag forces the Unity engine to use DirectX 11, which is the only renderer that works reliably under CrossOver.

---  

## Hardware Specs & Real‑World Performance

> **Tested machine:** Apple M4 Pro (12‑core: 8 P + 4 E), 24 GB unified memory, macOS 27.0, CrossOver 26.2/26.3.  

| Configuration | Expected FPS (max settings) |
|---------------|-----------------------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | **~120 FPS** (DXMT + `-force-d3d11` + TAAU) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | ~60 FPS (Medium, 100 % render scale) |
| **M3 (base, 8‑core, 24 GB)** | 45–60 FPS (GPU‑bound above ~1440p) |
| **M4 Pro (16 GB)** | 45–60 FPS (DXMT + `-force-d3d11` + TAAU) |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling, severe thermal throttling. |

### Key performance take‑aways

- **CPU is the bottleneck** – Rosetta 2 JIT translation and the Unity main thread peg the single core at ~100 % sustained.  
- **RAM is the limiting factor** on 16 GB machines; the game’s 5–6 GB GPU allocation competes with the OS and other apps.  
- **GPU headroom is abundant** on M4 Pro; performance is driven by CPU and memory bandwidth.  
- **Close background apps** (browsers, Discord, Creative Cloud, AI assistants) before launching to avoid swap pressure.  

### Thermal & Power

- Expect the chip to reach **~90 °C** under sustained play on actively cooled hardware.  
- Use a cooling pad or run on a Mac with a fan (MacBook Pro, Mac Studio, Mac mini).  

### MacBook Air warning

MacBook Air lacks active cooling; sustained CPU translation under Rosetta will cause **thermal throttling** and frequent stalls. **Not supported** for this workload.  

---  

## Technical Architecture

### 1. High‑level flow

```bash
Endfield.exe (Unity IL2CPP, 64‑bit)
   → EndfieldBase.dll (TenProtect “tpshell” protector)
   → ACE anti‑cheat (ACE‑Base64.dll, ACE‑Service64.exe, ACE‑BASE.sys)
   → DXMT (D3D11 → Metal) or D3DMetal (direct Metal)
   → Apple Silicon GPU (Metal 3/4)
```bash

### 2. The two novel Rosetta 2 fixes

| Bug | Symptom | Fix (in `dlls/ntdll/unix/signal_x86_64.c`) |
|-----|---------|-------------------------------------------|
| **Plain NOP (`0F 1F`) fault** | `c000001d` (illegal‑instruction) → infinite SEH unwind → stack overflow | Decode the multi‑byte NOP length (mod/rm + optional SIB + displacement) and advance `RIP` past it. |
| **Privileged instruction (`mov rbx, cr3`)** | `EXCEPTION_PRIV_INSTRUCTION` → ACE aborts with “driver error 13” | Call Wine’s `is_privileged_instr()`; if true, deliver `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. |

Both fixes are **general CrossOver‑on‑Apple‑Silicon bugs** and should be upstreamed to CodeWeavers (Bug 45083).

### 3. Anti‑cheat patching (dw‑proton)

- **Int3‑stub `KiUser*Dispatcher`** (`dlls/kernel32/module.c`): intercept `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and return a naked `int3` (`0xCC`) stub.  
- **Guarded by `#ifdef __x86_64__`** and a process‑name gate (`Endfield.exe` or `EM-Win64-Shipping.exe`).  
- **Optional force‑enable** via environment variable `PROTON_ENABLE_INT3_HACK=1`.  

These patches are **necessary** for ACE to initialise; they do **not** bypass the anti‑cheat, only make the environment appear “Windows‑like”.

### 4. Graphics translation pipeline

| Backend | Flag / Setting | What it does | Recommended for Endfield |
|---------|----------------|--------------|--------------------------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` (or `-force-d3d11`) | DirectX 11 → Metal (thin, native D3D11→Metal) | ✅ **Best choice** – fastest, lowest RAM, supports TAAU/FSR3. |
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` (or `-force-metal`) | DirectX 11/12 → Metal (via Apple’s D3DMetal framework) | Works but ~30‑40 % lower FPS than DXMT. |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | DirectX 10/11 → Vulkan → MoltenVK → Metal | Experimental; higher CPU overhead, EFMI not supported. |
| **Vulkan (native)** | `GFXARGS=-force-vulkan` | DirectX/Vulkan → MoltenVK → Metal | Experimental; requires MoltenVK 1.4.2+ and may black‑screen after FPS/V‑Sync changes. |

#### DLSS under DXMT

- **Stock DXMT 0.80** (bundled with CrossOver 26.3) has a **parameter‑conversion bug** that prevents DLSS from working.  
- Use **TAAU** or **AMD FSR3** until a patched DXMT (with the NGX resource‑parameter fix from <https://github.com/3Shain/dxmt/pull/235>) is available.  
- **GPTK4** updates the separate D3DMetal backend; it does **not** affect DXMT.  

### 5. Why DXMT + `-force-d3d11` wins

- **Thin translation layer** – maps D3D11 calls almost 1:1 to Metal, avoiding the heavier D3DMetal internal pipeline.  
- **GPTK4 synergy** – improves Metal shader compilation and resource handling, which benefits DXMT more than D3DMetal.  
- **Mod compatibility** – EFMI’s `d3d11.dll` wrapper chains cleanly through DXMT.  
- **Lower RAM usage** – ~8–12 GB vs. ~16 GB for D3DMetal, making the game viable on 16 GB machines.  

---  

## Installation & Setup

### 1. Requirements (re‑stated)

| Item | Minimum / Recommended |
|------|-----------------------|
| **Mac** | Apple Silicon (M‑series). |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 and 26.5. |
| **Rosetta 2** | Required for the x86_64 Wine build. |
| **CrossOver** | **26.3** (licensed). |
| **Xcode CLT** | `xcode-select --install`. |
| **Homebrew** | `/opt/homebrew` (Apple Silicon). |
| **Disk** | ~5 GB for source + build artefacts. |
| **Time** | ~20‑60 min build on an M4. |

### 2. Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

Or step‑by‑step:

```bash
./scripts/build-wine.sh deps      # install bison, mingw‑w64, meson, …
./scripts/build-wine.sh fetch     # download CrossOver 26.3 source
./scripts/build-wine.sh apply     # apply all patches
./scripts/build-wine.sh configure # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build     # make -j
```bash

### 3. Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

- Copies `CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
- Swaps the three patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`.  
- Re‑signs the bundle (`codesign --force --sign -`).  
- Verifies the signature (`codesign --verify`).  

> **Manual alternative** – see **[05‑swapping-into-crossover.md](05-swapping-into-crossover.md)** for a hand‑crafted recipe.

### 3. Create the game bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with:

- **Graphics backend:** `d3dmetal` (CrossOver’s bundled D3DMetal)  
- **MSync** enabled (required for stable memory handling)  
- **DLSS** support (via MetalFX) – see **[graphics-performance.md](graphics-performance.md)** for details.  

You can also re‑configure an existing bottle; see **[05‑swapping-into-crossover.md](05-swapping-into-crossover.md)**.

### 4. Install the game

1. Open the new bottle in CrossOver.  
2. Choose **Install Application into Bottle** → select the Gryphline launcher (`Launcher.exe`).  
3. Log in, let the launcher download and install **Arknights: Endfield**.  

> The launcher’s Chromium renderer crashes when launched from CrossOver’s *Start* button. The double‑clickable **`Arknights Endfield.app`** that the installer creates launches the launcher via the direct `wine --cx-app` path, which is stable.

### 5. Launch the game

- **Default (recommended):** double‑click `Arknights Endfield.app`.  
- **Direct launch (skip launcher):**  

```bash
./scripts/launch-endfield.sh

# or manually:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Debug logging:** set `DEBUG=1` (or `DEBUG=light`) to capture a full CrossOver log, or use `WINEDEBUG=+loaddll,+seh` for more granular insight.

---  

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** (repeated) | Bundle signature is broken after manual edits. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) or run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12. | Launch with `-force-d3d11` (via `scripts/launch-endfield.sh` or the launcher’s **Launch with DirectX 11** dropdown). |
| **Game crashes with “err:ntoskrnl:KeBugCheckEx 65636157 …”** | New ACE‑CORE driver (`ACE-CORE*.sys`) bugchecks on `DriverInit` return‑address check. | Apply the **ACE‑CORE** patches (downstream fork `mary-ext/crossover-wine-endfield`) or wait for the upstream fix. |
| **Launcher crashes immediately** | QtWebEngine/Chromium renderer under Wine. | Use the **direct wine path** (`Arknights Endfield.app`) or the **`scripts/launch-endfield.sh`** script which bypasses the GUI start button. |
| **Memory‑pressure freeze** (picture freezes, sound continues) | Swap > 6 GB with free memory ≈ 0. | Quit background apps, lower in‑game settings (Texture → Medium/Low), or cap FPS to 60. |
| **`unimplemented function … aborting`** (e.g., `msimg32.dll.AlphaBlend`) | Missing or mismatched Wine export. | Ensure you are using the **patched Wine** built by `scripts/build-wine.sh`; do **not** replace `d3d11.dll`/`d3d12.dll` with the `apple_gptk` copies – that breaks `unityplayer.dll` init (error 1114). |
| **`0xe0000008` (Out‑of‑Memory) in QtWebEngineProcess** | Chromium‑under‑Wine compositor OOM. | Not a Wine bug – the workaround is to launch via the direct wine path (`Arknights Endfield.app`) or use `scripts/launch-endfield.sh`. |

### Debug logging

- **Full log:** `CX_LOG=~/endfield-debug/$(date +%s)/cxlog.txt "$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "+..." --wait-children`  
- **Lightweight log (stderr only):** `"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children > wine.log 2>&1`  

---  

## References & Further Reading

- **Installation & build** – **[installation.md](installation.md)**  
- **Graphics & performance tuning** – **[graphics-performance.md](graphics-performance.md)**  
- **Troubleshooting guide** – **[troubleshooting.md](troubleshooting.md)**  
- **Performance on 16 GB machines** – **[14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**  
- **ACE‑CORE regression analysis** – **[14‑ace-core-regression.md](14-ace-core-regression.md)**  
- **Stage‑1 protector fault** – **[12‑stage1-protector-fault.md](12-stage1-protector-fault.md)**  
- **Working solution (full story)** – **[13‑working‑solution.md](13-working-solution.md)**  

---  

*End of Overview page.*
