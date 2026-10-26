# Rosetta Signal Fixes

> **Audience:** Developers, reverse-engineers, and advanced users interested in the low-level technical details of the Endfield_FineWine compatibility layer.
> **Applies to:** Arknights: Endfield running on Apple Silicon via patched CrossOver Wine.

---

## Overview

The **Rosetta Signal Fixes** are a pair of critical bug fixes in Wine's signal-handling subsystem (`signal_x86_64.c`) that make **Arknights: Endfield** run on Apple Silicon Macs through a custom-patched CrossOver Wine build.

These fixes were the **first of two novel discoveries** that enabled the game to launch on macOS — clearing the path past the VMProtect/TenProtect protector armor and allowing the **ACE anti-cheat** to initialize successfully. Without them, the game would enter an infinite exception loop and crash before the anti-cheat even loaded.

The fixes address two distinct bugs in how Apple's **Rosetta 2** translation environment raises and delivers CPU exceptions for x86_64 instructions running on ARM64