# FineWine Patch and Script Reference

## Overview

This page serves as a comprehensive reference for all patches and scripts in the FineWine project. FineWine consists of two main components:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime for running many Windows games on Apple Silicon
- **FineWine Patcher** — patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS

This reference documents all the patches and scripts that make these projects possible, organized by category for easy navigation.

## Patch Reference

### Stage 1: VMProtect/TenProtect Protector Fixes

These patches fix Rosetta 2 signal handling issues that prevent the VMProtect/TenProtect protector in `EndfieldBase.dll` from running correctly.

| Patch | File | Description |
|-------|------|-------------|
| `0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch` | `patches/x64/stage1-macos/0001-macos-rosetta-signal-fixes-nop-and-privinstr.patch` | Fixes two Rosetta 2 bugs: skipping multi-byte `0F 1F` NOPs and delivering correct exception type for privileged instructions (`mov cr3`) |

**Key fixes:**
- **NOP skip**: Decodes multi-byte `0F 1F` NOPs and moves RIP past them, preventing endless recursive fault loops
- **Privileged instruction fix**: Checks if faulting instruction is privileged using `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`

### Stage 2: dw-proton Anti-Cheat Patches

These patches port the Linux dw-proton anti-cheat fixes to CrossOver 26.3's Wine.

| Patch Category | File(s) | Description |
|----------------|---------|-------------|
| `em-backports` | `patches/x64/stage2-dwproton/em-backports/` | 17 patches implementing `ntoskrnl.exe` exports ACE needs: guarded mutex primitives, process metadata functions, token references, bug-check callbacks, memory tracking |
| `misc` | `patches/x64/stage2-dwproton/misc/` | 4 patches: int3 dispatcher spoof, NtDelayExecution QPC timing fix, and two others |
| `ace-core` | `patches/x64/stage2-dwproton/ace-core/` | 20+ patches for ACE-CORE driver support (late-2026 game update), including lsass.exe stub, kernel object support, and more |

### Key dw-proton Patches

| Patch | Purpose |
|-------|---------|
| `0002-misc/0008` | int3-stub spoof of `KiUserApcDispatcher`/`KiUserCallbackDispatcher` - defeats ACE's environment probe |
| `0003-misc/0009` | Gate the int3 hack - limits to `Endfield.exe`/`EM-Win64-Shipping.exe` processes + `PROTON_ENABLE_INT3_HACK=1` env var |
| `0004-misc/0004` | `NtDelayExecution` relative wait via QPC - computes deadline from `NtQueryPerformanceCounter` |
| `em-backports` | Implement missing `ntoskrnl.exe` functions ACE calls (guarded mutexes, process metadata, token references, etc.) |

### ACE-CORE Driver Updates (October 2026)

These patches address the October 2026 game update that replaced `ACE-BASE.sys` with `ACE-CORE*.sys`:

| Patch Series | Description |
|--------------|-------------|
| `ace-core/0001-0020` | Ported from `mary-ext/crossover-wine-endfield` downstream fork, fixes ACE-CORE driver entry bugs, kernel object support, and the "Tace" watchdog |

## Script Reference

### Build Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `scripts/build-wine.sh` | Build CrossOver Wine from source | `./scripts/build-wine.sh all` (one-shot) or step by step: `deps`, `fetch`, `apply`, `configure`, `build` |
| `scripts/build-wine-arm.sh` | Build ARM64 CrossOver Wine | Defaults to `ARM_WINE_TAG=wine-11.21`, applies `patches/ARM` |
| `scripts/build-dxmt.sh` | Build DXMT (Direct3D 11 → Metal) | `scripts/build-dxmt.sh all` |
| `scripts/build-moltenvk.sh` | Build MoltenVK (Vulkan → Metal) | `scripts/build-moltenvk.sh all` |
| `scripts/build-fex.sh` | Build FEX (x64 emulator) | `scripts/build-fex.sh` |
| `scripts/build-steam-bridge.sh` | Build Steam bridge components | `scripts/build-steam-bridge.sh all` |

### Deploy Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `scripts/swap-into-crossover.sh` | Deploy patched Wine into CrossOver copy | `./scripts/swap-into-crossover.sh` (full) or with flags: `--mod-chain`, `--bottle`, `--app` |
| `scripts/create-bottle.sh` | Create game bottle in patched CrossOver | `./scripts/create-bottle.sh` with variables: `BACKEND`, `MSYNC`, `METAL_HUD`, `MAX_FPS` |
| `scripts/notproton-register.sh` | Register FineWine in NotProton/Steam | `./scripts/notproton-register.sh` with flags: `--app`, `--display-name`, `--tool-name` |
| `scripts/launch-endfield.sh` | Launch Endfield from patched CrossOver | `./scripts/launch-endfield.sh` or with `DEBUG=light` for lightweight logging |

