# Known Issues

This page lists the **known issues** with Endfield_FineWine — what they look like, whether they are fixed, and what to do about them. It is the companion to [Troubleshooting](troubleshooting.md), which walks through fixes step by step; this page is the **register**: one entry per issue, with its status, cause, and workaround.

> [!TIP]
> **Start here if something is broken.** Scan the [quick index](#quick-index) for your symptom, then jump to the entry. If your problem is not listed, [capture a failure log](#reporting-a-new-issue) and open an issue on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

---

## Status legend

Every entry carries one of these statuses:

| Status | Meaning |
|---|---|
| ✅ **Fixed** | Resolved in the current release. Update to the latest [release](https://github.com/stoicswe/Endfield_FineWine/releases) if you still see it. |
| 🩹 **Workaround** | Not fixed in code, but there is a reliable way to get past it. |
| 🔶 **Open** | Reproducible, understood, no fix yet. |
| 🔬 **Investigating** | Reported, cause not confirmed. |
| ⛔ **Won't fix** | Out of scope or structurally impossible (e.g. kernel-mode anti-cheat on ARM). |

---

## Quick index

| Symptom | Status | Section |
|---|---|---|
| "CrossOver_Endfield_Patch is damaged and can't be opened" / exit 137 | 🩹 Workaround | [Setup & deployment](#setup--deployment) |
| Clicking a bottle program opens the **stock** CrossOver | 🩹 Workaround | [Setup & deployment](#setup--deployment) |
| ACE "driver error 13" comes back | 🩹 Workaround | [Setup & deployment](#setup--deployment) |
| Windows program returns `11` with only `msync:` lines | 🩹 Workaround | [Setup & deployment](#setup--deployment) |
| GRYPHLINK not listed in the bottle | 🩹 Workaround | [Setup & deployment](#setup--deployment) |
| Launcher opens then immediately closes | 🩹 Workaround | [Launcher & anti-cheat](#launcher--anti-cheat) |
| Launcher never shows a window with D3DMetal (CN launcher) | ✅ Fixed | [Launcher & anti-cheat](#launcher--anti-cheat) |
| `KeBugCheckEx 0x65636157` — game stopped launching after update | ✅ Fixed | [Launcher & anti-cheat](#launcher--anti-cheat) |
| `KeBugCheckEx 0x65636154` ("Tace") + services `STOPPED`/1067 | 🔶 Open (cosmetic) | [Launcher & anti-cheat](#launcher--anti-cheat) |
| Black margin around the Gryphline launcher | ✅ Fixed | [Launcher & anti-cheat](#launcher--anti-cheat) |
| White / blank screen after a game update | 🩹 Workaround | [In-game graphics](#in-game-graphics) |
| DXMT: enabling DLSS turns the scene black | 🔶 Open (upstream) | [In-game graphics](#in-game-graphics) |
| DXMT turns white after changing resolution / V-Sync | ✅ Fixed (patch) | [In-game graphics](#in-game-graphics) |
| Vulkan: logged out after teleporting to Snowy Forest | ✅ Fixed (patched MoltenVK) | [In-game graphics](#in-game-graphics) |
| Vulkan: bushes/grass render as stretched polygons | 🩹 Workaround | [In-game graphics](#in-game-graphics) |
| Vulkan: `'sampler' attribute parameter is out of bounds` | 🔶 Open (upstream) | [In-game graphics](#in-game-graphics) |
| `unityplayer.dll` "missing or corrupt" (error 1114) | 🩹 Workaround | [In-game graphics](#in-game-graphics) |
| High Resolution Mode renders a white screen | ⛔ Won't fix (leave off) | [In-game graphics](#in-game-graphics) |
| Black screen on later launches | 🩹 Workaround | [In-game graphics](#in-game-graphics) |
| Black window when starting `Endfield.exe` directly | ⛔ Won't fix (unsupported) | [Launching the game](#launching-the-game) |
| Two copies of the game running | 🩹 Workaround | [Launching the game](#launching-the-game) |
| Freeze with sound still playing (16 GB Macs) | 🩹 Workaround | [Performance & memory](#performance--memory) |
| MacBook Air overheats and stutters | ⛔ Won't fix (hardware) | [Performance & memory](#performance--memory) |
| ARM: game freezes at the Gryphline logo | ✅ Fixed | [Apple Silicon / ARM](#apple-silicon--arm) |
| ARM: crash or hang entering the world | ✅ Fixed | [Apple Silicon / ARM](#apple-silicon--arm) |
| ARM: crash after login (`GetAdaptersAddresses`) | ✅ Fixed | [Apple Silicon / ARM](#apple-silicon--arm) |
| ARM: ACE kernel drivers never start | 🔶 Open | [Apple Silicon / ARM](#apple-silicon--arm) |
| ARM: DXMT stalls / `Server connection timed out` | 🔶 Open | [Apple Silicon / ARM](#apple-silicon--arm) |
| ARM: first launch looks frozen for minutes | 🩹 Workaround (expected) | [Apple Silicon / ARM](#apple-silicon--arm) |
| ARM: Vulkan UI elements draw as white blocks | ✅ Fixed (patched MoltenVK) | [Apple Silicon / ARM](#apple-silicon--arm) |
| EFMI/XXMI mods don't load | 🔬 Investigating | [Modding](#modding-efmi--xxmi) |
| NotProton runner missing from Steam's dropdown | 🩹 Workaround | [Steam / NotProton](#steam--notproton) |
| Steam overlay (`Shift+Tab`) unavailable under NotProton | 🔶 Open | [Steam / NotProton](#steam--notproton) |

---

## Setup & deployment

### "CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137

**Status:** 🩹 Workaround

**Symptom.** macOS shows the "damaged" dialog repeatedly, or every binary inside the patched app is killed with exit code 137.

**Cause.** The patched bundle's code-signature seal is missing or broken. This happens if files inside the app were edited by hand, or if a copy was made without re-sealing.

**Fix.**
1. Click **Cancel** in the dialog — **not** *Move to Trash*.
2. Re-run the swap script, which re-seals the bundle:

   ```bash
   ./scripts/swap-into-crossover.sh
   ```

3. If you edited files inside the patched app by hand, re-seal it manually:

   ```bash
   codesign --force --sign - --preserve-metadata=entitlements \
     /Applications/CrossOver_Endfield_Patch.app
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
   ```

> [!WARNING]
> Do **not** just delete the seal. A bundle with a broken seal gets flagged as damaged and every binary in it is killed. Re-seal instead.

**Details:** [05-swapping-into-crossover.md → Verified recipe](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4)

---

### Clicking a bottle's program opens the *stock* CrossOver

**Status:** 🩹 Workaround

**Symptom.** You launch the game from a bottle program stub (or an old `Arknights Endfield.app`) and it opens the **stock** CrossOver instead of the patched one — the game then crashes on ACE.

**Cause.** CrossOver bakes the creating app's bundle identifier into every program stub it generates. Anything created *before* patching stays bound to the stock app.

**Fix.**
1. Quit both CrossOver apps.
2. Delete the stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**.

The Patcher's **Automated Setup…** does this correctly. See [installation.md §4](installation.md#4-create-the-bottle-and-install-the-game).

---

### ACE "driver error 13" comes back

**Status:** 🩹 Workaround

**Symptom.** The game fails with ACE's "driver error code (13-…)" dialog.

**Cause.** The patched `ntdll.so` / `ntoskrnl.exe` are not loading — usually because you launched the stock app, or the swap paths are wrong.

**Fix.**
1. Confirm you launched **`CrossOver_Endfield_Patch.app`**, not `CrossOver.app`.
2. Verify the three patched modules are present:

   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   ls -l "$CXR/lib/wine/x86_64-unix/ntdll.so" \
         "$CXR/lib/wine/x86_64-windows/kernel32.dll" \
         "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
   ```

3. Re-run `./scripts/swap-into-crossover.sh` if any are missing.

**Background:** [technical.md §3](technical.md#3-the-anti-cheat-port-from-linux-dw-proton)

---

### A Windows program returns `11` with only the two `msync:` lines

**Status:** 🩹 Workaround

**Symptom.** A program in the patched CrossOver returns status `11`, and the CrossOver error dialog shows only two `msync:` lines.

**Cause.** Those two lines are normal wineserver startup output (they appear on successful runs too), so the dialog has truncated the useful part. Status `11` is what macOS reports for a process killed by `SIGSEGV` — a Wine-side crash.

**Fix.** Run the same program through the patched app's `wine` from Terminal to see the real error:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --debugmsg err+all -- ~/Downloads/GRYPHLINK_*.exe
```

When reporting, include your macOS version and the exact CrossOver build:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```

CrossOver point builds that all say `26.3` can ship different Wine modules.

---

### GRYPHLINK isn't listed in the bottle

**Status:** 🩹 Workaround

**Symptom.** CrossOver shows only "Uninstall GRYPHLINK" — the launcher's shortcuts weren't registered with CrossOver's menus (seen after installing the launcher from the command line).

**Fix.** Re-register them, then reopen the bottle's page:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu \
  --bottle "Arknights Endfield" --install
```

---

## Launcher & anti-cheat

### The Gryphline launcher opens and then immediately closes

**Status:** 🩹 Workaround

**Symptom.** Started from the CrossOver app's bottle **Start** button, the launcher window appears for a second or two and then closes.

**Cause.** The launcher's **Chromium/QtWebEngine renderer** (`QtWebEngineProcess.exe`) crashes on that GUI path with `0xe0000008` (Chromium's out-of-memory fatal). It is **unrelated to the ACE fixes**, and **no bottle setting fixes it** — MSync off, High Resolution off, other graphics backends, GPU flags, and `--single-process` were all tested and still crash.

**Workaround.** Start `Launcher.exe` through the direct `wine --cx-app` path instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```

Then use the launcher's **Launch with DirectX 11** to start the game.

**Details:** [15-launcher-qtwebengine-crash.md](project-information/15-launcher-qtwebengine-crash.md)

---

### The launcher never shows a window with D3DMetal (CN launcher)

**Status:** ✅ Fixed

**Symptom.** The CN Gryphline launcher (`Hypergryph Launcher\1.6.0\Games.exe`) only runs with DXMT. With D3DMetal it never shows a window, and the log shows `d3d11.dll`'s `DllMain` faulting while `Qt5Gui.dll` loads, then a loader-lock hang.

**Cause.** The patched app mixed **D3DMetal 4.0b3's framework** with **CrossOver's D3DMetal 3.0 DLLs**. From 4.0b3 on, Apple's DLLs reach the framework through a jump table; the 3.0 DLLs use `__w