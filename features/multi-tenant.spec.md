# Feature: Multi-Tenancy

## Overview

The system supports multiple isolated tenants (organizations). Each tenant has their own users, data, and configuration. Tenants cannot access each other's resources.

## Requirements

### REQ-MT-001: Tenant Isolation
- Each tenant's data completely isolated
- Users can only access their own tenant
- API requests validated against JWT tenant

### REQ-MT-002: Tenant Identification
- Tenants identified by UUID (tenantId)
- Tenants have unique domain for login
- Domain-to-tenant mapping in Redis

### REQ-MT-003: Data Partitioning
- All Redis keys prefixed with tenant ID
- No cross-tenant data queries possible
- Tenant context in all API responses

### REQ-MT-004: Tenant Lifecycle
- Tenants created via registration
- Tenant status: active, inactive, suspended
- Only active tenants can authenticate

## Acceptance Criteria

### Isolation
- [ ] User A (tenant 1) cannot see User B (tenant 2) data
- [ ] API with tenant-1 token + tenant-2 header returns 403
- [ ] Redis keys follow pattern: `tenant:{tenantId}:*`

### Identification
- [ ] Login with domain resolves correct tenant
- [ ] Login with tenantId works directly
- [ ] Duplicate domains rejected on registration

### Status Management
- [ ] Active tenant: full access
- [ ] Inactive tenant: login returns 403
- [ ] Suspended tenant: login returns 403

## Data Contracts

### Tenant Object
```typescript
{
  tenantId: string;      // UUID v4
  name: string;          // Display name
  domain: string;        // Unique domain
  status: "active" | "inactive" | "suspended";
  createdAt: string;     // ISO timestamp
  updatedAt?: string;    // ISO timestamp
  settings?: Record<string, any>;  // Custom settings
}
```

### Redis Key Structure
```
tenant:{tenantId}                        # Tenant object (JSON)
tenant:domain:{domain}                   # Domain → tenantId mapping
tenant:{tenantId}:user:{userId}          # User object (JSON)
tenant:{tenantId}:user:email:{email}     # Email → userId mapping
tenant:{tenantId}:users                  # Set of user IDs
tenants:all                              # Set of all tenant IDs
token:blacklist:{token}                  # Blacklisted JWT tokens
session:{sessionId}                      # Session data (JSON)
```

## Error Handling

| Scenario | Status | Error Message |
|----------|--------|---------------|
| Tenant not found | 404 | "Tenant not found" |
| Tenant inactive | 403 | "Tenant is not active" |
| Tenant mismatch | 403 | "Tenant ID does not match authenticated user" |
| Domain exists | 409 | "Tenant with this domain already exists" |

## Security Considerations

1. **JWT Binding**: tenantId embedded in JWT, cannot be forged
2. **Header Validation**: x-tenant-id header must match JWT
3. **Key Prefixing**: All data access through tenant-scoped keys
4. **No Enumeration**: Cannot list other tenants

## Implementation Checklist

### llm-api-layer
- [ ] Tenant service with CRUD operations
- [ ] Redis key prefixing utilities
- [ ] JWT tenant validation
- [ ] Tenant status checking on auth
- [ ] Domain uniqueness enforcement

### orbit-ui
- [ ] Store tenant info in auth state
- [ ] Include tenant-id in all API calls
- [ ] Display tenant name in UI

## Examples

### Tenant Data in Redis
```
# Tenant object
SET tenant:550e8400-e29b-41d4-a716-446655440000
    '{"tenantId":"550e8400...","name":"Acme Corp","domain":"acme.com","status":"active"}'

# Domain mapping
SET tenant:domain:acme.com "550e8400-e29b-41d4-a716-446655440000"

# User in tenant
SET tenant:550e8400...:user:123e4567-e89b-12d3-a456-426614174000
    '{"userId":"123e4567...","email":"admin@acme.com","role":"admin"}'
```
