# Endfield_FineWine Documentation

## Overview

**Endfield_FineWine** is a compatibility project that enables running **Arknights: Endfield** on Apple Silicon Macs (M1/M2/M3) using **CrossOver Wine**. The project bridges the gap between the game's Windows/Xbox architecture and macOS, addressing both fundamental compatibility issues and the anti-cheat layer (ACE Anti-Cheat Expert) that prevents the game from launching on macOS.

The core challenge is that Arknights: Endfield relies on VMProtect/TenProtect (called "tpshell") to protect its code, which triggers a persistent crash loop in the game's protected code (`EndfieldBase.dll`) due to Rosetta 2's handling of x86_64 exception handling. Additionally, the game requires ACE anti-cheat integration, which introduces another layer of complexity.

---

## Problem Statement

Arknights: Endfield was previously classified as **"Installs, Will Not Run"** on macOS due to multiple blocking factors:

1. **Protector Crash Loop** – The tpshell (VMProtect/TenProtect) in `EndfieldBase.dll` enters an infinite execute-fault cycle at address `0x6CD268`, causing the game to crash immediately upon launch. This is a macOS-specific issue caused by Rosetta 2's handling of x86_64 exception delivery and the game's self-modifying code patterns.

2. **Anti-Cheat Integration** – The game requires ACE (Anti-Cheat Expert) anti-cheat, which interacts with macOS's security model and requires careful handling of the kernel driver (`ACE-BASE.sys`) and process isolation.

3. **Architecture Mismatch** – CrossOver's Wine fork on macOS uses a custom 64-bit build (via Rosetta 2) with a specialized `win32on64` module for 32-bit guest Windows code, which differs significantly from the Linux Wine implementation.

---

## Technical Architecture

### CrossOver Wine on macOS

CrossOver is a commercial Wine distribution that provides a 64-bit macOS environment for running Windows applications. On Apple Silicon, it operates through a unique architecture:

```text
┌─────────────────────────────────────────────────────────────┐
│ CrossOver.app (macOS)                                      │
│   └── SharedSupport/CrossOver/                            │
│       ├── bin/wine (64-bit Wine process)                  │
│       │   ├── win32on64 (32-bit guest Windows code)       │
│       │   ├── wineloader (launcher)                        │
│       │   └── win32on64-preloader (32-bit preloader)      │
│       ├── lib64/wine/ (PE + shared libraries)           │
│       │   └── apple_gpt/ (GPTK/D3DMetal payload)        │
│       └── lib64/libMoltenVK.dylib (Vulkan backend)      │
└─────────────────────────────────────────────────────────────┘
```bash

**Key Components:**

- **win32on64** – A custom 64-bit build that allows 32-bit Windows code to run on macOS. It uses a Catalina-era kernel feature (LDT manipulation) to run 32-bit code within a 64-bit process. This is **not** supported natively by upstream Wine and requires a custom Clang/LLVM build.

- **D3DMetal Backend** – The game's rendering engine is rewritten to translate DirectX 11/12 commands directly to Apple's Metal framework via D3DMetal (formerly GPTK4). This eliminates the need for DXVK/Vulkan translation layers.

- **Apple Silicon Optimization** – The game runs natively on Apple Silicon (ARM64) through Rosetta 2 translation, avoiding the overhead of emulating x86_64.

### The Core Fix: Kernel32 Dispatcher Spoof

The primary fix targets the tpshell (EndfieldBase.dll) crash loop. The game's protected code attempts to execute an invalid instruction (`0x6CD268`) inside the protected region, triggering a repeated exception-fault loop that eventually exhausts the stack.

The solution involves modifying `kernel32.dll` in the CrossOver Wine package to:

1. **Spoof `KiUser*Dispatcher`** – Intercept calls to `KiUserApcDispatcher` and `KiUserCallbackDispatcher` (used by tpshell) and return a fake `int3` stub instead of the real dispatcher. This prevents the protected code from entering the problematic exception handler.

2. **Preserve the original dispatcher** – The original dispatcher is retained so legitimate Windows calls continue to work.

3. **Maintain backward compatibility** – The fix is conditional and only activates when the protected code is detected.

---

## Implementation Roadmap

The project follows a phased implementation roadmap to minimize risk and validate each component incrementally.

### Phase 0: Environment Inventory

Before any changes, establish a baseline:

