# Schema: Chat Messages

## Overview

Chat schemas define the structure of messages exchanged between the user interface and LLM backend.

---

## TypeScript Definitions

### Chat Message (Backend/Ollama format)
```typescript
interface ChatMessage {
  role: "system" | "user" | "assistant";
  content: string;
}
```

### UI Message (Frontend/assistant-ui format)
```typescript
interface UIMessage {
  id: string;
  role: "system" | "user" | "assistant";
  content: string | UIMessagePart[];
  createdAt?: Date;
}

type UIMessagePart =
  | { type: "text"; text: string }
  | { type: "image"; image: string }
  | { type: "file"; file: string; mimeType: string };
```

### Chat Request
```typescript
interface ChatRequest {
  model: string;
  messages: ChatMessage[];
  stream: boolean;
  options?: ChatOptions;
}

interface ChatOptions {
  temperature?: number;  // 0-2, default 0.7
  top_p?: number;        // 0-1, default 0.9
  top_k?: number;        // integer >= 1
  num_predict?: number;  // max tokens to generate
  stop?: string[];       // stop sequences
}
```

### Chat Response (from Ollama)
```typescript
interface ChatResponse {
  model: string;
  message: ChatMessage;
  created_at: string;
  done: boolean;
  total_duration?: number;
  load_duration?: number;
  prompt_eval_count?: number;
  prompt_eval_duration?: number;
  eval_count?: number;
  eval_duration?: number;
}
```

---

## Validation Rules

### ChatMessage
| Field | Type | Constraints |
|-------|------|-------------|
| role | enum | "system", "user", or "assistant" |
| content | string | Non-empty |

### ChatRequest
| Field | Type | Constraints |
|-------|------|-------------|
| model | string | Non-empty, default "llama3.2" |
| messages | array | Min 1 message |
| stream | boolean | Default false |
| options | object | Optional |

### ChatOptions
| Field | Type | Constraints |
|-------|------|-------------|
| temperature | number | 0-2 |
| top_p | number | 0-1 |
| top_k | integer | >= 1 |
| num_predict | integer | >= 1 |
| stop | array | strings |

---

## Joi Schema (Backend)

```typescript
const chatMessageSchema = Joi.object({
  role: Joi.string().valid('system', 'user', 'assistant').required(),
  content: Joi.string().required(),
});

const chatRequestSchema = Joi.object({
  model: Joi.string().required(),
  messages: Joi.array().items(chatMessageSchema).min(1).required(),
  stream: Joi.boolean().default(false),
  options: Joi.object({
    temperature: Joi.number().min(0).max(2),
    top_p: Joi.number().min(0).max(1),
    top_k: Joi.number().integer().min(1),
    num_predict: Joi.number().integer().min(1),
    stop: Joi.array().items(Joi.string()),
  }).optional(),
});
```

---

## Zod Schema (Frontend)

```typescript
import { z } from "zod";

const ChatMessageSchema = z.object({
  role: z.enum(["system", "user", "assistant"]),
  content: z.string().min(1),
});

const ChatRequestSchema = z.object({
  model: z.string().default("llama3.2"),
  messages: z.array(ChatMessageSchema).min(1),
  stream: z.boolean().default(false),
  options: z.object({
    temperature: z.number().min(0).max(2).optional(),
    top_p: z.number().min(0).max(1).optional(),
    top_k: z.number().int().min(1).optional(),
    num_predict: z.number().int().min(1).optional(),
    stop: z.array(z.string()).optional(),
  }).optional(),
});

const ChatResponseSchema = z.object({
  model: z.string(),
  message: ChatMessageSchema,
  created_at: z.string().optional(),
  done: z.boolean(),
  prompt_eval_count: z.number().optional(),
  eval_count: z.number().optional(),
});
```

---

## Message Flow Transformations

### 1. UI → API Route (assistant-ui format)
```json
{
  "messages": [
    {
      "id": "msg_abc123",
      "role": "user",
      "content": [
        { "type": "text", "text": "What is TypeScript?" }
      ]
    }
  ]
}
```

### 2. API Route → Backend (Ollama format)
```json
{
  "model": "llama3.2",
  "messages": [
    {
      "role": "user",
      "content": "What is TypeScript?"
    }
  ],
  "stream": false
}
```

### 3. Backend → API Route (Ollama response)
```json
{
  "model": "llama3.2",
  "message": {
    "role": "assistant",
    "content": "TypeScript is a typed superset of JavaScript..."
  },
  "done": true,
  "prompt_eval_count": 15,
  "eval_count": 120
}
```

### 4. API Route → UI (AI SDK stream)
```
0:"TypeScript is a typed superset of JavaScript..."\n
e:{"finishReason":"stop","usage":{"promptTokens":15,"completionTokens":120}}\n
d:{"finishReason":"stop"}\n
```

---

## AI SDK Stream Format

### Text Chunk (prefix: `0:`)
```
0:"chunk text"\n
```
JSON-encoded string containing response text.

### Finish Event (prefix: `e:`)
```
e:{"finishReason":"stop","usage":{"promptTokens":N,"completionTokens":M}}\n
```

Finish reasons:
- `stop`: Normal completion
- `length`: Hit token limit
- `tool-calls`: Tool calls pending

### Done Event (prefix: `d:`)
```
d:{"finishReason":"stop"}\n
```
Final event indicating stream complete.

---

## Conversation Context

Messages are sent with full conversation history:

```json
{
  "messages": [
    { "role": "system", "content": "You are a helpful assistant." },
    { "role": "user", "content": "What is TypeScript?" },
    { "role": "assistant", "content": "TypeScript is..." },
    { "role": "user", "content": "How do I install it?" }
  ]
}
```

The LLM uses all previous messages as context for the response.

---

## Token Counting

Response includes token counts:
- `prompt_eval_count`: Tokens in input (prompt)
- `eval_count`: Tokens generated (completion)

Used for:
- Usage tracking
- Cost estimation
- Context window management
