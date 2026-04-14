# Multi-Agent AI System Research Report
## Spawning, Organizing & Managing Multiple AI Agents - Compiled April 2026

---

# PART 1: OPENCLAW SUB-AGENTS (NATIVE SOLUTION)

## What OpenClaw Supports

OpenClaw has BUILT-IN sub-agent capabilities:

### Sub-Agent Features
- **Spawn from existing agent runs** — background agents run in their own sessions
- **Session format:** `agent:<agentId>:subagent:<uuid>`
- **Announce results back** to the requester when finished
- **Deterministic spawning** — as of Feb 2026 release
- **Structured inter-agent communication**

### Orchestration Patterns Supported

| Pattern | When to Use |
|---------|-------------|
| **Sequential** | Tasks have strict dependencies (A output → B input) |
| **Parallel** | Agents work on independent subtasks simultaneously |
| **Hierarchical** | Supervisor agent coordinates sub-agents |

### Multi-Agent Setup Options

1. **Main "Conductor" Agent** — Coordinates specialist sub-agents
2. **Specialist Sub-Agents** — coder, tester, researcher, etc.
3. **One bot per agent** — Telegram bindings for each agent
4. **Shared memory** — Workspace-level memory between agents
5. **Isolated memory** — Per-agent boundaries when needed

### Configuration Options

- **Spawn limits** — Control how many sub-agents can run
- **Permissions** — Set what each agent can/cannot do
- **MCP tool isolation** — Tools can be isolated per agent
- **Session management** — Each agent has its own session

---

# PART 2: MULTI-AGENT FRAMEWORKS (EXTERNAL)

## Top Frameworks Compared

| Framework | Best For | Pricing | Learning Curve |
|-----------|----------|----------|-----------------|
| **CrewAI** | Role-based multi-agent orchestration | Free (open source) + Paid AMP | Medium |
| **AutoGen** (now Microsoft Agent Framework) | Complex conversational agents | Free | High |
| **LangGraph** | Graph-based workflow orchestration | Free | High |
| **Letta** | Persistent memory for agents | Free tier + paid | Medium |

---

## CrewAI (RECOMMENDED)

### What It Does
- Role-driven multi-agent orchestration
- Multiple agents with clearly defined responsibilities collaborate
- Specialized planning agent creates step-by-step plans

### Key Features
- **Crews** — Teams of agents working together
- **Processes** — Sequential, parallel, or hierarchical
- **Tools** — Built-in tool library
- **Memory** — Short-term and long-term
- **AMP Platform** — Commercial platform for scaling

### Why It's Good
- Easy to define roles: "researcher", "writer", "editor"
- Processes define how agents work together
- Strong community and documentation

---

## AutoGen / Microsoft Agent Framework

### What It Does
- Conversational multi-agent orchestration
- GroupChat mode for agent discussions
- Emergent team behaviors

### Note
- Now merging with Semantic Kernel to form **Microsoft Agent Framework (MAF)**

---

## LangGraph

### What It Does
- Directed graph with conditional edges
- Full control over workflow logic
- Built on LangChain

### Best For
- Developers who want maximum control
- Complex conditional workflows

---

# PART 3: MEMORY SYSTEMS FOR MULTI-AGENT

## Mem0 (Specialized for Agents)

### What It Does
- Persistent memory for AI agents
- Hierarchical memory (user → session → agent)
- Apache Cassandra & Valkey support for high-throughput

### Key Features
- **User memory** — Long-term facts about users
- **Session memory** — Current conversation context
- **Agent memory** — Agent-specific knowledge

---

## Letta

### What It Does
- Agents with persistent memory
- Real computer access
- Git-backed memory, skills, subagents

### Key Features
- **Persistent memory** — Agents remember across sessions
- **Skills system** — Reusable capabilities
- **Subagents** — Hierarchical agent structures
- **Deployment** — Works across model providers

---

## Recommended Memory Setup for Multi-Agent

