---
title: Installation Guide
description: Detailed installation instructions for all platforms
order: 1
---

# Installation Guide

This guide covers installation on all major platforms.

## System Requirements

- **Operating System:** Windows 10+, macOS 10.15+, or Linux
- **Node.js:** Version 18.0.0 or higher
- **Memory:** 4GB RAM minimum (8GB recommended)
- **Disk Space:** 500MB free space

## Installation Methods

### Method 1: Using npm

```bash
npm install -g your-package
```

### Method 2: Using Yarn

```bash
yarn global add your-package
```

### Method 3: Using Bun

```bash
bun add -g your-package
```

### Method 4: Manual Installation

1. Download the latest release from [GitHub Releases](#)
2. Extract the archive
3. Run the installer:

```bash
cd your-package
./install.sh  # Linux/Mac
install.bat   # Windows
```

## Platform-Specific Instructions

### Windows

1. Open PowerShell as Administrator
2. Run the installation command:

```powershell
npm install -g your-package
```

3. Verify installation:

```powershell
your-package --version
```

### macOS

1. Open Terminal
2. Install using Homebrew (recommended):

```bash
brew install your-package
```

Or use npm:

```bash
npm install -g your-package
```

### Linux

#### Ubuntu/Debian

```bash
# Add repository
curl -fsSL https://example.com/install.sh | sudo bash

# Install package
sudo apt-get update
sudo apt-get install your-package
```

#### Fedora/RHEL

```bash
sudo dnf install your-package
```

#### Arch Linux

```bash
yay -S your-package
```

## Docker Installation

Run the application in Docker:

```bash
docker pull your-org/your-package:latest
docker run -p 3000:3000 your-org/your-package
```

Using Docker Compose:

```yaml
version: '3.8'
services:
  app:
    image: your-org/your-package:latest
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
```

## Verification

After installation, verify everything works:

```bash
# Check version
your-package --version

# Run health check
your-package doctor

# Start the application
your-package start
```

## Updating

To update to the latest version:

```bash
npm update -g your-package
```

## Uninstallation

To remove the package:

```bash
npm uninstall -g your-package
```

## Next Steps

- [Configure your installation](configuration.md)
- [Learn core concepts](core-concepts.md)
- [Run your first project](../getting-started.md)
