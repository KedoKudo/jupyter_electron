# Quick Start Guide: Building Jupyter IDE from VSCode

This guide provides the essential steps to build a standalone Jupyter IDE from VSCode source.

## Prerequisites

```bash
# Ubuntu/Debian
sudo apt-get install -y nodejs npm git python3 python3-pip \
    build-essential libx11-dev libxkbfile-dev libsecret-1-dev pkg-config

# Install build tools globally
npm install -g gulp yarn node-gyp
```

## Quick Build Process

### 1. Clone VSCode
```bash
git clone --depth 1 --branch 1.96.0 https://github.com/microsoft/vscode.git
cd vscode
```

### 2. Install Dependencies
```bash
yarn install --frozen-lockfile
```

### 3. Customize Product Configuration

Create `product.json` with your customizations:

```json
{
  "nameShort": "Jupyter IDE",
  "nameLong": "Jupyter IDE",
  "applicationName": "jupyter-ide",
  "extensionsGallery": {
    "serviceUrl": "https://open-vsx.org/vscode/gallery",
    "itemUrl": "https://open-vsx.org/vscode/item"
  },
  "extensionRecommendations": [
    "ms-toolsai.jupyter",
    "ms-python.python"
  ],
  "enableTelemetry": false
}
```

### 4. Build for Your Platform

```bash
# Linux
yarn run gulp vscode-linux-x64

# macOS (Apple Silicon)
yarn run gulp vscode-darwin-arm64

# Windows
yarn run gulp vscode-win32-x64
```

### 5. Package Extensions

Download Jupyter extensions from Open VSX:

```bash
# Create extensions directory
mkdir -p resources/app/extensions

# Download extensions (manual or script)
# Place .vsix files in resources/app/extensions/
```

### 6. Test Your Build

```bash
# Find your built application
cd ../VSCode-linux-x64  # or appropriate platform

# Run it
./bin/code-oss
```

## Extension Installation After First Launch

On first launch, install Jupyter extensions:

1. Press `Ctrl+Shift+X` to open Extensions
2. Search for "Jupyter"
3. Install:
   - Jupyter
   - Jupyter Keymap
   - Jupyter Notebook Renderers
   - Python (ms-python.python)

## Automated Build Script

Save as `build.sh`:

```bash
#!/bin/bash
set -e

VSCODE_VERSION="1.96.0"

# Clone
git clone --depth 1 --branch "$VSCODE_VERSION" \
    https://github.com/microsoft/vscode.git vscode
cd vscode

# Customize
cp ../product.json ./product.json

# Build
yarn install --frozen-lockfile
yarn run gulp vscode-linux-x64

echo "Build complete! Output: ../VSCode-linux-x64"
```

Run with:
```bash
chmod +x build.sh
./build.sh
```

## Key Configuration Files

### product.json
Controls branding, extensions, marketplace, telemetry

### package.json
Dependencies and build scripts

### extensions/
Built-in extensions directory

## Common Issues

### Build Fails with Memory Error
```bash
# Increase Node memory
export NODE_OPTIONS="--max-old-space-size=8192"
yarn run gulp vscode-linux-x64
```

### Native Module Build Fails
```bash
# Rebuild native modules
npm rebuild
```

### Extension Marketplace Access
- Use Open VSX instead of Microsoft Marketplace
- Configure in product.json extensionsGallery section

## Resources

- Full Research: See `VSCODE_STANDALONE_RESEARCH.md`
- VSCode Wiki: https://github.com/microsoft/vscode/wiki
- VSCodium Reference: https://github.com/VSCodium/vscodium

## Estimated Times

- First build: 30-45 minutes
- Subsequent builds: 5-10 minutes
- Extension setup: 5-10 minutes

## Next Steps

1. ✅ Complete proof of concept build
2. ✅ Test Jupyter functionality
3. ✅ Customize branding and welcome page
4. ✅ Set up automated builds
5. ✅ Create distribution packages
6. ✅ Set up update mechanism
