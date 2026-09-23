# The Working Solution

This document explains how Arknights: Endfield successfully runs on Apple Silicon macOS through a custom-patched CrossOver Wine build. The solution overcame significant technical hurdles including VMProtect/TenProtect protection, ACE anti-cheat, and graphics compatibility issues to achieve a playable experience.

> **Status**: ✅ Working - Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.2.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited)

## Overview

The working solution consists of two key discoveries that addressed Rosetta 2-specific issues preventing the game from launching:

1. **NOP Instruction Handling Fix**: Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions used by VMProtect/TenProtect
2. **Privileged Instruction Classification Fix**: Rosetta 2 misreports privileged instructions as illegal instructions instead of privilege violations

These fixes, combined with dw-proton's ACE compatibility patches, enable the game to:
- Bypass VMProtect/TenProtect protection
- Pass ACE anti-cheat checks