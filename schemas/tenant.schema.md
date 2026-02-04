# Schema: Tenant

## Overview

Tenant represents an organization or company using the platform. All data is isolated per tenant.

---

## TypeScript Definition

```typescript
interface Tenant {
  tenantId: string;    // UUID v4, primary identifier
  name: string;        // Organization display name
  domain: string;      // Unique domain for login
  status: "active" | "inactive" | "suspended";
  createdAt: string;   // ISO 8601 timestamp
  updatedAt?: string;  // ISO 8601 timestamp
  settings?: Record<string, any>;  // Custom configuration
}
```

---

## Validation Rules

| Field | Type | Constraints |
|-------|------|-------------|
| tenantId | string | UUID v4, auto-generated |
| name | string | 3-100 chars |
| domain | string | Valid domain format, globally unique |
| status | enum | "active", "inactive", or "suspended" |
| createdAt | string | ISO 8601, auto-generated |
| updatedAt | string | ISO 8601, auto-updated |
| settings | object | Optional, free-form JSON |

---

## Joi Schema (Backend)

```typescript
const tenantSchema = Joi.object({
  tenantId: Joi.string().uuid().required(),
  name: Joi.string().min(3).max(100).required(),
  domain: Joi.string().domain().required(),
  status: Joi.string().valid('active', 'inactive', 'suspended').required(),
  createdAt: Joi.string().isoDate().required(),
  updatedAt: Joi.string().isoDate().optional(),
  settings: Joi.object().optional(),
});
```

---

## Zod Schema (Frontend)

```typescript
import { z } from "zod";

const TenantSchema = z.object({
  tenantId: z.string().uuid(),
  name: z.string().min(3).max(100),
  domain: z.string(),
  status: z.enum(["active", "inactive", "suspended"]).optional(),
});

type Tenant = z.infer<typeof TenantSchema>;
```

---

## Redis Storage

**Key Pattern**: `tenant:{tenantId}`

**Example**:
```json
{
  "tenantId": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Acme Corporation",
  "domain": "acme.com",
  "status": "active",
  "createdAt": "2024-01-15T10:00:00.000Z",
  "settings": {
    "maxUsers": 50,
    "features": ["chat", "agents"]
  }
}
```

**Index Keys**:
- `tenant:domain:{domain}` → tenantId (for domain lookup)
- `tenants:all` → Set of all tenantIds

---

## Status Meanings

### active
- Normal operating state
- Users can login
- All features available

### inactive
- Tenant disabled (e.g., trial expired)
- Users cannot login
- Data preserved

### suspended
- Tenant suspended (e.g., policy violation)
- Users cannot login
- Requires admin intervention

---

## API Representations

### Create Tenant Request (via registration)
```json
{
  "tenantName": "Acme Corporation",
  "domain": "acme.com"
}
```

### Tenant Response
```json
{
  "tenantId": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Acme Corporation",
  "domain": "acme.com"
}
```

Note: `status`, `createdAt`, `settings` typically not exposed to regular users.

---

## Domain Rules

1. Must be valid domain format (e.g., "acme.com")
2. Globally unique across all tenants
3. Used for login identification
4. Cannot be changed after creation (current implementation)

---

## Tenant Creation Flow

```typescript
// 1. Check domain uniqueness
const existing = await getTenantByDomain(domain);
if (existing) throw Conflict("Domain exists");

// 2. Create tenant record
const tenant = {
  tenantId: uuid(),
  name: tenantName,
  domain: domain,
  status: "active",
  createdAt: new Date().toISOString(),
};

// 3. Store in Redis
await redis.set(`tenant:${tenant.tenantId}`, JSON.stringify(tenant));
await redis.set(`tenant:domain:${domain}`, tenant.tenantId);
await redis.sadd("tenants:all", tenant.tenantId);
```

---

## Settings Schema (Future)

```typescript
interface TenantSettings {
  maxUsers?: number;           // User limit
  features?: string[];         // Enabled features
  llmConfig?: {
    defaultModel?: string;     // Default LLM model
    maxTokens?: number;        // Token limit per request
  };
  branding?: {
    logoUrl?: string;
    primaryColor?: string;
  };
}
```
