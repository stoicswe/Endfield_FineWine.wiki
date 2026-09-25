# Source References

> This page consolidates the primary sources used throughout the Endfield_FineWine project, explains their relevance, and provides practical guidance for accessing and using them. All links are current as of **2026‑09‑23**.

---

## Table of Contents

1. [ACE Anti‑Cheat & Endfield](#ace-anti-cheat--endfield)  
2. [dw‑proton / GE‑Proton / Wine ntoskrnl Patches](#dw-proton--ge-proton--wine-ntoskrnl-patches)  
3. [CrossOver Wine Architecture & Building](#crossover-wine-architecture--building)  
4. [Graphics: GPTK / D3DMetal / DXMT / DXVK](#graphics-gptk--d3dmetal--dxmt--dxvk)  
5. [Rosetta 2 & Wine Detection](#rosetta-2--wine-detection)  
6. [The User’s Original Research Notes](#the-users-original-research-notes)  
7. [Practical Tips & Troubleshooting](#practical-tips--troubleshooting)  

---

## 1. ACE Anti‑Cheat & Endfield

The **Anti‑Cheat Expert (ACE)** is a rebranded version of **TenProtect (tpshell)**, used by Tencent Games for titles such as *Arknights: Endfield*. ACE runs a kernel driver (`ACE‑BASE.sys`) and a user‑mode component that probes the environment for Wine signatures.

| Source | Description | Link |
|--------|-------------|------|
| **GE‑Proton issue #433** | The commit that identified the 4‑patch fix for Endfield; includes the exact commit hash and context. | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> |
| **dw‑proton fix commit** | `b816be489049a10453b470c6a12dcf552ea41773` – the commit that introduced the int3 spoof, ntoskrnl back‑ports, and timing fixes. | <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch> |
| **PCGamingWiki – Anti‑Cheat Expert** | Overview of ACE, its kernel driver, and the “user‑mode only” variant that runs on Wine 10.5+. | <https://www.pcgamingwiki.com/wiki/Anti-Cheat_Expert> |
| **PCGamingWiki – Arknights: Endfield** | Specific notes on Endfield’s ACE integration and known failure modes. | <https://www.pcgamingwiki.com/wiki/Arknights:_Endfield> |
| **CVE‑2024‑22830** | Details about the `ACE‑BASE.sys` driver (local privilege escalation). | <https://nvd.nist.gov/vuln/detail/CVE-2024-22830> |
| **AreWeAntiCheatYet #1905** | Community discussion confirming Endfield launches with the latest Proton‑DW. | <https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905> |
| **rhea.dev – Endfield on Linux** | Full write‑up of the Linux setup, including the exact dw‑proton patches used. | <https://rhea.dev/articles/2026-01/windows-games-on-linux-endfield> |
| **WineHQ bug 59411** | Bug report describing the “unimplemented function ntoskrnl.exe” abort that matches Endfield’s failure on stock Wine. | <https://bugs.winehq.org/show_bug.cgi?id=59411> |

### How to use these references

- **For a quick overview** of ACE’s architecture, start with the PCGamingWiki pages.  
- **To understand the exact patches** that make Endfield launch, read the dw‑proton commit and the GE‑Proton issue.  
- **If you need legal context** (e.g., driver signing, anti‑cheat licensing), consult the CVE and AreWeAntiCheatYet pages.

---

## 2. dw‑proton / GE‑Proton / Wine ntoskrnl Patches

The **dw‑proton** project (Dawn Winery) is the Linux‑focused fork that supplies the patches needed for Endfield to run under Proton. These patches are not file‑based but live as commits in a dedicated Wine fork.

| Source | What it contains | Link |
|--------|------------------|------|
| **dw‑proton Gitea repo** (Anubis‑walled) | The original source tree where the 4‑patch commit lives. | <https://dawn.wine/dawn-winery/dwproton> |
| **dw‑proton Wine fork** (`base` branch) | The current‑tree location of the patches; the 4‑patch commit is `e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6`. | <https://dawn.wine/dawn-winery/wine-dwproton> |
| **dw‑proton GitHub mirror** | Public mirror for easier browsing. | <https://github.com/dawn-winery/dwproton-mirror> |
| **wine‑fork proxy mirror** | Mirrors the upstream Wine source with dw‑proton patches applied. | <https://github.com/NelloKudo/wine-dwproton> |
| **Historical `patches/wine/` tree** | Older file‑based patch layout (pre‑release 11.0‑2). | <https://github.com/TomerGamerTV/dwproton> |
| **Etaash‑mathamsetty/wine‑ntoskrnl** | Additional ntoskrnl back‑ports (synchronization barriers, flag emulation, etc.). | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> |
| **wine‑staging ntdll‑Hide_Wine_Exports** | Patch that hides Wine export symbols from ACE (not used by dw‑proton). | <https://github.com/wine-staging/wine-staging/blob/master/patches/ntdll-Hide_Wine_Exports/0001-ntdll-Add-support-for-hiding-wine-version-informatio.patch> |
| **wine‑staging ntoskrnl stubs** | Minimal stub implementations for ntoskrnl functions (used as reference). | <https://github.com/wine-compholio/wine-staging/tree/master/patches/ntoskrnl-Stubs> |
| **Proton version‑spoof commit** | Shows how Proton sets `CurrentVersion`/`ProductName` for ACE detection. | <https://github.com/ValveSoftware/wine/commit/e9264df6e63b5df87d81e950675df7290ad43615> |

### Key take‑aways

- The **int3 spoof** (`KiUserApcDispatcher`/`KiUserCallbackDispatcher`) is guarded by `#ifdef __x86_64__`, meaning it only applies to an **x86_64** Wine build (the one used under Rosetta 2 on Apple Silicon).  
- The **ntoskrnl back‑ports** are pure C and portable; they can be copied into any Wine build that matches the required API surface.  
- The **wintrust signature‑check bypass** (historical) is irrelevant on macOS because CrossOver uses `winemac.drv`, not `winex11.drv`/`winewayland.drv`.

---

## 3. CrossOver Wine Architecture & Building

CrossOver is CodeWeavers’ commercial Wine distribution. Its macOS build is an **x86_64** Wine binary that runs under **Rosetta 2** on Apple Silicon. The key architectural points:

| Aspect | Details |
|--------|---------|
| **32‑bit support** | Uses a custom **`win32on64`** scheme: 32‑bit Windows code runs inside a 64‑bit process via a Catalina‑era LDT setup. Requires a patched Clang/LLVM that can emit the necessary thunk code. |
| **Rosetta 2** | The entire CrossOver Wine process (including `win32on64`) is translated from x86_64 → arm64 by Rosetta 2. This means the int3 spoof (`#ifdef __x86_64__`) **does compile** for the current build, but a native arm64 CrossOver would lose it. |
| **Bundle layout** | See the diagram in the [CrossOver Architecture](#crossover-wine-architecture--building) section below. |
| **Graphics stack** | Uses **D3DMetal** (direct DX→Metal), **DXMT**, **DXVK**, and **MoltenVK** (Vulkan→Metal). GPTK 4 upgrades D3DMetal to version 4 for Metal 4 support. |
| **Code‑signing & SIP** | The bundle’s code signature is stripped by CXPatcher; re‑signing with an ad‑hoc signature (`codesign --force --sign -`) is required for swapped binaries. SIP protects `/Applications` but user‑installed apps like CrossOver are not subject to SIP filesystem restrictions. |

### Bundle diagram (simplified)

```yaml
CrossOver.app/
└─ Contents/
   └─ SharedSupport/
      └─ CrossOver/
         ├─ bin/                ← wineloader, wineserver, wine64, etc.
         ├─ lib/wine/           ← 32‑bit PE + .so (dxvk, d3d11, …)
         ├─ lib64/wine/         ← 64‑bit PE + .so (dxvk, d3d12, …)
         ├─ lib64/apple_gpt/      ← GPTK/D3DMetal payload (CXPatcher)
         └─ etc/CrossOver.conf   ← per‑bottle config (CX_GRAPHICS_BACKEND, etc.)
```bash

### Building a custom Wine (milestone 4)

1. **Obtain the CrossOver source** that matches your installed CrossOver version (e.g., `crossover-sources-26.3.0.tar.gz`).  
2. **Install the toolchain**:  
   ```bash
   brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config
   brew install freetype gnutls molten-vk sdl2
```bash
3. **Configure and build** (run under `arch -x86_64` to force Rosetta):  
   ```bash
   export CC="$(brew --prefix cx-llvm)/bin/clang"
   export CXX="${CC}++"
   export BISON="$(brew --prefix bison)/bin/bison"
   export MACOSX_DEPLOYMENT_TARGET=10.14
   ./configure --enable-win64 --with-vulkan --disable-tests \
               --without-alsa --without-capi --without-dbus --without-inotify \
               --without-oss --without-pulse --without-udev --without-usb \
               --without-v4l2 --without-gsm
   make -j$(sysctl -n hw.ncpu)
```bash
4. **Swap the binaries** into a copy of `CrossOver.app` (see [05-swapping-into-crossover.md](#05-swapping-into-crossover-md)).  

> **Tip:** Verify the build by launching a simple `winecfg` from the patched bundle before applying any anti‑cheat patches.

---

## 4. Graphics: GPTK / D3DMetal / DXMT / DXVK

Endfield defaults to **Vulkan**, but the most reliable path on macOS is **DirectX 11 → D3DMetal**. Below is a quick reference of the available back‑ends.

| Backend | How it works | When to use |
|---------|--------------|-------------|
| **D3DMetal** (default in CrossOver 26) | DirectX 11/12 → Apple’s **D3DMetal** framework (Metal 3/4). Handles DX11 natively; DX12 goes through `vkd3d`. | Recommended for Endfield; enables MetalFX (DLSS‑style) upscaling. |
| **DXMT** | DirectX 11 → Metal via the **dxmt** library (3Shain). Supports MetalFX and MSync. | Good for DX11‑only titles; useful if you want to force DX11 without changing the game’s settings. |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK → Metal. Extra hop, higher CPU overhead. | Use only if you need Vulkan features (e.g., HDR, advanced shaders) and are willing to accept higher CPU usage. |
| **MoltenVK (Vulkan)** | Vulkan → Metal (via MoltenVK). Requires **MoltenVK 1.4.2+** to avoid swap‑chain black‑screen bugs. | Experimental; works after upgrading MoltenVK (see [graphics‑performance.md](#graphics-performance-md)). |
| **GPTK 4** | Apple’s **Game Porting Toolkit 4** adds **Metal 4** and frame‑generation support. | Optional upgrade; requires macOS 27 (beta) and D3DMetal 4. Use only after confirming the game runs in DX11. |

### Enabling the recommended path

1. **Launch with DirectX 11** – use the Gryphline launcher’s **“Launch with DirectX 11”** dropdown or pass `-force-d3d11`.  
2. **Set the CrossOver bottle graphics backend** to `d3dmetal` (or `dxmt` if you prefer). This is done in **Advanced Settings → Graphics** or via the `cxbottle.conf` key `CX_GRAPHICS_BACKEND`.  
3. **Enable DLSS (MetalFX)** and **MSync** in the same settings panel; they are automatically applied when D3DMetal is selected.  

> **Note:** The in‑game graphics menu does **not** expose a “DirectX 11” toggle; you must set it via the launcher or command‑line flag.

---

## 5. Rosetta 2 & Wine Detection

### Rosetta 2 detection surface

- **CPUID brand string** `VirtualApple` (the strongest Rosetta tell).  
- **Missing AVX/AVX2/AVX‑512** – Rosetta raises `SIGILL` on AVX‑512 instructions; macOS 15+ adds AVX/AVX2 support, but the protector may still probe for unsupported extensions.  
- **Timing‑sensitive code** – Rosetta’s JIT can introduce latency that ACE checks for.

### Wine‑export hiding & OS spoofing (free, no rebuild)

| Technique | How to apply | Effect |
|-----------|--------------|--------|
| **winecfg → Windows version** | Set to **Windows 10** or **Windows 11** in the GUI. | Writes `HKLM\Software\Microsoft\Windows NT\CurrentVersion` keys; ACE reads a plausible build number. |
| **HideWineExports registry value** | `reg add "HKCU\Software\Wine" /v HideWineExports /d Y /f` (or per‑app under `AppDefaults`). | Removes `ntdll`/`kernel32` export symbols that ACE could use for fingerprinting. |
| **PROTON_ENABLE_INT3_HACK=1** | Export the env var before launching. | Enables the int3 spoof for `Endfield.exe`/`EM‑Win64‑Shipping.exe` even if the process name doesn’t match. |

> **Tip:** These free tweaks can be tried **before** rebuilding any Wine code; they often reveal whether the blocker is environment‑based or kernel‑API based.

---

## 6. The User’s Original Research Notes

The project began with a set of informal notes stored in `~/Downloads/Arknights_Endfield_on_macos_Crossover.md`. Those notes captured:

- The initial “Installs, Will Not Run” assessment by CodeWeavers.  
- The community consensus that CrossOver + Endfield was impossible.  
- The discovery that the failure was a **protector exception‑dispatch loop** (`EndfieldBase.dll`) rather than a missing kernel function.  

All subsequent research (milestones 1‑14) built directly on those notes, especially the capture‑log methodology described in **[10‑milestone-1-results.md](#10-milestone-1-results-md)** and the **stage‑1 protector fault investigation** in **[12‑stage1-protector-fault.md](#12-stage1-protector-fault-md)**.

If you need the raw notes, they are still available in the Downloads folder; they contain the original hypotheses, command‑line experiments, and early log excerpts.

---

## 7. Practical Tips & Troubleshooting

### 7.1 Capturing a reliable failure log

CrossOver’s `bin/wine` wrapper overwrites `WINEDEBUG`, so a plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing. Use the dedicated script:

```bash

# Full log (includes CrossOver’s internal messages)

CX_LOG="$HOME/endfield-debug/20260714-152216/cxlog.txt"
"$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  "C:/Program Files/GRYPHLINK/Launcher.exe" > "$CX_LOG" 2>&1
```bash

- **Lightweight alternative** (stderr only, less verbose):
  ```bash
  "$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "err+all" \
    --wait-children \
    "C:/Program Files/GRYPHLINK/Launcher.exe" > wine.log 2>&1
```bash

### 7.2 Building the patched Wine (milestone 4)

1. **Verify your toolchain** – ensure `bison ≥ 3.0` is first on `$PATH` (`which bison`).  
2. **Run the build script** (it handles deps, fetch, configure, and build):
   ```bash
   ./scripts/build-wine.sh all
```bash
  - This script automatically uses the `cx-llvm` compiler if available; otherwise it falls back to the bundled clang from the CrossOver source tarball.  
3. **Check the build output** for any “bison too old” errors; if you see them, reinstall `bison` via Homebrew.

### 7.3 Swapping modules into CrossOver (milestone 6)

```bash

# 1. Copy the original CrossOver app to a new location (preserve the original)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Swap the three patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
  cp "$BUILD/wine/$f" "$CXR/lib/wine/$f"
done

# 3. Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```bash

- **If you see “damaged and can’t be opened”** after the first launch, the bundle’s signature was stripped incorrectly. Re‑run the `codesign` command and verify with `codesign -dv --strict`.

### 7.4 Common failures & fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** (repeated) | Bundle seal broken after manual edits. | Remove quarantine (`xattr -drs com.apple.quarantine …`), re‑sign the outer bundle (`codesign --force --sign - …`), then verify with `codesign -dv --strict`. |
| **White/blank screen after a game update** | Game reset renderer to Vulkan/DX12; CrossOver’s bundled MoltenVK is too old. | Launch with **DirectX 11** (`-force-d3d11`) or upgrade MoltenVK to **1.4.2+** (install via `scripts/package.sh`). |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | Swap‑chain recreation bug in stock MoltenVK. | Use the **patched MoltenVK** from `patches/moltenvk` or stay in DirectX 11. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs (e.g., `apple_gptk` copies) placed in the Wine lib path. | Restore the original `d3d11/d3d12/dxgi.dll` files from a clean CrossOver install; avoid manually dropping `apple_gptk` DLLs. |
| **High CPU usage / freeze on 16 GB Macs** | Memory pressure from unified memory; background apps consume RAM. | Close browsers, Discord, Creative Cloud, etc.; enable **MSync** in the bottle settings. |
| **Launcher works but game crashes** | Direct launch (`Endfield.exe`) bypasses the launcher’s `-force-d3d11` flag. | Always start via the Gryphline launcher or use `scripts/launch-endfield.sh`. |

### 7.5 Where to find deeper engineering details

- **Stage‑1 protector fault investigation:** see **[12‑stage1-protector-fault.md](#12-stage1-protector-fault-md)**.  
- **Full build & deployment pipeline:** **[04‑building-crossover-wine.md](#04-building-crossover-wine-md)** and **[05‑swapping-into-crossover.md](#05-swapping-into-crossover-md)**.  
- **Graphics backend selection:** **[06‑graphics-and-gptk.md](#06-graphics-and-gptk-md)**.  
- **Performance measurements on low‑memory Macs:** **[14‑performance-on-16gb-macs.md](#14-performance-on-16gb-macs-md)**.  

---

### Final Note

All the references listed above are **essential** for understanding why the Endfield_FineWine project works and how to reproduce or extend the solution. Keep this page handy while you work through the build, swap, and launch steps — especially the **milestone‑ordered roadmap** in **[09‑implementation-roadmap.md](#09-implementation-roadmap-md)**, which tells you exactly which experiments to run next.

Happy hacking, and may your frames stay high! 🚀
