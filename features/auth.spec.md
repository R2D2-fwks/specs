# Feature: Authentication & Authorization

## Overview

Multi-tenant authentication system allowing users to register organizations (tenants) and authenticate to access LLM services.

## Requirements

### REQ-AUTH-001: Tenant Registration
- New organizations can self-register
- Registration creates tenant + admin user
- Domain must be unique across system
- Returns JWT token on successful registration

### REQ-AUTH-002: User Login
- Users authenticate with email + password
- Must specify tenant via domain OR tenantId
- Returns JWT token valid for 4 hours
- Creates session record in Redis

### REQ-AUTH-003: Token Management
- JWT contains: userId, tenantId, role
- Tokens blacklisted on logout
- Blacklisted tokens rejected on validation

### REQ-AUTH-004: User Management (Admin)
- Admins can create users in their tenant
- Admins can list all users in their tenant
- Users cannot access other tenants' data

## Acceptance Criteria

### Registration
- [ ] POST /api/auth/register with valid data returns 201 + token
- [ ] Duplicate domain returns 409 Conflict
- [ ] Invalid email format returns 400
- [ ] Password < 8 chars returns 400
- [ ] Username with special chars returns 400

### Login
- [ ] Valid credentials return 200 + token
- [ ] Invalid password returns 401
- [ ] Non-existent user returns 401
- [ ] Inactive tenant returns 403
- [ ] Missing domain AND tenantId returns 400

### Logout
- [ ] POST /api/auth/logout with valid token returns 200
- [ ] Subsequent requests with same token return 401

### Authorization
- [ ] Requests without token return 401
- [ ] Requests with expired token return 401
- [ ] User accessing admin endpoint returns 403
- [ ] User accessing different tenant returns 403

## Data Contracts

### Register Request
```typescript
{
  tenantName: string;  // min 3, max 100 chars
  domain: string;      // valid domain format
  username: string;    // alphanumeric, 3-30 chars
  email: string;       // valid email
  password: string;    // min 8 chars
}
```

### Register Response (201)
```typescript
{
  message: "Tenant and admin user created successfully";
  tenant: { tenantId: string; name: string; domain: string };
  user: { userId: string; username: string; email: string; role: "admin" };
  token: string;
}
```

### Login Request
```typescript
{
  email: string;
  password: string;
  domain?: string;    // XOR with tenantId
  tenantId?: string;  // XOR with domain
}
```

### Login Response (200)
```typescript
{
  message: "Login successful";
  token: string;
  user: { userId: string; username: string; email: string; role: string };
  tenant: { tenantId: string; name: string; domain: string };
  sessionId: string;
}
```

## Error Handling

| Scenario | Status | Error Message |
|----------|--------|---------------|
| Invalid credentials | 401 | "Invalid credentials" |
| Tenant not found | 404 | "Tenant not found" |
| Tenant inactive | 403 | "Tenant is not active" |
| User inactive | 403 | "User account is not active" |
| Domain exists | 409 | "Tenant with this domain already exists" |
| Validation failed | 400 | Field-specific message |

## Examples

### Successful Registration
```bash
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "tenantName": "Acme Corp",
    "domain": "acme.com",
    "username": "admin",
    "email": "admin@acme.com",
    "password": "SecurePass123"
  }'
```

### Successful Login
```bash
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@acme.com",
    "password": "SecurePass123",
    "domain": "acme.com"
  }'
```

## Implementation Checklist

### llm-api-layer
- [ ] POST /api/auth/register endpoint
- [ ] POST /api/auth/login endpoint
- [ ] POST /api/auth/logout endpoint
- [ ] GET /api/auth/me endpoint
- [ ] JWT validation middleware
- [ ] Token blacklist checking
- [ ] Joi validation schemas

### orbit-ui
- [ ] Login form component
- [ ] Register form component
- [ ] Auth guard wrapper
- [ ] Auth store (Zustand)
- [ ] Auth service (API client)
- [ ] User menu with logout
