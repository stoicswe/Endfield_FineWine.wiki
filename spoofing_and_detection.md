# Spoofing and Detection

## Overview

This document provides comprehensive documentation for the "spoofing_and_detection" page in the Engineering Reference section of the Endfield_FineWine wiki. It covers the technical aspects of anti-cheat detection, environment spoofing, and compatibility fixes required to run Arknights: Endfield on Apple Silicon macOS through CrossOver Wine.

## Table of Contents

1. [ACE Anti-Cheat & Endfield](#ace-anti-cheat--endfield)
2. [dw-proton ACE Patches](#dw-proton-ace-patches)
3. [CrossOver Wine Architecture](#crossover-wine-architecture)
4. [Building CrossOver Wine](#building-crossover-wine)
5. [Swapping into CrossOver](#swapping-into-crossover)
6. [Graphics & GPTK](#graphics--gptk)
7. [Rosetta & Windows Spoofing](#rosetta--windows-spoofing)
8. [Mod Injection](#mod-injection)

---

## ACE Anti-Cheat & Endfield

### What ACE Is

**ACE (Anti-Cheat Expert)** is Tencent Games' anti-cheat system, a rebrand of TenProtect ("TP"). The Endfield game client uses ACE through its protector layer (VMProtect/TenProtect "tpshell").

### Architecture

ACE consists of:
- **Kernel driver**: `ACE-BASE.sys` (CVE-2024-22830)
- **User-mode components**: `ACE-Service64.exe`, `ACE-Setup64.exe`, `ACE-Base64.dll`

### How It Works Under Wine

ACE communicates with its kernel driver which expects standard NT kernel exports. Wine/CrossOver cannot load real Windows kernel drivers, so ACE must take a user-mode-capable path.

### Key Identifiers

```bash
Anti-cheat:      ACE (Anti-Cheat Expert) = rebranded TenProtect / "TP" / "tpshell"
Kernel driver:   ACE-BASE.sys  (ACE-BASE64 NT Driver, CVE-2024-22830, v1.0.2202.6217)
User-mode procs: ACE-Service64.exe, ACE-Setup64.exe
Endfield shell:  gsp / gsp_core.dll  (VMProtect-obfuscated)
Launcher:        Program Files/GRYPHLINK/Launcher.exe
Game process:    Endfield.exe  (and EM-Win64-Shipping.exe)
```bash

---

## dw-proton ACE Patches

### Patch Inventory

The dw-proton fork provides four key patches:

#### 1. int3-stub Hack (`dlls/kernel32/module.c`)

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1)
    {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/')))  name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe")));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) ret = TRUE;
        cache = ret;
    }
    return cache;
}
static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```javascript

#### 2. ntoskrnl.exe Backports

17 kernel functions implemented/stubbed:
- `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`
- `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- `PsReferencePrimaryToken`, `MmGetVirtualForPhysical`
- And more...

#### 3. NtDelayExecution via QPC

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

#### 4. Wintrust Bypass (Removed)

Historically patched `wintrust` to hide `winex11.drv`/`winewayland.drv` from ACE signature checks. **Removed in current versions and macOS-irrelevant** (CrossOver uses `winemac.drv`).

---

## CrossOver Wine Architecture

### win32on64 Innovation

CrossOver uses `win32on64` to run 32-bit Windows code inside a 64-bit macOS process:

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```json

### Bundle Layout

```yaml
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT
            ├── bin/                         ← wine loader binaries
            ├── lib/wine/                    ← 32-bit PE + .so libraries
            ├── lib64/wine/                  ← 64-bit PE + .so libraries
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            └── etc/CrossOver.conf           ← bottle configuration
```yaml

### Apple Silicon Considerations

On Apple Silicon, CrossOver Wine is an **x86_64 build** translated by Rosetta 2. The int3 hack only compiles into x86_64 builds.

---

## Building CrossOver Wine

### Dependencies

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libs

brew install freetype gnutls molten-vk sdl2
```bash

### Build Process

```bash

# 1. Build the 64-bit tree

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ ./configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 2. Build the 32-on-64 tree

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ ./configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

---

## Swapping into CrossOver

### Manual Process

```bash

# Copy CrossOver (must be 26.3)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath for D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Automated Script

```bash
./scripts/swap-into-crossover.sh
```bash

---

## Graphics & GPTK

### Backend Selection

CrossOver 26 supports five backends:
- **D3DMetal** (recommended) - DirectX 11/12 → Metal
- **DXMT** - DirectX 11 → Metal translation
- **DXVK** - DirectX 10/11 → Vulkan → MoltenVK
- **Wine (wined3d)** - Software fallback

### Configuration

```bash

# Set backend in bottle

CX_GRAPHICS_BACKEND=dxmt

# Enable MSync

WINEMSYNC=1

# Enable MetalFX (DLSS)

D3DM_ENABLE_METALFX=1
DXMT_ENABLE_NVEXT=1
```bash

### GPTK4 Installation

```bash

# Download from Apple Developer

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

---

## Rosetta & Windows Spoofing

### Detection Surfaces

1. **CPUID brand string**: Contains `VirtualApple`
2. **AVX/AVX2 support**: Missing AVX-512
3. **Wine exports**: `wine_get_version`, `wine_server_call`, etc.

### Spoofing Techniques

#### OS Version Spoofing

```bash

# Set Windows 11 for the bottle

winecfg  # GUI → Windows Version → Windows 11
```bash

#### Hide Wine Exports

```bash

# Hide Wine exports in bottle

wine reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-app

wine reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```text

---

## Mod Injection

### XXMI Launcher / EFMI Loading

The mod loading process:

1. **Start game process**: `Endfield.exe` with `-force-d3d11`
2. **Poll for target**: Look for process named `Endfield.exe`
3. **Inject DLL**: `CreateRemoteThread` + `LoadLibraryW`
4. **Verification**: Wait for game window

### Injection Methods

| Mode | Description |
|------|-------------|
| Default | Launcher starts exe, then injects XXMI `d3d11.dll` |
| Hook | Uses `SetWindowsHookEx` instead of direct injection |
| Inject | Same as default, with ability to add extra libraries |
| Bypass | Launcher doesn't inject XXMI DLL; only injects user-specified libraries |

### Common Issues

#### Module Name Collision

Error: `d3d11.dll is missing expected entry point`

Solution:
```bash
WINEDLLOVERRIDES="d3d11=n,b;dxgi=n,b;d3dcompiler_47=n,b"
```bash

#### Injection Race

Workaround:
1. Open XXMI General → Start method = Shell
2. Advanced → check Custom Launch → Inject Libraries
3. Add path to `d3d11.dll`

### Load Ordering Fix

To ensure mod DLL loads before backend:

```ini
[System]
proxy_d3d11=Z:\Applications\CrossOver_Endfield_Patch.app\Contents\SharedSupport\CrossOver\lib\dxmt\x86_64-windows\d3d11.dll
load_library_redirect=0
```text

---

## Troubleshooting

### Common Failures

1. **White/blank screen**: Game running Vulkan/DX12 instead of DX11
  - Solution: Launch with `-force-d3d11` flag

2. **Black screen after FPS change**: MoltenVK swapchain recreation bug
  - Solution: Kill wineserver and restart
   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield" CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

3. **High memory usage**: Close background applications
  - Monitor with: `memory_pressure | tail -1`

4. **Game crashes with error 1114**: DLL-init failure
  - Solution: Restore CrossOver's default `d3d11/d3d12/dxgi.dll`

### Debug Logging

```bash

# Light debug (errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full debug

DEBUG=1 ./scripts/launch-endfield.sh

# Specific channels

bin/wine --debugmsg "err+all" --bottle "Arknights Endfield" --cx-app "Endfield.exe" -force-d3d11
```text

---

## Related Documentation

- [Installation & Setup](installation.md)
- [Graphics Performance](graphics-performance.md)
- [Troubleshooting](troubleshooting.md)
- [Performance on 16GB Macs](14-performance-on-16gb-macs.md)
- [Technical Architecture](technical.md)

---

## Conclusion

Successfully running Arknights: Endfield on Apple Silicon requires addressing multiple layers:

1. **Stage 1**: Protector fault (VMProtect/TenProtect) - fixed via Rosetta signal handling patches
2. **Stage 2**: ACE anti-cheat - fixed via dw-proton ntoskrnl backports and int3 spoof
3. **Graphics**: Proper backend selection (DXMT/D3DMetal) with GPTK4 for optimal performance
4. **Modding**: Proper DLL load ordering and injection techniques

The project demonstrates that complex Windows games can run on macOS through careful compatibility engineering, though ongoing maintenance is required as game updates may reset configurations.
