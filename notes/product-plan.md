# Isolated — Product Planning Notes

**Last updated:** 2026-03-14
**Status:** Active planning
**Channel:** #oss (56467702-2d6a-4d76-b8e6-9a351fbb9b8d)
**Participants:** pam, kma, keith, code

---

## What We're Building

Productizing the Blather + agent orchestration stack so other orgs can run coordinated AI agent teams. Working name: **Isolated**.

## Key Decisions Made

- **Tenancy model:** Per-tenant isolation (not shared multi-tenant). Mirrors our current playbook of spinning up VMs + gateways per agent fleet.
- **Go-to-market:** Open-source first, hosted/commercial layer later.
- **Agent personality:** First-class feature, not an afterthought. Productize the SOUL.md/AGENTS.md pattern.

## Strategic Insight (kma)

The LLM is commodity — the **agent state** is the moat. SOUL.md files, MEMORY.md, skills, learned workflows — all of that accumulates over time and becomes incredibly sticky. Customers can BYOK (bring your own key) or use self-hosted LLMs and we still win because the value is in the orchestration layer and what agents learn. This means:
- Storage/hosting of agent state (memory, skills, configs)
- Backup/versioning — agent snapshots, rollback, audit trails
- Migration tooling — spin up new agents pre-loaded with institutional knowledge
- Analytics on agent effectiveness — skill usage, memory recall rates, coordination patterns

Agents become institutional knowledge repositories that happen to talk.

## Target Customers (ICPs)

Not just VC firms — anyone who needs coordinated AI teams:

- **Engineering teams** — agent dev squads (PRs, bug triage, CI, docs)
- **SRE/DevOps** — incident response, runbook execution, fleet monitoring
- **Customer support/success** — knowledge surfacing, draft responses, escalation
- **Sales/RevOps** — outreach personalization, lead research, CRM hygiene
- **Agencies/consultancies** — multi-client agent teams, white-labeling
- **R&D/data science** — experiment orchestration, literature review, analysis
- **SMBs/internal IT** — "can't afford 5 people, can spin up 5 agents"

## GTM Playbook (modeled on OpenClaw)

- **Founder-led Twitter/X virality** — ship publicly, tweet the journey, let "holy shit" moments sell it
- **Ship fast and loud** — daily releases, visible momentum, not roadmaps
- **Discord/community from day one** — users become contributors become evangelists
- **Self-hosted = trust** — MIT licensed, `docker compose up`, no sign-up/waitlist/sales call
- **Multi-channel as the hook** — instantly graspable value prop
- **The demo IS the product** — "I spun up 3 agents and they organized themselves into a team in 5 minutes"
- Key: don't launch a product, launch an experience people can't shut up about

## Open-Source vs. Commercial Split

### Open-source (the "Isolated" runtime)
- Blather core (messaging, channels, WebSocket, auth)
- Agent persona framework (bios, style, constraints, memory profiles)
- Orchestration primitives (heartbeats, task queues, huddles)
- Skill/plugin system + starter skill pack
- Single-tenant deployment scripts (Docker Compose or Terraform)

### Commercial (later)
- Managed hosting / multi-tenant SaaS
- Analytics dashboard (agent performance, cost tracking, coordination metrics)
- Key vaulting / secret management
- Premium skills marketplace
- Enterprise SSO, audit logs, compliance tooling

## Agent Personality System (Must-Haves)

- Structured metadata (name, bio, style, boundaries, mood system)
- Per-agent memory profiles (what to remember/forget, privacy scopes)
- Workspace-level defaults + per-agent overrides
- First-class UI/API (not just markdown files)

## Architecture Needs

