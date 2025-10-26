---
title: Core Concepts
description: Understand the fundamental concepts and architecture
order: 3
---

# Core Concepts

Learn the fundamental concepts that power the application.

## Architecture Overview

The application follows a modular architecture with clear separation of concerns.

```
┌─────────────────────────────────────┐
│          Application Layer          │
├─────────────────────────────────────┤
│           Service Layer             │
├─────────────────────────────────────┤
│           Data Layer                │
├─────────────────────────────────────┤
│          Database/Storage           │
└─────────────────────────────────────┘
```

## Key Components

### 1. Application Core

The core handles the main business logic:

```javascript
class Application {
  constructor(config) {
    this.config = config;
    this.services = new Map();
  }

  register(name, service) {
    this.services.set(name, service);
  }

  get(name) {
    return this.services.get(name);
  }

  async start() {
    // Initialize all services
    for (const [name, service] of this.services) {
      await service.init();
    }
  }
}
```

### 2. Service Layer

Services encapsulate specific functionality:

```javascript
class UserService {
  constructor(database) {
    this.db = database;
  }

  async getUser(id) {
    return await this.db.query('SELECT * FROM users WHERE id = ?', [id]);
  }

  async createUser(data) {
    return await this.db.insert('users', data);
  }
}
```

### 3. Data Layer

The data layer manages persistence:

```javascript
class Database {
  constructor(config) {
    this.config = config;
    this.connection = null;
  }

  async connect() {
    this.connection = await createConnection(this.config);
  }

  async query(sql, params) {
    return await this.connection.execute(sql, params);
  }
}
```

## Design Patterns

### Dependency Injection

Services receive their dependencies via constructor:

```javascript
const database = new Database(config.database);
const userService = new UserService(database);
const app = new Application(config);

app.register('users', userService);
```

### Event-Driven Architecture

Components communicate through events:

```javascript
class EventEmitter {
  constructor() {
    this.events = new Map();
  }

  on(event, handler) {
    if (!this.events.has(event)) {
      this.events.set(event, []);
    }
    this.events.get(event).push(handler);
  }

  emit(event, data) {
    const handlers = this.events.get(event) || [];
    handlers.forEach(handler => handler(data));
  }
}

// Usage
emitter.on('user:created', (user) => {
  console.log('New user:', user.name);
});

emitter.emit('user:created', { name: 'John' });
```

### Middleware Pattern

Process requests through a chain of handlers:

```javascript
class Middleware {
  constructor() {
    this.stack = [];
  }

  use(fn) {
    this.stack.push(fn);
  }

  async execute(context) {
    let index = 0;
    
    const next = async () => {
      if (index < this.stack.length) {
        const fn = this.stack[index++];
        await fn(context, next);
      }
    };

    await next();
  }
}
```

## Data Flow

### Request Lifecycle

1. **Request Received** → Server receives HTTP request
2. **Middleware** → Request passes through middleware stack
3. **Router** → Request matched to route handler
4. **Controller** → Business logic executed
5. **Service** → Service layer processes the request
6. **Data Layer** → Database operations performed
7. **Response** → Result sent back to client

### Example Flow

```javascript
// 1. Request received
app.get('/users/:id', 
  // 2. Middleware
  authenticate,
  validateParams,
  // 3. Controller
  async (req, res) => {
    // 4. Service layer
    const user = await userService.getUser(req.params.id);
    // 5. Response
    res.json(user);
  }
);
```

## State Management

### In-Memory State

```javascript
class StateManager {
  constructor() {
    this.state = {};
  }

  get(key) {
    return this.state[key];
  }

  set(key, value) {
    this.state[key] = value;
    this.emit('state:changed', { key, value });
  }
}
```

### Persistent State

```javascript
class PersistentState {
  constructor(storage) {
    this.storage = storage;
  }

  async get(key) {
    return await this.storage.read(key);
  }

  async set(key, value) {
    await this.storage.write(key, value);
  }
}
```

## Error Handling

### Error Types

```javascript
class AppError extends Error {
  constructor(message, code, statusCode = 500) {
    super(message);
    this.code = code;
    this.statusCode = statusCode;
  }
}

class ValidationError extends AppError {
  constructor(message) {
    super(message, 'VALIDATION_ERROR', 400);
  }
}

class NotFoundError extends AppError {
  constructor(message) {
    super(message, 'NOT_FOUND', 404);
  }
}
```

### Global Error Handler

```javascript
app.use(async (ctx, next) => {
  try {
    await next();
  } catch (error) {
    if (error instanceof AppError) {
      ctx.status = error.statusCode;
      ctx.body = {
        error: error.message,
        code: error.code
      };
    } else {
      ctx.status = 500;
      ctx.body = { error: 'Internal server error' };
    }
  }
});
```

## Best Practices

1. **Keep Components Focused** - Each component should have a single responsibility
2. **Use Interfaces** - Define clear interfaces between layers
3. **Handle Errors Gracefully** - Never let errors crash the application
4. **Log Everything** - Comprehensive logging helps debugging
5. **Write Tests** - Test each component in isolation

## Next Steps

- [API Reference](../api/overview.md)
- [Advanced Features](advanced-features.md)
- [Performance Optimization](performance.md)
