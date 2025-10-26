---
title: Getting Started
description: Learn how to get started with our platform in just a few minutes
order: 2
sidebar_label: Quick Start
---

# Getting Started

Get up and running in less than 5 minutes!

## Prerequisites

Before you begin, ensure you have:

- Node.js 18+ or Bun installed
- Git installed
- A text editor (VS Code recommended)

## Installation

### Step 1: Install the Package

```bash
npm install your-package
# or
bun add your-package
```

### Step 2: Initialize Configuration

```bash
npx your-package init
```

This will create a configuration file in your project root.

### Step 3: Configure Your Project

Edit the generated `config.json`:

```json
{
  "name": "My Project",
  "version": "1.0.0",
  "settings": {
    "enabled": true
  }
}
```

## Your First Project

Let's create a simple "Hello World" example:

```javascript
import { create } from 'your-package';

const app = create({
  name: 'Hello World'
});

app.start();
console.log('App is running!');
```

## Verify Installation

Run the following command to verify everything is working:

```bash
npm run dev
```

You should see output indicating the server is running.

## Next Steps

Now that you're set up, check out:

- [Configuration Guide](guides/configuration.md)
- [Core Concepts](guides/core-concepts.md)
- [API Reference](api/overview.md)

## Troubleshooting

### Common Issues

**Problem:** Installation fails with permissions error
```bash
# Solution: Use sudo (Linux/Mac) or run as administrator (Windows)
sudo npm install -g your-package
```

**Problem:** Command not found
```bash
# Solution: Ensure the package is installed globally
npm install -g your-package
```

## Need Help?

- 📖 Read the [full documentation](README.md)
- 💬 Join our [Discord community](#)
- 🐛 Report bugs on [GitHub Issues](#)
