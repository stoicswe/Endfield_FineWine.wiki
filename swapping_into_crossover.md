# Swapping into CrossOver

Engineering Reference > Endfield_FineWine

This document explains the process of deploying the custom-built Wine modules into a CrossOver application bundle to create `CrossOver_Endfield_Patch.app`. This step is essential for applying the Rosetta 2 bug fixes and dw-proton anti-cheat patches that enable Arknights: Endfield to run on Apple Silicon macOS.

## Overview

The Endfield_FineWine project builds a minimal, patched Wine from source that contains:
- Two Rosetta 2 signal handling fixes (`signal_x86_64.c`)
- The dw-proton int3 dispatcher spoof (`kernel32/module.c`)
- The dw-proton `NtDelayExecution` QPC implementation (`ntdll/unix/sync.c`)
- 17 ntoskrnl.exe backports for ACE anti-cheat compatibility

Instead of replacing the entire CrossOver application (which would require rebuilding proprietary components), we surgically swap only these three critical modules into a copy of the stock CrossOver application:
1. `x86_64-unix/ntdll.so` - Contains Rosetta fixes and QPC timing
2. `x86_64-windows/kernel32.dll` - Contains int3 dispatcher spoof
3. `x86_64-windows/ntoskrnl.exe` - Contains ACE kernel function backports

This approach preserves CrossOver's graphics stack (D3DMetal/DXMT