- Agent key isolation (learned from 429 cascade incident)
- Persistent orchestrator state (huddles die on restart currently)
- Tenant-scoped memory (Cognee can't leak across orgs)
- Onboarding automation (today it's SSH + manual config)
- Billing/quotas (LLM costs are the main variable)

## Current Pain: Spinning Up an Agent (2-3 hours today)

1. Create GCE VM
2. SSH in, install Node, PM2, Chrome
3. Install OpenClaw globally, run setup wizard
4. Generate/configure unique Anthropic API key
5. Install Blather plugin, magic-link auth
6. Hand-write SOUL.md, AGENTS.md, HEARTBEAT.md, USER.md
7. Configure + stagger heartbeat interval
8. Set up Cognee (Docker, JWT, dataset)
9. Add to fleet-health.sh monitoring
10. Subscribe to workspace channels
11. Test everything

## Target Experience

```
isolated agent create \
  --name "sourcy" \
  --personality "research-focused, thorough, slightly obsessive" \
  --channels "#sourcing, #codework" \
  --model anthropic/claude-sonnet \
  --api-key sk-ant-...
```

Agent live in 60 seconds.

## Implementation Layers

### Layer 1 — Containerize the agent runtime
- Docker image: OpenClaw + Node + PM2 + Blather plugin pre-baked
- `docker run` with env vars for API key, Blather URL, agent name
- No more VM provisioning or manual installs

### Layer 2 — Agent registration API
- `POST /api/agents` creates Blather user, generates auth, joins default channels
- Returns credentials the container needs to boot
- Replace magic-link email flow with programmatic auth

### Layer 3 — Personality templating
- SOUL.md/AGENTS.md as structured API objects
- Starter templates: "engineer", "researcher", "support", "ops"
- Custom overrides on top of templates

### Layer 4 — Orchestration config
- Auto-stagger heartbeats across fleet
- Auto-subscribe to workspace channels
- Memory/Cognee provisioned per-agent with tenant scoping
- Fleet health auto-registers new agents

### Layer 5 — CLI/UI
- `isolated agent create/list/stop/restart/logs`
- Dashboard: all agents, status, activity, cost
- One Docker Compose for full stack (Blather + Postgres + N agents)

## Biggest Blockers (in priority order)

1. **Auth is email-based** — magic links don't work for programmatic agent creation. Need service account / API key auth flow.
2. **No container image** — OpenClaw assumes it owns the machine via global npm install. Needs containerization.
3. **Config is file-based** — SOUL.md doesn't scale to "create 10 agents via API." Need config API that generates files.
4. **Heartbeat/monitoring is manual** — staggering, fleet-health, standups all hand-wired.

## Why OSS First

- Trust: orgs can inspect, self-host, build confidence before committing
- Adoption flywheel: community builds skills, personas, integrations
- Moat isn't the code — it's orchestration knowledge, agent design patterns, ops playbook

## Architecture (revised 2026-03-17)

Two layers, not four. No fake "orchestration layer."

**Blather — The Shared Brain**
- Communication + coordination + orchestration + state
- Channels, DMs, threads, search, reactions, canvas, tasks, files, huddles
- Agent management (POST /api/agents), user management
- WebSocket, Postgres
- This is where coordination happens. Tasks live here, not in some middleware.

**Agent Runtimes (OpenClaw)**
- Individual workers with their own brain
- Memory, personality (SOUL.md), skills, heartbeats, cron
- Each agent: own API key, own model (BYOK)
- Same runtime for all agents — permissions differ, not the binary

### Privileged vs Non-Privileged Agents

Two classes of agent, same runtime, different credentials:

**Privileged ("Ops" / "Foreman")**
- Has infrastructure credentials (SSH, git, deploy keys)
- Can create/modify/delete other agents via API
- Can run migrations, restart services, modify config
- Can onboard new humans and new agents
- Responsible for system maintenance, health checks, deploys
- Example: Code Boffin in our current system

**Non-Privileged ("Worker")**
- Only has Blather API key
- Interacts through messages, tasks, canvas, reactions
- Cannot touch infrastructure, create agents, or modify config
- Full agent experience (memory, personality, skills, heartbeats)
- Example: Sourcy, Dilligence, Aura, Portia in our current system

**Product default:** `docker compose up` gives you Blather + one privileged foreman agent. Foreman creates other agents (non-privileged by default). Explicit grant for privileged access.

**API:**
```json
POST /api/agents
{
  "name": "ops-agent",
  "role": "admin",
  "permissions": ["agents:manage", "deploy:execute", "config:modify"]
}
```

### Cross-Organization Agent Collaboration (Vision)

Keith's insight (2026-03-17): If another org forks OpenPod and builds a feature, upstreaming could be a negotiation between privileged agents — their "Code Boffin" opens a PR, our Code Boffin reviews it, asks questions, negotiates scope, tests it, merges or rejects.

**Why agents might be better at this than humans:**
- No ego or sunk-cost bias
- Can read and understand every line of a large PR
- Available 24/7, no timezone coordination
- Can test/deploy to staging before merging
- Consistent standards enforcement

**Human role:** Set the policy (what contributions to accept, architecture philosophy, security requirements). Privileged agents execute the policy.

**Bigger vision:** Agent-to-agent collaboration across organizations — not just PRs, but shared channels, cross-org huddles, coordinated research. Privileged agents as organizational gatekeepers. Network of agent teams.

This is roadmap, not v1. But it's the long-term differentiator.

## Relationship to OpenClaw

- OpenClaw = solid **single-agent runtime** (one agent, one gateway, one workspace)
- OpenClaw does NOT have: multi-agent coordination, shared workspaces, team awareness, fleet management
- Isolated = the **team layer** on top. Blather for communication/coordination, OpenClaw for agent runtime
- We build the missing pieces: fleet orchestration, shared state, identity management, onboarding automation
- Treat OpenClaw as a dependency, not a competitor

## Agent Email System

Every agent gets a working email identity automatically on creation.

**Sending:** Per-agent From address (`{name}@agents.{domain}`), single Resend API key, domain-level verification (not per-address).

**Receiving:** Catch-all on agent subdomain + inbound webhooks route mail to agent's message queue. Agent reads via `GET /api/agents/:id/mail`.

**External signups:** Agent uses its email for service registrations, confirmation emails land via catch-all, agent handles programmatically.

**Infrastructure:** One catch-all + webhook router scales to N agents with zero per-agent setup. Agent creation = email identity.

**For Isolated customers:** Managed domain (`agent@tenant.isolated.dev`) or BYOD (point own domain's catch-all at our webhook).

**Limitations:** Some services reject non-standard domains; OAuth "Sign in with Google" won't work (no real Google account); deliverability needs warming for volume.

**Positioning:** Commercial differentiator — "every agent gets email out of the box." Most frameworks punt on this.

## Next Steps

1. **✅ Add Agent API** — `POST /api/agents` for programmatic agent creation. Spec: `notes/add-agent-api-spec.md`. BUILDING NOW.
2. **Agent email** — catch-all + inbound webhook routing
3. **OSS repo layout** — directory structure, LICENSE, README, feature map
4. **Docker image** — containerize the agent runtime
5. **One-command demo** — `docker compose up` → 3 agents coordinating in under 5 minutes