```bash

# CrossOver version and Wine components

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver --version
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Identify the exact CrossOver version and Wine base version

cat /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString
```text

Document the following metrics:
- macOS version (e.g., 27.0, 26.5)
- CrossOver version (e.g., 26.3.0)
- Wine base version (e.g., 11.0)
- Architecture (x86_64 on Apple Silicon)

### Phase 1: Capture the Real Failure Signature

The most critical step is reproducing the exact crash signature. Use the official debugging infrastructure:

```bash

# Launch with extended logging and process monitoring

CX_LOG="~/endfield_debug.log" \
CX_LOG="~/endfield_debug.log" \
WINEDEBUG="+loaddll,+module,+ntoskrnl,+seh,+relay" \
WINEDEBUG="WINEDEBUG=1" \
"CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine" \
"C:/Program Files/GRYPHLINK/Launcher.exe"

# Monitor for the crash pattern

tail -f ~/endfield_debug.log | grep -E "(0x6CD268|EXCEPTION_ACCESS_VIOLATION|collided unwind)"
```text

The target signature is:
- **Address:** `0x6CD268` (constant in `EndfieldBase.dll`)
- **Exception Type:** `EXCEPTION_ACCESS_VIOLATION` (c0000005)
- **Behavior:** Repeated execute-fault → collided unwind → stack overflow → game crash

### Phase 2: Free User-Space Spoofs (No Rebuild)

Attempt to isolate environment detection from the kernel layer:

```bash

# Set Windows version to avoid early tpshell activation

winecfg --version=Windows 10.0

# Hide Wine exports (reduces exposure)

winecfg --hide-wine-exports

# Test if the crash disappears

CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine -e "Endfield.exe"
```text

If the crash vanishes, the blocker is indeed environment detection. If it persists, move to Phase 3.

### Phase 3: Minimal Patch Set (Stage 2)

Once the environment layer is isolated, apply the core fix to `kernel32.dll`:

**Location:** `CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine32on64/` (or wherever `kernel32.dll` resides in the 32-bit guest)

**Modifications:**
1. Locate the `KiUser*Dispatcher` function (typically in `kernel32.dll` or `win32on64.dll`)
2. Add a condition to detect tpshell/EndfieldBase.dll patterns
3. Return an `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
4. Preserve the original dispatcher for legitimate Windows calls

**Example patch pattern (conceptual):**

```cpp
// Original: KiUserApcDispatcher calls the real dispatcher
extern "C" PyObject* KiUserApcDispatcher(PyObject* self, PyObject* ctx) {
    // ... complex logic ...
}

// Fixed: Return int3 stub for tpshell
bool IsEndfieldBase() {
    // Heuristic: check if we're in EndfieldBase.dll
    return (ctx->GetModuleName() == "EndfieldBase.dll");
}

PyObject* KiUserApcDispatcher(PyObject* self, PyObject* ctx) {
    if (IsEndfieldBase()) {
        // Return int3 stub instead of real dispatcher
        return (PyObject*)&_INT3_STUB;
    }
    return RealKiUserApcDispatcher(ctx);
}
```bash

### Phase 4: Build and Swap

1. **Build the patched Wine**  
   Use the CrossOver CLI or scripted build:
   
   ```bash

# Build the patched wine (requires custom Clang/LLVM)

   ./configure --enable-win32on64 --with-crossover
   make -j$(nproc)
   
# Or use the existing patched wine from the repo

   cp CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine patched_wine
```bash

2. **Swap the Wine binary**  
   Replace the existing `wine` binary in the CrossOver app bundle:

   ```bash

# Backup original

   cp /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine original_wine
   
# Move patched version

   cp patched_wine /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine
   
# Update references

   sed -i 's|/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine|/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine|'
     scripts/swap-into-crossover.sh
```bash

3. **Re-sign and quarantine** (if needed):
   ```bash
   codesign --force --deep --sign - CrossOver.app
   spctl -a -vv CrossOver.app
```bash

### Phase 5: Graphical Backend Configuration

Ensure the graphical backend is correctly configured:

```bash

# Configure the D3DMetal backend

winecfg --enable-d3dmetal --d3dmetal-4.0

# Verify the backend is active

