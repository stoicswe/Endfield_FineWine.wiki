# Endfield_FineWine — Quick Start

> **⚠️ These patches for Crossover are provided as-is.** While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on windows, it is your choice to use this tool and you therefore take on the risks associated with that.

> **Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 📋 Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |

> **Hardware warning:** MacBook Air is **OFF-LIMITS** (no active cooling). Expect ~90 °C thermals under sustained play. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

---

## 🛠️ Build the Patched Wine

The build scripts render a live dashboard in the terminal (step checklist, progress bars, a scrolling tail of each step's log; full logs land in `build/*.log`). Piped output / CI gets the plain log instead — set `NO_UI=1` to force it.

### One-shot build

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)
```bash

### Step-by-step (useful if something needs attention)

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the **standard toolchain** — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md).

---

## 📦 Deploy into CrossOver

### Scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Manual

If you prefer to do it by hand (e.g. to understand or audit it):

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

Prefer a GUI? The [FineWine Patcher.app](../patcher-app/README.md) does the same module swap + re-seal without any developer tools.

---

## 🛠️ Create the bottle and install the game

> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app. If you installed the launcher before patching, remove the stock app's launchers from `~/Applications/CrossOver/` and re-create this step from `CrossOver_Endfield_Patch.app`.

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into it: download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`), keep the default install location, log in, and let the launcher download the game.

**Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install from the CrossOver you selected on its main page: it creates the patched copy, offers an optional **GPTK4 / D3DMetal 4** replacement (link to Apple's download page + mounted-DMG detection), then creates the bottle (name, backend, MSync and upscaler are editable) and starts the installer you downloaded.

> **Bottle settings editable via script:**
> ```bash
> UPDATE=1 ./scripts/create-bottle.sh    # re-applies settings to an existing bottle
> METAL_HUD=1 ./scripts/create-bottle.sh # enable Apple's Metal Performance HUD overlay
> MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh  # disable MSync for that bottle
> ```

---

## 🚀 Run the game

Start the game from the Gryphline launcher, which also installs and updates it. Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

### Direct launcher path (workaround for QtWebEngine crash)

If the launcher's window closes immediately when started from the CrossOver app's bottle *Start* button (the launcher's Chromium/QtWebEngine renderer crashes on that GUI path), start the launcher through the `wine` command instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Direct game launch (unsupported)

> **Not supported:** starting `Endfield.exe` directly, without the Gryphline launcher, is not a supported way to use FineWine. On recent game builds it can stop at a black window. These commands are kept for reference only.

```bash

# Launch script (handles wineserver cleanup, graphics args, debug logging):

./scripts/launch-endfield.sh

# Or invoke wine directly:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug logging

To capture a debug log from the launcher, add `--debugmsg` to the `wine` command above (for example `--debugmsg err+all`). The script's `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only — cheap enough to leave on while playing) and `DEBUG=1 ./scripts/launch-endfield.sh` (the full CrossOver log — heavy) use the unsupported direct launch. Calling `bin/wine` yourself? Pass channels with `--debugmsg` (e.g. `--debugmsg err+all`), not `WINEDEBUG`: CrossOver's wrapper overwrites that variable.

---

## 📚 See also

- [notproton.md](notproton.md) — running Arknights: Endfield through Steam with NotProton.
- [graphics-performance.md](graphics-performance.md) — graphics backends and the optional GPTK4 upgrade.
- [troubleshooting.md](troubleshooting.md) — when something goes wrong.
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — memory-constrained Macs.
- [scripts/README.md](../scripts/README.md) — every script, including the failure-capture helper.

---

## 💡 Quick troubleshooting tips

| Issue | Fix |
|---|---|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. |
| **ACE "driver error 13" comes back** | Verify the swap paths and that you launched the *patched* app. |
| **Clicking a bottle's program opens the *stock* CrossOver** | Delete the stubs under `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**. |
| **Game stopped launching after a late-2026 update** | The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver. **Fixed** by the `ace-core/0001–0014` patches; see [14-ace-core-regression.md](14-ace-core-regression.md). |
| **Launcher opens and then immediately closes** | The launcher's Chromium/QtWebEngine renderer crashes on the GUI path. **Workaround:** start `Launcher.exe` through the `wine` command (command above). |
| **Black window when starting `Endfield.exe` directly** | Direct launches are not supported; start from the Gryphline launcher instead. |
| **Game runs, but DLSS turns the scene black** | CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug. Use **TAAU** or **AMD FSR3** with that build. |
| **Memory-pressure freeze on 16 GB Mac** | Freeze with sound still playing? Force-quit `Endfield.exe`, free memory, and relaunch. |
| **Two copies of the game running** | Quit both and start one — they fight over the same files. |

---

## 📖 Quick reference checklist

```bash

# 1. Prerequisites ✅

# 2. Build patched Wine ✅

# 3. Deploy into CrossOver ✅

# 4. Create bottle ✅

# 5. Install Gryphline launcher ✅

# 6. Launch with DirectX 11 ✅

```html

> **Tip:** Keep a terminal handy with `CX_LOG` and `WINEDEBUG` for debugging. Set `DEBUG=light ./scripts/launch-endfield.sh` for cheap error-only logging during play.

---

*This quick start guide is designed to get you from "nothing" to "game running" as efficiently as possible. For deeper technical details, performance tuning, and troubleshooting, refer to the full documentation in the `docs/` and `project-information/` directories.*
