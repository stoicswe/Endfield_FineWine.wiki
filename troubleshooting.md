# Troubleshooting Guide — Endfield_FineWine

**FineWine** runs **Arknights: Endfield** and other Windows games on Apple Silicon macOS. It has two parts:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime (no CrossOver, no Rosetta 2).
- **FineWine Patcher** — patches a licensed copy of **CrossOver 26.3** so Endfield's protection and ACE anti-cheat run on macOS.

This guide covers both. It is organized by symptom, with diagnostic steps, fixes, and log-analysis guidance.

---

## 1. How to use this guide

1. **Start with the Quick diagnostic checklist (§3)** to narrow down the category.
2. **Go to the matching section** (Installation, Launch errors, Graphics, Performance, etc.).
3. **Follow the problem → solution blocks** in order. Most include the exact command to run.
4. **If nothing works, capture logs (§10)** and file an issue (§12).

> [!TIP]
> Keep one Terminal window open while testing. Many fixes below require running Wine or CrossOver binaries directly.

---

## 2. Supported configurations & system requirements

| Component | Requirement | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M1, M2, M3, M4, M5 series) | Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Required for the patched CrossOver (x86_64 Wine) | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3 specifically (licensed) | The swapped Wine modules must match CrossOver 26.3's Wine 11.0 ABI. |
| **Memory** | 16 GB unified memory minimum | 24 GB+ recommended. MacBook Air is **not recommended** (no fan, thermal throttling). |
| **Disk** | ~5 GB for the build tree; ~20–60 min build time | |
| **The game** | Licensed Arknights: Endfield via the Gryphline launcher | |

### MacBook Air warning

MacBook Airs have **no active cooling**. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, freezes, and stalls. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) for this workload.

---

## 3. Quick diagnostic checklist

| Symptom | Likely section |
|---|---|
| Build script fails or missing dependencies | §4.1 |
| Patched app won't open ("damaged", exit 137) | §4.2 |
| Bottle creation fails or launcher won't install | §4.3 |
| Game crashes before the login screen | §5.1 / §5.2 |
| Black, white, or blank screen | §5.3 |
| Gryphline launcher opens then closes | §5.4 |
| Low FPS, stuttering, or freezes | §7 |
| Memory pressure / swap on a 16 GB Mac | §7.2 |
| Game runs but text/input is broken (CJK) | §8.4 |
| Steam / NotProton integration issues | §9.3 |
| Mods (XXMI / EFMI) don't load | §9.5 |

---

## 4. Installation & setup

### 4.1 Build failures

**Problem:** `./scripts/build-wine.sh all` fails during dependencies, fetch, configure, or build.

**Common causes and fixes:**

| Error | Cause | Fix |
|---|---|---|
| `Your bison version is too old` | macOS ships bison 2.3; Wine needs ≥ 3.0 | `brew install bison` and ensure Homebrew's `bison` is first on `PATH` (`which bison` must not be `/usr/bin/bison`). |
| `mingw-w64` / `meson` not found | Missing Homebrew packages | `brew install mingw-w64 meson pkg-config` |
| `cx-llvm` unavailable | `gcenx/wine/cx-llvm` bottle is gone (issue #51) | Not needed. Endfield is 64-bit only; build a **64-bit-only Wine** with the standard toolchain (Apple/Homebrew clang). |
| Configure fails with clang errors | Wrong compiler for x86_64 objects | Set `x86_64_CC=clang` when configuring. |
| Build takes very long / times out | Normal for a full Wine build | Expect 20–60 minutes. Run `./scripts/build-wine.sh all` and let it finish. |

**Step-by-step build (easier to debug):**

```bash
./scripts/build-wine.sh deps   # Homebrew dependencies
./scripts/build-wine.sh fetch  # CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply  # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build  # make -j
```

If a step fails, fix it and re-run only that step, then continue.

---

### 4.2 Deploying the patched CrossOver

#### "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly) / binaries killed with exit 137

**Cause:** The patched bundle's code signature seal is missing or broken. macOS kills every binary inside it.

**Fix:**

1. Click **Cancel** (not *Move to Trash*) on the dialog.
2. Re-run the swap script, which re-seals the bundle:

```bash
./scripts/swap-into-crossover.sh
```

3. If you edited files inside the patched app by hand, re-seal it:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```

**Why re-seal instead of stripping the seal:** Stripping the signature (what CXPatcher does) causes every binary to be SIGKILLed on macOS 27 once the bundle carries a `com.apple.provenance` xattr. Re-sealing only the outer bundle ad-hoc keeps CodeWeavers' nested signatures and entitlements intact. See [docs/05-swapping-into-crossover.md](05-swapping-into-crossover.md) for the verified recipe.

#### "CrossOver.app is version X, expected 26.3"

**Cause:** The swapped modules must match CrossOver 26.3's Wine 11.0 ABI.

**Fix:** Install CrossOver 26.3 specifically. Do not use CrossOver 27 or a different point release unless you have rebuilt the Wine modules against that exact build.

#### Codesign: "code has no resources but signature indicates they must be present"

**Cause:** You are trying to launch per-program stubs CrossOver created in `~/Applications/CrossOver/`. Those stubs' signatures don't verify.

**Fix:** Start programs from the CrossOver window, not from the per-program app stubs. Delete old stubs created by the stock app and re-create them from `CrossOver_Endfield_Patch.app`.

---

### 4.3 Bottle creation & game installation

#### Clicking a bottle's program opens the *stock* CrossOver

**Cause:** CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it. A bottle made before patching stays bound to the stock app.

**Fix:**

1. Quit both CrossOver apps.
2. Delete the stock app's launchers from `~/Applications/CrossOver/`.
3. Create the bottle and install the Gryphline launcher **from `CrossOver_Endfield_Patch.app`** (the Patcher's **Automated Setup…** does this automatically).

#### GRYPHLINK isn't listed in the bottle (only "Uninstall GRYPHLINK")

**Cause:** The launcher's shortcuts weren't registered with CrossOver's menus (common after command-line installation).

**Fix:**

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```

Then reopen the bottle's page.

#### The Gryphline launcher opens and immediately closes from the bottle's Start button

**Cause:** The launcher's Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) crashes on the CrossOver GUI path. This is unrelated to ACE fixes.

**Fix:** Start the launcher through the direct `wine