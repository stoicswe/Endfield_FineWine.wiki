# Spoofing and Detection Engineering Reference

## Overview

This document provides comprehensive technical details about the anti-cheat (ACE) detection mechanisms and spoofing techniques required to run Arknights: Endfield on Apple Silicon macOS through CrossOver Wine. This covers the core engineering challenges, implemented solutions, and verification processes.

## Table of Contents

1. [Technical Architecture Overview](#technical-architecture-overview)
2. [Detection Mechanisms](#detection-mechanisms)
3. [Spoofing Implementation](#spoofing-implementation)
4. [Patch Details](#patch-details)
5. [Verification and Testing](#verification-and-testing)
6. [Related Documentation](#related-documentation)
7. [Troubleshooting](#troubleshooting)

---

## Technical Architecture Overview

### Core Challenge

Arknights: Endfield employs a sophisticated anti-cheat system (ACE - Anti-Cheat Expert) that performs multiple verification checks to ensure the game is running in a legitimate Windows environment. On macOS through CrossOver Wine, several detection mechanisms trigger that prevent the game from launching.

### System Components

The spoofing solution addresses three primary detection vectors:

1. **Process Environment Detection** - Verifies Windows-specific APIs and system calls
2. **Module Signature Verification** - Checks for expected Windows DLLs and modules
3. **Timing and Performance Analysis** - Validates system timing characteristics

### Architecture Diagram

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Arknights: Endfield                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐ │
│  │   Endfield.exe  │    │  ACE-Base64.dll  │    │  ACE-Service64  │ │
│  └─────────────────┘    └─────────────────┘    │   (Windows)     │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │                 │ │
│                                             │
