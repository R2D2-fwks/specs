# Schema: User

## Overview

User represents an authenticated individual within a tenant organization.

---

## TypeScript Definition

```typescript
interface User {
  userId: string;      // UUID v4, primary identifier
  tenantId: string;    // UUID v4, parent tenant
  username: string;    // Display name, alphanumeric
  email: string;       // Unique within tenant
  password: string;    // bcrypt hash (never exposed in API)
  role: "admin" | "user";
  status: "active" | "inactive";
  createdAt: string;   // ISO 8601 timestamp
  updatedAt?: string;  // ISO 8601 timestamp
}

// User without sensitive fields (API responses)
interface UserWithoutPassword {
  userId: string;
  username: string;
  email: string;
  role: "admin" | "user";
  status: "active" | "inactive";
  createdAt: string;
  updatedAt?: string;
}
```

---

## Validation Rules

| Field | Type | Constraints |
|-------|------|-------------|
| userId | string | UUID v4, auto-generated |
| tenantId | string | UUID v4, required |
| username | string | 3-30 chars, alphanumeric only |
| email | string | Valid email format, unique per tenant |
| password | string | Min 8 chars (before hashing) |
| role | enum | "admin" or "user" |
| status | enum | "active" or "inactive" |
| createdAt | string | ISO 8601, auto-generated |
| updatedAt | string | ISO 8601, auto-updated |

---

## Joi Schema (Backend)

```typescript
const userSchema = Joi.object({
  userId: Joi.string().uuid().required(),
  tenantId: Joi.string().uuid().required(),
  username: Joi.string().alphanum().min(3).max(30).required(),
  email: Joi.string().email().required(),
  password: Joi.string().min(8).required(),
  role: Joi.string().valid('admin', 'user').required(),
  status: Joi.string().valid('active', 'inactive').required(),
  createdAt: Joi.string().isoDate().required(),
  updatedAt: Joi.string().isoDate().optional(),
});
```

---

## Zod Schema (Frontend)

```typescript
import { z } from "zod";

const UserSchema = z.object({
  userId: z.string().uuid(),
  username: z.string().min(3).max(30).regex(/^[a-zA-Z0-9]+$/),
  email: z.string().email(),
  role: z.enum(["admin", "user"]),
  status: z.enum(["active", "inactive"]),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime().optional(),
});

type User = z.infer<typeof UserSchema>;
```

---

## Redis Storage

**Key Pattern**: `tenant:{tenantId}:user:{userId}`

**Example**:
```json
{
  "userId": "123e4567-e89b-12d3-a456-426614174000",
  "tenantId": "550e8400-e29b-41d4-a716-446655440000",
  "username": "johndoe",
  "email": "john@acme.com",
  "password": "$2b$10$...",
  "role": "user",
  "status": "active",
  "createdAt": "2024-01-15T10:30:00.000Z"
}
```

**Index Keys**:
- `tenant:{tenantId}:user:email:{email}` → userId (for email lookup)
- `tenant:{tenantId}:users` → Set of userIds

---

## API Representations

### Create User Request
```json
{
  "username": "johndoe",
  "email": "john@acme.com",
  "password": "SecurePass123",
  "role": "user"
}
```

### User Response (password excluded)
```json
{
  "userId": "123e4567-e89b-12d3-a456-426614174000",
  "username": "johndoe",
  "email": "john@acme.com",
  "role": "user",
  "status": "active",
  "createdAt": "2024-01-15T10:30:00.000Z"
}
```

---

## Roles & Permissions

### Admin
- Create users in tenant
- List all users in tenant
- All user permissions

### User
- Access chat functionality
- View own profile
- Cannot manage other users

---

## Password Handling

### Hashing (on create/update)
```typescript
const hashedPassword = await bcrypt.hash(password, 10);
```

### Verification (on login)
```typescript
const isValid = await bcrypt.compare(inputPassword, storedHash);
```

### Security Rules
- Never return password in API responses
- Never log passwords
- Use bcrypt with cost factor 10+
- Minimum 8 characters required
