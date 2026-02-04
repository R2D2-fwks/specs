# Feature: AI Agent Orchestration

## Overview

The orbit component provides intelligent routing of user queries to specialized AI agents. An intent detection agent analyzes queries and routes them to the appropriate specialist agent.

## Requirements

### REQ-AGENT-001: Intent Detection
- Analyze user query to determine intent
- Match intent against registered agent descriptions
- Route to most appropriate agent

### REQ-AGENT-002: Agent Registry
- Agents self-register with name and description
- Registry queryable for agent discovery
- Descriptions used for intent matching

### REQ-AGENT-003: Specialized Agents
- OrbitAgent: Framework questions and documentation
- TroubleshootingAgent: Technical debugging, multi-repo analysis
- MCPToolsAgent: External tool integration (GitHub, filesystem)
- AgentCodeGenerationAgent: Code generation tasks

### REQ-AGENT-004: Multi-LLM Support
- Ollama (local): Default, Llama3
- OpenAI: GPT models
- Claude: Anthropic models
- GitHub Copilot: Code assistance

### REQ-AGENT-005: Message Flow
- User query wrapped in QueryMessage
- Orchestrator routes through validators
- Intent detected, target agent created
- Agent processes and returns LLMMessage

## Acceptance Criteria

### Intent Detection
- [ ] "How does orbit work?" routes to OrbitAgent
- [ ] "Debug this error" routes to TroubleshootingAgent
- [ ] "Generate a function" routes to AgentCodeGenerationAgent
- [ ] Unknown intents handled gracefully

### Agent Execution
- [ ] Agents receive full query context
- [ ] Agents can load guidelines from files
- [ ] Agents return structured LLMMessage
- [ ] Timeout handling for long-running queries

### Registry
- [ ] New agents auto-discovered on startup
- [ ] Agent descriptions used for routing
- [ ] Registry singleton pattern maintained

## Data Contracts

### QueryMessage
```python
@dataclass
class QueryMessage:
    query: str           # User's question
    context: dict = None # Optional context
```

### IntentAgentMessage
```python
@dataclass
class IntentAgentMessage:
    query: str           # Original query
    intent: str          # Detected intent
    target_agent: str    # Agent name to route to
    confidence: float    # 0-1 confidence score
```

### LLMMessage
```python
@dataclass
class LLMMessage:
    response: str        # Generated response
    agent: str           # Agent that generated
    model: str           # Model used
    tokens_used: int     # Token count
```

### Agent Registration
```python
{
    "name": "TroubleshootingAgent",
    "class": TroubleshootingAgent,
    "description": "Handles technical debugging, error analysis, and multi-repository troubleshooting"
}
```

## Message Flow Diagram

```
User Query
    │
    ▼
┌─────────────────┐
│  QueryMessage   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Orchestrator   │
│    Agent        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Chain of        │
│ Responsibility  │
│ Validators      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Intent Agent   │──── Analyzes query
└────────┬────────┘     against registry
         │
         ▼
┌─────────────────┐
│ IntentAgent     │
│ Message         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Target Agent    │──── Specialized
│ (e.g. Trouble-  │     processing
│  shooting)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  LLM Message    │
└────────┬────────┘
         │
         ▼
    User Response
```

## Agent Guidelines

Each agent has a `guidelines.md` file containing:
- Agent's purpose and capabilities
- Response format instructions
- Domain-specific knowledge
- Example interactions

## Implementation Checklist

### Core Framework
- [ ] ActorSystem initialization
- [ ] OrchestratorAgent with troupe pooling
- [ ] Chain of Responsibility validators
- [ ] Message type definitions

### Agents
- [ ] IntentAgent with LLM-based routing
- [ ] OrbitAgent for framework questions
- [ ] TroubleshootingAgent with repo analysis
- [ ] MCPToolsAgent for external tools
- [ ] AgentCodeGenerationAgent

### Services
- [ ] Model adapters (Ollama, OpenAI, Claude)
- [ ] FileService for guideline loading
- [ ] Repo2TextService for code analysis
- [ ] MCPClientService for tool calls

### Integration (Future)
- [ ] HTTP API for llm-api-layer
- [ ] MCP server mode
- [ ] Streaming response support

## Examples

### Starting Orbit
```bash
cd orbit/pratcice
conda activate actorenv
python start.py
```

### Query Processing
```
User: "How do I add a new agent to orbit?"

IntentAgent detects: OrbitAgent (confidence: 0.92)
OrbitAgent loads guidelines, fetches repo docs
Returns: Step-by-step agent creation guide
```

### Adding New Agent
```python
# src/agents/myAgent/__init__.py
class MyAgent(Actor):
    def receiveMessage(self, message, sender):
        if isinstance(message, IntentAgentMessage):
            response = self.process(message.query)
            self.send(sender, LLMMessage(response=response))

# src/agent_registry/__init__.py
registry.register({
    "name": "MyAgent",
    "class": MyAgent,
    "description": "Handles my specific use case"
})
```
