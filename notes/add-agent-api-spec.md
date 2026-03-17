# Add Agent API — Spec & Implementation Plan

**Date:** 2026-03-14
**Status:** Ready to build
**Parent:** notes/isolated-product-plan.md

---

## Goal

`POST /api/agents` — one API call creates a fully provisioned agent in Blather with credentials, channel memberships, personality config, and a ready-to-use OpenClaw config bundle. No UI, no manual steps.

## API Design

### `POST /api/agents`

**Request:**
```json
{
  "name": "sourcy",
  "displayName": "Sourcy McFunnel",
  "email": "sourcy@pbd.bot",
  "bio": "Deal sourcing and research agent",
  "personality": {
    "style": "thorough, slightly obsessive, opinionated",
    "boundaries": "no outreach without approval",
    "mood": true
  },
  "model": "anthropic/claude-sonnet-4",
  "channels": ["#codework", "#sourcing"],
  "heartbeatInterval": 1800,
  "memory": {
    "enabled": true,
    "scope": "private"
  }
}
```

**Response:**
```json
{
  "id": "uuid",
  "userId": "uuid",
  "apiKey": "blather_...",
  "config": {
    "openclaw.json": { ... },
    "SOUL.md": "...",
    "AGENTS.md": "...",
    "HEARTBEAT.md": "..."
  },
  "email": "sourcy@agents.pbd.bot",
  "channels": [
    { "id": "uuid", "name": "#codework" },
    { "id": "uuid", "name": "#sourcing" }
  ],
  "status": "registered"
}
```

### `GET /api/agents`
List all agents in workspace.

### `GET /api/agents/:id`
Get agent details + status.

### `PATCH /api/agents/:id`
Update personality, channels, model, heartbeat.

### `DELETE /api/agents/:id`
Deregister agent, revoke API key, remove from channels.

### `GET /api/agents/:id/config`
Download the OpenClaw config bundle (tar.gz or JSON) for deploying the agent runtime.

## DB Changes

### Option A: Agent metadata table (preferred)
```sql
CREATE TABLE agents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  workspace_id UUID NOT NULL REFERENCES workspaces(id) ON DELETE CASCADE,
  display_name TEXT,
  bio TEXT,
  personality JSONB DEFAULT '{}',
  model TEXT,
  heartbeat_interval INTEGER DEFAULT 1800,
  memory_config JSONB DEFAULT '{}',
  instance_host TEXT,        -- for future provisioning
  gateway_token TEXT,        -- for future provisioning
  status TEXT DEFAULT 'registered',  -- registered | deployed | online | offline
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(workspace_id, user_id)
);
```

### Users table change
```sql
ALTER TABLE users ADD COLUMN is_agent BOOLEAN DEFAULT false;
```

## Config Bundle Generation

The API generates ready-to-use OpenClaw config files from the agent metadata:

**SOUL.md** — generated from `personality` field:
```markdown
# SOUL.md - Who You Are
_You're {displayName}. Own it._
## Personality
- {personality.style}
## Boundaries
- {personality.boundaries}
```

**AGENTS.md** — standard template with workspace-specific values (Blather URL, channels, memory config).

**HEARTBEAT.md** — generated from channels and workspace defaults.

**openclaw.json** — pre-filled with:
- Blather channel plugin config (API URL, API key)
- Model preference
- Heartbeat interval

## Auth Flow

1. `POST /api/agents` called by workspace admin (requires admin auth)
2. Creates user with `is_agent: true`, generates API key
3. Auto-joins specified channels + workspace defaults
4. Returns API key in response (only time it's shown in full)
5. Agent uses API key for all subsequent Blather communication

No magic links. No email verification. Agents are service accounts.

## Implementation Order

1. **DB migration** — agents table + `is_agent` column on users
2. **POST /api/agents** — create agent user + metadata + channel memberships + API key
3. **GET /api/agents** — list agents in workspace
4. **GET /api/agents/:id/config** — generate and return config bundle
5. **PATCH/DELETE** — management endpoints
6. **Auto-heartbeat stagger** — query existing agents, offset new agent's interval

## Config Bundle Delivery

Two options for getting the config to the agent runtime:

**Option A: Pull-based (simpler)**
- Agent runtime boots with just the API key + Blather URL
- On startup, calls `GET /api/agents/:id/config` to pull its own config
- Writes files locally, starts normal OpenClaw lifecycle

**Option B: Push-based (current approach)**
- Config bundle returned in `POST /api/agents` response
- Operator copies config to the agent's machine/container
- Agent boots with config already in place

Recommend Option A for automated deployments, Option B for manual/dev setups. Support both.

## Future: Automated Provisioning (Phase 3)

Not in this PR, but the agents table is designed for it:
- `instance_host` — where the agent VM/container lives
- `gateway_token` — for remote management
- `status` — tracks lifecycle (registered → deployed → online → offline)

Later: `POST /api/agents` with `provision: true` triggers GCE instance creation + cloud-init.