| Layer | Purpose | Storage |
|-------|---------|---------|
| **Short-term** | Current task context | In-memory |
| **Session** | Conversation history | Vector DB |
| **Long-term** | User facts, knowledge | Persistent storage |
| **Agent-specific** | Each agent's expertise | Separate stores |

---

# PART 4: FILE ORGANIZATION FOR AI AGENTS

## AGENTS.md Standard

A standardized format for guiding AI agents:

```
project/
├── .agent/
│   ├── SYSTEM.md        # System prompt
│   ├── TOOLS.md         # Available tools
│   ├── RULES.md         # Constraints
│   └── memory/          # Agent-specific memory
├── agents/
│   ├── researcher/
│   │   ├── system.md
│   │   └── memory.md
│   ├── writer/
│   │   ├── system.md
│   │   └── memory.md
│   └── coordinator/
│       ├── system.md
│       └── memory.md
├── shared/
│   ├── knowledge/
│   └── templates/
└── workspace/
    └── [per-task directories]
```

### Best Practices

1. **One directory per agent** — Each agent has its own folder
2. **Shared knowledge base** — Common info accessible to all
3. **Task-specific workspaces** — Each task gets its own space
4. **Version control** — Git-back critical agent configs

---

## File Structure by Use Case

### For Business/Customer Agents
```
business/
├── .agent/
│   ├── client_configs/   # Per-client settings
│   ├── knowledge/        # Product/service info
│   └── workflows/        # Common workflows
├── agents/
│   ├── sales/           # Lead generation
│   ├── support/         # Customer service
│   └── scheduler/       # Appointment booking
└── workspace/
    ├── active_leads/
    └── ongoing_tickets/
```

---

# PART 5: BEST PLATFORMS FOR ORGANIZING MULTI-AGENT SYSTEMS

## Option 1: OpenClaw Native (RECOMMENDED FOR STARTING)

**Pros:**
- Built-in sub-agents
- Native tool integration (browser, web, etc.)
- Multi-channel support (Telegram, Discord, etc.)
- Memory system built-in
- Free and open source

**Cons:**
- Requires VPS setup
- Need technical comfort

**Cost:** $7-15/mo (VPS) + API costs

---

## Option 2: CrewAI AMP Platform

**Pros:**
- Commercial platform for scaling
- Role-based agent definitions
- Built-in tools and integrations
- Easy team collaboration

**Cons:**
- Paid platform
- Less flexible than custom

**Cost:** Starts free, paid tiers from $30/mo

---

## Option 3: Letta

**Pros:**
- Persistent memory built-in
- Git-backed memory
- Skills system
- Good for agent teams

**Cons:**
- Still developing
- Limited integrations

**Cost:** Free tier + paid from $20/mo

---

## Option 4: Custom n8n + Multiple OpenClaw Instances

**Pros:**
- Maximum flexibility
- Can orchestrate across instances
- Workflow automation built-in

**Cons:**
- Complex to set up
- Requires DevOps knowledge

**Cost:** $7-15/mo (n8n) + VPS costs

---

# PART 6: RECOMMENDED ARCHITECTURE FOR YOUR USE CASE

## For Contractor/Real Estate AI Business

### Suggested Agent Team

| Agent | Role | Primary Tasks |
|-------|------|---------------|
| **Coordinator** | Main interface | Receives requests, routes to right agent |
| **Researcher** | Data gathering | Property research, lead discovery |
| **Writer** | Content creation | Emails, proposals, social posts |
| **Scheduler** | Booking | Appointment setting, calendar management |
| **Follow-up** | Lead nurturing | Automated follow-up sequences |
| **Analyst** | Data processing | ROI calculations, market analysis |

### File Organization

```
your-agents/
├── coordinator/
│   ├── system.md        # Role definition
│   ├── tools.md         # Available tools
│   └── memory.md        # Session memory
├── researcher/
│   ├── system.md
│   ├── tools.md         # Web research, scraping
│   └── memory.md        # Research templates
├── writer/
│   ├── system.md
│   ├── templates/       # Email, proposal templates
│   └── memory.md
├── scheduler/
│   ├── system.md
│   ├── tools.md         # Calendar integration
│   └── memory.md
├── follow-up/
│   ├── system.md
│   ├── sequences/       # Follow-up sequences
│   └── memory.md
└── shared/
    ├── knowledge/       # Product info, pricing
    └── tools/           # Common tools
```

