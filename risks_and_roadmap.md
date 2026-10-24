# Risks and Roadmap

*Endfield_FineWine – Project History*  

> **Status (2026‑07‑14):** ✅ **Working** – Arknights: Endfield launches on Apple Silicon macOS under a custom‑patched CrossOver Wine, past the VMProtect/TenProtect protector, past the ACE anti‑cheat, and rendering through Apple’s D3DMetal.  
> **Key references:**  
> - [10‑milestone‑1‑results.md](10-milestone-1-results.md) – the real failure signature captured on stock CrossOver.  
> - [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md) – detailed analysis of the stage‑1 fault.  
> - [13‑working‑solution.md](13-working-solution.md) – the final patch set and deployment steps.  

---

## Overview

Arknights: Endfield (Gryphline / Tencent) uses **ACE – Anti‑Cheat Expert**, a rebranded TenProtect kernel driver. The game was previously considered impossible on macOS because the ACE driver cannot be loaded by Wine/CrossOver.  

The solution consists of:

1. **Stage‑1** – a Rosetta‑2‑specific exception‑handling fix in `EndfieldBase.dll` (the VMProtect/TenProtect “tpshell” protector).  
2. **Stage‑2** – dw‑proton’s anti‑cheat patches (int3‑stub, ntoskrnl em‑backports, QPC timing, etc.) that make the ACE driver load and run.  

The roadmap below shows how to de‑risk each stage, validate the build pipeline, and finally ship a reproducible, signed CrossOver bundle that runs Endfield on Apple Silicon.

---

## Risks

The project is de‑risked by a **two‑stage approach**. Each risk is described, its current status, and concrete mitigation steps.

### 1. ACE runs a macOS check no user‑space Wine patch can satisfy

**What it is** – ACE may fingerprint the Rosetta 2 environment (e.g. `VirtualApple` CPUID brand string, missing AVX‑512, Rosetta timing) and abort before the game even reaches the ACE driver.  

**Current status** – **DOWNGRADED** by Milestone 1. The actual failure captured on M3/CrossOver 26/27 is a **protector‑exception loop** (`EndfieldBase.dll`) *before* ACE loads, not a categorical ACE force‑quit.  

**Mitigation**  

| Step | Command / Action | Why it helps |
|------|------------------|--------------|
| 1️⃣ | `winecfg` → set **Windows version** to **Windows 10** (or 11) | Writes `HKCU\Software\Wine\CurrentVersion` keys that ACE reads; removes the “unknown OS” flag. |
| 2️⃣ | `wine reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f` | Hides Wine’s tell‑tale exports (`wine_get_version`, `wine_server_fd_to_handle`, …) – a cheap user‑space spoof that does **not** require a rebuild. |
| 3️⃣ | Run the **faithful launcher** (`GRYPHLINK/Launcher.exe`) instead of a direct `Endfield.exe` launch (see Milestone 1b). | Confirms whether the protector loop is the only blocker. |
| 4️⃣ | If ACE still aborts, run **Milestone 3** (Linux dw‑proton bisect) to identify the minimal patch set that satisfies ACE on Linux. | Shows whether the macOS failure is truly a macOS‑specific environment check or a missing kernel function. |

**References** – [07‑rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md), [10‑milestone‑1‑results.md](10-milestone-1-results.md).

---

### 2. Linux fixes don’t port to CrossOver’s Wine

**What it is** – dw‑proton’s patches (int3‑stub, ntoskrnl em‑backports, QPC timing) are written for **Proton’s Wine** (x86_64 native) and assume a clean Wine build. CrossOver’s `winecx` fork adds `win32on64` (Rosetta‑2‑translated) and a different `winecx` base version.  

**Current status** – **Not yet ported**. The int3 hack is `#ifdef __x86_64__`; a native arm64 CrossOver build would not compile it.  

**Mitigation**  

