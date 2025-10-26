---
title: Configuration Guide
description: Learn how to configure your application for optimal performance
order: 2
---

# Configuration Guide

Complete guide to configuring your application.

## Configuration File

The main configuration file is `config.json` in your project root.

### Basic Configuration

```json
{
  "name": "My Application",
  "version": "1.0.0",
  "port": 3000,
  "environment": "development"
}
```

### Advanced Configuration

```json
{
  "name": "My Application",
  "version": "1.0.0",
  "server": {
    "port": 3000,
    "host": "localhost",
    "cors": {
      "enabled": true,
      "origins": ["http://localhost:3000"]
    }
  },
  "database": {
    "type": "postgres",
    "host": "localhost",
    "port": 5432,
    "name": "myapp"
  },
  "logging": {
    "level": "info",
    "format": "json"
  }
}
```

## Environment Variables

Use environment variables for sensitive data:

```bash
# .env file
DATABASE_URL=postgresql://user:pass@localhost:5432/db
API_KEY=your-secret-key
NODE_ENV=production
```

Load in your application:

```javascript
import { config } from 'dotenv';
config();

const dbUrl = process.env.DATABASE_URL;
```

## Configuration Options

### Server Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `port` | number | 3000 | Server port |
| `host` | string | "localhost" | Server host |
| `cors.enabled` | boolean | false | Enable CORS |
| `cors.origins` | string[] | [] | Allowed origins |

### Database Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `type` | string | "postgres" | Database type |
| `host` | string | "localhost" | Database host |
| `port` | number | 5432 | Database port |
| `name` | string | "app" | Database name |

### Logging Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `level` | string | "info" | Log level |
| `format` | string | "text" | Log format |

## Configuration Best Practices

### 1. Use Environment-Specific Configs

```javascript
// config/development.json
{
  "debug": true,
  "logging": "verbose"
}

// config/production.json
{
  "debug": false,
  "logging": "error"
}
```

### 2. Never Commit Secrets

Use `.gitignore`:

```gitignore
.env
.env.local
config/secrets.json
```

### 3. Validate Configuration

```javascript
import { z } from 'zod';

const configSchema = z.object({
  port: z.number().min(1000).max(65535),
  host: z.string(),
  database: z.object({
    url: z.string().url()
  })
});

const config = configSchema.parse(loadConfig());
```

## Dynamic Configuration

Load configuration at runtime:

```javascript
import { readFileSync } from 'fs';

function loadConfig(env = 'development') {
  const configPath = `./config/${env}.json`;
  const config = JSON.parse(readFileSync(configPath, 'utf-8'));
  return config;
}

const config = loadConfig(process.env.NODE_ENV);
```

## Configuration Examples

### Development

```json
{
  "environment": "development",
  "debug": true,
  "hot_reload": true,
  "cache": false
}
```

### Production

```json
{
  "environment": "production",
  "debug": false,
  "hot_reload": false,
  "cache": true,
  "minify": true
}
```

## Next Steps

- [Learn about core concepts](core-concepts.md)
- [Deploy to production](deployment.md)
- [API Reference](../api/overview.md)