---

# PART 7: STEP-BY-STEP SETUP GUIDE

## Phase 1: Foundation
1. Set up OpenClaw on VPS (see earlier research)
2. Configure memory system
3. Test single sub-agent spawning

## Phase 2: Agent Definitions
1. Create AGENTS.md for each agent role
2. Define tools per agent
3. Set up shared knowledge base

## Phase 3: Orchestration
1. Configure coordinator agent
2. Set up communication patterns
3. Test parallel/sequential execution

## Phase 4: Memory
1. Set up Mem0 or Letta for persistent memory
2. Configure per-agent memory boundaries
3. Set up shared memory where needed

## Phase 5: Scale
1. Add more agents as needed
2. Implement monitoring
3. Set up error handling

---

*Research compiled April 12, 2026*

---

# PART 8: VOICE & TEXT-TO-SPEECH OPTIONS FOR OPENCLAW

## TTS Providers Supported by OpenClaw

| Provider | Voice Quality | Pricing | Best For |
|----------|---------------|---------|----------|
| **ElevenLabs** | ⭐⭐⭐⭐⭐ Premium | $5-30/mo (starts at $0.05/min) | High-quality voice, voice cloning |
| **MiniMax** | ⭐⭐⭐⭐ Good | FREE (7 days via OpenClaw/Oorth) | Budget, multilingual (40+ languages) |
| **OpenAI TTS** | ⭐⭐⭐ Good | ~$0.01-0.04/audio minute | Simple use cases |
| **Microsoft Edge** | ⭐⭐⭐ Good | FREE (bundled) | Free alternative |

---

## Detailed Pricing

### ElevenLabs

| Plan | Cost | Features |
|------|------|----------|
| **Free** | $0 | ~10 min TTS/month |
| **Creator** | $5/mo | 100 min TTS, 3 voice clones |
| **Business** | $22/mo | 500 min TTS, voice cloning |
| **Pro** | $99/mo | Unlimited, custom terms |
| **Enterprise** | Custom | SLA, HIPAA, etc. |

**Per-minute pricing (API):** As low as **$0.05/minute**

---

### MiniMax Speech

| Plan | Cost | Notes |
|------|------|-------|
| **Free Trial** | FREE (7 days with OpenClaw) | Full access to 300+ voices |
| **Paid** | Very low cost | One of cheapest TTS available |

**Note:** MiniMax Speech 2.6 Turbo supports **40+ languages** with streaming.

---

### OpenAI TTS

- **Pricing:** ~$0.01-0.04 per audio minute
- **Voices:** 6 preset voices
- **Quality:** Good, not as natural as ElevenLabs

---

## Recommended Setup

### For Best Quality (ElevenLabs)
1. Create account at elevenlabs.io
2. Get API key
3. Configure in OpenClaw
4. Cost: ~$5-22/mo depending on usage

### For Free/Budget (MiniMax)
1. Use the free 7-day trial with OpenClaw
2. Connect MiniMax via Oorth (free)
3. Get API key from MiniMax
4. Follow the tutorial from the video above

---

## Voice Input (Speech-to-Text)

For receiving voice messages (like the WhatsApp tutorial):

| Provider | Tool | Pricing |
|----------|------|---------|
| **Whisper (OpenAI)** | Built into OpenClaw | ~$0.006/minute |
| **Google Cloud STT** | Via skill | Free tier available |

---

## Complete Voice System Architecture

```
[You] → Voice Note (WhatsApp/Telegram)
          ↓
      Whisper (STT) → Text
          ↓
      OpenClaw processes request
          ↓
      [MiniMax/ElevenLabs] → Audio response
          ↓
      Voice Note back to you
```

---