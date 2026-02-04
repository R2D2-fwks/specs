# Feature: Chat with LLM

## Overview

Users can have conversations with LLMs through a chat interface. Messages are sent to Ollama via the API layer, with responses streamed back to the UI.

## Requirements

### REQ-CHAT-001: Send Message
- Authenticated users can send chat messages
- Messages include conversation history (context)
- Model can be specified (default: llama3.2)
- Requires tenant-id header matching JWT

### REQ-CHAT-002: Receive Response
- Responses streamed in real-time
- UI displays progressive text rendering
- Token usage tracked in response

### REQ-CHAT-003: Conversation Threading
- Messages grouped into threads
- Users can create new threads
- Users can switch between threads
- Thread history persisted client-side

### REQ-CHAT-004: Multi-Model Support
- Users can list available models
- Users can select model per request
- Default model configurable

## Acceptance Criteria

### Sending Messages
- [ ] POST /api/llm/chat with valid auth returns 200
- [ ] Missing Authorization header returns 401
- [ ] Missing x-tenant-id header returns 401
- [ ] Mismatched tenant-id returns 403
- [ ] Empty messages array returns 400
- [ ] Invalid model name returns appropriate error

### Response Streaming
- [ ] Response arrives as stream
- [ ] UI renders text progressively
- [ ] Final response includes usage stats
- [ ] Stream can be cancelled mid-response

### Thread Management
- [ ] New thread starts with empty messages
- [ ] Thread persists messages locally
- [ ] Switching threads loads correct history
- [ ] Thread list shows all conversations

## Data Contracts

### Chat Request (to llm-api-layer)
```typescript
{
  model: string;           // default: "llama3.2"
  messages: Array<{
    role: "system" | "user" | "assistant";
    content: string;
  }>;
  stream: boolean;         // default: false
  options?: {
    temperature?: number;  // 0-2
    top_p?: number;        // 0-1
    top_k?: number;        // integer >= 1
    num_predict?: number;  // max tokens
    stop?: string[];       // stop sequences
  };
}
```

### Chat Response (from llm-api-layer)
```typescript
{
  model: string;
  message: {
    role: "assistant";
    content: string;
  };
  created_at: string;
  done: boolean;
  total_duration?: number;
  prompt_eval_count?: number;
  eval_count?: number;
  tenant_id: string;
  user_id: string;
}
```

### UI Stream Format (AI SDK)
```
0:"chunk of text"\n
0:"more text"\n
e:{"finishReason":"stop","usage":{"promptTokens":10,"completionTokens":50}}\n
d:{"finishReason":"stop"}\n
```

### Models Response
```typescript
{
  models: Array<{
    name: string;
    modified_at: string;
    size: number;
    digest: string;
    details?: {
      format?: string;
      family?: string;
      parameter_size?: string;
    };
  }>;
  tenant_id: string;
}
```

## Error Handling

| Scenario | Status | Error Message |
|----------|--------|---------------|
| Not authenticated | 401 | "Missing authentication" |
| Missing tenant header | 401 | "Unauthorized - missing auth headers" |
| Tenant mismatch | 403 | "Tenant ID does not match authenticated user" |
| Empty messages | 400 | "messages must contain at least 1 item" |
| Ollama unavailable | 503 | "LLM service unavailable" |
| Model not found | 400 | "Model not found" |

## Examples

### Send Chat Message
```bash
curl -X POST http://localhost:3001/api/llm/chat \
  -H "Authorization: Bearer <token>" \
  -H "x-tenant-id: <tenant-uuid>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.2",
    "messages": [
      {"role": "user", "content": "What is TypeScript?"}
    ],
    "stream": false
  }'
```

### List Models
```bash
curl http://localhost:3001/api/llm/models \
  -H "Authorization: Bearer <token>" \
  -H "x-tenant-id: <tenant-uuid>"
```

## Implementation Checklist

### llm-api-layer
- [ ] POST /api/llm/chat endpoint
- [ ] GET /api/llm/models endpoint
- [ ] GET /api/llm/health endpoint
- [ ] Ollama service wrapper
- [ ] Tenant validation middleware
- [ ] Request/response logging

### orbit-ui
- [ ] Chat thread component
- [ ] Message input composer
- [ ] Streaming response display
- [ ] Thread list sidebar
- [ ] Model selector (future)
- [ ] API route proxy to backend

### Integration
- [ ] Auth headers passed from UI to API
- [ ] Response transformed to AI SDK format
- [ ] Error states handled in UI
