# Endfield_FineWine Troubleshooting Documentation

## Project Overview

**Endfield_FineWine** enables running Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine. This documentation compiles common failures, diagnostic procedures, and solutions for the patched CrossOver build. All content draws from the project's extensive research documentation.

---

## 1. Common Error Messages and Solutions

### White/Blank Screen After Game Update

**Symptom:** Game shows white/blank screen following a late-2026 update.
**Cause:** Game update resets renderer to Vulkan or DirectX 12, which fail under CrossOver 26.3.
**Solution:**
- Force DirectX 11 mode via launcher dropdown "Launch with DirectX 11" or `-force-d3d11` flag
- Avoid overwriting CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (causes error 1114)
- If using DXMT backend: ensure `CX_GRAPHICS_BACKEND=dxmt` is set

### Black Screen After Changing FPS or V-Sync (Vulkan Mode)

**Symptom:** Screen goes black after FPS/V-Sync changes in Vulkan mode; game continues running but won't close normally.
**Solution:**
```bash

# Kill wineserver

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k

# Install newer MoltenVK or switch to DX11

# Or delete pipeline cache and rebuild

rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python

### Error 1114: `unityplayer.dll` "missing or corrupt"

**Symptom:** DLL-init failure when launching Endfield.exe directly.
**Cause:** Swapping graphics DLLs (d3d11/d3d12/dxgi) with `apple_gptk` copies, or launching directly without proper working directory.
**Solution:**
- Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from stock `CrossOver.app`
- Launch via Gryphline launcher (not direct `Endfield.exe`)
- Use `scripts/launch-endfield.sh` which handles `-force-d3d11` and wineserver cleanup

### ACE "driver error 13"

**Symptom:** ACE anti-cheat fails with "driver error 13" at launch.
**Cause:** Patched `ntdll.so`/`ntoskrnl.exe` not loading; launched from stock CrossOver instead of patched app.
**Solution:**
- Verify you're launching `CrossOver_Endfield_Patch.app`, not stock `CrossOver.app`
- Ensure module swap was performed via `scripts/swap-into-crossover.sh`
- Check that patched modules have valid ad-hoc signatures

### Launcher Crash (QtWebEngine Renderer)

**Symptom:** Gryphline launcher opens then immediately closes.
**Root cause:** Chromium renderer process (`QtWebEngineProcess.exe`) dies with `0xe0000008` (OOM fatal) during compositor startup.
**Workaround:**
- Use direct wine path: `scripts/launch-endfield.sh` or double-click generated `Arknights Endfield.app`
- Avoid CrossOver GUI's "Start" button path (crashes launcher's Chromium renderer)
- Launch via `./scripts/make-launcher-app.sh` which creates alias using direct `wine --cx-app` path

### Game Stops Launching After Late-2026 Update (ACE-CORE Regression)

**Symptom:** Log ends in `err:ntoskrnl:KeBugCheckEx 65636157 0 0 0 0`; game won't launch.
**Cause:** Game replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry`.
**Solution:**
- Apply `ace-core/0001-0014` patches from `patches/stage2-dwproton/ace-core/`
- Ensure `lsass.exe` stub is present (patched by `ace-core/0007`)
- Rebuild and swap Wine modules after patch application

---

## 2. Diagnostic Steps and Tools

### Capturing Failure Logs

#### Using `scripts/01-capture-failure.sh`

```bash

# Basic capture (light - Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# With specific debug channels

CX_LOG="$OUTDIR/cxlog.txt" "$CXBIN/wine" --bottle "Arknights Endfield" \
  --debugmsg "+process,+module,+loaddll,+seh,+ntoskrnl" --wait-children --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" > wine.log 2>&1
```bash

#### Alternative Log Capture Methods

```bash

# Using CX_LOG environment variable (recommended)

CX_LOG="$HOME/endfield-debug/cxlog.txt" \
  "$CXBIN/wine" --bottle "Arknights Endfield" --debugmsg "+process" --wait-children --cx-app "Target.exe"

# OS-level file tracing (definitive for file operations)

sudo fs_usage -f filesys  # Run during launch, stop with Ctrl+C

# Process monitoring

top -l 1 -o mem -n 10 -stats command,mem
ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"
```bash

#### Key Log Locations

- `~/endfield-debug/<timestamp>/cxlog.txt` - Full CrossOver log
- `~/endfield-debug/wine.log` - Plain wine stderr redirect
- `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/cxlog.txt` - Bottle-specific log
- `Endfield.cxlog` - Captured during failure runs

### Using WINEDEBUG Channels

| Channel | Purpose |
|---------|---------|
| `+process` | Process creation/termination events |
| `+module` | Module loading/unloading messages |
| `+loaddll` | DLL load attempts (most useful for mod/DLL analysis) |
| `+seh` | Structured exception handling |
| `+ntoskrnl` | ntoskrnl.exe function calls |
| `+relay` | Comprehensive relay trace (very large) |
| `err+all` | All error messages |

**Note:** CrossOver's `bin/wine` Perl wrapper overwrites exported `WINEDEBUG`; always use `--debugmsg` flag or `CX_LOG` variable.

### Performance Monitoring Tools

```bash

# System memory pressure

memory_pressure | tail -1

# Swap usage

sysctl vm.swapusage

# GPU statistics

ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'

# Per-thread CPU of game

ps -M -p "$(pgrep -f 'Endfield[.]exe' | head -1)"

# Biggest memory users

top -l 1 -o mem -n 10 -stats command,mem
```bash

---

## 3. Installation and Setup Issues

### CrossOver Version Requirements

- **Required:** CrossOver 26.3 specifically (modules must match Wine 11.0 ABI)
- **Compatible:** macOS 15 (Sequoia) or newer; tested on macOS 27.0 and 26.5
- **Not supported:** Intel Macs; CrossOver 27 retires 32-bit bottles and Intel Mac support

### Rosetta 2 Requirement

```bash

# Install if not already present

softwareupdate --install-rosetta --agree-to-license
```bash

The patched Wine is x86_64; Rosetta 2 translates it to arm64 at runtime.

### Building Patched Wine from Source

```bash

# Clone repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build all (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

**Dependencies (Homebrew):**
```bash
brew install bison gnutls mingw-w64 meson pkg-config flex
brew install freetype gnutls molten-vk sdl2

# Verify bison version: must be ≥ 3.0 (not /usr/bin/bison)

```bash

### Deploying into CrossOver

#### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash
This copies `/Applications/CrossOver.app` into staging, swaps patched modules, re-seals bundle, and creates `Arknights Endfield.app` launcher.

#### Manual Deployment

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskr
