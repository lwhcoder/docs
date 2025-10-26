---
title: Users API
description: Complete reference for user management endpoints
order: 2
---

# Users API Reference

Manage users through the API.

## Endpoints

### List Users

Get a paginated list of users.

```http
GET /api/v1/users
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| page | integer | No | Page number (default: 1) |
| limit | integer | No | Items per page (default: 20) |
| status | string | No | Filter by status: `active`, `inactive` |
| role | string | No | Filter by role |
| search | string | No | Search by name or email |

**Example Request:**

```bash
curl -X GET "https://api.example.com/v1/users?page=1&limit=10" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Example Response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "usr_123",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "admin",
      "status": "active",
      "created_at": "2025-10-25T12:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "pages": 10
  }
}
```

---

### Get User

Retrieve a specific user by ID.

```http
GET /api/v1/users/:id
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | User ID |

**Example Request:**

```bash
curl -X GET "https://api.example.com/v1/users/usr_123" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Example Response:**

```json
{
  "success": true,
  "data": {
    "id": "usr_123",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "admin",
    "status": "active",
    "created_at": "2025-10-25T12:00:00Z",
    "updated_at": "2025-10-25T14:30:00Z",
    "metadata": {
      "last_login": "2025-10-25T10:00:00Z",
      "login_count": 42
    }
  }
}
```

---

### Create User

Create a new user.

```http
POST /api/v1/users
```

**Request Body:**

```json
{
  "name": "Jane Smith",
  "email": "jane@example.com",
  "password": "secure_password",
  "role": "user"
}
```

**Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | Yes | User's full name |
| email | string | Yes | Valid email address |
| password | string | Yes | Min 8 characters |
| role | string | No | User role (default: `user`) |

**Example Request:**

```bash
curl -X POST "https://api.example.com/v1/users" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Smith",
    "email": "jane@example.com",
    "password": "secure_password"
  }'
```

**Example Response:**

```json
{
  "success": true,
  "data": {
    "id": "usr_124",
    "name": "Jane Smith",
    "email": "jane@example.com",
    "role": "user",
    "status": "active",
    "created_at": "2025-10-25T15:00:00Z"
  }
}
```

---

### Update User

Update an existing user.

```http
PUT /api/v1/users/:id
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | User ID |

**Request Body:**

```json
{
  "name": "Jane Doe",
  "role": "admin",
  "status": "inactive"
}
```

**Example Request:**

```bash
curl -X PUT "https://api.example.com/v1/users/usr_124" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "role": "admin"
  }'
```

**Example Response:**

```json
{
  "success": true,
  "data": {
    "id": "usr_124",
    "name": "Jane Doe",
    "email": "jane@example.com",
    "role": "admin",
    "status": "active",
    "updated_at": "2025-10-25T16:00:00Z"
  }
}
```

---

### Delete User

Delete a user permanently.

```http
DELETE /api/v1/users/:id
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | User ID |

**Example Request:**

```bash
curl -X DELETE "https://api.example.com/v1/users/usr_124" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

**Example Response:**

```json
{
  "success": true,
  "message": "User deleted successfully"
}
```

---

## User Object

### Properties

| Property | Type | Description |
|----------|------|-------------|
| id | string | Unique user identifier |
| name | string | User's full name |
| email | string | User's email address |
| role | string | User role: `user`, `admin`, `moderator` |
| status | string | Account status: `active`, `inactive`, `banned` |
| created_at | string | ISO 8601 timestamp |
| updated_at | string | ISO 8601 timestamp |
| metadata | object | Additional user data |

### Example Object

```json
{
  "id": "usr_123",
  "name": "John Doe",
  "email": "john@example.com",
  "role": "admin",
  "status": "active",
  "created_at": "2025-10-25T12:00:00Z",
  "updated_at": "2025-10-25T14:30:00Z",
  "metadata": {
    "last_login": "2025-10-25T10:00:00Z",
    "login_count": 42,
    "preferences": {
      "theme": "dark",
      "notifications": true
    }
  }
}
```

## Error Responses

### Validation Error

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "email": "Invalid email format",
      "password": "Must be at least 8 characters"
    }
  }
}
```

### Not Found

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "User not found"
  }
}
```

### Duplicate Email

```json
{
  "success": false,
  "error": {
    "code": "DUPLICATE_EMAIL",
    "message": "Email already exists"
  }
}
```

## Code Examples

### JavaScript

```javascript
// Create user
const response = await fetch('https://api.example.com/v1/users', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    name: 'John Doe',
    email: 'john@example.com',
    password: 'secure_password'
  })
});

const user = await response.json();
```

### Python

```python
import requests

headers = {
    'Authorization': 'Bearer YOUR_API_KEY',
    'Content-Type': 'application/json'
}

data = {
    'name': 'John Doe',
    'email': 'john@example.com',
    'password': 'secure_password'
}

response = requests.post(
    'https://api.example.com/v1/users',
    headers=headers,
    json=data
)

user = response.json()
```

## Next Steps

- [API Overview](overview.md)
- [Authentication](../guides/authentication.md)
- [Resources API](resources.md)
