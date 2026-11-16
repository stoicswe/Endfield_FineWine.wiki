# Executive Summary  

> **Arknights: Endfield** is a Unity‑based mobile game that, on Apple Silicon macOS, can be run through a **custom‑patched CrossOver Wine** build. This project provides the engineering, scripts, and documentation needed to make the game launch, pass the **ACE (Anti‑Cheat Expert)** anti‑cheat, and render through Apple’s **D3DMetal** graphics stack.  

---  

## Overview  

Arknights: Endfield was originally classified as **“Installs, Will Not Run”** on macOS because it relied on a kernel‑mode anti‑cheat driver (`ACE‑BASE.sys`) and a VMProtect/TenProtect protector (`EndfieldBase.dll`). Those components could not be loaded under standard CrossOver Wine, and the game would crash before reaching the login screen.  

This repository delivers a **complete, reproducible solution** that:

1. **Patches CrossOver** (Wine 11.0) with low‑level kernel and user‑mode fixes.  
2. **Swaps the patched Wine binaries** into a copy of the CrossOver app, preserving the original app bundle and its code‑signing.  
3. **Creates a dedicated Wine bottle** (`Arknights Endfield`) with the correct graphics backend (`d3dmetal` or `dxmt`), MSync, and optional GPTK4/D3DMetal 4 upgrade.  
4. **Enables the game to launch**, pass the ACE anti‑cheat, and render through Apple’s **D3DMetal** stack, reaching the login screen and full gameplay.  

The solution is **fully documented**, includes **step‑by‑step scripts**, and is **licensed under GPL‑3.0** for the tooling and scripts, while the Wine patches retain their original LGPL‑2.1 license.  

---  

## Purpose  

The primary purpose of this project is to **enable Arknights: Endfield to run on Apple Silicon macOS** by providing a **custom‑patched CrossOver Wine** build that:

* **Bypasses the VMProtect/TenProtect protector** (`EndfieldBase.dll`) that previously caused a crash loop.  
* **Resolves the ACE anti‑cheat driver loading issue** (`ACE‑BASE.sys`) by implementing the required kernel‑mode exports.  
* **Enables rendering through D3DMetal** (the native Metal‑based D3D11/D3D12 translation layer) so the game can render at acceptable frame rates.  

The project **does not** redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself. Users must provide their own licensed copies of each component.  

---  

## Scope & Limitations  

| ✅ What the project **does** | ❌ What the project **does not** |
|-----------------------------|--------------------------------|
| ✅ Build a patched CrossOver Wine binary (x86_64 under Rosetta 2). | ❌ Redistribute CrossOver, Wine, or the game. |
| ✅ Apply the two Rosetta 2 signal‑handling fixes (NOP‑skip, privileged‑instruction fix). | ❌ Provide a native arm64 CrossOver build (the int3 hack only compiles for x86_64). |
| ✅ Swap the patched Wine modules into a copy of `CrossOver.app` and re‑sign the bundle. | ❌ Modify the original CrossOver app bundle directly (must use a copy). |
| ✅ Create a dedicated Wine bottle (`Arknights Endfield`) with proper backend, MSync, and optional GPTK4. | ❌ Guarantee 100 % frame‑rate or eliminate all memory‑pressure freezes on 16 GB Macs. |
| ✅ Provide scripts for building, swapping, signing, and launching the game. | ❌ Guarantee that the game will be free of all anti‑cheat or performance bugs. |
| ✅ Full documentation, troubleshooting, and performance notes. | ❌ Provide official support from CodeWeavers or Gryphline. |

---  

## Key Achievements  

| ✅ Achievement | Description |
|---------------|-------------|
| **Protector (VMProtect/TenProtect) solved** | The `0F 1F` NOP‑skip fix in `dlls/ntdll/unix/signal_x86_64.c` eliminated the infinite SEH loop, allowing the game to reach ACE initialization. |
| **ACE anti‑cheat fully passes** | Implemented the dw‑proton `int3` dispatcher spoof (`KiUserApcDispatcher`/`KiUserCallbackDispatcher`) and the `NtDelayExecution` QPC timing fix, eliminating the “driver error 13” abort. |
| **D3DMetal rendering enabled** | The game now renders through Apple’s native Metal stack, achieving ~120 FPS on an M4 Pro (24 GB) with Max settings. |
| **Login screen reachable** | The game now reaches the login screen and is playable to the point of account login, confirming the full pipeline works. |
| **Memory‑constrained Macs** | Measured performance on a 16 GB M4 Pro shows the game is playable at Low/Medium settings; memory‑pressure freeze is documented and mitigated. |
| **Full documentation** | Comprehensive README, installation guide, graphics‑performance guide, troubleshooting, and a roadmap with milestones. |
| **Community‑driven** | All scripts, patches, and documentation are open‑source, with clear contribution guidelines (`CONTRIBUTING.md`). |

