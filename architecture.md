# Orbit Toolkit Architecture

## System Overview

Orbit Toolkit is a multi-tenant AI chat platform consisting of three main components:

```
┌─────────────────────────────────────────────────────────────────┐
│                         ORBIT TOOLKIT                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────┐    ┌──────────────────┐    ┌─────────────┐ │
│  │   orbit-ui    │───▶│  llm-api-layer   │───▶│    orbit    │ │
│  │   (Next.js)   │    │    (Hapi.js)     │    │  (Thespian) │ │
│  │   Port 3000   │    │    Port 3001     │    │   Agents    │ │
│  └───────────────┘    └──────────────────┘    └─────────────┘ │
│         │                     │                      │         │
│         │                     ▼                      ▼         │
│         │              ┌─────────────┐        ┌───────────┐   │
│         │              │    Redis    │        │  Ollama   │   │
│         │              │   Sessions  │        │    LLM    │   │
│         │              └─────────────┘        └───────────┘   │
│         │                                                      │
│         └──────────────────────────────────────────────────────│
│                    User Browser (localhost:3000)               │
└─────────────────────────────────────────────────────────────────┘
```

## Components

### 1. orbit-ui (Frontend)
- **Purpose**: User-facing chat interface
- **Tech**: Next.js 16, React 19, TypeScript, Tailwind CSS
- **Key Features**:
  - Multi-threaded conversations
  - Authentication UI (login/register)
  - Streaming message display
  - Markdown rendering with code highlighting

### 2. llm-api-layer (API Gateway)
- **Purpose**: Authentication, authorization, API routing
- **Tech**: Hapi.js, Redis, JWT, TypeScript
- **Key Features**:
  - Multi-tenant isolation
  - JWT-based authentication
  - Rate limiting (planned)
  - Ollama proxy with tenant context

### 3. orbit (Agent Orchestration)
- **Purpose**: Intelligent query routing to specialized agents
- **Tech**: Python, Thespian (Actor Model), Multiple LLM backends
- **Key Features**:
  - Intent detection
  - Agent registry and routing
  - Multi-LLM support (Ollama, OpenAI, Claude)
  - MCP tool integration

## Data Flow

### Authentication Flow
```
1. User enters credentials in orbit-ui
2. orbit-ui POST /api/auth/login → llm-api-layer
3. llm-api-layer validates against Redis
4. Returns JWT token + tenant info
5. orbit-ui stores in Zustand (persisted to localStorage)
```

### Chat Flow
```
1. User sends message in orbit-ui
2. orbit-ui POST /api/chat (with JWT + tenant-id headers)
3. Next.js API route forwards to llm-api-layer
4. llm-api-layer validates auth, calls Ollama
5. Response streamed back through the chain
6. orbit-ui renders streaming response
```

### Future: Agent Flow (via orbit)
```
1. User sends complex query
2. llm-api-layer routes to orbit
3. orbit IntentAgent detects intent
4. Routes to specialized agent (Troubleshooting, CodeGen, etc.)
5. Agent processes with LLM + tools
6. Response returned through chain
```

## Security Model

- **Authentication**: JWT tokens (4-hour TTL)
- **Authorization**: Role-based (admin/user scopes)
- **Tenant Isolation**: Redis key prefixing, JWT tenant binding
- **Password Security**: bcrypt with 10 salt rounds
- **Token Blacklisting**: On logout, tokens invalidated in Redis

## Environment Configuration

| Service | Port | Key Environment Variables |
|---------|------|---------------------------|
| orbit-ui | 3000 | `LLM_API_URL`, `NEXT_PUBLIC_LLM_API_URL` |
| llm-api-layer | 3001 | `JWT_SECRET`, `REDIS_URL`, `OLLAMA_URL` |
| orbit | - | `PAT_TOKEN`, `CLAUDE_API_KEY`, `OPENAI_API_KEY` |
| Redis | 6379 | - |
| Ollama | 11434 | - |