winecfg --show-backend
```text

The game should now launch with:
- **Renderer:** D3DMetal (DirectX 11 → Metal)
- **Graphics:** Metal 4 (D3DMetal 4.0)
- **Sync:** MSync (for low-latency sync)

---

## Detailed Build Instructions

### Prerequisites

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| macOS | 14.5+ | 27.0+ |
| CrossOver | 26.3.0 | 27.0+ |
| Apple Silicon | M1/M2/M3 | M3+ |
| Disk Space | 10 GB free | 20 GB free |
| Internet | 50 Mbps | 100 Mbps+ |

### Step-by-Step Build

1. **Install CrossOver**  
   Download and install CrossOver 26.3.0 from [CodeWeavers](https://www.codeweavers.com/crossover).

2. **Obtain the Patched Wine**  
   Extract the `patched_wine` binary from the repository (see [scripts/swap-into-crossover.sh](https://github.com/Endfield_FineWine/docs/scripts/swap-into-crossover.sh)).

3. **Replace the Wine Binary**  
   ```bash

# Backup original

   cp "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine" original_wine
   
# Copy patched version

   cp patched_wine "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine"
   
# Verify the patch is present

   grep -r "KiUserApcDispatcher" /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine
```bash

4. **Restart the Launcher**  
   ```bash
   rm -rf "~/Apps/CrossOver.app"  # Clean previous instance
   open /Applications/CrossOver.app
```bash

5. **Launch Endfield**  
   Double-click `Endfield.exe` or use the Gryphlink launcher.

---

## Troubleshooting

### Issue: Game still crashes at `0x6CD268`

**Diagnosis:** The crash loop persists despite the patch.

**Possible Causes:**
- The patch was applied to the wrong Wine binary (e.g., the 64-bit `wine` instead of `win32on64`)
- The game is loading a different `EndfieldBase.dll` (e.g., from a cached installation)
- The patch condition is too broad/narrow

**Solutions:**
1. Verify the patched binary is actually `win32on64`:
   ```bash
   ls -la "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine32on64/"
```bash
2. Check for multiple Wine instances:
   ```bash
   wine -v  # List all wine instances
   winecfg --list-all-packages
```bash
3. Reinstall the patched Wine and restart the CrossOver app.

### Issue: Launch succeeds but game freezes after login

**Diagnosis:** The game launches but hangs during login screens.

**Possible Causes:**
- ACE anti-cheat initialization failure
- Missing GPTK/D3DMetal integration
- Resource exhaustion (RAM pressure)

**Solutions:**
- Verify ACE is properly initialized by checking the log for `ACE-BASE.sys` startup messages
- Ensure the GPTK/D3DMetal payload is correctly linked:
  ```bash
  ls -la "/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine/lib64/apple_gpt/"
```bash
- Reduce in-game settings (lower texture quality, disable shadows) to reduce memory pressure.

### Issue: High memory usage (OOM) on M1/M2

**Diagnosis:** The game consumes excessive RAM, causing the system to swap aggressively.

**Solutions:**
- Lower the resolution (e.g., 1440p → 1080p)
- Enable DLSS/DLAA (if available)
- Close background applications (especially macOS background services)

---

## Known Issues & Limitations

| Issue | Status | Workaround |
|-------|--------|------------|
| **macOS-specific crash loop** | Solved with kernel32 dispatcher spoof | — |
| **ACE anti-cheat detection** | Partial mitigation via DX11/DX12 path | Consider DX11 path only; DX12/Vulkan may still fail |
| **Native arm64 support** | Planned for CrossOver 27 | Future-proof the build for native arm64 |
| **GPTK4 integration** | Optional (D3DMetal 4) | Can be enabled via `winecfg` |
| **Performance on 16GB Mac** | Moderate (CPU-bound) | Recommend 24GB+ RAM for smooth operation |

---

## Verification Checklist

After completing the build, verify the following:

- [ ] CrossOver version is 26.3.0+
- [ ] `win32on64` module exists in the Wine bundle
- [ ] `kernel32.dll` contains the `KiUser*Dispatcher` spoof
- [ ] `EndfieldBase.dll` loads at `0x6FFFE...` (expected base address)
- [ ] Log shows no `EXCEPTION_ACCESS_VIOLATION` at `0x6CD268`
- [ ] Game launches and reaches the login screen
- [ ] Game runs without crashes during gameplay

---

## References

- [Endfield_FineWine README](README.md) – Main project documentation
- [docs/10-milestone-1-results.md](10-milestone-1-results.md) – Milestone 1 results
- [docs/12-stage
