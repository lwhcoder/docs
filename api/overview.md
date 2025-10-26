---
title: API Overview
description: Complete API reference and documentation
order: 1
---

# API Overview

Welcome to the API documentation. This guide covers all available endpoints and their usage.

## Base URL

```
https://api.example.com/v1
```

## Authentication

All API requests require authentication using an API key:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://api.example.com/v1/endpoint
```

### Getting an API Key

1. Sign up for an account
2. Go to Settings → API Keys
3. Click "Generate New Key"
4. Copy and store your key securely

## Rate Limiting

API requests are rate limited:

- **Free tier:** 100 requests/hour
- **Pro tier:** 1,000 requests/hour
- **Enterprise:** Custom limits

Rate limit headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1635724800
```

## Response Format

All responses are in JSON format:

### Success Response

```json
{
  "success": true,
  "data": {
    "id": "123",
    "name": "Example"
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Resource not found"
  }
}
```

## Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

## Pagination

List endpoints support pagination:

```bash
GET /api/v1/users?page=2&limit=20
```

Response includes pagination metadata:

```json
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

## Filtering & Sorting

### Filtering

```bash
GET /api/v1/users?status=active&role=admin
```

### Sorting

```bash
GET /api/v1/users?sort=created_at&order=desc
```

## Common Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | integer | Page number (default: 1) |
| `limit` | integer | Items per page (default: 20, max: 100) |
| `sort` | string | Field to sort by |
| `order` | string | Sort order: `asc` or `desc` |
| `fields` | string | Comma-separated fields to include |

## API Endpoints

### Users

- `GET /users` - List all users
- `GET /users/:id` - Get a specific user
- `POST /users` - Create a new user
- `PUT /users/:id` - Update a user
- `DELETE /users/:id` - Delete a user

### Resources

- `GET /resources` - List all resources
- `GET /resources/:id` - Get a specific resource
- `POST /resources` - Create a new resource
- `PUT /resources/:id` - Update a resource
- `DELETE /resources/:id` - Delete a resource

## Example Requests

### JavaScript/Fetch

```javascript
const response = await fetch('https://api.example.com/v1/users', {
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
  }
});

const data = await response.json();
```

### Node.js/Axios

```javascript
const axios = require('axios');

const response = await axios.get('https://api.example.com/v1/users', {
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY'
  }
});

console.log(response.data);
```

### cURL

```bash
curl -X GET \
  https://api.example.com/v1/users \
  -H 'Authorization: Bearer YOUR_API_KEY'
```

### Python

```python
import requests

headers = {
    'Authorization': 'Bearer YOUR_API_KEY'
}

response = requests.get('https://api.example.com/v1/users', headers=headers)
data = response.json()
```

## Webhooks

Subscribe to events via webhooks:

```json
{
  "url": "https://your-site.com/webhook",
  "events": ["user.created", "user.updated"],
  "secret": "your_webhook_secret"
}
```

Webhook payload:

```json
{
  "event": "user.created",
  "timestamp": "2025-10-25T12:00:00Z",
  "data": {
    "id": "123",
    "name": "John Doe"
  }
}
```

## SDKs & Libraries

Official SDKs available for:

- JavaScript/TypeScript
- Python
- Go
- Ruby
- PHP

```bash
npm install @your-org/api-client
```

## Best Practices

1. **Cache responses** when possible
2. **Handle rate limits** gracefully
3. **Use pagination** for large datasets
4. **Validate input** before sending requests
5. **Store API keys** securely
6. **Use HTTPS** for all requests

## Next Steps

- [Users API Reference](users.md)
- [Resources API Reference](resources.md)
- [Authentication Guide](../guides/authentication.md)
