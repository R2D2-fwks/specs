# API Specification: orbit-ui (Next.js API Routes)

## Base URL
```
http://localhost:3000
```

## Overview

orbit-ui exposes API routes that proxy requests to llm-api-layer. The frontend uses these routes to avoid CORS issues and to transform responses into the expected format.

---

## Endpoints

### POST /api/chat
Proxy chat requests to llm-api-layer and transform responses for assistant-ui.

**Auth Required**: Yes (via headers from client)

**Request Headers**:
```
Authorization: Bearer <token>
x-tenant-id: <uuid>
Content-Type: application/json
```

**Request Body** (from assistant-ui):
```json
{
  "messages": [
    {
      "id": "msg_123",
      "role": "user",
      "content": "What is TypeScript?"
    }
  ],
  "model": "llama3.2"
}
```

**Response**: AI SDK Data Stream format
```
0:"TypeScript is "\n
0:"a typed superset "\n
0:"of JavaScript..."\n
e:{"finishReason":"stop","usage":{"promptTokens":10,"completionTokens":50}}\n
d:{"finishReason":"stop"}\n
```

**Response Headers**:
```
Content-Type: text/plain; charset=utf-8
X-Vercel-AI-Data-Stream: v1
```

---

## Stream Format Details

The AI SDK uses a specific text-based streaming format:

### Text Chunks (prefix: `0:`)
```
0:"chunk of text"\n
```
Each line prefixed with `0:` contains a JSON-encoded string of text.

### Finish Event (prefix: `e:`)
```
e:{"finishReason":"stop","usage":{"promptTokens":10,"completionTokens":50}}\n
```
Sent when generation completes. Contains:
- `finishReason`: "stop", "length", "tool-calls", etc.
- `usage`: Token counts

### Done Event (prefix: `d:`)
```
d:{"finishReason":"stop"}\n
```
Final event signaling stream completion.

---

## Data Transformation

### Input Transformation (UI → Backend)

The route transforms assistant-ui messages to Ollama format:

**From** (assistant-ui):
```json
{
  "messages": [
    {
      "id": "msg_123",
      "role": "user",
      "content": [
        { "type": "text", "text": "Hello" },
        { "type": "image", "image": "data:image/..." }
      ]
    }
  ]
}
```

**To** (llm-api-layer):
```json
{
  "model": "llama3.2",
  "messages": [
    {
      "role": "user",
      "content": "Hello"
    }
  ],
  "stream": false
}
```

### Output Transformation (Backend → UI)

**From** (llm-api-layer):
```json
{
  "model": "llama3.2",
  "message": {
    "role": "assistant",
    "content": "Hi there! How can I help?"
  },
  "done": true,
  "prompt_eval_count": 10,
  "eval_count": 15
}
```

**To** (AI SDK stream):
```
0:"Hi there! How can I help?"\n
e:{"finishReason":"stop","usage":{"promptTokens":10,"completionTokens":15}}\n
d:{"finishReason":"stop"}\n
```

---

## Error Handling

### Authentication Errors
```json
{
  "error": "Unauthorized - missing auth headers"
}
```
Status: 401

### Backend Errors
Proxied from llm-api-layer:
```json
{
  "statusCode": 403,
  "error": "Forbidden",
  "message": "Tenant ID does not match authenticated user"
}
```

### Internal Errors
```json
{
  "error": "Internal server error"
}
```
Status: 500

---

## Implementation Notes

### Current Implementation
```typescript
// app/api/chat/route.ts
export async function POST(req: NextRequest) {
  const { messages, model } = await req.json();

  // Get auth from request headers
  const authHeader = req.headers.get("authorization");
  const tenantId = req.headers.get("x-tenant-id");

  // Transform messages
  const ollamaMessages = messages.map(msg => ({
    role: msg.role,
    content: typeof msg.content === "string"
      ? msg.content
      : msg.content.filter(c => c.type === "text").map(c => c.text).join("")
  }));

  // Call backend
  const response = await fetch(`${LLM_API_URL}/api/llm/chat`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": authHeader,
      "x-tenant-id": tenantId,
    },
    body: JSON.stringify({ model, messages: ollamaMessages, stream: false }),
  });

  // Transform to AI SDK stream format
  return new Response(createStream(response), {
    headers: {
      "Content-Type": "text/plain; charset=utf-8",
      "X-Vercel-AI-Data-Stream": "v1",
    },
  });
}
```

### Future: True Streaming
When llm-api-layer supports streaming:
```typescript
// Stream chunks as they arrive
const stream = response.body;
const transformedStream = stream.pipeThrough(new TransformStream({
  transform(chunk, controller) {
    // Transform Ollama stream to AI SDK format
    controller.enqueue(`0:${JSON.stringify(chunk.content)}\n`);
  }
}));
```

---

## Client Usage

### From assistant.tsx
```typescript
const transport = new AssistantChatTransport({
  api: "/api/chat",
  headers: () => ({
    Authorization: `Bearer ${token}`,
    "x-tenant-id": tenantId,
  }),
});

const runtime = useChatRuntime({ transport });
```

The transport automatically:
1. Sends messages to `/api/chat`
2. Includes auth headers
3. Parses AI SDK stream format
4. Updates UI with streaming text
