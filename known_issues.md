# Known Issues

Comprehensive catalog of known issues, workarounds, and unresolved problems with the Endfield_FineWine patched CrossOver build. Issues are organized by severity and category, with symptoms, root causes (where known), and resolution steps.

> **Last updated:** November 2026
> **Status overview:** Most issues are resolved or have workarounds. A small number remain open (see [Unresolved Issues](#unresolved-issues)).

---

## Table of Contents

1. [Critical / Blocking Issues](#critical--blocking-issues)
2. [Installation & Setup Issues](#installation--setup-issues)
3. [Graphics & Rendering Issues](#graphics--rendering-issues)
4. [Performance Issues](#performance-issues)
5. [Platform-Specific Issues](#platform-specific-issues)
6. [Anti-Cheat & ACE Issues](#anti-cheat--ace-issues)
7. [Unresolved Issues](#unresolved-issues)
8. [How to Report an Issue](#how-to-report-an-issue)

---

## Critical / Blocking Issues

These issues prevent the game from launching or playing at all.

### 1. ACE-CORE Driver Bugcheck (`0x65636157` / `0x65636154`)

| Attribute | Detail |
|---|---|
| **Status** | ✅ `0x65636157` FIXED · ⚠️ `0x65636154` COSMETIC |
| **Severity** | Was blocking; now cosmetic |
| **Platforms** | All (x64/Rosetta) |

**Symptoms:**
- Game stops launching after a late-2026 update
- Log ends with: `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`
- `65636157` decodes as ASCII `"Wace"` — an ACE-CORE custom bugcheck code
- Later: `KeBugCheckEx 65636154` (`"Tace"`) from a background watchdog thread
- Service Control Manager reports both `ACE-CORE` services as `STOPPED` (exit code `1067`)

**Root Cause:**
- A late-2026 Endfield update replaced `ACE-BASE.sys` with a hardened `ACE-CORE*.sys` driver
- `0x65636157`: ACE-CORE inspects the `DriverInit` return address and bugchecks when it is not a kernel address (bits 48–63 clear = user space). Fixed by OR-ing `0xFFFF800000000000` into the return address before jumping to `DriverInit` ([`ace-core/0003`](../patches/x64/stage2-dwproton/ace-core/0003))
- `0x65636154`: A timed notify-routine handshake watchdog. The driver registers callbacks that Wine no-ops; the watchdog fires after ~1 second when the expected event never arrives. **Cosmetic** — the user-mode ACE path keeps the game fully playable.

**Resolution:**
- The `ace-core/0001–0017` patch series is included in the FineWine build
- `0x65636157` is fully resolved
- `0x65636154` remains as a cosmetic kernel-component watchdog; gameplay is unaffected
- See [14 — The ACE-CORE Regression](project-information/14-ace-core-regression.md)

---

### 2. Gryphline Launcher QtWebEngine Crash

| Attribute | Detail |
|---|---|
| **Status** | ⚠️ UNRESOLVED |
| **Severity** | Blocking (launcher path) · Workaround exists |
| **Platforms** | All (x64/Rosetta) |

**Symptoms:**
- Clicking the GRYPHLINK/Endfield link in the CrossOver bottle opens the launcher window, which disappears within 1–2 seconds
- `Launcher.exe` spawns `Games.exe` (the real QtWebEngine UI) and exits normally
- The Chromium renderer process dies with: `wine: Unhandled exception 0xe0000008`
- `0xe0000008` is Chromium's "out of memory" fatal code

**Root Cause:**
- Chromium's `CompositorTileWorker1..4` (plus `GpuMemoryThread`) raise `0xe0000008` right after starting the compositor
- The vectored handler that declines it lives in `Qt5WebEngineCore.dll`
- **Instrumented Wine syscalls show zero failing calls** — the OOM is decided inside Chromium, not triggered by a failing Wine syscall
- Likely related to shared-memory allocation for tile workers

**Workaround:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash
Start `Launcher.exe` through the direct `wine` command instead of the GUI's Start button. This path is verified to stay up.

**Details:** [15 — The Gryphline Launcher Crash](project-information/15-launcher-qtwebengine-crash.md)

---

### 3. D3DMetal 4.0b3 Glue Mismatch (CN Launcher Crash)

| Attribute | Detail |
|---|---|
| **Status** | ✅ FIXED |
| **Severity** | Was blocking for CN launcher users |
| **Platforms** | All (when GPTK4 installed) |

**Symptoms:**
- CN Gryphline launcher (`Hypergryph Launcher\1.6.0\Games.exe`) only runs with DXMT
- With D3DMetal it never shows a window
- Log shows: `EXCEPTION_ACCESS_VIOLATION` inside `d3d11.dll`'s `DllMain`, then stack overflow and loader-lock hang

**Root Cause:**
- A GPTK4 (D3DMetal 4.0b3) framework was installed over CrossOver's D3DMetal 3.0 DLLs
- From 4.0b3 on, Apple's DLLs reach the framework through a jump table; the 3.0 DLLs use `__wine_unix_call` and call wrong functions with garbage arguments
- Fault in `D3D10CreateBlob` on `movq %rax, (%rbx)` with `rbx = 0xfffffffffffffff0`

**Resolution:**
- The patcher now installs matching D3DMetal DLLs from the GPTK source
- Refuses a 4.0b3+ framework without matching DLLs
- Shows **Repair D3DMetal** for existing mixed copies
- See [18 — D3DMetal Glue Mismatch](project-information/18-d3dmetal-glue-mismatch.md)

---

## Installation & Setup Issues

### 4. "CrossOver_Endfield_Patch is damaged and can't be opened"

| Attribute | Detail |
|---|---|
| **Status** | ✅ Resolved (documented procedure) |
| **Severity** | Blocking |

**Symptoms:**
- Double-clicking the patched app shows a "damaged" dialog
- Every binary inside is SIGKILLed (exit 137)
- Even unmodified binaries fail to run

**Root Cause:**
- The patched bundle's signature seal is missing or broken
- This happens when the copy carries a `com.apple.provenance` xattr (e.g., created by an AI coding agent's shell)
- After first failure, macOS tags the bundle with `com.apple.macl` and blocks further edits

**Resolution:**
```bash

# Re-run the swap script (it re-seals automatically)

./scripts/swap-into-crossover.sh

# Or manually re-seal the outer bundle ad-hoc

xattr -rd com.apple.FinderInfo /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```python

**Important:** Click **Cancel** (not *Move to Trash*) when the dialog appears. The script moves old copies to Trash itself.

**Details:** [05 — Swapping into CrossOver → Verified Recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### 5. Bottle or Launcher Opens Stock CrossOver Instead of Patched

| Attribute | Detail |
|---|---|
| **Status** | ✅ Resolved (documented procedure) |
| **Severity** | Blocking |

**Symptoms:**
- Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the **stock** CrossOver
- ACE "driver error 13" comes back immediately

**Root Cause:**
- CrossOver bakes the creating app's bundle identifier into every program stub it generates
- A bottle or launcher made in the stock app keeps opening the stock CrossOver

**Resolution:**
1. Quit both apps
2. Delete the stubs under `~/Applications/CrossOver/…`
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**
4. The Patcher's **Automated Setup…** does this automatically

---

### 6. CrossOver Version Mismatch

| Attribute | Detail |
|---|---|
| **Status** | ✅ Prevented by build scripts |
| **Severity** | Blocking |

**Symptoms:**
- `"CrossOver.app is version X, expected 26.3"`
- Build fails or modules don't apply

**Resolution:**
- Install CrossOver **26.3** specifically
- The swapped modules must match the build's Wine 11.0 ABI
- Check your version: `defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`

---

### 7. Windows Program Returns `11` with Only `msync:` Lines

| Attribute | Detail |
|---|---|
| **Status** | ✅ Misdiagnosed — not actually broken |
| **Severity** | Informational |

**Symptoms:**
- A Windows program in the patched CrossOver returns `11`
- The CrossOver error dialog shows only two `msync:` lines

**Root Cause:**
- Those two `msync:` lines are **normal wineserver startup output** (they appear on successful runs too)
- The dialog has truncated the useful part of the error

**Resolution:**
Run the same program through the patched app's wine from Terminal to see the real error:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash
Status `11` is what macOS reports for a process killed by `SIGSEGV` — this is a Wine-side crash, not an installer error.

---

### 8. GRYPHLINK Not Listed in Bottle

| Attribute | Detail |
|---|---|
| **Status** | ✅ Workaround exists |
| **Severity** | Moderate |

**Symptoms:**
- CrossOver shows only "Uninstall GRYPHLINK" for the launcher
- The launcher's shortcuts weren't registered with CrossOver's menus

**Root Cause:**
- Seen after installing the launcher from the command line (bypassing CrossOver's GUI)

**Resolution:**
Re-register the shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

---

## Graphics & Rendering Issues

### 9. White / Blank Screen After Game Update

| Attribute | Detail |
|---|---|
| **Status** | ✅ Workaround exists |
| **Severity** | High (blocks gameplay) |
| **Platforms** | All |

**Symptoms:**
- Game shows white/blank screen, very common after a game update
- Log shows: `Cannot load DXIL conversion library`

**Root Cause:**
- The game shipped an update that reset its renderer to **DirectX 12**
- `vkd3d` can't compile the game's DXIL/SM6 shaders under CrossOver 26.3
- Setting the CrossOver backend to D3DMetal does **not** reroute the game's DX12 off vkd3d

**Resolution:**
Run the game in **DirectX 11**:
- Start it with the launcher's **Launch with DirectX 11** (dropdown next to Start button)
- Or launch with `-force-d3d11`
- **Vulkan also works** through the patched MoltenVK the Patcher bundles

**Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**).

---

### 10. DXMT: DLSS Turns Scene Black

| Attribute | Detail |
|---|---|
| **Status** | ⚠️ Workaround exists (stock DXMT) |
| **Severity** | Moderate |
| **Platforms** | DXMT backend only |

**Symptoms:**
- Enabling DLSS turns the scene black
- Log shows: `NGX: missing evaluation parameter Color`

**Root Cause:**
- CrossOver 26.3's bundled DXMT 0.80 cannot retrieve textures stored through NGX's `SetVoidPointer` as D3D resource pointers
- The missing conversion in `castable()` makes that lookup fail

**Resolution:**
- Use **TAAU** or **AMD FSR3** with stock DXMT 0.80
- A DXMT build containing the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX
- FineWine 1.2.3 alone does not install this DXMT fix

---

### 11. DXMT Turns White After Resolution/Mode Change

| Attribute | Detail |
|---|---|
| **Status** | ✅ FIXED (patch available) |
| **Severity** | Moderate |
| **Platforms** | DXMT backend only |

**Symptoms:**
- DXMT turns white after changing resolution, display mode, V-Sync, or returning from focus loss

**Root Cause:**
- CrossOver 26.3's Wine 11.0 can leave an older macOS client surface behind when Endfield recreates its Vulkan/DXGI swapchain

**Resolution:**
The Wine backport in `patches/x64/stage1-macos/0011-win32u-reuse-client-surfaces-on-swapchain-recreation.patch` keeps and reuses that surface. Rebuild and reapply the patched Wine modules.

Until then:
- Use **Fullscreen Window** mode
- Avoid changing V-Sync
- If the setting was saved in the broken state, restore V-Sync with:
```bash
wine reg add "HKCU\\Software\\Hypergryph\\Endfield" /v video_quality_vsync_v2_2_h
