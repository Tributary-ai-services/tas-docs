# TAS Agent Builder Design Session

> **Date:** January 30, 2025  
> **Context:** Design discussion for TAS Agent Builder capability registry, recommendations, and workflow builder  
> **Repository:** https://github.com/Tributary-ai-services/tas-agent-builder/tree/init

---

## Table of Contents

1. [Background: AGENTS.md vs Agent Definitions](#background-agentsmd-vs-agent-definitions)
2. [Agent Definition Specs Landscape](#agent-definition-specs-landscape)
3. [Key Conceptual Distinctions](#key-conceptual-distinctions)
4. [Capability Types Model](#capability-types-model)
5. [Unified Capability Registry](#unified-capability-registry)
6. [Functional Categories Taxonomy](#functional-categories-taxonomy)
7. [Neo4j Graph Model](#neo4j-graph-model)
8. [Recommendation API](#recommendation-api)
9. [Reviews & Ratings System](#reviews--ratings-system)
10. [UI Wireframes](#ui-wireframes)
11. [Next Steps](#next-steps)

---

## Background: AGENTS.md vs Agent Definitions

### What AGENTS.md Actually Is

AGENTS.md is essentially "a README for agents" — a dedicated, predictable place to provide context and instructions to help AI **coding agents** work on your project. It's designed for tools like Claude Code, Cursor, GitHub Copilot, etc. to understand:

- Build/test commands (`pnpm test`, `make build`)
- Code style and conventions
- Project structure and gotchas
- Git workflows and PR guidelines

README.md files are for humans; AGENTS.md complements this by containing the extra, sometimes detailed context coding agents need that might clutter a README or aren't relevant to human contributors.

### Why It's Wrong for TAS

AGENTS.md tells AI coding tools **how to work on your codebase** — run these tests, follow these conventions, don't touch these files. The successful ones put commands early, include flags and options, show code examples for styling, and set clear boundaries about what the AI should never touch.

For TAS, we need something entirely different:

| AGENTS.md | TAS Agent/Workflow Builder |
|-----------|---------------------------|
| Instructions *to* AI coding tools | Definitions *of* AI agent workflows |
| Helps Cursor/Claude Code work on *your code* | Orchestrates agent execution via Argo |
| Static project guidance | Dynamic, executable workflow specs |
| Lives in repo root | Lives in your platform as deployable artifacts |

**Decision:** Stick with internal spec for now, allow imports/exports to external formats later.

---

## Agent Definition Specs Landscape

### 1. ADL (Agent Definition Language) — nextmoca

**Most aligned with enterprise needs.**

ADL is a vendor-neutral, declarative standard for defining AI agents, including their tools, LLM settings, RAG inputs, permissions, and dependencies.

ADL covers:
- Agent identity (name, description, role, owner, version)
- LLM configuration (provider, model, temperature, max tokens)
- Tools and capabilities (functions the agent can call, parameters, types, descriptions)
- Retrieval inputs (RAG)
- Permissions and boundaries (file read/write allow lists, network policies, sandbox constraints)
- Dependencies (required packages with optional version pinning)
- Lifecycle/audit metadata

**Example:**
```json
{
  "name": "campaign_image_generator",
  "description": "Generate a 1024x1024 marketing image from a creative brief.",
  "role": "Creative Producer",
  "llm": "openai",
  "llm_settings": {
    "temperature": 0,
    "max_tokens": 4096
  },
  "tools": [
    {
      "name": "generate_campaign_image",
      "description": "Generate a high-quality image from a prompt.",
      "parameters": [
        { "name": "prompt", "type": "string", "required": true }
      ],
      "invocation": { "type": "python_function" }
    }
  ],
  "rag": [],
  "permissions": { }
}
```

**Gap:** ADL doesn't have an `mcpServers` concept yet — would need extension for TAS federation.

**Repo:** https://github.com/nextmoca/adl

### 2. Agent Skills (SKILL.md) — Anthropic/GitHub Standard

Skills are **NOT agent definitions** — they're context/instructions that shape agent behavior. Skills extend the LLM pipeline that an agent would use.

SKILL.md follows a two-part structure — YAML frontmatter and content. The frontmatter configures HOW the skill runs (permissions, model, metadata), while the markdown content tells Claude WHAT to do.

```yaml
---
name: pdf-processing
description: Extract text and tables from PDF files, fill forms, merge documents.
license: Apache-2.0
metadata:
  author: example-org
  version: "1.0"
allowed-tools: "Bash, Read"
---

# PDF Processing Instructions
...detailed instructions here...
```

Agent Skills is an open standard that enables portability across different AI agents.

### 3. Open Agent Specification (Agent Spec)

Agent Spec is a declarative, framework-agnostic language for defining agents, their workflows, and building blocks ("components"). Components include agents, flows (workflows), nodes (LLMNode, ToolNode), tools, and future extensions for memory and planning modules.

### Comparison Matrix

| Spec | Agent Definition | Workflow/Orchestration | Tools/MCP | Governance | Maturity |
|------|-----------------|----------------------|-----------|------------|----------|
| **ADL (nextmoca)** | ✅ Strong | ❌ Explicit non-goal | ✅ Tool schemas | ✅ Permissions, audit | Early (v0.1) |
| **Agent Skills** | ✅ Instructions | ❌ Not covered | ✅ allowed-tools | ⚠️ Basic | Production (Anthropic) |
| **Agent Spec** | ✅ Strong | ✅ Flows/nodes | ✅ ToolNode | ⚠️ Basic | Research stage |

---

## Key Conceptual Distinctions

### Skills vs Agents

| Concept | What It Is | Analogy |
|---------|-----------|---------|
| **Skill** | Runtime context injection | A reference manual you hand someone |
| **Agent** | The defined entity | The person holding the manual |

An agent might *use* skills as part of its execution, but the skill doesn't define the agent:

```
Agent: "Research Analyst"
  ├── LLM: claude-sonnet-4-20250514
  ├── Tools: [web-search, document-reader]
  ├── Permissions: {network: allowed, filesystem: read-only}
  └── Skills loaded at runtime:
        ├── citation-formatting
        └── academic-writing-style
```

**ADL** is for the "what is this agent" contract. **Skills** are an optional "how does the LLM behave during execution" layer.

### MCP vs Tools

MCP is the **protocol**, not a tool. It's the transport layer that standardizes how tools (and resources, and prompts) are exposed to LLMs.

| Layer | What It Is | Example |
|-------|-----------|---------|
| **Tool** | A specific capability | "web-search", "read-file", "query-postgres" |
| **MCP Server** | A service that exposes tools via the protocol | Your 1,535 federated servers |
| **MCP (Protocol)** | The standardized interface for discovery + invocation | Like HTTP is to REST APIs |

### Inline Tools vs MCP Tools (API Level)

At the API level, they're distinct parameters:

**Inline Tools (tightly coupled)**
```json
{
  "model": "claude-sonnet-4-20250514",
  "tools": [
    {
      "name": "web_search",
      "description": "Search the web",
      "input_schema": {
        "type": "object",
        "properties": {
          "query": { "type": "string" }
        }
      }
    }
  ],
  "messages": [...]
}
```

**MCP Servers (loosely coupled)**
```json
{
  "model": "claude-sonnet-4-20250514",
  "mcp_servers": [
    { "uri": "mcp://search.internal" }
  ],
  "messages": [...]
}
```

Two different fields. Inline tools are schema-defined at call time; MCP servers are references where tools are discovered dynamically.

---

## Capability Types Model

Three distinct capability types need unified presentation:

| Type | What It Is | Coupling | Discovery |
|------|-----------|----------|-----------|
| **Inline Tools** | Schema-defined functions passed at call time | Tight | Static (you define it) |
| **MCP Tools** | Tools exposed via MCP servers | Loose | Dynamic (server advertises) |
| **Skills** | Context/instructions that shape agent behavior | N/A (not a tool) | Static (loaded into prompt) |

### Internal Model (Combined in UI)

```yaml
agent:
  name: research-analyst
  
  # Tightly coupled - schema defined here
  inlineTools:
    - name: custom-calculator
      description: "Domain-specific calculation"
      inputSchema:
        type: object
        properties:
          expression: { type: string }
  
  # Loosely coupled - discovered via MCP
  mcpServers:
    - uri: mcp://search.tas.internal
    - uri: mcp://docs.tas.internal
    
  # Knowledge/behavior extensions
  skills:
    - citation-formatting
    - academic-writing
```

---

## Unified Capability Registry

### Registry Entry Schema

```yaml
capability:
  id: "firecrawl-mcp"
  type: mcp_server  # | inline_tool | skill
  
  metadata:
    name: "Firecrawl"
    description: "Web scraping and search"
    category: "Web Scraping"
    publisher: "firecrawl.dev"
    official: true
    
  release:
    status: ga          # alpha | beta | ga | deprecated | sunset
    version: "2.1.0"
    releasedAt: "2025-01-15"
    supportedUntil: null  # for deprecated/sunset
    
  pricing:
    model: paid          # free | freemium | paid | enterprise | internal
    tier: usage          # flat | usage | tiered | custom
    currency: USD
    details:
      free_quota: 1000   # requests/month
      overage_per_unit: 0.002
      unit: "request"
    billingUrl: "https://firecrawl.dev/pricing"
    
  ratings:
    aggregate:
      stars: 4.8           # 1-5 scale
      count: 342           # total reviews
      distribution:
        5: 280
        4: 45
        3: 12
        2: 3
        1: 2
        
    dimensions:
      reliability: 4.9
      performance: 4.7
      documentation: 4.5
      ease_of_use: 4.8
      value: 4.3
      
    sentiment:
      recommended_pct: 96
    
  metrics:
    installs: 12500
    latency_p50_ms: 120
    latency_p99_ms: 450
    success_rate: 0.994
    
  functions:           # functional classification
    - discovery
    - extraction
```

### Status Definitions

| Status | Badge | Meaning | SLA |
|--------|-------|---------|-----|
| **Alpha** | `α` | Experimental, expect breaking changes | None |
| **Beta** | `β` | Feature complete, stabilizing | Best effort |
| **GA** | ✓ | Production ready | Per publisher |
| **Deprecated** | ⚠️ | Still works, migration recommended | Limited |
| **Sunset** | ⛔ | End of life date set | None after date |

### Pricing Models

| Model | Icon | Meaning |
|-------|------|---------|
| **Free** | ✓ | No cost |
| **Freemium** | ✓/💰 | Free tier + paid overage |
| **Paid** | 💰 | Pay-per-use or subscription |
| **Enterprise** | 🏢 | Requires license/contract |
| **Internal** | 🔒 | TAS-internal, no external cost |

---

## Functional Categories Taxonomy

```yaml
capability_functions:
  
  discovery:
    label: "Discovery"
    icon: "🔍"
    description: "Find and gather information"
    subtypes:
      - web_search
      - web_scraping
      - api_query
      - database_search
      - document_retrieval
      - knowledge_base
      
  extraction:
    label: "Extraction"
    icon: "📥"
    description: "Parse and extract structured data"
    subtypes:
      - text_extraction
      - table_extraction
      - entity_extraction
      - metadata_extraction
      
  analysis:
    label: "Analysis"
    icon: "📊"
    description: "Process, transform, and reason over data"
    subtypes:
      - data_transformation
      - statistical_analysis
      - comparison
      - sentiment_analysis
      - trend_detection
      - summarization
      
  generation:
    label: "Generation"
    icon: "✨"
    description: "Create new content"
    subtypes:
      - text_generation
      - image_generation
      - code_generation
      - structured_data
      
  presentation:
    label: "Presentation"
    icon: "📄"
    description: "Format and structure output"
    subtypes:
      - report_formatting
      - visualization
      - template_rendering
      - document_creation
      
  publishing:
    label: "Publishing"
    icon: "📤"
    description: "Deliver and distribute results"
    subtypes:
      - messaging          # slack, email, sms
      - file_storage       # gdrive, s3, dropbox
      - document_management # notion, confluence
      - crm_update         # salesforce, hubspot
      - notification
      
  storage:
    label: "Storage"
    icon: "💾"
    description: "Persist and retrieve state"
    subtypes:
      - database
      - vector_store
      - cache
      - file_system
      
  orchestration:
    label: "Orchestration"
    icon: "🔄"
    description: "Control flow and coordination"
    subtypes:
      - scheduling
      - triggers
      - webhooks
      - human_in_loop
      - approval_gates
      
  integration:
    label: "Integration"
    icon: "🔗"
    description: "Connect to external systems"
    subtypes:
      - authentication
      - api_gateway
      - data_sync
      
  security:
    label: "Security"
    icon: "🔒"
    description: "Access control and compliance"
    subtypes:
      - pii_detection
      - redaction
      - encryption
      - audit_logging
```

### Intent Detection & Mapping

```yaml
intents:
  
  competitive_intelligence:
    patterns:
      - "competitor"
      - "competitive analysis"
      - "market research"
      - "pricing intelligence"
      - "competitor pricing"
    typical_functions:
      - discovery: 0.9
      - analysis: 0.8
      - presentation: 0.7
      - publishing: 0.6
      - scheduling: 0.5
      
  content_creation:
    patterns:
      - "write"
      - "create content"
      - "blog post"
      - "social media"
      - "marketing copy"
    typical_functions:
      - generation: 0.9
      - discovery: 0.5
      - presentation: 0.7
      - publishing: 0.8
      
  data_pipeline:
    patterns:
      - "ETL"
      - "sync data"
      - "data pipeline"
      - "import"
      - "export"
    typical_functions:
      - extraction: 0.9
      - analysis: 0.6
      - storage: 0.9
      - orchestration: 0.7
      
  customer_support:
    patterns:
      - "support"
      - "helpdesk"
      - "ticket"
      - "customer question"
    typical_functions:
      - discovery: 0.8
      - generation: 0.7
      - publishing: 0.6
      - storage: 0.5
      
  reporting:
    patterns:
      - "report"
      - "weekly summary"
      - "dashboard"
      - "metrics"
      - "KPI"
    typical_functions:
      - discovery: 0.7
      - analysis: 0.9
      - presentation: 0.9
      - publishing: 0.7
      - scheduling: 0.6
```

---

## Neo4j Graph Model

### Node Types

```cypher
// Capability node
(:Capability {
  id: "firecrawl-mcp",
  name: "Firecrawl",
  type: "mcp_server",        // mcp_server | inline_tool | skill
  description: "Web scraping and search capabilities",
  stars: 4.8,
  review_count: 342,
  status: "ga",
  pricing_model: "freemium"
})

// Function classification
(:Function {
  id: "discovery",
  label: "Discovery",
  icon: "🔍"
})

(:Subfunction {
  id: "web_scraping",
  label: "Web Scraping"
})

// Category (for browsing)
(:Category {
  id: "web-scraping",
  label: "Web Scraping"
})

// Keywords for matching
(:Keyword {
  term: "competitor"
})

// Intent patterns
(:Intent {
  id: "competitive_intelligence",
  label: "Competitive Intelligence",
  patterns: ["competitor", "competitive", "market research", "pricing intelligence"]
})
```

### Relationships

```cypher
// Capability relationships
(c:Capability)-[:HAS_FUNCTION]->(f:Function)
(c:Capability)-[:HAS_SUBFUNCTION]->(sf:Subfunction)
(c:Capability)-[:IN_CATEGORY]->(cat:Category)
(c:Capability)-[:TAGGED_WITH]->(k:Keyword)
(c:Capability)-[:MATCHES_INTENT]->(i:Intent)
(c:Capability)-[:COMPLEMENTS]->(c2:Capability)
(c:Capability)-[:ALTERNATIVE_TO]->(c2:Capability)
(c:Capability)-[:UPGRADES]->(c2:Capability)

// Intent relationships
(i:Intent)-[:TYPICALLY_NEEDS]->(f:Function)
(i:Intent)-[:COMMONLY_USES]->(c:Capability)

// Usage patterns from platform
(a:Agent)-[:USES]->(c:Capability)
(u:User)-[:INSTALLED]->(c:Capability)
(w:Workflow)-[:INCLUDES_STEP {order: 1}]->(c:Capability)
```

### Recommendation Query

```cypher
// Given: user description analyzed into intents and keywords
// Example: intents = ["competitive_intelligence", "reporting"]
//          keywords = ["competitor", "pricing", "weekly", "report", "slack"]
//          functions_needed = ["discovery", "analysis", "presentation", "publishing", "scheduling"]

// Step 1: Find capabilities matching intents
MATCH (c:Capability)-[:MATCHES_INTENT]->(i:Intent)
WHERE i.id IN $intents
WITH c, count(i) as intent_matches

// Step 2: Boost by keyword matches
OPTIONAL MATCH (c)-[:TAGGED_WITH]->(k:Keyword)
WHERE k.term IN $keywords
WITH c, intent_matches, count(k) as keyword_matches

// Step 3: Get function classification
MATCH (c)-[:HAS_FUNCTION]->(f:Function)
WHERE f.id IN $functions_needed

// Step 4: Factor in quality signals
WITH c, f, intent_matches, keyword_matches,
     c.stars as quality,
     c.review_count as popularity

// Step 5: Boost by collaborative filtering (similar agents use this)
OPTIONAL MATCH (similar:Agent)-[:USES]->(c)
WHERE similar.description_embedding IS NOT NULL
  AND gds.similarity.cosine(similar.description_embedding, $description_embedding) > 0.7
WITH c, f, intent_matches, keyword_matches, quality, popularity,
     count(similar) as similar_agent_usage

// Step 6: Score and rank
WITH c, f,
     (intent_matches * 3.0 + 
      keyword_matches * 2.0 + 
      quality * 1.5 + 
      log(popularity + 1) * 0.5 +
      similar_agent_usage * 2.0) as score

ORDER BY f.id, score DESC

// Step 7: Return grouped by function
RETURN f.id as function,
       f.label as function_label,
       f.icon as function_icon,
       collect({
         id: c.id,
         name: c.name,
         type: c.type,
         description: c.description,
         stars: c.stars,
         status: c.status,
         pricing: c.pricing_model,
         score: score,
         match_reason: CASE 
           WHEN intent_matches > 0 THEN "Matches your intent"
           WHEN keyword_matches > 0 THEN "Keyword match"
           ELSE "Popular for similar agents"
         END
       })[0..3] as capabilities  // top 3 per function
```

---

## Recommendation API

### Recommend Capabilities from Description

```yaml
# POST /api/v1/agents/recommend-capabilities
# Authorization: Bearer <user_token>

request:
  body:
    description: "Research competitor pricing and product changes weekly. Analyze trends and generate a report for the sales team via Slack."
    selected_capabilities: []       # optional pre-selected
    excluded_capabilities: []       # optional exclusions
    functions_filter: null          # optional limit to specific functions

response:
  200:
    analysis:
      detected_intents:
        - id: "competitive_intelligence"
          confidence: 0.92
        - id: "reporting"
          confidence: 0.85
          
      extracted_keywords:
        - "competitor"
        - "pricing"
        - "weekly"
        - "report"
        - "sales"
        - "slack"
        
      inferred_functions:
        - id: "discovery"
          relevance: 0.95
          reason: "Need to gather competitor data"
        - id: "analysis"
          relevance: 0.88
          reason: "Trend analysis mentioned"
        - id: "presentation"
          relevance: 0.82
          reason: "Report generation needed"
        - id: "publishing"
          relevance: 0.90
          reason: "Slack delivery specified"
        - id: "orchestration"
          relevance: 0.75
          reason: "Weekly schedule implied"
          
    recommendations:
      - function: "discovery"
        label: "Discovery"
        icon: "🔍"
        capabilities:
          - id: "firecrawl-mcp"
            name: "Firecrawl"
            type: "mcp_server"
            match_reason: "Best for scraping competitor sites"
            stars: 4.8
            status: "ga"
            pricing: "freemium"
            score: 0.94
            
          - id: "exa-search"
            name: "Exa Search"
            type: "mcp_server"
            match_reason: "Semantic search for market data"
            stars: 4.7
            status: "ga"
            pricing: "paid"
            score: 0.89
            
      - function: "analysis"
        label: "Analysis"
        icon: "📊"
        capabilities:
          - id: "competitive-analysis-skill"
            name: "Competitive Analysis"
            type: "skill"
            match_reason: "Framework for competitor comparison"
            stars: 4.6
            status: "ga"
            pricing: "free"
            score: 0.91
            
      - function: "publishing"
        label: "Publishing"
        icon: "📤"
        capabilities:
          - id: "slack-mcp"
            name: "Slack MCP"
            type: "mcp_server"
            match_reason: "Directly mentioned in description"
            stars: 4.8
            status: "ga"
            pricing: "free"
            score: 0.98
            
    suggested_workflow:
      description: "Based on your description, here's a typical flow:"
      steps:
        - order: 1
          function: "orchestration"
          action: "Trigger weekly on Monday 9am"
        - order: 2
          function: "discovery"
          action: "Scrape competitor pricing pages"
        - order: 3
          function: "analysis"
          action: "Compare to previous week, identify changes"
        - order: 4
          function: "presentation"
          action: "Generate formatted report"
        - order: 5
          function: "publishing"
          action: "Post to #sales-intel Slack channel"
```

### Similar Capabilities

```yaml
# GET /api/v1/capabilities/{capability_id}/similar

response:
  200:
    similar:
      - capability_id: "apify-mcp"
        similarity_score: 0.89
        relationship: alternative     # alternative | complement | upgrade
        comparison:
          shared_categories: ["Web Scraping"]
          differentiators:
            - "Apify has built-in proxy rotation"
            - "Firecrawl has better JS rendering"
          pricing_comparison:
            this: "$0.002/req"
            other: "$0.005/req (includes proxy)"
            
      - capability_id: "document-reader"
        similarity_score: 0.72
        relationship: complement
        comparison:
          workflow_pattern: "Often used together: scrape → read"
          shared_users_pct: 67
```

### Also Used Widget

```yaml
# GET /api/v1/capabilities/{capability_id}/also-used

response:
  200:
    also_installed:
      - capability_id: "document-reader"
        co_occurrence_pct: 67
        correlation: 0.82
        
    commonly_paired_in_agents:
      - capability_id: "markdown-formatter"
        pairing_pct: 58
        
    commonly_paired_in_workflows:
      - capability_id: "email-sender"
        pattern: "scrape → process → notify"
        pairing_pct: 34
```

---

## Reviews & Ratings System

### Review Schema

```yaml
reviews:
  - id: "rev_abc123"
    author:
      id: "usr_jane"
      display: "jane@acme.corp"
      verified: true
      badges: ["power_user", "early_adopter"]
    stars: 5
    title: "Rock solid for production scraping"
    body: "Been using this for 6 months across 3 agents..."
    dimensions:
      reliability: 5
      performance: 5
      documentation: 4
    helpful_count: 47
    createdAt: "2025-01-10T09:15:00Z"
    response:
      author:
        id: "pub_firecrawl"
        display: "firecrawl-team"
        is_publisher: true
      body: "Thanks for the kind words!"
      createdAt: "2025-01-11T10:00:00Z"
```

### Rating Dimensions by Capability Type

| Dimension | MCP Server | Inline Tool | Skill |
|-----------|-----------|-------------|-------|
| **Reliability** | ✓ | — | — |
| **Performance** | ✓ | ✓ | — |
| **Documentation** | ✓ | ✓ | ✓ |
| **Ease of Use** | ✓ | ✓ | ✓ |
| **Value** | ✓ (if paid) | ✓ (if paid) | ✓ (if paid) |
| **Accuracy** | ✓ | ✓ | ✓ |
| **Token Efficiency** | — | — | ✓ |
| **Output Quality** | — | — | ✓ |

### Review API

```yaml
# POST /api/v1/capabilities/{capability_id}/reviews
request:
  body:
    stars: 5
    title: "Rock solid"
    body: "Been using this..."
    dimensions:
      reliability: 5
      performance: 5
    anonymous: false

# GET /api/v1/capabilities/{capability_id}/reviews?sort=helpful&limit=20

# POST /api/v1/reviews/{review_id}/helpful
request:
  body:
    helpful: true

# POST /api/v1/reviews/{review_id}/response  (publisher only)
request:
  body:
    body: "Thanks for the feedback!"

# POST /api/v1/reviews/{review_id}/flag
request:
  body:
    reason: spam
    details: "This looks like a competitor..."
```

### Review Eligibility Policy

```yaml
reviewPolicy:
  eligibility:
    requireUsage: true
    minUsageCount: 3
    minUsageDays: 7
    
  submission:
    requireStars: true
    requireTitle: true
    minBodyLength: 50
    maxBodyLength: 2000
    
  moderation:
    autoFlag:
      - profanity
      - spam_patterns
      - competitor_mention
```

---

## UI Wireframes

### Capability Registry Browser

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Capability Registry                [Filter ▾] [Sort ▾] [Status ▾] [💰▾]│
├─────────────────────────────────────────────────────────────────────────┤
│ [All] [MCP Servers] [Tools] [Skills]                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ 🔌 Firecrawl MCP                    ⭐ 4.8   GA    💰 Pay-per-use      │
│    Web scraping and search                        $0.002/req           │
│    Tools: scrape, search, crawl                              [+ Add]   │
│                                                                         │
│ 📘 Code Review                      ⭐ 4.9   GA    ✓ Free              │
│    Comprehensive PR review workflow               Official             │
│    Requires: git access                                    [+ Install] │
│                                                                         │
│ 🔌 Experimental SQL Agent           ⭐ 3.2   β     ✓ Free              │
│    Natural language to SQL                        Community            │
│    ⚠️ Beta - may have breaking changes                      [+ Add]   │
│                                                                         │
│ 🔌 Capital IQ MCP                   ⭐ 4.7   GA    🏢 Enterprise       │
│    Financial data and analytics                   License required     │
│    Tools: financials, estimates, ratios                    [Request]   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Agent Builder with Recommendations

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Create New Agent                                                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ Name: Competitor Intelligence Agent                                     │
│                                                                         │
│ Description:                                                            │
│ ┌─────────────────────────────────────────────────────────────────────┐│
│ │ Research competitor pricing and product changes weekly. Analyze     ││
│ │ trends and generate a report for the sales team via Slack.          ││
│ └─────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│                                                      [Suggest Tools →] │
└─────────────────────────────────────────────────────────────────────────┘

                                    ▼

┌─────────────────────────────────────────────────────────────────────────┐
│ Recommended Capabilities                              [Edit Description]│
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ 🔍 DISCOVERY                                                            │
│ ├─ 🔌 Firecrawl           ⭐4.8  "scrape competitor sites"    [+ Add]  │
│ ├─ 🔌 Exa Search          ⭐4.7  "semantic web search"        [+ Add]  │
│ └─ 🔌 SimilarWeb MCP      ⭐4.5  "traffic & market data"      [+ Add]  │
│                                                                         │
│ 📊 ANALYSIS                                                             │
│ ├─ 📘 Competitive Analysis ⭐4.6  "framework for comparison"  [+ Add]  │
│ └─ 🔌 Pandas MCP          ⭐4.4  "data transformation"        [+ Add]  │
│                                                                         │
│ 📄 PRESENTATION                                                         │
│ ├─ 📘 Report Writing      ⭐4.7  "structured business reports" [+ Add] │
│ └─ 🔌 Chart Generator     ⭐4.3  "visualizations"             [+ Add]  │
│                                                                         │
│ 📤 PUBLISHING                                                           │
│ ├─ 🔌 Slack MCP           ⭐4.8  "send to Slack channels"     [+ Add]  │
│ └─ 🔌 Google Docs MCP     ⭐4.6  "create/update docs"         [+ Add]  │
│                                                                         │
│ ⏰ SCHEDULING                                                           │
│ └─ 🔌 Cron Trigger        ⭐4.5  "weekly schedule"            [+ Add]  │
│                                                                         │
│ ─────────────────────────────────────────────────────────────────────  │
│ Selected (3): Firecrawl, Report Writing, Slack MCP      [Continue →]   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Real-time Suggestion (As User Types)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Description:                                                            │
│ ┌─────────────────────────────────────────────────────────────────────┐│
│ │ Research competitor pricing and send weekly report to Slack|        ││
│ └─────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│ 💡 Detected: Competitive Intelligence + Reporting                       │
│    Suggested flow:                                                      │
│    ⏰ Weekly → 🔍 Scrape → 📊 Analyze → 📄 Format → 📤 Slack            │
│                                                                         │
│    [View Recommended Tools]                                             │
│                                                                         │
│    ✓ Slack detected — auto-added Slack MCP                             │
└─────────────────────────────────────────────────────────────────────────┘
```

### Capability Detail View with Ratings

```
┌─────────────────────────────────────────────────────────────────────────┐
│ 🔌 Firecrawl MCP                                                        │
│    Web scraping and search                                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│ ★★★★★ 4.8  (342 reviews)                    96% recommended            │
│ ████████████████████░░░░                                                │
│                                                                         │
│ Reliability   ★★★★★ 4.9    Performance    ★★★★★ 4.7                    │
│ Documentation ★★★★★ 4.5    Ease of Use   ★★★★★ 4.8                    │
│ Value         ★★★★☆ 4.3                                                │
│                                                                         │
│ ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│ ★★★★★  280 ████████████████████████████████████                        │
│ ★★★★☆   45 ██████                                                       │
│ ★★★☆☆   12 ██                                                           │
│ ★★☆☆☆    3 ░                                                            │
│ ★☆☆☆☆    2 ░                                                            │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│ Trust & Verification                                                    │
│                                                                         │
│ ✓ Official          Publisher verified by TAS                          │
│ ✓ Security Audit    Passed TAS security review 2025-01                 │
│ ✓ SLA Backed        99.9% uptime guarantee                             │
│                                                                         │
│ Used by 47 agents in your organization                                 │
│ Used by 1,240 agents across TAS platform                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Next Steps

### Missing From This Design

1. **Current codebase integration** — Need to map this design to existing tas-agent-builder code structure
2. **Argo Workflow compilation** — How capability selections compile to Argo WorkflowTemplates
3. **MCP federation integration** — How to query/filter against 1,535+ servers
4. **Tenant/space scoping** — How capabilities are permissioned per tenant
5. **Cost attribution model** — Full tracking from agent execution to capability costs

### Suggested Implementation Order

1. **Phase 1: Capability Registry**
   - Neo4j schema for capabilities, functions, intents
   - Basic CRUD API for capabilities
   - Registry browser UI

2. **Phase 2: Recommendation Engine**
   - Intent detection from description
   - Function inference
   - Neo4j recommendation queries
   - Real-time suggestion API

3. **Phase 3: Ratings & Reviews**
   - Review submission/moderation
   - Aggregate ratings
   - "Also used" collaborative filtering

4. **Phase 4: Agent Builder Integration**
   - Wire recommendations into agent creation flow
   - Capability selection UI
   - Workflow suggestion

---

## References

- **ADL (Agent Definition Language):** https://github.com/nextmoca/adl
- **Agent Skills Spec:** https://agentskills.io/specification
- **MCP Servers Directory:** https://mcpservers.org/
- **Claude Skills Documentation:** https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- **TAS Agent Builder Repo:** https://github.com/Tributary-ai-services/tas-agent-builder/tree/init
