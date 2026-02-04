# API Specification: llm-api-layer

## Base URL
```
http://localhost:3001
```

## Authentication
- Type: Bearer Token (JWT)
- Header: `Authorization: Bearer <token>`
- Additional: `x-tenant-id: <uuid>` for LLM endpoints

---

## Endpoints

### Health & Info

#### GET /
Returns API information and available endpoints.

**Auth Required**: No

**Response 200**:
```json
{
  "name": "LLM API Layer",
  "version": "1.0.0",
  "description": "Multi-tenant API layer with authentication",
  "endpoints": { ... }
}
```

#### GET /health
Returns service health status.

**Auth Required**: No

**Response 200**:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "services": {
    "redis": "connected",
    "server": "running"
  }
}
```

**Response 503**:
```json
{
  "status": "unhealthy",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "error": "Redis connection failed"
}
```

---

### Authentication

#### POST /api/auth/register
Create new tenant with admin user.

**Auth Required**: No

**Request Body**:
```json
{
  "tenantName": "Acme Corp",
  "domain": "acme.com",
  "username": "admin",
  "email": "admin@acme.com",
  "password": "SecurePass123"
}
```

**Validation**:
- `tenantName`: string, 3-100 chars, required
- `domain`: valid domain format, required
- `username`: alphanumeric, 3-30 chars, required
- `email`: valid email, required
- `password`: min 8 chars, required

**Response 201**:
```json
{
  "message": "Tenant and admin user created successfully",
  "tenant": {
    "tenantId": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Acme Corp",
    "domain": "acme.com"
  },
  "user": {
    "userId": "123e4567-e89b-12d3-a456-426614174000",
    "username": "admin",
    "email": "admin@acme.com",
    "role": "admin",
    "status": "active"
  },
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Error Responses**:
- `400`: Validation error
- `409`: Domain already exists

---

#### POST /api/auth/login
Authenticate user and get token.

**Auth Required**: No

**Request Body**:
```json
{
  "email": "admin@acme.com",
  "password": "SecurePass123",
  "domain": "acme.com"
}
```
OR
```json
{
  "email": "admin@acme.com",
  "password": "SecurePass123",
  "tenantId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Validation**:
- `email`: valid email, required
- `password`: required
- `domain` XOR `tenantId`: one required

**Response 200**:
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "userId": "123e4567-e89b-12d3-a456-426614174000",
    "username": "admin",
    "email": "admin@acme.com",
    "role": "admin",
    "status": "active"
  },
  "tenant": {
    "tenantId": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Acme Corp",
    "domain": "acme.com"
  },
  "sessionId": "sess_abc123"
}
```

**Error Responses**:
- `400`: Validation error
- `401`: Invalid credentials
- `403`: Tenant/user inactive
- `404`: Tenant not found

---

#### POST /api/auth/logout
Invalidate current token.

**Auth Required**: Yes

**Response 200**:
```json
{
  "message": "Logout successful"
}
```

---

#### GET /api/auth/me
Get current authenticated user.

**Auth Required**: Yes

**Response 200**:
```json
{
  "user": {
    "userId": "123e4567-e89b-12d3-a456-426614174000",
    "username": "admin",
    "email": "admin@acme.com",
    "role": "admin",
    "status": "active"
  },
  "tenant": {
    "tenantId": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Acme Corp",
    "domain": "acme.com"
  }
}
```

---

### User Management

#### POST /api/users
Create new user in tenant.

**Auth Required**: Yes (admin only)

**Request Body**:
```json
{
  "username": "johndoe",
  "email": "john@acme.com",
  "password": "SecurePass123",
  "role": "user"
}
```

**Response 201**:
```json
{
  "message": "User created successfully",
  "user": {
    "userId": "...",
    "username": "johndoe",
    "email": "john@acme.com",
    "role": "user",
    "status": "active"
  }
}
```

**Error Responses**:
- `403`: Not admin
- `409`: Email exists in tenant

---

#### GET /api/users
List all users in tenant.

**Auth Required**: Yes (admin only)

**Response 200**:
```json
{
  "users": [
    { "userId": "...", "username": "admin", "email": "admin@acme.com", "role": "admin" },
    { "userId": "...", "username": "johndoe", "email": "john@acme.com", "role": "user" }
  ],
  "count": 2
}
```

---

### LLM Endpoints

#### POST /api/llm/chat
Send chat message to LLM.

**Auth Required**: Yes
**Headers Required**: `x-tenant-id`

**Request Body**:
```json
{
  "model": "llama3.2",
  "messages": [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user", "content": "What is TypeScript?" }
  ],
  "stream": false,
  "options": {
    "temperature": 0.7,
    "top_p": 0.9
  }
}
```

**Response 200**:
```json
{
  "model": "llama3.2",
  "message": {
    "role": "assistant",
    "content": "TypeScript is a typed superset of JavaScript..."
  },
  "created_at": "2024-01-15T10:30:00.000Z",
  "done": true,
  "total_duration": 1234567890,
  "prompt_eval_count": 25,
  "eval_count": 150,
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "123e4567-e89b-12d3-a456-426614174000"
}
```

**Error Responses**:
- `401`: Missing auth
- `403`: Tenant mismatch
- `400`: Invalid request
- `503`: Ollama unavailable

---

#### GET /api/llm/models
List available LLM models.

**Auth Required**: Yes
**Headers Required**: `x-tenant-id`

**Response 200**:
```json
{
  "models": [
    {
      "name": "llama3.2",
      "modified_at": "2024-01-15T10:00:00.000Z",
      "size": 4000000000,
      "digest": "sha256:abc123..."
    }
  ],
  "tenant_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

#### GET /api/llm/health
Check Ollama service health.

**Auth Required**: No

**Response 200**:
```json
{
  "status": "healthy",
  "service": "ollama",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

**Response 503**:
```json
{
  "status": "unhealthy",
  "service": "ollama",
  "timestamp": "2024-01-15T10:30:00.000Z"
}
```

---

## JWT Token Structure

**Payload**:
```json
{
  "aud": "urn:audience:api",
  "iss": "urn:issuer:api",
  "userId": "123e4567-e89b-12d3-a456-426614174000",
  "tenantId": "550e8400-e29b-41d4-a716-446655440000",
  "role": "admin",
  "iat": 1705312200,
  "exp": 1705326600
}
```

**TTL**: 4 hours (14400 seconds)

---

## Error Response Format

All errors follow this structure:
```json
{
  "statusCode": 401,
  "error": "Unauthorized",
  "message": "Invalid credentials"
}
```
