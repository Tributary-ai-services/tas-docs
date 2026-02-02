# TAS Agent Builder Design Summary

## Problem Statement

Building an agent builder for TAS that needs to recommend tools/capabilities to users based on their agent descriptions, while presenting a unified view of MCP servers, inline tools, and skills.

---

## Key Design Decisions

### 1. AGENTS.md is NOT What We Need

AGENTS.md is for telling AI coding tools how to work on a codebase (build commands, code style). We need **agent definitions** — specs that define what an agent is, what tools it uses, and how it executes.

**Decision:** Use internal spec, allow import/export to ADL and other formats later.

### 2. Three Capability Types, Unified UI

| Type | Description | API Field |
|------|-------------|-----------|
| **MCP Tools** | Loosely coupled, discovered via servers | `mcp_servers` |
| **Inline Tools** | Tightly coupled, schema defined at call time | `tools` |
| **Skills** | Context/instructions that shape LLM behavior | System prompt injection |

**Decision:** Present all three as "Capabilities" in the UI, distinguished by icons/badges.

### 3. Skills ≠ Tools

Skills extend what an LLM *knows how to do*. Tools extend what an agent *can call*. An agent uses tools; skills teach it *how* to use them well.

---

## Capability Registry Schema

```yaml
capability:
  id: string
  type: mcp_server | inline_tool | skill
  
  metadata:
    name: string
    description: string
    category: string
    publisher: string
    official: boolean
    
  release:
    status: alpha | beta | ga | deprecated | sunset
    version: string
    
  pricing:
    model: free | freemium | paid | enterprise | internal
    
  ratings:
    stars: 1-5
    count: number
    dimensions:
      reliability: number
      performance: number
      documentation: number
      ease_of_use: number
      value: number
      
  functions: [discovery, analysis, presentation, ...]
```

---

## Functional Categories

| Function | Icon | Purpose |
|----------|------|---------|
| **Discovery** | 🔍 | Find and gather information |
| **Extraction** | 📥 | Parse and extract structured data |
| **Analysis** | 📊 | Process, transform, reason over data |
| **Generation** | ✨ | Create new content |
| **Presentation** | 📄 | Format and structure output |
| **Publishing** | 📤 | Deliver and distribute results |
| **Storage** | 💾 | Persist and retrieve state |
| **Orchestration** | 🔄 | Control flow and coordination |
| **Security** | 🔒 | Access control and compliance |

---

## Recommendation Flow

```
User enters agent description
         ↓
Detect intents (competitive_intelligence, reporting, etc.)
         ↓
Extract keywords (competitor, slack, weekly, etc.)
         ↓
Infer needed functions (discovery → analysis → presentation → publishing)
         ↓
Query Neo4j for matching capabilities per function
         ↓
Return grouped recommendations with match reasons
```

---

## Neo4j Graph Model

**Nodes:**
- `Capability` — tools, servers, skills
- `Function` — discovery, analysis, etc.
- `Intent` — competitive_intelligence, reporting, etc.
- `Keyword` — searchable terms
- `Category` — browsing taxonomy

**Key Relationships:**
- `(Capability)-[:HAS_FUNCTION]->(Function)`
- `(Capability)-[:MATCHES_INTENT]->(Intent)`
- `(Capability)-[:COMPLEMENTS]->(Capability)`
- `(Agent)-[:USES]->(Capability)`

---

## API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /agents/recommend-capabilities` | Get recommendations from description |
| `GET /capabilities` | Browse registry |
| `GET /capabilities/{id}/similar` | Find alternatives/complements |
| `GET /capabilities/{id}/also-used` | Collaborative filtering |
| `POST /capabilities/{id}/reviews` | Submit review |
| `GET /capabilities/{id}/ratings` | Get aggregate ratings |

---

## UI Components

1. **Capability Registry Browser** — filterable by type, status, pricing, function
2. **Agent Builder with Recommendations** — grouped by function with match reasons
3. **Real-time Suggestions** — as user types description, show detected intents
4. **Capability Detail View** — ratings, reviews, trust signals, "also used"

---

## Implementation Phases

| Phase | Scope |
|-------|-------|
| **1** | Neo4j schema + Capability CRUD + Registry browser |
| **2** | Intent detection + Function inference + Recommendation API |
| **3** | Ratings/reviews + Collaborative filtering |
| **4** | Agent builder integration + Workflow suggestions |

---

## Open Questions

- How to map to existing tas-agent-builder Go code?
- Argo Workflow compilation from capability selections?
- MCP federation query patterns for 1,535+ servers?
- Multi-tenant capability permissions?

---

## References

- [ADL Spec](https://github.com/nextmoca/adl)
- [Agent Skills](https://agentskills.io/specification)
- [MCP Servers Directory](https://mcpservers.org/)
- [Full Design Doc](./tas-agent-builder-design-session.md)
