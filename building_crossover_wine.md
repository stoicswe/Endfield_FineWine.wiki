# Building CrossOver Wine from Source

> **Engineering Reference** — This document details the process of building CrossOver's Wine from source on Apple Silicon for use with Endfield_FineWine. It covers dependencies, build configuration, patching, and deployment procedures specific to enabling Arknights: Endfield to run on macOS through a custom-patched Wine environment.

## Overview

Building CrossOver's Wine from source is a critical step in the Endfield_FineWine workflow. This process creates a minimally patched Wine build that includes:
- Rosetta 2 signal handling fixes for VMProtect/TenProtect compatibility
- dw-proton