# Swapping into CrossOver

Engineering Reference > Swapping into CrossOver

This document details the process of integrating a custom-built Wine into CrossOver for the Endfield_FineWine project. It covers the technical aspects of module replacement, code-signing requirements, and verification procedures necessary to run Arknights: Endfield on Apple Silicon macOS.

## Overview

Swapping custom Wine modules into CrossOver is a critical step in the Endfield_FineWine workflow. This process involves:

1. Building a patched Wine from source
2. Replacing specific Wine modules in a CrossOver application bundle
3. Properly code-signing the modified bundle to satisfy macOS security requirements
4. Verifying the integrity of the modified application

The Endfield_FineWine project requires swapping only three core Wine modules:
- `ntdll.so` (contains Rosetta 2 signal fixes and QPC timing)
- `kernel32.dll` (contains the KiUser*Dispatcher int3 spoof)
- `ntoskrnl.exe` (contains 17 ntoskrnl.exe em-backports)

All other components (graphics, audio, window management, etc.) are provided by the stock CrossOver installation.

## Prerequisites

Before attempting to swap Wine into CrossOver, ensure you have:

- Built the patched Wine using `./scripts/build-wine.sh all`
- A licensed copy of CrossOver 26.3 installed at `/Applications/CrossOver.app`
- Apple Silicon Mac (M-series) running macOS 15.0 or newer
- Rosetta 2 installed (`softwareupdate --install-rosetta --agree-to-license`)
- Xcode Command Line Tools installed

## The Swapping Process

### Automated Method (Recommended)

The simplest approach is to use the provided script:

```bash
./scripts/swap-into-crossover.sh
```bash

This script performs the following steps:
1. Creates a staging copy of `/Applications/CrossOver.app`
2. Swaps the three required Wine modules from your build
3. Adds the necessary rpath to `ntdll.so` for D3DMetal compatibility
4. Applies ad-hoc code-signing to preserve bundle integrity
5. Verifies the signed bundle before placement
6. Moves the final application to `/Applications/CrossOver_Endfield_Patch.app`

### Manual Method

For auditing or educational purposes, you can perform the swap manually:

#### Step 1: Prepare the CrossOver Copy

```bash

# Create a working copy of CrossOver (preserves the original)

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# Set up paths for convenience

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"  # Path to your Wine build
```bash

#### Step 2: Swap the Wine Modules

```bash

# Backup original modules and replace with patched versions

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules from your build

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/
