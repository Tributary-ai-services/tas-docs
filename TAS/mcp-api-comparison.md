# MCP Integration: Anthropic vs OpenAI API Comparison

## Overview

Both Anthropic and OpenAI now support the Model Context Protocol (MCP) for connecting AI models to external tools and data sources. This document compares their implementation approaches.

---

## API-Level Comparison

| Aspect | Anthropic | OpenAI |
|--------|-----------|--------|
| **API Endpoint** | Messages API (`/v1/messages`) | Responses API |
| **Parameter** | `mcp_servers` array | `tools` array with `type: "mcp"` |
| **Beta Header** | Required: `anthropic-beta: mcp-client-2025-04-04` | None required |
| **Auth Parameter** | `authorization_token` | `authorization` |
| **Tool Filtering** | `tool_configuration.allowed_tools` | `allowed_tools` directly |
| **Tool Discovery** | Implicit (handled internally) | Explicit `mcp_list_tools` output item |

---

## Request Examples

### Anthropic

```python
import anthropic

client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1000,
    messages=[{"role": "user", "content": "What tools do you have?"}],
    mcp_servers=[{
        "type": "url",
        "url": "https://mcp.example.com/sse",
        "name": "my-server",
        "authorization_token": "YOUR_TOKEN",
        "tool_configuration": {
            "enabled": True,
            "allowed_tools": ["tool_1", "tool_2"]
        }
    }],
    extra_headers={
        "anthropic-beta": "mcp-client-2025-04-04"
    }
)
```

### OpenAI

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="gpt-4o",
    input="What tools do you have?",
    tools=[{
        "type": "mcp",
        "server_label": "my-server",
        "server_url": "https://mcp.example.com/mcp",
        "authorization": "Bearer YOUR_TOKEN",
        "allowed_tools": ["tool_1", "tool_2"]
    }]
)
```

---

## Key Behavioral Differences

### Tool Discovery

- **Anthropic**: Handles tool discovery internally—no separate list step visible in response
- **OpenAI**: Returns explicit `mcp_list_tools` output item showing all imported tools; cached in context for subsequent turns

### Response Content Blocks

- **Anthropic**: Returns `mcp_tool_use` and `mcp_tool_result` blocks
- **OpenAI**: Returns `mcp_call` and `mcp_list_tools` items

### Caching

- **OpenAI**: Explicitly caches tool lists via `mcp_list_tools` item—server not re-queried while in context
- **Anthropic**: Handles caching internally

---

## Supported Transports

| Transport | Anthropic | OpenAI |
|-----------|-----------|--------|
| **HTTP (Streamable)** | ✅ | ✅ (Recommended) |
| **SSE** | ✅ | ✅ (Deprecated) |
| **stdio** | ✅ (via Agent SDK) | ✅ (via Agents SDK) |

---

## SDK Support

| Feature | Anthropic | OpenAI |
|---------|-----------|--------|
| **Agent SDK** | `@anthropic-ai/claude-agent-sdk` | `openai-agents-python` |
| **Custom in-process servers** | `createSdkMcpServer()` | `MCPServerStdio`, `MCPServerStreamableHttp` |
| **Tool helpers** | `tool()` function with Zod schemas | Similar pattern |

---

## OpenAI-Specific Features

1. **Connectors** — Pre-built integrations (Google Calendar, Slack, etc.) via `connector_id`
2. **Apps SDK** — Widget rendering in ChatGPT with `text/html+skybridge` resources
3. **Deep Research Integration** — MCP servers can power ChatGPT's deep research feature

---

## Anthropic-Specific Features

1. **Simpler Integration** — Less boilerplate, internal handling of discovery
2. **Agent SDK** — TypeScript SDK with streaming support and custom tool creation
3. **Claude Code Integration** — Native MCP support in Claude Code CLI

---

## Practical Considerations

### Compatibility

- **Same MCP server works for both APIs** — Streamable HTTP endpoints are consumable by either
- Wire protocol is identical; differences are in API surface

### When to Choose

| Use Case | Recommendation |
|----------|----------------|
| Simple tool integration | Anthropic (less boilerplate) |
| Need visibility into tool discovery | OpenAI (explicit `mcp_list_tools`) |
| Building ChatGPT apps with UI | OpenAI Apps SDK |
| Claude Code / CLI workflows | Anthropic |
| Multi-provider support | Build standard MCP server, works with both |

---

## Resources

- [Anthropic MCP Connector Docs](https://docs.anthropic.com/en/docs/agents-and-tools/mcp-connector)
- [OpenAI MCP Guide](https://platform.openai.com/docs/guides/tools-connectors-mcp)
- [MCP Specification](https://modelcontextprotocol.io/specification)
- [MCP GitHub](https://github.com/modelcontextprotocol)

---

*Last updated: February 2026*