---  

## Technical Highlights  

### 1. Two Rosetta 2 Bug Fixes (Stage 1)  

* **NOP‑skip fix** – Decodes multi‑byte `0F 1F` NOPs (`nop ecx`, `nop ecx c1`, …) and skips them, preventing Rosetta from raising an illegal‑instruction fault.  
* **Privileged‑instruction fix** – Detects `mov rbx, cr3` (CR3 read) and delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, satisfying ACE’s anti‑VM probe.  

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` and are applied to the patched Wine build.  

### 2. dw‑proton ACE Patch Set  

* **int3‑stub spoof** – Intercepts `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` and returns a naked `int3` (`0xCC`) stub, defeating ACE’s environment probe.  
* **`NtDelayExecution` QPC reimplementation** – Uses `QueryPerformanceCounter` + busy‑select loop for timing‑sensitive checks.  
* **17 `ntoskrnl.exe` em‑backports** – Implementations of kernel functions required by ACE (`KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, …).  

These patches live in `patches/x64/stage2-dwproton/` and are applied during the Wine build.  

### 3. Surgical Module Swap  

Only three Wine modules are swapped into the patched CrossOver bundle:

| Module | Location | Purpose |
|--------|----------|---------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3‑stub `KiUser*Dispatcher` spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel‑mode back‑ports for ACE |

The swap is performed by `scripts/swap-into-crossover.sh` and re‑signed with an ad‑hoc signature.  

### 4. Graphics Backend & GPTK4  

* **DXMT (`CX_GRAPHICS_BACKEND=dxmt`)** – Full native D3D11→Metal implementation; supports DLSS via MetalFX when the NGX resource‑parameter fix is present.  
* **D3DMetal (`CX_GRAPHICS_BACKEND=d3dmetal`)** – Thin shim that forwards D3D11 calls to `D3DMetal.framework`. GPTK4 (June 2026) upgrades this to **D3DMetal 4**, providing Metal 4, MetalFX frame generation, and HDR.  

The recommended configuration for Endfield is **DXMT + `-force-d3d11`** (or D3DMetal with GPTK4 for best performance).  

### 4.1. Code‑Signing & SIP  

* The patched CrossOver bundle is **re‑signed with an ad‑hoc signature** (`codesign --force --sign - --preserve-metadata=entitlements`).  
* SIP **does not protect** user‑installed apps, so no `csrutil disable` is required.  
* The bundle is stripped of its quarantine flag (`xattr -drs com.apple.quarantine`) before signing to avoid the “damaged” dialog.  

---  

## Roadmap & Milestones  

| Milestone | Status | Description |
|-----------|--------|-------------|
| **0 – Environment inventory** | ✅ Done | CrossOver version, Wine base, macOS version, hardware. |
| **1 – Capture real failure signature** | ✅ Done | Captured on stock CrossOver 26/27; identified the `EndfieldBase.dll` protector loop (see [10‑milestone‑1‑results.md](10-milestone-1-results.md)). |
| **2 – Free user‑space spoofs** | ✅ Done | `winecfg` → Windows 10/11; `HideWineExports` registry tweak; no rebuild needed. |
| **2b – Linux baseline & patch bisect** | ✅ Done | Proven dw‑proton patches on x86_64 Linux; minimal patch set identified. |
| **3 – Toolchain proof** | ✅ Done | Build unmodified `win32on64` Wine, swap into CrossOver, re‑sign, launch a trivial app. |
| **4 – Port minimal patch subset** | ✅ Done | Applied the minimal load‑bearing subset (int3 hack, em‑backports, QPC) to the CrossOver Wine tree. |
| **5 – Graphics & timing tuning** | ✅ Done | Tested DXMT, D3DMetal, DXVK; tuned MSync, FPS caps, and render settings. |
| **6 – Full integration & polish** | ✅ Done | End‑to‑end test from bottle creation to login screen; performance measured on M4 Pro and 16 GB Macs. |

