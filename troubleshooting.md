Based on the comprehensive documentation provided, here is the complete troubleshooting guide for Endfield_FineWine:

---

# Troubleshooting Guide

**Arknights: Endfield** on Apple Silicon macOS via patched CrossOver Wine. Common failures, diagnostic steps, and solutions.

For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](#debug-logging) below.

---

## Table of Contents

1. [Setup & Deployment](#setup--deployment)
2. [In-Game Graphics](#in-game-graphics)
3. [Runtime & Performance](#runtime--performance)
4. [Configuration & Environment](#configuration--environment)
5. [Debugging Procedures](#debugging-procedures)
6. [Log Analysis](#log-analysis)
7. [System Requirements](#system-requirements)
8. [Integration & Compatibility](#integration--compatibility)
9. [Escalation & Support](#escalation--support)

---

## Setup & Deployment

### "CrossOver.app is version X, expected 26.2"

The swap requires a matching Wine ABI. Install **CrossOver 26.2** specifically from [codeweavers.com](https://www.codeweavers.com/crossover). The patched modules are built against the Wine 11.0 ABI that ships with 26.2.

**Diagnostic:** Check the installed version:
```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version
```bash

---

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

The patched bundle's signature seal is missing or broken. This happens when:

- Files inside the patched app were edited by hand
- The bundle was launched before verification completed
- The copy carries a `com.apple.provenance` xattr (from a Gatekeeper-checked download)

**Solution A — Re-seal via the swap script (recommended):**

Click **Cancel** (not *Move to Trash*) on the dialog, then re-run:
```bash
./scripts/swap-into-crossover.sh
```javascript
This re-seals the bundle. It moves an old copy macOS won't let it delete to the Trash.

**Solution B — Manual re-seal:**
```bash
codesign --force --sign - --preserve-metadata=entitlements \
  /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

**Prevention:** Never launch the bundle before it verifies. A failed first launch leaves it tagged with `com.apple.macl` and blocks further edits inside it.

**Root cause details:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### ACE "driver error 13" comes back

The patched `ntdll.so` / `ntoskrnl.exe` aren't loading. Verify:

1. You launched the **patched** app (`CrossOver_Endfield_Patch.app`), **not** the stock `CrossOver.app`
2. The swap paths are correct — the 3 patched modules must be in:
```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/
   ├── x86_64-unix/ntdll.so
   ├── x86_64-windows/kernel32.dll
   └── x86_64-windows/ntoskrnl.exe
```bash
3. `ntdll.so` has the correct rpath for CrossOver's `lib64`:
   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -A2 LC_RPATH
```bash
   It must include `@loader_path/../../../lib64` (for `cxcompatdb.so` → `libgnutls.30.dylib`).

**Diagnostic log line to look for:**
```text
warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib
```text

---

### Start programs from the CrossOver window, not per-program app stubs

CrossOver creates per-program app stubs in `~/Applications/CrossOver/` (also found by Spotlight/Launchpad). **Do not use these** — their signatures don't verify (`codesign`: "code has no resources but signature indicates they must be present"), so macOS can report them as damaged.

Always start from the main **CrossOver → Arknights Endfield** bottle window.

---

### GRYPHLINK isn't listed in the bottle (only "Uninstall GRYPHLINK")

The launcher's shortcuts weren't registered with CrossOver's menus. This happens after installing the launcher from the command line. Re-register them:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

Then reopen the bottle's page in CrossOver.

---

## In-Game Graphics

### White / blank screen (very common after a game update)

**Root cause:** The game shipped an update that reset its renderer to **Vulkan or DirectX 12**, and neither works well under CrossOver 26.2:

- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Native Vulkan** → MoltenVK also fails

**Fix: Run the game in DirectX 11.**

Start it with the launcher's **Launch with DirectX 11** (dropdown next to the Start button; the plain Start button uses the default renderer), or launch Unity with `-force-d3d11`.

DX11 uses the mature D3DMetal/DXMT path and renders correctly.

**Do NOT fix this by overwriting CrossOver's `d3d11/d3d12/dxgi.dll`** with the `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). Those D3DMetal DLLs are only meant to be loaded through CrossOver's own backend mechanism.

**Background:** [graphics-performance.md](graphics-performance.md) · [06-graphics-and-gptk.md](06-graphics-and-gptk.md)

---

### `unityplayer.dll` "missing or corrupt" (error 1114)

A DLL-init failure, usually caused by:

1. **Swapping graphics DLLs** (see white-screen fix above) — restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`)
2. **Launching `Endfield.exe` directly without the launcher's working directory** — the Gryphline launcher sets up the game's working directory and session. Prefer the launcher.

**If you did overwrite the DLLs, restore them:**
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d11.dll \
   "$CXR/lib/wine/x86_64-windows/d3d11.dll"
cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/d3d12.dll \
   "$CXR/lib/wine/x86_64-windows/d3d12.dll"
cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/dxgi.dll \
   "$CXR/lib/wine/x86_64-windows/dxgi.dll"
```bash

---

### High Resolution Mode renders a white screen

Leave it **off** in the bottle's Advanced Settings. Known issue: [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

---

### Black screen on later launches

Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2). Workaround: delete the game's registry data and log in again:

- `HKCU\Software\Gryphline\Endfield`
- `HKCU\Software\Gryphline\sdk_data\…`

This resets settings and login cache. Access via CrossOver → *Run Command* → `regedit`.

---

### DX11 device creation fails with `80004005`

Symptom: `d3d11: failed to create device and context (80004005)` and the game falls back to Vulkan (which doesn't render).

**Root cause:** `ntdll.so` in the patched build lacked the `@loader_path/../../../lib64` rpath, so `cxcompatdb.so` (which applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` per process) failed to load. Without it, d3d11 fell through to wined3d.

**Fix (now automated in `swap-into-crossover.sh`):**
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

**Verification:** With `--debugmsg +process`, every process should log:
```text
set_graphics_backend using d3dmetal as the graphics backend
```text

**Diagnosis chain:** [13-working-solution.md → The 2026-07-16 regression](13-working-solution.md#the-2026-07-16-regression-ntdllso-rpath--cxcompatdb--no-d3dmetal-solved)

---

## Runtime & Performance

### Two copies of the game running

E.g., a direct `launch-endfield.sh` start plus one from the launcher. They fight over the same files ("The process cannot access the file…" in `Player.log`). Quit both and start one.

---

### Freeze with sound still playing on a 16 GB Mac

The memory-pressure freeze described in [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

**Early warning signs while playing:**
- Swap climbing past ~6 GB with free memory near zero
- One game thread at ~90-100% CPU for 5+ minutes
- GPU memory in use collapsing while sound continues

**Recovery:** Force-quit `Endfield.exe` (progress is saved server-side), free memory, and relaunch.

**Prevention:** Quit other apps before playing — browsers, chat, Creative Cloud, AI assistants. With them open the machine was deep in swap before the game got going.

---

### "Device Load: Hardware overloaded" warning

This can be **ignored**. The game is judging the spoofed NVIDIA adapter and a Rosetta-bound main thread. It's not an actual hardware failure.

---

### Low frame rate / stutter

**The frame-rate limit is the Unity main thread under Rosetta** (~100% of one core); the GPU sits at 55-65% busy. Spend spare GPU capacity on image quality, not on settings that add draw calls or memory.

**Settings to adjust on a 16 GB Mac (in priority order):**

| Lever | Effect |
|---|---|
| **Texture Quality** | Main *memory* lever — textures live in unified memory. Low or Medium on 16 GB; drop it first if large areas hitch or freeze. |
| **Shadows, Scene Details, Vegetation Density** | Add draw calls → work for the main thread that is already the bottleneck. |
| **Resolution / anti-aliasing** | GPU work, and the GPU has headroom. DLSS works. |
| **Volumetric Fog / Clouds** | Off / Very Low |
| **Ambient Occlusion / Reflections** | Very Low / Off |

**Recommended starting point (16 GB):** Graphics Quality *Very Low*, Resolution 1800×1169, FPS 120 (V-Sync off), Texture Quality *Medium*, DLSS → DLAA, NVIDIA Reflex on.

**Full details:** [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)

---

### Chromatic Aberration / image sharpness

**Chromatic Aberration** is a deliberate colour-fringe blur — turning it off sharpens the image for free. A little **Sharpening** (0.3-0.5) helps with DLSS.

---

## Configuration & Environment

### CrossOver backend selection

CrossOver 26's Advanced Settings expose five per-bottle backends: `Auto | DXMT | D3DMetal | DXVK | Wine (wined3d)`.

The GUI stores these in the bottle's `cxbottle.conf` (`~/Library/Application Support/CrossOver/Bottles/<bottle>/cxbottle.conf`):

| GUI Setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

**Recommended for Endfield:** `CX_GRAPHICS_BACKEND=d3dmetal`, `D3DM_ENABLE_METALFX=1`, `WINEMSYNC=1`

`scripts/create-bottle.sh` writes these for you.

---

### Setting the Windows version / OS spoofing

The bottle should be set to **Windows 11** (or Windows 10). This writes the `CurrentVersion` registry keys that ACE reads. Check in CrossOver → bottle → *Configuration* → *Windows Version*.

**Free spoofs to try (no rebuild):**
```bash

# Inside the bottle, via wine reg:

# HKCU\Software\Wine value HideWineExports = Y

# or per-app: HKCU\Software\Wine\AppDefaults\Endfield.exe

```text

**Background:** [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)

---

### ROSETTA_ADVERTISE_AVX

No key needed — CrossOver's `bin/wine` wrapper sets `ROSETTA_ADVERTISE_AVX=1` by default unless you set it to `0`. This enables AVX/AVX2 on macOS 15+.

---

## Debugging Procedures

### Debug logging

Three levels of logging, from cheap to heavy:

**Light (Wine errors only — cheap enough to leave on while playing):**
```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

**Full (the complete CrossOver log — heavy):**
```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

**Calling `bin/wine` directly?** Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), **not** `WINEDEBUG`. CrossOver's wrapper overwrites that variable — with `-all`, or with `CX_LOG` set, with its own heavy default channel list.

**With `CX_LOG` set**, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends your `--debugmsg` channels to that list. `--wait-children` keeps the wrapper attached until the game's children exit.

**Capture methods:**
```bash

# Full log (baked into scripts/01-capture-failure.sh):

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Lightweight (only the channels you ask for, on stderr):

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" \
  --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

**Why a plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing:** CrossOver's `bin/wine`