### Utility Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `scripts/01-capture-failure.sh` | Capture failure logs | `./scripts/01-capture-failure.sh` with `CX_LOG` and `--debugmsg` channels |
| `scripts/capture-hang.sh` | Capture hang snapshots | `./scripts/capture-hang.sh` |
| `scripts/test-finewine-runtime.sh` | Test FineWine runtime | Full test suite with various checks |
| `scripts/lib/runtime-components.sh` | Write runtime.json components | Called by `build-finewine-runtime.sh` |
| `scripts/lib/check-exit-thunks.py` | Check for empty exit thunks | `python3 -I tests/test-arm64ec-thunks.py` |

## How to Apply Patches

### Building and Applying Patches

```bash

# One-shot build and deploy

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps -> fetch -> apply -> configure -> build

./scripts/build-wine.sh all

# Or step by step

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # download CrossOver 26.3.0 source (~150 MB)
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure (clang -arch x86_64)
./scripts/build-wine.sh build      # make -j, only the modules that get swapped (FULL=1 builds whole tree)
```yaml

### Patch Application Order

The `apply` step applies patches in this order:
1. `stage2-dwproton/em-backports` (17 patches)
2. `misc` (4 patches)
3. `ace-core` (20 patches)
4. `stage1-macos` (12 patches)

Each step's full output goes to `build/<step>.log`.

### Deploying into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh

# Manual deployment (if needed)

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Swap patched modules into the copy

./scripts/swap-into-crossover.sh
```bash

## How to Run Scripts

### Creating a Bottle

```bash

# Scripted bottle creation

./scripts/create-bottle.sh

# With specific options

BACKEND=dxmt MSYNC=1 METAL_HUD=0 UPDATE=1 ./scripts/create-bottle.sh

# Common cases

# Turn MSync off (launcher crash workaround)

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh

# Turn Metal HUD on for existing bottle

UPDATE=1 METAL_HUD=1 ./scripts/create-bottle.sh
```bash

### Launching the Game

```bash

# Direct launch through patched CrossOver

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"

# With debug logging

CX_LOG="$OUTDIR/cxlog.txt" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
    --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "$TARGET"

# Through NotProton/Steam

./scripts/notproton-register.sh

# Then in Steam: right-click game → Properties → Compatibility →

# Force the use of a specific Steam Play compatibility tool →

# CrossOver 26.3 - Endfield FineWine - Rosetta

```bash

### Debug Logging

```bash

# Light log (only error channels)

"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1

# Full log with CX_LOG

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "+process,+module,+seh,+unwind,+loaddll" --wait-children --cx-app "$TARGET"

# With DXMT-specific channels

"$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "+d3d,+dxgi,+d3d11" --wait-children --cx-app "$TARGET"
```bash

## Troubleshooting Common Issues

### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3 specifically.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

1. Click **Cancel** (not *Move to Trash*)
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals it
3. If you edited files inside the patched app by hand, re-seal it yourself:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### ACE "driver error 13" comes back

Check the swap paths, and that you launched the *patched* app.

### Clicking a bottle's program opens the *stock* CrossOver

CrossOver bakes the creating app's bundle identifier into every program stub it generates. Delete the stubs under `~/Applications/CrossOver/…` and re-create them from the patched app.

### Program stubs reported as damaged

Start programs from the CrossOver window, not from the per-program app stubs CrossOver creates in `~/Applications/CrossOver/`.

### "11" error with msync lines

Status `11` is what macOS reports for a process killed by `SIGSEGV`. Run the same program through the patched app's `wine` from Terminal to see the real error.

### GRYPHLINK not listed in the bottle

Re-register shortcuts:
```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install
```bash

### Launcher opens and immediately closes

The launcher's Chromium/QtWebEngine renderer crashes on the GUI path. Start it through `wine --cx-app` instead:
```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

## Related Documentation

- [installation.md](installation.md) — Full requirements, building, deploying, bottle setup and launch options
- [troubleshooting.md](troubleshooting.md) — Common failures and their fixes
- [graphics-performance.md](graphics-performance.md) — Choosing a renderer and backend, GPTK4
- [performance.md](performance.md) — FPS targets per chip, thermals, swap pressure and tuning
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Measured behaviour on a 16 GB Mac
- [technical.md](technical.md) — Technical architecture: how the patched CrossOver runs Endfield
- [patches/README.md](../patches/README.md) — Every patch and what it does
- [scripts/README.md](../scripts/README.md) — Every build, deploy, bottle, launch and test script
- [project-information/](project-information/README.md) — Engineering write-ups, in the order the work was done

## Additional Resources

- [FineWine Patcher.app](../patcher-app/README.md) — GUI equivalent of the shell scripts
- [finewine-app/README.md](../finewine-app/README.md) — The standalone FineWine app documentation
- [docs/README.md](../docs/README.md) — Documentation index and entry points
- [project-information/13-working-solution.md](project-information/13-working-solution.md) — The full story of the fix that made Endfield run
- [project-information/04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) — Building CrossOver Wine from source on Apple Silicon

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md). The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).
