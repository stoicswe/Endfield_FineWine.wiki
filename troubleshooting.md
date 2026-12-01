# Troubleshooting — Endfield_FineWine

A practical guide to diagnosing and fixing problems when running **Arknights: Endfield** (and other Windows games) on Apple Silicon macOS through **FineWine** (standalone) or the **FineWine Patcher** (patched CrossOver).

> [!NOTE]
> This guide covers the two most common failure classes: **setup/deployment** problems (the game won't install or launch) and **runtime** problems (the game launches but misbehaves). For deeper engineering detail, follow the links into `docs/technical.md` and `docs/project-information/`.

## Contents

1. [Before you start: system requirements](#1-before-you-start-system-requirements)
2. [How to capture logs (do this first)](#2-how-to-capture-logs-do-this-first)
3. [Installation & deployment issues](#3-installation--deployment-issues)
4. [Launcher & anti-cheat (ACE) issues](#4-launcher--anti-cheat-ace-issues)
5. [In-game graphics issues](#5-in-game-graphics-issues)
6. [Performance & thermal problems](#6-performance--thermal-problems)
7. [Configuration & environment issues](#7-configuration--environment-issues)
8. [FineWine standalone & runtime issues](#8-finewine-standalone--runtime-issues)
9. [NotProton / Steam integration](#9-notproton--steam-integration)
10. [Log analysis guide](#10-log-analysis-guide)
11. [Escalation & support](#11-escalation--support)

---

## 1. Before you start: system requirements

Most "it doesn't work" reports trace back to a mismatched requirement. Verify these first.

| Requirement | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| Mac | Apple Silicon (M-series) | Apple Silicon (M-series) |
| macOS | **26 or newer** | **15 (Sequoia) or newer** |
| Rosetta 2 | Not required (x64 via FEX) | **Required** (`softwareupdate --install-rosetta --agree-to-license`) |
| CrossOver | None | **26.3 exactly**, licensed (or the ARM preview) |
| Game | Any supported title | Arknights: Endfield only |

### Symptom: "CrossOver.app is version X, expected 26.3"

**Cause:** The module swap requires a matching Wine ABI. CrossOver point builds that all report `26.3` can ship different Wine modules.

**Solution:** Install CrossOver **26.3** from [codeweavers.com](https://www.codeweavers.com/crossover). Confirm the exact build:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```bash

### Symptom: Rosetta-related crashes on the Patcher

**Solution:** Install Rosetta 2 and confirm:

```bash
softwareupdate --install-rosetta --agree-to-license
/usr/bin/pgrep -q oahd && echo "Rosetta running"
```bash

> [!WARNING]
> **MacBook Air is not recommended** (either tool). It has no fan and throttles hard under sustained CPU translation — expect ~90 °C and frame rates that start high then collapse. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) with **16 GB RAM minimum**.

---

## 2. How to capture logs (do this first)

**Nearly every "something else?" problem needs a log.** Capture one before opening an issue.

### The one-shot failure capture (recommended)

```bash
./scripts/01-capture-failure.sh
```bash

Use `WINEDEBUG=+ntoskrnl,+module,+loaddll` for driver/load failures.

### Launcher log bundle (single command, leaves a zip on the Desktop)

```bash
bash <<'EOF'
APP="${APP:-/Applications/CrossOver_Endfield_Patch.app}"
BOTTLE="${BOTTLE:-Arknights Endfield}"
CXBIN="$APP/Contents/SharedSupport/CrossOver/bin"
OUT="$HOME/Desktop/finewine-launcher-logs-$(date +%Y%m%d-%H%M%S)"; mkdir -p "$OUT"
CX_LOG="$OUT/cxlog.txt" "$CXBIN/wine" --bottle "$BOTTLE" \
  --debugmsg "+seh,+loaddll,+process,+module,err+all" \
  --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$OUT/stdout-stderr.txt" 2>&1
cd "$HOME/Desktop" && zip -qr "$OUT.zip" "$(basename "$OUT")" && echo "Send: $OUT.zip"
EOF
```python

> [!IMPORTANT]
> Pass debug channels with `--debugmsg` (or `CX_DEBUGMSG`), **not** an exported `WINEDEBUG`. CrossOver's `bin/wine` is a wrapper that overwrites `WINEDEBUG`. With `CX_LOG` set, CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,+threadname` and appends your `--debugmsg` channels.

### Lightweight per-run log (cheap enough to leave on while playing)

```bash
DEBUG=light ./scripts/launch-endfield.sh    # Wine errors only (unsupported direct launch)
```bash

---

## 3. Installation & deployment issues

### Symptom: "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly); binaries killed with exit 137

**Cause:** The patched bundle's code-signing seal is missing or broken. macOS kills every binary inside a bundle whose seal fails, and a failed first launch tags the bundle read-only.

**Solution:**
1. Click **Cancel** (not *Move to Trash*).
2. Re-run the swap, which re-seals the outer bundle:
   ```bash
   ./scripts/swap-into-crossover.sh
```bash
3. If you edited files inside the patched app by hand, re-seal it:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "verifies"
```bash

> [!TIP]
> Never strip the seal — re-seal the outer bundle only (nested CodeWeavers signatures and entitlements are preserved). See `docs/project-information/05-swapping-into-crossover.md`.

### Symptom: Clicking a bottle's program (or an old `Arknights Endfield.app`) opens the *stock* CrossOver

**Cause:** CrossOver bakes the creating app's bundle identifier into every launcher stub. Anything created before patching stays bound to the stock app.

**Solution (order matters on fresh installs — patch *first*):**
1. Quit both CrossOver apps.
2. Delete the stock app's launchers under `~/Applications/CrossOver/…`.
3. Create the bottle and install the Gryphline launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this).

### Symptom: A Windows program returns `11`, with only two `msync:` lines in the CrossOver error dialog

**Cause:** Those two lines are normal wineserver startup output; the dialog truncated the useful error. Status `11` is what macOS reports for a process killed by `SIGSEGV` — a Wine-side crash, not an installer error.

**Solution:** Run the program through the patched app's wine from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```bash

Include your macOS version and exact CrossOver build in any report, and cross-check against the previous FineWine release.

### Symptom: GRYPHLINK isn't listed in the bottle (CrossOver shows only "Uninstall GRYPHLINK")

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (seen after command-line install).

**Solution:** Re-register them, then reopen the bottle page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```bash

### Symptom: GPTK4 / D3DMetal install fails with "Operation not permitted"

**Cause:** App Management protects apps that have been launched.

**Solution:** Use the scripted path, which builds a fresh copy:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## 4. Launcher & anti-cheat (ACE) issues

### Symptom: Gryphline launcher opens, then immediately closes (from CrossOver's *Start* button)

**Cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the GUI path with `0xe0000008`. This is unrelated to the ACE fixes — **no bottle setting fixes it** (MSync off, High Resolution off, other backends, GPU flags, and `--single-process` all tested).

**Solution:** Start the launcher through the direct `wine --cx-app` path instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

See `docs/project-information/15-launcher-qtwebengine-crash.md`. (Direct `Endfield.exe` launch is **not** a supported workaround — it can stop at a black window.)

### Symptom: Game stopped launching after a late-2026 update; log ends in `err:ntoskrnl:KeBugCheckEx 65636157`

**Cause:** The game replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborts during `DriverEntry` (the `DriverInit` return address is not a kernel address, and `lsass.exe` was missing).

**Solution:** **Fixed** by the `ace-core/0001–0014` patches. Ensure your patched app carries the current module set (including `lsass.exe` and a patched `wineboot.exe`) and re-create the bottle so `wineboot` re-runs. See `docs/project-information/14-ace-core-regression.md` and issue [#43](https://github.com/stoicswe/Endfield_FineWine/issues/43). Capture a failure log with `scripts/01-capture-failure.sh` using `WINEDEBUG=+ntoskrnl,+module,+loaddll`.

### Symptom: Log shows `err:ntoskrnl:KeBugCheckEx 65636154` and both ACE-CORE services report `STOPPED`, exit code `1067`

**Cause:** `65636154` decodes to `"Tace"`. This is a **harmless** timed notify-routine handshake: ACE-CORE arms callbacks (all stubs in Wine), a watchdog waits 1 s, then bug-checks `ExitProcess()`-ing its `winedevice` host. The SCM sees `STOPPED`/`1067` (`ERROR_PROCESS_ABORTED`). The user-mode ACE process is separate and stays connected.

**Solution:** **No action needed — gameplay is unaffected.** The kernel component is not actually running, but the game plays normally. Analysis: `docs/project-information/14-ace-core-regression.md §13.9`.

### Symptom: ACE "driver error 13" comes back

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading, or you launched the stock app.

**Solution:** Verify the swap paths landed and that you launched **`CrossOver_Endfield_Patch.app`**, not the stock app.

### Symptom: ACE Center dialog `(1-1812-1020)` — "An exception occurred when the game security component was running"

**Cause:** A later ACE stage (historically an MDL/section-view issue; the fix is `ace-core/0010`).

**Solution:** Ensure the full `ace-core` series is deployed and re-create the bottle. See `docs/project-information/14-ace-core-regression.md §12–13`.

### Symptom: Launcher opens inconsistently, crashes, leaves `winedevice`/`.exe` processes behind

**Cause:** On Apple Silicon this can be the Rosetta/ACE timing path interacting with MSync, especially with D3DMetal.

**Solution:** Force-quit leftover Wine processes, then re-apply with MSync disabled:
```bash
pkill -9 wineserver || true; pkill -9 Endfield.exe || true
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash
If it started after switching to DXMT, test the fallback: D3DMetal backend, Vulkan renderer, no DirectX 11. Repeated `c0000005` nested exceptions ending in stack overflow point to the Wine/ACE timing path, not graphics — capture with `scripts/01-capture-failure.sh`.

### Symptom: Launcher never shows a window with D3DMetal, but works with DXMT (CN Hypergryph launcher)

**Cause:** D3DMetal 4.0b3+ framework mixed with CrossOver's 3.0 DLLs — every DirectX 11 program crashes in `d3d11.dll` and hangs on the loader lock.

**Solution:** The Patcher shows **Repair D3DMetal** for such a copy (Automated Setup repairs it automatically); otherwise re-patch with the GPTK DMG mounted, or without the GPTK step. See `docs/project-information/18-d3dmetal-glue-mismatch.md`.

> [!TIP]
> **Start programs from the CrossOver window**, not from the per-program stubs in `~/Applications/CrossOver/` (also what Spotlight/Launchpad find). Those stubs' signatures don't verify and macOS may report them as damaged.

---

## 5. In-game graphics issues

> [!IMPORTANT]
> **The golden rule for Endfield: run it in DirectX 11.** Start it via the launcher's **Launch with DirectX 11** (dropdown next to Start), which passes `-force-d3d11`. The game defaults to Vulkan/DX12; **DirectX 12 fails** under CrossOver 26.3 (`vkd3d` can't compile DXIL/SM6 shaders → white screen). **Vulkan also works** through the bundled patched MoltenVK.

### Symptom: White / blank screen (very common after a game update)

**Cause:** An update reset the renderer to **DirectX 12**.

**Solution:** Run in DirectX 11 (launcher's **Launch with DirectX 11**, or `-force-d3d11`). Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies — that breaks `unityplayer.dll` init (error **1114**). Background: `docs/graphics-performance.md`.

### Symptom: `unityplayer.dll` "missing or corrupt" (error 1114)

**Cause:** A DLL-init failure, usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory.

**Solution:** Restore CrossOver's default `d3d11/d3d12/dxgi.dll` and launch via the Gryphline launcher.

### Symptom: DXMT — enabling DLSS turns the scene black, with `NGX: missing evaluation parameter Color`

**Cause:** CrossOver 26.3's bundled DXMT 0.80 can't retrieve textures stored through NGX's `SetVoidPointer`.

**Solution:** Use **TAAU** or **AMD FSR3** with that build