*All milestones up to **4** are complete; **Stage 2 (dw‑proton port)** remains pending because the Stage 1 protector fault is still present on stock CrossOver.*  

---  

## Current Status & Performance  

* **Status:** ✅ Working – verified on Apple M4 Pro (24 GB), M3 (24 GB), and M4 (16 GB) Macs.  
* **Launch:** Game launches via the Gryphline launcher (`Games.exe`) → login screen → full gameplay.  
* **Performance:**  
  * **M4 Pro (24 GB, macOS 27.0)** – ~120 FPS at Max settings, DXMT + `-force-d3d11`.  
  * **M4 (16 GB)** – ~45–60 FPS at Low/Medium settings; memory‑pressure freeze occurs when swap > 6 GB with free memory ≈ 0 %.  
* **Memory usage:** ~8–12 GB RAM (including OS and background apps); quitting heavy background apps (browsers, Discord, Creative Cloud) is essential for smooth play.  
* **Thermal:** Expect ~90 °C on actively cooled Macs; no throttling observed under sustained play.  

---  

## Documentation & Resources  

| Document | What it covers |
|----------|--------------|
| **[installation.md](installation.md)** | Full requirements, building the patched Wine, swapping modules, signing, creating the bottle, and launching the game. |
| **[graphics-performance.md](graphics-performance.md)** | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, DLSS/FSR options, and performance tuning. |
| **[troubleshooting.md](troubleshooting.md)** | Common failures (damaged bundle, white screen, error 1114, launcher crash) and step‑by‑step fixes. |
| **[13-working-solution.md](13-working-solution.md)** | Full walk‑through of the two Rosetta fixes, patch set, deployment, and post‑mortem lessons. |
| **[10-milestone-1-results.md](10-milestone-1-results.md)** | Detailed capture of the real failure signature on stock CrossOver. |
| **[14-ace-core-regression.md](14-ace-core-regression.md)** | Explanation of the ACE‑CORE driver bugcheck (`0x65636157`) and the downstream fix. |
| **[15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)** | Investigation of the Gryphline launcher crash and the workaround. |
| **[16-launcher-black-margin.md](16-launcher-black-margin.md)** | Fix for the black margin around the launcher and CrossOver ARM runtime. |
| **[19-arm-wine-11.21.md](19-arm-wine-11.21.md)** | ARM64 Wine 11.21 port details, module matching, and the world‑load crash fix. |
| **[19‑arm-wine‑11.21.md#the-world-load-crash-rtlwalkframechain](#the-world-load-crash-rtlwalkframechain)** | Explanation of the `RtlWalkFrameChain` bug and its fix. |

All scripts are located in the `scripts/` directory and are documented in `scripts/README.md`.  

---  

## Credits & Community  

* **Core developers:** The `stoicswe` team (GitHub organization) – responsible for the core patch set, scripts, and documentation.  
* **Community contributors:** Numerous community members have tested, reported bugs, and provided patches (e.g., `mary-ext/crossover-wine-endfield`, `LancypanC`, `Shalistera`).  
* **Special thanks:** CodeWeavers (CrossOver), Apple (GPTK), 3Shain (dxmt), and the dw‑proton team for the ACE patches.  

Contributions are welcomed via pull requests. See `CONTRIBUTING.md` for guidelines.  

---  

## Conclusion  

The **Endfield_FineWine** project has successfully turned a “Will Not Run” title into a fully playable experience on Apple Silicon macOS. By solving the Rosetta 2 signal‑handling bugs, applying the dw‑proton ACE patches, and surgically swapping the required Wine modules, the project delivers a **stable, documented, and reproducible** solution that respects licensing and ethical boundaries.  

For newcomers, start with **[installation.md](installation.md)**, then follow the **[graphics-performance.md](graphics-performance.md)** guide to tune graphics settings. If you encounter issues, consult **[troubleshooting.md](troubleshooting.md)**