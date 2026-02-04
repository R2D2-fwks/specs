# Integration Specification: orbit-ui ↔ llm-api-layer

## Overview

This document specifies how orbit-ui (frontend) integrates with llm-api-layer (backend) for authentication and chat functionality.

---

## Authentication Integration

### Flow Diagram
```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│   Browser   │         │    orbit-ui      │         │ llm-api-    │
│             │         │   (Next.js)      │         │   layer     │
└──────┬──────┘         └────────┬─────────┘         └──────┬──────┘
       │                         │                          │
       │  1. Enter credentials   │                          │
       │ ─────────────────────▶  │                          │
       │                         │                          │
       │                         │  2. POST /api/auth/login │
       │                         │ ────────────────────────▶│
       │                         │                          │
       │                         │  3. { token, user,       │
       │                         │       tenant }           │
       │                         │ ◀────────────────────────│
       │                         │                          │
       │  4. Store in Zustand    │                          │
       │     (localStorage)      │                          │
       │ ◀─────────────────────  │                          │
       │                         │                          │
```

### State Management

**Zustand Store** (`lib/auth-store.ts`):
```typescript
interface AuthState {
  token: string | null;
  user: User | null;
  tenant: Tenant | null;
  isAuthenticated: boolean;
  setAuth: (token, user, tenant) => void;
  clearAuth: () => void;
}
```

**Persistence**: localStorage via Zustand persist middleware
**Key**: `orbit-auth`

### Login Sequence

1. User enters domain, email, password
2. `LoginForm` calls `authService.login()`
3. `authService` POSTs to `http://localhost:3001/api/auth/login`
4. On success, `useAuthStore.setAuth()` stores credentials
5. `AuthGuard` renders children (chat UI)

### Logout Sequence

1. User clicks logout
2. `UserMenu` calls `authService.logout(token)`
3. Backend blacklists token
4. `useAuthStore.clearAuth()` removes local state
5. `AuthGuard` renders login form

---

## Chat Integration

### Flow Diagram
```
┌─────────────┐      ┌──────────────────┐      ┌─────────────┐      ┌─────────┐
│   Browser   │      │    orbit-ui      │      │ llm-api-    │      │ Ollama  │
│ (assistant- │      │  /api/chat       │      │   layer     │      │         │
│    ui)      │      │                  │      │             │      │         │
└──────┬──────┘      └────────┬─────────┘      └──────┬──────┘      └────┬────┘
       │                      │                       │                   │
       │ 1. Send message      │                       │                   │
       │    + auth headers    │                       │                   │
       │ ────────────────────▶│                       │                   │
       │                      │                       │                   │
       │                      │ 2. Forward with       │                   │
       │                      │    auth headers       │                   │
       │                      │ ──────────────────────▶                   │
       │                      │                       │                   │
       │                      │                       │ 3. Generate       │
       │                      │                       │ ──────────────────▶
       │                      │                       │                   │
       │                      │                       │ 4. Response       │
       │                      │                       │ ◀──────────────────
       │                      │                       │                   │
       │                      │ 5. Ollama response    │                   │
       │                      │ ◀──────────────────────                   │
       │                      │                       │                   │
       │ 6. AI SDK stream     │                       │                   │
       │    format            │                       │                   │
       │ ◀────────────────────│                       │                   │
       │                      │                       │                   │
```

### Request Chain

**1. Browser → orbit-ui**
```
POST /api/chat
Headers:
  Authorization: Bearer eyJ...
  x-tenant-id: 550e8400-...
  Content-Type: application/json

Body:
{
  "messages": [
    { "role": "user", "content": "Hello" }
  ]
}
```

**2. orbit-ui → llm-api-layer**
```
POST http://localhost:3001/api/llm/chat
Headers:
  Authorization: Bearer eyJ...
  x-tenant-id: 550e8400-...
  Content-Type: application/json

Body:
{
  "model": "llama3.2",
  "messages": [
    { "role": "user", "content": "Hello" }
  ],
  "stream": false
}
```

**3. llm-api-layer → Browser**
```
Response transformed to AI SDK stream:
0:"Hello! How can I help?"\n
e:{"finishReason":"stop",...}\n
d:{"finishReason":"stop"}\n
```

### Header Propagation

The `AssistantChatTransport` is configured with dynamic headers:

```typescript
const transport = new AssistantChatTransport({
  api: "/api/chat",
  headers: () => ({
    ...(token && { Authorization: `Bearer ${token}` }),
    ...(tenant?.tenantId && { "x-tenant-id": tenant.tenantId }),
  }),
});
```

The Next.js API route reads and forwards these headers:
```typescript
const authHeader = req.headers.get("authorization");
const tenantId = req.headers.get("x-tenant-id");
```

---

## Error Handling

### Authentication Errors

| Error | orbit-ui Response | User Experience |
|-------|-------------------|-----------------|
| Missing token | 401 + error message | Redirect to login |
| Expired token | 401 + error message | Redirect to login |
| Invalid token | 401 + error message | Redirect to login |

### Authorization Errors

| Error | llm-api-layer Response | orbit-ui Handling |
|-------|------------------------|-------------------|
| Tenant mismatch | 403 Forbidden | Display error, stay on page |
| User inactive | 403 Forbidden | Clear auth, redirect to login |

### Backend Errors

| Error | llm-api-layer Response | orbit-ui Handling |
|-------|------------------------|-------------------|
| Ollama down | 503 Service Unavailable | Display "Service unavailable" |
| Internal error | 500 Internal Error | Display generic error |

---

## Environment Configuration

### orbit-ui (.env.local)
```env
# Backend API URL (server-side)
LLM_API_URL=http://localhost:3001

# Backend API URL (client-side, for auth service)
NEXT_PUBLIC_LLM_API_URL=http://localhost:3001
```

### llm-api-layer (.env)
```env
PORT=3001
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-key
OLLAMA_URL=http://localhost:11434
```

---

## CORS Configuration

llm-api-layer allows all origins:
```typescript
routes: {
  cors: {
    origin: ['*'],
    credentials: true
  }
}
```

For production, restrict to orbit-ui domain:
```typescript
origin: ['https://orbit-ui.example.com']
```

---

## Testing the Integration

### Manual Testing

```bash
# 1. Start all services
redis-server &
ollama serve &
cd llm-api-layer && PORT=3001 npm run dev &
cd orbit-ui && npm run dev &

# 2. Open browser
open http://localhost:3000

# 3. Register new account
# 4. Send chat message
# 5. Verify response appears
```

### Integration Test Checklist

- [ ] Can register new tenant from UI
- [ ] Can login with valid credentials
- [ ] Login fails with wrong password (401)
- [ ] Chat message sends successfully
- [ ] Response displays in UI
- [ ] Logout clears session
- [ ] Logged-out user sees login form
- [ ] Refresh preserves auth state

---

## Sequence: Complete User Journey

```
1. User visits http://localhost:3000
2. AuthGuard checks isAuthenticated (false)
3. LoginForm displayed
4. User enters: domain, email, password
5. authService.login() called
6. POST to llm-api-layer /api/auth/login
7. Backend validates, returns token + user + tenant
8. useAuthStore.setAuth() stores credentials
9. AuthGuard re-renders, shows Assistant
10. User types message in composer
11. AssistantChatTransport sends to /api/chat
12. Next.js route forwards to llm-api-layer
13. llm-api-layer validates JWT + tenant
14. Ollama generates response
15. Response transformed to AI SDK stream
16. assistant-ui renders streaming text
17. User sees complete response
```
