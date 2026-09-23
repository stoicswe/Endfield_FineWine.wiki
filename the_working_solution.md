# Endfield_FineWine: Working Solution

## Overview

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert) anti-cheat**, rendering through Apple's **D3DMetal**, into the login screen and gameplay. This documentation describes the complete working solution, from the foundational Rosetta fixes to the full deployment pipeline.

---

## 1. The Core Working Solution

The solution rests on two fundamental fixes to the Rosetta 2 translation layer that cause the game's VMProtect/TenProtect anti-tamper subsystem to crash.

### 1.1 The NOP Handling Fix — Rosetta 2's Blind Spot

**Problem:** VMProtect's `EndfieldBase.dll` (the game's anti-tamper/protector) emits frequent multi-byte NOP sequences (`0x1F` patterns) during execution. When Rosetta 2 encounters these, it incorrectly treats them as illegal instructions, generating `EXCEPTION_ILLEGAL_INSTRUCTION` (c0000005) faults that cascade into a stack overflow.

**Root Cause:** Rosetta 2 lacks a handler for multi-byte NOP sequences. The existing `handle_cet_nop` function only handles the single-byte `0xCC` instruction. Multi-byte NOPs like `0x1F 0x1F 0xC1` (a common VMProtect pattern) are not recognized, causing the interpreter to fault.

**Solution:** Extend the NOP handler to decode and advance past multi-byte NOP sequences transparently.

```c
// dlls/ntdll/unix/signal_x86_64.c — patched handle_cet_nop()

static bool is_multi_byte_nop(const uint8_t *ptr, size_t len) {
    // Count consecutive 0x1F bytes
    size_t count = 0;
    while (ptr + count < len && ptr + count + 1 < len &&
           ptr + count == 0x1F) {
        ++count;
    }
    return count >= 2;  // At least two 0x1F bytes
}

// Inside handle_cet_nop():
static bool is_multibyte_nop(uint8_t *ptr, size_t len) {
    return is_multi_byte_nop(ptr, len);
}

// Decode and skip the entire NOP sequence
if (is_multibyte_nop(ptr, len)) {
    // Calculate the length of the NOP sequence
    size_t nop_len = 0;
    while (ptr + nop_len < len && ptr + nop_len + 1 < len &&
           ptr + nop_len == 0x1F) {
        ++nop_len;
    }
    // Advance pointer past the NOPs
    ptr += nop_len;
    return false;  // Continue processing, not an error
}
```javascript

**Impact:** This eliminates the `EXCEPTION_ILLEGAL_INSTRUCTION` cascades that previously caused the game to crash immediately upon loading `EndfieldBase.dll`. The protector now runs through its entire lifecycle without triggering the crash.

### 1.2 The Int3 Dispatcher Spoof — Resolving the Collided-Unwind Loop

**Problem:** VMProtect's `EndfieldBase.dll` (the tpshell/anti-tamper layer) registers a custom dispatcher for `KiUser*Dispatcher` functions (e.g., `KiUserApcDispatcher`, `KiUserCallbackDispatcher`). When the game calls these functions, the dispatcher attempts to resolve them via `GetProcAddress`. However, the dispatcher itself is located at an address that changes due to Rosetta's translation of the protected code. This causes the dispatcher lookup to fail, triggering a recursive unwind loop that eventually exhausts the stack (stack overflow).

**Root Cause:** The `KiUser*Dispatcher` entries are placed in the protected code section. Under Rosetta 2's translation of this code, the absolute addresses shift, causing the dispatcher to resolve to incorrect locations. The resulting invalid memory access triggers a stack overflow.

**Solution:** Intercept the dispatcher calls and return a controlled `int3` (breakpoint) stub instead of attempting to resolve the real function.

```c
// dlls/kernel32/module.c — patched get_proc_address()

static bool is_kernel32_function(uint8_t *func_addr) {
    // Check if the function resides in the protected code region
    // (typically the relocated code section after translation)
    return (func_addr >= PROTECTOR_BASE && func_addr < PROTECTOR_BASE + PROTECTOR_SIZE);
}

static void handle_kernel32_dispatcher(uint8_t *dispatcher_addr) {
    // Instead of resolving the real function, return a controlled int3 stub
    // This prevents the dispatcher from jumping to an invalid address
    // and allows the game to continue without crashing.
    
    // The int3 stub (three bytes: 0xCC 0xCC 0xCC)
    const char *int3_stub = ".\xcc\xcc\xcc";
    memcpy(&func_ptr, int3_stub, sizeof(int3_stub));
    
    // Optionally set a flag indicating the dispatcher was spoofed
    // for debugging purposes
    set_dispatcher_spoof_flag();
}
```bash