| Step | Action | Note |
|------|--------|--------|
| 1️⃣ | Build a **vanilla 64‑bit CrossOver Wine** (no patches) and verify it launches a trivial app (Milestone 4). | Confirms the build/swap/sign pipeline works before adding patches. |
| 2️⃣ | Apply **only the minimal patch subset** identified in Milestone 3 (int3 hack + required ntoskrnl exports + QPC timing). | Keeps the patch set small and focused. |
| 3️⃣ | Re‑sign the patched bundle (see Milestone 5) and test Endfield. | If the game still fails, the problem is outside the patch set (e.g., Rosetta timing). |

**References** – [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md), [08‑risks‑unknowns‑open‑questions.md](08-risks-unknowns-open-questions.md).

---

### 3. Build‑toolchain unavailability

**What it is** – `win32on64` requires CodeWeavers‑patched clang/LLVM. The `gcenx/wine/cx-llvm` Homebrew bottle was removed (issue #51, May 2025).  

**Mitigation**  

| Option | How to obtain | Pros / Cons |
|------|-------------|-------------|
| **Compile bundled clang/LLVM** from the CrossOver source tarball (`crossover-sources-26.x.tar.gz`). | `./configure` → `make` (multi‑hour). | Self‑contained, version‑matched, but slower. |
| **Use a pre‑built `cx-llvm` bottle** (if still available). | `brew install gcenx/wine/cx-llvm`. | Fast, but bottle may be unavailable (issue #51). |
| **Switch to WoW64‑only** (no 32‑bit code). | Endfield is 64‑bit only → no `win32on64` needed. | Simplifies the toolchain; only standard clang/LLVM required. |

**References** – [04‑building‑crossover‑wine.md](04-building-crossover-wine.md), [09‑implementation‑roadmap.md](09-implementation-roadmap.md).

---

### 4. Rosetta 2 timing / sync mismatch

**What it is** – ACE is timing‑sensitive (uses `NtDelayExecution`). The QPC‑based busy‑wait reimplementation (`dlls/ntdll/unix/sync.c`) was validated on Linux x86_64. Under Rosetta 2 the timing may diverge enough to cause ACE to miss its expected window.  

**Mitigation**  

| Action | Command / Check |
|------|----------|----------|
| Verify QPC accuracy on your machine | `sysctl vm.swapusage` → `memory_pressure` → `ps -M -p $(pgrep -f Endfield)` |
| Test the **timing‑sensitive path** with `WINEDEBUG=+ntoskrnl,+module,+loaddll` and watch for `KeBugCheckEx 0x65636154` (the “Tace” bugcheck). | If it appears, you need to tune the QPC loop (e.g., increase `select()` timeout). |
| Ensure **MSync** is enabled in the bottle (`CX_GRAPHICS_BACKEND=d3dmetal` + `WINEMSYNC=1`). | Prevents the memory‑pressure freeze described in [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md). |

**References** – [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md), [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md).

---

### 5. macOS code‑signing / hardened runtime / library validation blocks swapped binaries

**What it is** – SIP protects `/Applications` but **does not** protect user‑installed apps. After you replace CrossOver’s binaries, macOS may reject the bundle because the **bundle’s code signature is missing** or because a swapped library fails Apple’s **library validation** (error 1114).  

**Mitigation**  

| Step | Command | Explanation |
|------|---------|-------------|
| **A. Strip the bundle’s signature** (CXPatcher‑style) | `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` | Removes the existing signature; the loader falls back to unsigned‑load behavior. |
| **B. Re‑sign the whole bundle ad‑hoc** | `codesign --force --deep --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` | Adds an ad‑hoc signature that satisfies SIP on Apple Silicon; required for any swapped PE/DLL. |
| **C. Remove quarantine** | `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` | Removes the Gatekeeper “damaged” flag that would otherwise block execution. |
| **D. Verify** | `codesign --verify --deep --strict CrossOver_Endfield_Patch.app` | Ensures the bundle is valid before the first launch. |
| **E. Optional – allow unsigned libraries** | Add `com.apple.security.cs.disable-library-validation` to the bundle’s entitlements (via `codesign --force --sign - …`). | Needed only if you replace `ntdll.so`, `kernel32.dll`, etc. with unsigned copies. |

**Practical recipe (2026‑09, CrossOver 26.3 / macOS 27)**  

```bash

# 1. Copy the original CrossOver.app to a new location

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Strip the existing signature (CXPatcher style)

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app

# 3. Verify

codesign --verify --deep --strict CrossOver_Endfield_Patch.app && echo "✅ Bundle verified"

# 4. Launch the game (direct or via Gryphline launcher)

./scripts/launch-endfield.sh   # uses -force-d3d11
```text

**References** – [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md), [08‑risks‑unknowns‑open‑questions.md](08-risks-unknowns-open-questions.md).

---

## Roadmap

The roadmap is ordered by **information gain** and **cost**. Milestones 0‑1 are already complete; the remaining milestones are listed with their purpose, dependencies, and concrete steps.

### Milestone 0 – Environment inventory (30 min, no risk)

*Goal*: Record exactly what you are running (CrossOver version, Wine base, macOS version, hardware).  

**Steps**  

```bash

# CrossOver version + Wine version it bundles

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# Is the bundled Wine x86_64 or arm64?

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver
file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64 2>/dev/null

# macOS + hardware

sw_vers
uname -m
sysctl -n machdep.cpu.brand_string
```text

**Record** the output in a `inventory.txt` file – this feeds every later decision.

**Reference** – [09‑implementation‑roadmap.md](09-implementation-roadmap.md).

---

### Milestone 1 – Capture the REAL failure signature ⭐

*Goal*: Verify the exact failure mode on **stock** CrossOver (no patches).  

**Steps**  

```bash

# 1. Create a fresh bottle (or use an existing one)

./scripts/create-bottle.sh "Arknights Endfield"

# 2. Launch via the Gryphline launcher (GUI) – this is the “faithful” path

./scripts/launch-endfield.sh   # or click the “Launch” button in the GUI

# 3. Capture logs with full debug channels

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin"
"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" &> "$CX_LOG"
```python

**What to look for**  

- `EXCEPTION_ACCESS_VIOLATION (c0000005)` at **address 0x6CD268** in `EndfieldBase.dll`.  
- Repeated “collided unwind” messages and a **stack‑overflow** after ~273 faults.  
- No ACE (`ACE-Service64.exe`) or `ntoskrnl` import warnings – the failure occurs **before** ACE loads.  

**Decision**  

- If you see the above → **Stage 1 is the blocker** (user‑space fixable).  
- If ACE force‑quits with a clean “unimplemented function … aborting” → **categorical ACE failure** (kill‑signal).  

**Reference** – [10‑milestone‑1‑results.md](10-milestone-1-results.md), [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md).

---

### Milestone 2 – Free user‑space spoofs (no rebuild)

**Goal**: Isolate “environment detection” from “kernel‑API surface” without rebuilding.  

**Steps**  

```bash

# 1. Spoof the OS version

<CrossOver winecfg>            # GUI → Windows Version → Windows 10 (or 11)

# 2. Hide Wine exports (optional, per‑app)

<CrossOver wine> reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" \
    /v HideWineExports /d Y /f

# 3. Retest the faithful launcher path

./scripts/launch-endfield.sh   # or click “Launch” in the GUI
```json

**Interpretation**  

- **ACE progresses further** → environment detection was the issue; you can now try the int3 spoof (Milestone 6).  
- **No change** → the blocker is deeper (kernel‑API surface) – proceed to Milestone 6 (patch set).  

**Reference** – [07‑rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md).

---

### Milestone 3 – Linux baseline + patch bisect (no macOS compilation)

**Goal** – Prove that the dw‑proton patch set works on a known‑good Linux platform and identify the **minimal** subset that must be ported.  

**Steps**  

1. **Install Endfield** on an x86_64 Linux box using a pre‑built dw‑proton (Heroic, Lutris, or Proton‑GE). Verify it launches.  
2. **Bisect the 4 patches** in commit `b816be489` (int3 hack, gate, QPC timing, wintrust bypass).  
  - Disable the int3 hack (`PROTON_ENABLE_INT3_HACK=0`) and see if the game still launches.  
  - Remove em‑backports one‑by‑one; note which `ntoskrnl` export is actually called.  
  - Remove the QPC patch; verify timing still works.  
3. **Document the minimal patch set** (e.g. `int3‑stub + ntoskrnl‑em‑backports + QPC‑timing`).  

**Output** – a short list of patches (e.g. `0009‑int3‑stub`, `0004‑ntoskrnl‑em‑backports`, `0004‑qpc‑timing`) that you will apply in Milestone 6.  

**Reference** – [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md), [09‑implementation‑roadmap.md](09-implementation-roadmap.md).

---

### Milestone 4 – Toolchain + swap + sign pipeline proof (first build, no patch risk)

**Goal** – Verify that you can **build**, **swap**, **sign**, and **load** an **unmodified** CrossOver Wine into a patched bundle, then launch a trivial app (e.g., `winecfg`).  

**Steps**  

1. **Obtain the correct CrossOver source** (match the Wine base version you installed).  
   ```bash

# Example: download the tarball for CrossOver 26.3

   curl -L -o crossover-sources-26.3.tar.gz \
        https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.tar.gz
   tar -xzf crossover-sources-26.3.tar.gz
   cd crossover-sources-26.3
```bash

2. **Install the toolchain** (Homebrew on Apple Silicon).  

   ```bash
   brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
   brew install freetype gnutls molten-vk sdl2
```bash

3. **Build the 64‑bit Wine** (under Rosetta 2).  

   ```bash
   export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
   export CC="$(brew --prefix cx-llvm)/bin/clang"
   export CXX="${CC}++"
   export BISON="$(brew --prefix bison)/bin/bison"
   export MACOSX_DEPLOYMENT_TARGET=10.14
   export BUILDROOT="$PWD/build"
   export INSTALLROOT="$PWD/install"

   mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
   ./configure --enable-win64 --with-vulkan --disable-tests \
       --without-alsa --without-capi --without-dbus --without-inotify \
       --without-oss --without-pulse --without-udev --without-usb \
       --without-v4l2 --without-gsm --without-quicktime --without-x
   make -j$(sysctl -n hw.ncpu)
```bash

4. **Build the 32‑on‑64 tree** (optional, only if you need 32‑bit support).  

5. **Swap the binaries** into a copy of `CrossOver.app`.  

   ```bash
   APP="/Applications/CrossOver.app"
   DEST="/Applications/CrossOver_Endfield_Patch.app"
   ditto --noextattr --noqtn "$APP" "$DEST"

# Copy the newly built binaries

   cp -a "$BUILDROOT/wine64/bin/wine64" "$DEST/Contents/SharedSupport/CrossOver/bin/"
   cp -a "$BUILDROOT/wine64/lib/wine/"* "$DEST/Contents/SharedSupport/CrossOver/lib/wine/"

# Re‑sign and strip quarantine

   codesign --force --deep --sign - --preserve-metadata=entitlements "$DEST"
   xattr -drs com.apple.quarantine "$DEST"
```bash

6. **Launch a test app** (e.g., `winecfg` or `notepad`).  

   ```bash
   "$DEST/Contents/SharedSupport/CrossOver/bin/wine64" \
       "$DEST/Contents/SharedSupport/CrossOver/bin/winecfg" \
       --bottle "test-bottle" &
```python

**Decision** – If the test app runs without crashing, the pipeline is sound; you can now safely apply the patched patches (Milestone 6).

**Reference** – [04‑building‑crossover‑wine.md](04-building-crossover-wine.md), [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md).

---

### Milestone 5 – (optional) Graphics payload integration

If Endfield needs **GPTK4 / D3DMetal 4** for optimal performance, stage the payload swap after the game launches (Milestone 7). Use CXPatcher or a manual `ditto`/`codesign` workflow; see [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md).

---

### Milestone 6 – Port the minimal patch subset ⭐

**Goal** – Apply the **minimal** dw‑proton patches that make Endfield launch on macOS.  

**Patches to apply** (order matters):  

| Patch | File(s) | Purpose |
|------|---------|---------|
| `0009‑int3‑stub` | `dlls/kernel32/module.c` | Spoof `KiUserApcDispatcher` / `KiUserCallbackDispatcher` with a 4×`int3` stub (guarded by `#ifdef __x86_64__` and process‑name gate). |
| `0004‑ntoskrnl‑em‑backports` | `dlls/ntoskrnl.exe/ntoskrnl.c`, `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | Implement the 18 required kernel functions (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, …). |
| `0004‑qpc‑timing` | `dlls/ntdll/unix/sync.c` | Replace relative `NtDelayExecution` waits with QPC‑based busy‑wait. |

**How to apply**  

```bash

# 1. Apply the int3 hack

git apply patches/stage2-dwproton/misc/0009-int3-stub.patch

# 2. Apply the em‑backports

git apply patches/stage2-dwproton/ace-core/0004-ntoskrnl-Implement-ACE-CORE-new-imports.patch

# 3. Apply the QPC timing patch

git apply patches/stage2-dwproton/misc/0004-qpc-timing.patch
```python

**Verification**  

```bash

# Re‑build the Wine tree

./scripts/build-wine.sh all

# Swap into a fresh CrossOver copy (see Milestone 5)

./scripts/swap-into-crossover.sh --bottle "Arknights Endfield" --app "$DEST_APP"

# Verify the patched modules are present

ls "$DEST/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
ls "$DEST/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

**Reference** – [patches/README.md](patches/README.md), [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md).

---

### Milestone 7 – Graphics & timing tuning

**Only after the game launches** (i.e., after Milestone 6).  

| Backend | How to enable | Expected outcome |
|---------|---------------|----------------|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Set in bottle `cxbottle.conf` or via `./scripts/create-bottle.sh` (`UPDATE=1`). | Full D3D11 → Metal translation; best FPS on M4 Pro (≈120 FPS). |
| **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) | Default for unpatched CrossOver; can be forced with `-force-metal`. | Works but ~50 % slower and uses more RAM. |
| **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`) | Set backend in bottle; launch with `-force-d3d11`. | Vulkan → MoltenVK; stable but higher memory usage. |
| **MoltenVK (Vulkan default)** | Launch with `GFXARGS=-force-vulkan` (or via GUI). | Works with patched MoltenVK 1.4.2; may black‑screen after FPS changes (fixed by `swap-into-crossover.sh`). |

**Tuning tips**  

- **Cap FPS** (`-force-d3d11` + in‑game “60 FPS” or `D3DM_MAX_FPS=60`).  
- **Lower render scale** (70‑80 %) and **disable Volumetric Fog/Cloud** to reduce memory pressure on 16 GB Macs.  
- **Use TAAU or AMD FSR3** on stock DXMT; enable **DLSS via MetalFX** only with a DXMT build that includes the NGX resource‑parameter fix (see [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)).  

**Reference** – [graphics-performance.md](graphics-performance.md), [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md).

---

### Milestone 8 – Memory‑pressure freeze on 16 GB Macs

**Observed symptom** – the game freezes while sound continues playing; swap usage climbs past 6 GB and free memory drops to near 0.  

**Root cause** – unified memory contention (GPU VRAM shares the same pool as the OS and other apps).  

**Mitigations**  

| Action | Command / Setting |
|--------|-----------------|
| Quit background apps (browsers, Discord, Creative Cloud) | `killall Safari; killall Discord` |
| Cap FPS to 60 FPS | `./scripts/launch-endfield.sh -force-d3d11 -fps 60` |
| Lower texture quality to **Medium** | In‑game graphics settings |
| Use **DXMT** backend (lower RAM usage) | `CX_GRAPHICS_BACKEND=dxmt` |
| Force‑disable MSync for the bottle (if needed) | `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` |

**Reference** – [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md).

---

### Milestone 8 – Graphics backend selection (D3DMetal / DXMT / DXVK / Vulkan)

**Recommendation** – start with **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) and `-force-d3d11`.  

- **DXMT** provides a native D3D11 implementation that works with the patched CrossOver build and is the backend where ReShade and other DX11 mods are known to work on macOS.  
- **D3DMetal** is the fallback; it is slower and uses more RAM.  
- **DXVK** is a viable fallback but adds a Vulkan→Metal hop and does not support DLSS.  
- **Vulkan** (MoltenVK) is the most flexible but requires a newer MoltenVK (1.4.2+) and may still black‑screen after swapchain recreation.  

**How to set the backend**  

```bash

# In the bottle configuration (cxbottle.conf) or via the GUI:

CX_GRAPHICS_BACKEND=dxmt   # or d3dmetal, dxvk, wined3d
```bash

**Reference** – [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md), [03‑crossover‑wine‑architecture.md](03-crossover-wine-architecture.md).

---

### Milestone 9 – Toolchain validation (build + swap + sign)

**Steps** (re‑stated for emphasis)  

1. Build **unmodified** `wine64` and `wine32on64` (x86_64) under Rosetta 2.  
2. **Swap** the built binaries into a fresh `CrossOver_Endfield_Patch.app`.  
3. **Re‑sign** the bundle ad‑hoc:  

   ```bash
   codesign --force --deep --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
   xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
```bash

4. **Launch** a trivial app (`winecfg` or `notepad`) from the patched bundle.  

If any step fails, resolve the specific risk (toolchain, signing, quarantine) before proceeding.

**Reference** – [09‑implementation‑roadmap.md](09-implementation-roadmap.md), [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md).

---

### Milestone 7 – Graphics & timing tuning (post‑launch)

- **Force DirectX 11** (`-force-d3d11` or GUI “Launch with DirectX 11”).  
- **Enable MSync** in the bottle (`WINEMSYNC=1`).  
- **Test timing stability** with `WINEDEBUG=+ntoskrnl,+module,+loaddll` while playing a long session.  

**Reference** – [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md), [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md).

---

### Milestone 8 – Memory‑pressure freeze on 16 GB Macs

**Symptoms** – freeze, high swap, low free memory.  

**Key settings**  

```bash

# Example bottle creation that avoids the freeze

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh "Arknights Endfield"
```bash

**Tips**  

- Keep **free memory** > 200 MB before launching.  
- Close heavy apps (Chrome, VS Code, Docker) before starting the game.  
- Use **DXMT** (lower RAM) instead of D3DMetal when possible.  

**Reference** – [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md).

---

### Milestone 9 – Toolchain validation (re‑run)

If you rebuild the patched Wine after Milestone 6, repeat Milestone 4 to ensure the pipeline still works.  

**Checklist**  

- `make` succeeds without errors.  
- `swap-into-crossover.sh` completes without “bundle damaged” errors.  
- `codesign` verification passes.  
- A **trivial** game (e.g., `winecfg`) launches from the patched bundle.  

**Reference** – [09‑implementation‑roadmap.md](09-implementation-roadmap.md).

---

### Milestone 10 – Capture the real failure signature (already done)

The detailed log (`cxlog.txt`) from Milestone 1 shows the **protector exception loop** (`EndfieldBase.dll`) as the definitive failure. All subsequent milestones are built on this knowledge.

**Reference** – [10‑milestone‑1‑results.md](10-milestone-1-results.md).

---

### Milestone 11 – Linux vs. macOS comparison

The Linux failure (WineHQ 59411) occurs **after** ACE loads; the macOS failure is **earlier** (protector loop). This distinction justifies the two‑stage approach.  

**Reference** – [11‑linux‑vs‑macos‑comparison.md](11-linux-vs-macos-comparison.md).

---

### Milestone 12 – Stage‑1 protector fault (already solved)

The stage‑1 fault (`0x6CD268` execute‑fault) is solved by the **0F 1F NOP‑skip** patch in `dlls/ntdll/unix/signal_x86_64.c`.  

**Reference** – [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md).

---

### Milestone 13 – ACE‑CORE regression (Oct 2026)

The new `ACE‑CORE*.sys` driver bugchecks (`0x65636157`) because it validates the **return address** of `DriverInit`. The fix is to set bits 48‑63 of that address (see `mary-ext/crossover-wine-endfield` fork).  

**Reference** – [14‑ace‑core‑regression.md](14-ace-core-regression.md).

---

### Milestone 14 – Final polish & documentation

- Update all docs with the final patch set.  
- Add a **“Known Issues”** section to the wiki (e.g., launcher QtWebEngine crash – see [15‑launcher‑qtwebengine‑crash.md](15-launcher-qtwebengine-crash.md)).  
- Publish the **full build‑and‑swap scripts** in the repository’s `scripts/` folder.  

**Reference** – [13‑working‑solution.md](13-working-solution.md).

---

## Quick‑Start Checklist (for a fresh developer)

1. **Read Milestone 0** – record your environment.  
2. **Run Milestone 1** – capture the real failure on stock CrossOver.  
3. **Apply Milestone 2** (free spoofs) – confirm whether the protector loop is the only issue.  
4. **Build a vanilla 64‑bit CrossOver Wine** (Milestone 4).  
5. **Swap the binaries** into `CrossOver_Endfield_Patch.app` (Milestone 5).  
6. **Sign & de‑quarantine** the bundle (Milestone 5).  
7. **Run Milestone 6** – apply the minimal dw‑proton patches, rebuild, and test Endfield.  
8. **If the game launches**, move to Milestone 7 (graphics tuning) and Milestone 8 (memory‑pressure tuning).  

---

## Troubleshooting Tips

| Symptom | Likely cause | Quick fix |
|--------|--------------|-------------|
| `CrossOver_Endfield_Patch.app` “damaged and can’t be opened” repeatedly | Bundle seal is broken (missing `com.apple.quarantine` removal or incomplete `codesign`). | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| Game crashes immediately after launch, no log | Wrong bottle backend (`CX_GRAPHICS_BACKEND`) or missing `-force-d3d11`. | Verify `CX_GRAPHICS_BACKEND` in `cxbottle.conf`; add `-force-d3d11` to launch command. |
| `0xe0000008` crash in the Gryphline launcher | Chromium‑under‑Wine compositor OOM (renderer process). | Use the **direct wine path** (`wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`). |
| `KeBugCheckEx 0x65636157` after ACE loads | Missing `lsass.exe` stub or ACE‑CORE driver integrity check. | Ensure `lsass.exe` is present (installed via `ace-core/0007`) and that the driver’s `DriverInit` receives a kernel‑address return value (patch `0003`). |
| “Library not loaded: @rpath/libgnutls.30.dylib” | `ntdll.so` missing the `@loader_path/../../../lib64` rpath. | Run `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` then re‑sign. |

---

## Final Notes

- **Do not** modify the `patches/` directory directly; always work on a **copy** of the CrossOver source tree.  
- **Always keep a clean backup** of the original `CrossOver.app` before any swap.  
- **Test on a fresh bottle** after each major change – the bottle’s `cxbottle.conf` can hide subtle backend mismatches.  
- **Document every change** (commit message, date, and a short “why”) – this makes future debugging far easier.  

---  

*End of documentation.*
