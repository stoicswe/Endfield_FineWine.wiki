# Building CrossOver Wine

## Overview

Building CrossOver Wine from source is a critical step in the Endfield_FineWine project. This process allows you to create a custom Wine build that includes the necessary patches to run Arknights: Endfield on Apple Silicon macOS systems. The build process is complex and requires careful attention to detail, but it provides the foundation for the entire compatibility solution.

## Requirements

### Hardware

- **Apple Silicon (M-series) Mac** - Intel Macs are not supported
- **Minimum RAM**: 16 GB (recommended 24 GB+ for optimal performance)
- **Storage**: ~5 GB for the build tree

### Software

- **macOS**: 15 (Sequoia) or newer (tested on 27.0 and 26.5)
- **Rosetta 2**: Required for x86_64 Wine builds
- **CrossOver**: Version 26.3 (licensed from CodeWeavers)
- **Xcode Command Line Tools**: `xcode-select --install`
- **Homebrew**: For dependency management

## Dependencies

### Essential Homebrew Packages

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# Additional dependencies

brew install gphoto2 gst-plugins-base krb5 sane-backends
```text

### Critical Notes

- **Bison version**: Must be ≥3.0 (Homebrew version, not system version)
- **cx-llvm**: Required for `win32on64` compilation (see risk #3 in [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md))
- **macOS deployment target**: Set to 10.14 to avoid linker errors

## Build Process

### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### Step 2: Build Dependencies

```bash
./scripts/build-wine.sh deps
```bash

### Step 3: Fetch CrossOver Wine Source

```bash
./scripts/build-wine.sh fetch
```bash

### Step 4: Apply Patches

```bash
./scripts/build-wine.sh apply
```bash

### Step 5: Configure Build

```bash
./scripts/build-wine.sh configure
```bash

### Step 6: Build Wine

```bash
./scripts/build-wine.sh build
```bash

### Complete Build Script

For a one-shot build (20-60 minutes):
```bash
./scripts/build-wine.sh all
```bash

### Step-by-Step Alternative

If you prefer more control:
```bash

# Set up environment

export PATH="/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/Apple/usr/bin"
export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
export BUILDROOT="$PWD/build"
export INSTALLROOT="$PWD/install"

# Build 64-bit Wine

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2" \
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format" \
LDFLAGS="-Wl,-headerpad_max_install_names" \
./configure --enable-win64 --with-vulkan --disable-tests \
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss \
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm \
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# Build 32-bit on 64-bit Wine

mkdir -p "$BUILDROOT/wine32on64" && cd "$BUILDROOT/wine32on64"
CC=clang CXX=clang++ ./configure --enable-win32on64 --with-wine64="$BUILDROOT/wine64" \
  --without-cms --without-openal --without-gstreamer --without-gphoto --without-krb5 \
  --without-sane --without-vulkan --disable-vulkan_1 --disable-winedbg \
  --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

## Configuration Options

### Key Build Flags

- `--enable-win64`: Build 64-bit Wine (required for Endfield)
- `--with-vulkan`: Enable Vulkan support
- `--enable-win32on64`: Build 32-bit Windows code inside 64-bit Wine
- `--disable-tests`: Skip test builds to save time

### Environment Variables

- `CC`/`CXX`: Compiler selection
- `CFLAGS`/`LDFLAGS`: Optimization and warning flags
- `MACOSX_DEPLOYMENT_TARGET`: Minimum macOS version
- `BUILDROOT`/`INSTALLROOT`: Build output directories

## Troubleshooting

### Common Issues

#### Bison Version Error

**Problem**: "Your bison version is too old"
**Solution**: Ensure Homebrew bison is first in PATH:
```bash
which bison  # Should show /usr/local/bin/bison, not /usr/bin/bison
```bash

#### Missing Dependencies

**Problem**: "command not found" for required tools
**Solution**: Re-run dependency installation:
```bash
brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig
```bash

#### Build Time Issues

**Problem**: Build taking longer than expected
**Solution**:
- Use `-j$(sysctl -n hw.ncpu)` for parallel builds
- Ensure sufficient free disk space
- Monitor system temperature (Apple Silicon may throttle)

#### Rosetta 2 Compatibility

**Problem**: Build fails under native arm64
**Solution**: Always build x86_64 Wine under Rosetta:
```bash
arch -x86_64 ./scripts/build-wine.sh all
```bash

### Debug Logging

Enable verbose logging during build:
```bash
./scripts/build-wine.sh build --verbose
```bash

## Best Practices

### Pre-Build Checklist

1. **Verify CrossOver version**: Ensure you're building for the same version as your installed CrossOver (26.3)
2. **Check disk space**: Ensure ~5 GB free space
3. **Install Rosetta 2**: Required for x86_64 Wine builds
4. **Update Homebrew**: Ensure latest package versions

### During Build

1. **Monitor system resources**: Watch CPU and memory usage
2. **Use parallel builds**: Leverage multiple cores with `-j` flag
3. **Save progress**: The build can take 20-60 minutes
4. **Document build parameters**: Record exact flags used

### Post-Build Verification

1. **Verify binaries**: Check that `wine64` and `wine32on64` are created
2. **Test minimal app**: Launch a simple application to verify the build
3. **Check for errors**: Review build logs for any warnings or errors

### Maintenance

1. **Version control**: Keep build scripts and patches in version control
2. **Backup builds**: Store successful builds for future reference
3. **Update dependencies**: Regularly update Homebrew packages

## Advanced Topics

### Building for Different macOS Versions

To target specific macOS versions:
```bash
export MACOSX_DEPLOYMENT_TARGET=10.15  # For macOS Catalina+
export CFLAGS="-mmacosx-version-min=10.15"
```bash

### Custom Build Directories

```bash
export BUILDROOT="$HOME/Builds/wine"
export INSTALLROOT="$HOME/Builds/wine-install"
```bash

### Parallel Build Optimization

```bash

# Determine optimal job count

NPROC=$(sysctl -n hw.ncpu)
./scripts/build-wine.sh build -j$NPROC
```bash

## References

- [04-building-crossover-wine.md](04-building-crossover-wine.md) - Original build documentation
- [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) - Build toolchain risks
- [05-swapping-into-crossover.md](05-swapping-into-crossover.md) - Deploying built Wine into CrossOver
- [13-working-solution.md](13-working-solution.md) - Complete working solution documentation

## Related Documentation

- [Installation Guide](installation.md) - Complete setup instructions
- [Graphics Performance](graphics-performance.md) - Graphics backend configuration
- [Troubleshooting](troubleshooting.md) - Common issues and solutions
- [Technical Architecture](technical.md) - Under-the-hood technical details

---

*This documentation is part of the Endfield_FineWine project. For the most current information, refer to the official repository and documentation.*