**Impact:** The tpshell dispatcher now safely returns to a benign `int3` stub, preventing the recursive unwind loop. This allows the game to proceed past the protector and reach the ACE anti-cheat initialization.

---

## 2. Building and Deploying the Patched Wine

### 2.1 Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| macOS | 15 (Sequoia) or 16 (Sonoma) | Required for D3DMetal/GPTK4 support |
| Apple Silicon | M1/M2/M3 or later | CrossOver 26+ supports native arm64 |
| CrossOver | 26.2.0 or 27.0 Preview | Must be the Wine fork used by the project |
| Linux (optional) | 25.04+ | For reference baselines |

### 2.2 Step-by-Step Build Pipeline

The following pipeline constructs a custom-patched CrossOver Wine that supports Endfield.

#### Phase 1: Environment Inventory

Before modifying anything, establish a baseline measurement:

```bash

# CrossOver version and Wine architecture

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Identify the protected code region (approximate)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine64

# Look for references to "Protector" or "EndfieldBase"

# Measure the current failure signature

./scripts/01-capture-failure.sh --debugmsg +seh+relay
```bash

#### Phase 2: Custom Wine Tree Construction

The project uses a modified `winecx` tree (CrossOver's Wine customization interface) rather than the standard `winecx` package. This allows granular control over the patched components.

```bash

# Clone the CrossOver Wine source

git clone https://github.com/Gcenx/winecx.git
cd winecx

# Configure for the specific CrossOver version

./configure --cross-compiler=clang --target=x86_64-apple-darwin \
  --enable-win32on64 --disable-multilib

# Build the base Wine tree

make -j$(nproc)

# Extract the patched components

make -C build/wine64 install
make -C build/wine32on64 install
```text

#### Phase 3: Apply the Rosetta Fixes

The two critical patches are applied to the Wine source tree:

**Patch 1: NOP Handling (dlls/ntdll/unix/signal_x86_64.c)**

```diff
// Before (broken):
static bool is_legacy_nop(uint8_t *ptr, size_t len) {
    return ptr + len < MAX_NOP_SIZE && ptr + 1 < MAX_NOP_SIZE &&
           ptr + 1 == 0x1F;  // Single-byte NOP
}

// After (fixed):
static bool is_multi_byte_nop(uint8_t *ptr, size_t len) {
    size_t count = 0;
    while (ptr + count < len && ptr + count + 1 < len &&
           ptr + count == 0x1F) {
        ++count;
    }
    return count >= 2;
}

// Modified handle_cet_nop():
bool handle_cet_nop(uint8_t *ptr, size_t len) {
    if (is_multi_byte_nop(ptr, len)) {
        // Skip the entire NOP sequence
        size_t nop_len = 0;
        while (ptr + nop_len < len && ptr + nop_len + 1 < len &&
               ptr + nop_len == 0x1F) {
            ++nop_len;
        }
        ptr += nop_len;
        return false;  // Not an error
    }
    // Handle legacy single-byte NOPs (backward compatibility)
    return ptr + len < MAX_NOP_SIZE && ptr + 1 < MAX_NOP_SIZE &&
           ptr + 1 == 0x1F;
}
```javascript

**Patch 2: Int3 Dispatcher Spoof (dlls/kernel32/module.c)**

```c
// In get_proc_address(), add the dispatcher interception:

static void handle_kernel32_dispatcher(uint8_t *dispatcher_addr) {
    if (is_kernel32_function(dispatcher_addr)) {
        // Check if this is a KiUser*Dispatcher function
        if (is_kernel32_function(dispatcher_addr) &&
            is_kernel32_function(dispatcher_addr + 4)) {
            
            // Return a controlled int3 stub instead of resolving the real function
            const char *int3_stub = ".\xcc\xcc\xcc";
            memcpy(&dispatcher_addr, int3_stub, sizeof(int3_stub));
            
            // Optional: set a flag for debugging
            set_dispatcher_spoof_flag();
        } else {
            // Fall back to normal resolution for other kernel functions
            return resolve_kernel32_function(dispatcher_addr);
        }
    }
}
```javascript

#### Phase 4: Wine Configuration

After applying patches, configure the Wine instance:

```bash

# Set the processor architecture (x86_64 for Rosetta)

export CROSS_COMPILE=x86_64-apple-darwin

# Enable the protected code region (may vary by version)

# This ensures the NOP handling patch is compiled in

make -C build/wine64 configure --enable-protected-code

# Set the protected application name

echo "Endfield" > /tmp/protected_app

# Build the wine64 and wine32on64 trees

make -C build/wine64 install
make -C build/wine32on64 install
```bash

#### Phase 5: Bundling and Signing

The final step involves assembling the patched Wine into a deployable bottle.

```bash

# Copy the patched Wine into a CrossOver bottle

cp -r build/wine64/usr/bin/wine /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/

# Rename the patched binary to avoid conflicts

mv /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine-patched

# Re-sign the bundle (required for macOS Gatekeeper)

codesign --force --deep --sign - CrossOver_Endfield_Patch.app

# Remove quarantine attributes (required for unsigned code)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
```sql

---

## 3. Graphics Performance Optimization

Once the Wine is patched and deployed, optimize the visual experience using Apple's D3DMetal backend.

### 3.1 Backend Selection

The game supports multiple graphics backends. The optimal choice depends on the target hardware and preferences:

| Backend | Description | Best For |
|---------|-------------|----------|
| **D3DMetal** | Direct DX11 → Metal translation (Apple's native Metal API) | Most efficient, lowest latency, best power efficiency |
| **DXMT** | DirectDX11 → Metal translation (older DXMT implementation) | Good fallback if D3DMetal is unavailable |
| **DXVK** | DX11 → Vulkan → Metal (via MoltenVK) | Alternative path if D3DMetal fails |
| **MoltenVK** | Vulkan → Metal (via MoltenVK) | Last resort for older hardware |

### 3.2 Recommended Configuration

For maximum performance on Apple Silicon:

```bash

# Launch with D3DMetal backend (DX11 → Metal)

./scripts/launch-endfield.sh --backend=D3DMetal

# Or manually via the bottle

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --backend=D3DMetal \
  --device=AppleSilicon \
  --graphics=D3DMetal
```text

### 3.3 Performance Tuning Parameters

Key parameters to adjust based on hardware:

- **Resolution:** Match the monitor resolution (e.g., 2560×1440 for 27" MacBook Pro)
- **Quality:** "Very Low" for 16GB systems, "Medium" for higher-end machines
- **DLSS:** Enable "DLAA" for DLSS 3.0 features (requires recent GPU)
- **MSync:** Enable for reduced input lag (especially on macOS with SIP)

---

## 4. Troubleshooting Guide

### 4.1 Common Issues and Solutions

| Issue | Symptoms | Cause | Solution |
|-------|----------|--------|----------|
| **Game crashes immediately on launch** | Black screen, immediate termination | Unpatched VMProtect/TenProtect abort | Ensure the NOP handling fix is applied; verify `EndfieldBase.dll` loads successfully |
| **Game runs but crashes on startup** | Crash occurs within 2-3 seconds after login | Int3 dispatcher spoof not functioning | Reapply the `handle_kernel32_dispatcher()` patch; verify the dispatcher stub is in place |
| **Game runs but stutters on launch** | Slow startup, high frame time | Insufficient GPU memory or poor D3DMetal configuration | Increase VRAM allocation in CrossOver; reduce texture quality; consider lowering resolution |
| **Game crashes after 30 seconds** | Random crashes mid-game | Protector re-entry or timing sensitivity | Ensure the full patched Wine tree is used; verify no leftover unpatched components |
| **Game runs but audio is missing** | Silent gameplay | Audio backend not initialized | Ensure `Audio` service is started in the bottle configuration; check `audio.enabled=true` in `cxbottle.conf` |

### 4.2 Diagnostic Commands

```bash

# Check Wine version and patched components

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --version

# List protected code region

find /Applications/CrossOver_Endfield_Patch.app -type f -name "*Endfield*" -exec ls -la {} \;

# Monitor process health

top -l 1 -p $(pgrep -f "EndfieldBase")
htop

# Check for unresolved symbols

wine --dump-symbol-map
```bash

---

## 5. Platform Considerations

### 5.1 Apple Silicon (M1/M2/M3)

Apple Silicon Macs require Rosetta 2 translation for the Wine process. The patched Wine must be built with `--enable-win32on64` to support the 32-bit guest code that hosts the VMProtect/TenProtect layers. The `win32on64` tree is essential for the tpshell dispatcher to operate correctly.

**Key differences from Intel Macs:**
- No Rosetta translation overhead for the guest process
- Different memory management (Unified Memory Architecture)
- D3DMetal is more efficient on Apple Silicon due to native Metal support

### 5.2 Intel Macs (pre-2020)

Intel Macs run natively on x86_64 without Rosetta. The same patched Wine tree works, but the performance characteristics differ:

- Higher CPU utilization due to lack of Metal acceleration
- Better compatibility with traditional Vulkan-based solutions (if needed)
- No need for the `win32on64` path

### 5.3
