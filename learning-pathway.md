# Learning Pathway

A structured guide to mastering Hermes Agent, from first install to advanced multi-agent systems.

Based on the [official learning path](https://hermes-agent.nousresearch.com/docs/getting-started/learning-path) but expanded with practical exercises and context.

> **Visual learner?** Open [roadmap.html](roadmap.html) for an interactive node-graph version of this pathway.

---

## Level 1: Getting Started

*You have Hermes installed and can hold a basic conversation.*

### Install & Verify

```bash
# Install
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# Interactive setup (model, provider, tools)
hermes setup

# Health check
hermes doctor
```

### Your First Conversation

```bash
# Start chatting
hermes

# Or a one-shot query
hermes chat -q "Explain how Hermes skills work"
```

### Key Concepts to Understand

| Concept | What | Where |
|---------|------|-------|
| **config.yaml** | Main settings file at `~/.hermes/config.yaml` | [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) |
| **.env** | API keys and secrets at `~/.hermes/.env` | [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) |
| **Providers** | Which LLM API to use (OpenRouter, Anthropic, etc.) | [Providers](https://hermes-agent.nousresearch.com/docs/integrations/providers) |
| **Toolsets** | Groups of tools the agent can use | [Tools](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools) |

### Practice

- [ ] Run `hermes setup` and configure at least one provider
- [ ] Have a multi-turn conversation in the CLI
- [ ] Try `/help` to see all slash commands
- [ ] Run `hermes doctor` and fix any warnings

### Recommended Reading

- [Installation](https://hermes-agent.nousresearch.com/docs/getting-started/installation)
- [Quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart)

**Time:** ~30 minutes

---

## Level 2: Core Skills

*You can configure Hermes, switch models, and use the built-in tools effectively.*

### Configuration

```bash
# View config
hermes config

# Edit config
hermes config edit

# Set specific values
hermes config set model.default anthropic/claude-sonnet-4
hermes config set approvals.mode smart
```

### Models & Providers

Hermes supports 20+ providers. Switch freely:

```bash
# Interactive model picker
hermes model

# Per-query override
hermes chat -m anthropic/claude-sonnet-4 -q "Explain transformers"
hermes chat --provider openrouter -q "Summarise this URL"
```

Key providers:
- **OpenRouter** — recommended default, access to every model via one API key
- **Anthropic** — Claude models direct
- **Google Gemini** — free tier available
- **DeepSeek** — cost-effective for reasoning tasks
- **Local** — Ollama, llama.cpp for fully offline use

### Built-in Tools

Hermes comes with powerful tools out of the box:

| Toolset | What it does |
|---------|-------------|
| `terminal` | Run shell commands, manage processes |
| `file` | Read, write, patch, search files |
| `web` | Web search and content extraction |
| `browser` | Full browser automation |
| `vision` | Image analysis |
| `code_execution` | Sandboxed Python execution |
| `memory` | Persistent cross-session memory |

```bash
# Enable/disable tools interactively
hermes tools
```

### Slash Commands You Should Know

| Command | What |
|---------|------|
| `/new` | Fresh session |
| `/model` | Switch model mid-session |
| `/undo` | Remove last exchange |
| `/compress` | Compress context when getting long |
| `/reset` | New session with current config |
| `/help` | See all commands |

### Sessions

Sessions are your conversation history. Hermes auto-saves them.

```bash
# List recent sessions
hermes sessions list

# Browse interactively
hermes sessions browse

# Resume a session
hermes --continue           # most recent
hermes --resume SESSION_ID  # specific session
```

### Practice

- [ ] Configure a second provider and switch between them with `/model`
- [ ] Ask Hermes to read a file, edit it, and run a command — observe tool usage
- [ ] Use `/undo` to remove a bad exchange, then retry
- [ ] Resume a previous session with `hermes --continue`

### Recommended Reading

- [CLI Usage](https://hermes-agent.nousresearch.com/docs/user-guide/cli)
- [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration)
- [Tools Reference](https://hermes-agent.nousresearch.com/docs/reference/tools-reference)
- [Sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions)

**Time:** ~1-2 hours

---

## Level 3: Messaging & Gateway

*You can run Hermes as a bot on Discord, Telegram, Slack, or other platforms.*

### Setting Up the Gateway

The gateway connects Hermes to messaging platforms:

```bash
# Interactive platform setup
hermes gateway setup

# Run foreground (for testing)
hermes gateway run

# Install as background service
hermes gateway install
hermes gateway start

# Check status
hermes gateway status
```

### Supported Platforms

| Platform | Setup |
|----------|-------|
| Discord | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord) |
| Telegram | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram) |
| Slack | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/slack) |
| WhatsApp | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/whatsapp) |
| Signal | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/signal) |
| Matrix | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/matrix) |
| Email | [Guide](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/email) |
| + 10 more | [Overview](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/) |

### Gateway Slash Commands

| Command | What |
|---------|------|
| `/status` | Connection and session info |
| `/restart` | Restart the gateway |
| `/sethome` | Set current chat as home channel |
| `/approve` / `/deny` | Approve/deny pending commands |
| `/model` | Switch model |
| `/platforms` | Show platform connection status |

### Voice Mode

Hermes supports voice conversations on messaging platforms:

```
/voice on     # voice-to-voice mode
/voice tts    # always respond with voice
/voice off    # disable voice
```

### Practice

- [ ] Set up Hermes on one messaging platform (Discord or Telegram recommended)
- [ ] Have a conversation via the platform — observe tool access works identically
- [ ] Try `/status` and `/sethome` in the gateway
- [ ] Enable voice mode and send a voice message

### Recommended Reading

- [Messaging Overview](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/)
- [Security](https://hermes-agent.nousresearch.com/docs/user-guide/security)
- [Voice Mode Guide](https://hermes-agent.nousresearch.com/docs/guides/use-voice-mode-with-hermes)
- [Daily Briefing Bot](https://hermes-agent.nousresearch.com/docs/guides/daily-briefing-bot)

**Time:** ~1-2 hours

---

## Level 4: Skills & Memory

*You can install, create, and manage skills. You understand memory and context files.*

### Skills System

Skills are reusable knowledge packages that teach Hermes how to handle specific tasks:

```bash
# Browse available skills
hermes skills browse

# Search for a skill
hermes skills search "code review"

# Install a skill
hermes skills install ID

# Or install from a URL
hermes skills install https://raw.githubusercontent.com/.../SKILL.md

# List installed skills
hermes skills list
```

### Creating Custom Skills

A skill is a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: my-skill
description: "What this skill does"
version: 1.0.0
tags: [tag1, tag2]
---

# My Skill

## Trigger
When the user asks to...

## Steps
1. First, do X
2. Then, do Y

## Pitfalls
- Watch out for Z
```

Skills can include supporting files:
- `references/` — reference docs the skill loads
- `templates/` — file templates
- `scripts/` — executable scripts

### Memory

Hermes has two memory stores:
- **User profile** (`memory target=user`) — who you are, preferences, communication style
- **Agent notes** (`memory target=memory`) — environment facts, lessons learned, conventions

Memory persists across sessions. The agent reads it at the start of every conversation.

### Context Files

Place these in your project to give Hermes project-specific context:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Instructions for any AI agent |
| `CLAUDE.md` | Claude-specific instructions (Hermes reads these too) |
| `.cursorrules` | Cursor rules (Hermes reads these too) |

### Curator

The Curator automatically manages agent-created skills — tracking usage, marking idle ones stale, archiving old ones, and maintaining backups.

```bash
hermes curator status    # see what curator is doing
hermes curator run       # trigger a maintenance pass
hermes curator pin NAME  # protect a skill from archival
```

### Practice

- [ ] Browse and install 2-3 skills from the hub
- [ ] Create a custom skill for a recurring task you do
- [ ] Save something to memory and verify it persists across sessions
- [ ] Create an `AGENTS.md` in a project and observe Hermes loading it

### Recommended Reading

- [Skills Overview](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)
- [Creating Skills](https://hermes-agent.nousresearch.com/docs/developer-guide/creating-skills)
- [Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)
- [Context Files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files)
- [Curator](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator)

**Time:** ~2-3 hours

---

## Level 5: Automation

*You can schedule tasks, chain actions, and build automated pipelines.*

### Cron Jobs

Schedule recurring tasks — daily briefings, periodic checks, automated reports:

```bash
# List jobs
hermes cron list

# Create with natural language schedule
hermes cron create "every day at 9am"

# Or use cron syntax
hermes cron create "0 9 * * *"
```

Cron jobs support:
- **Delivery** — send results to Discord, Telegram, Slack, etc.
- **Skills** — pre-load skills before each run
- **Scripts** — run a script first, feed output to the agent
- **Context chaining** — pipe job A's output into job B

### Webhooks

Create HTTP endpoints that trigger Hermes:

```bash
# Create a webhook route
hermes webhook subscribe github-pr

# It's now live at your-server/webhooks/github-pr
# POST to it with any payload
```

### Delegation

Spawn subagents for parallel work:

```
# Single task — agent handles it and returns summary
delegate_task(goal="Research GRPO papers and write summary to ~/research/grpo.md")

# Batch — run up to 3 tasks in parallel
delegate_task(tasks=[
  {goal: "Write unit tests for auth module"},
  {goal: "Write unit tests for payment module"},
  {goal: "Write unit tests for user module"}
])
```

Key concepts:
- **leaf** — default, focused worker that can't re-delegate
- **orchestrator** — can spawn its own sub-workers
- Subagents get isolated context and terminal sessions

### Practice

- [ ] Create a cron job that runs daily and delivers to a messaging platform
- [ ] Set up a webhook and trigger it with `curl`
- [ ] Use `delegate_task` to run 2 tasks in parallel
- [ ] Chain two cron jobs together with context_from

### Recommended Reading

- [Cron](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron)
- [Delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation)
- [Delegation Patterns Guide](https://hermes-agent.nousresearch.com/docs/guides/delegation-patterns)
- [Daily Briefing Bot](https://hermes-agent.nousresearch.com/docs/guides/daily-briefing-bot)
- [Webhooks](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/webhooks)

**Time:** ~2-3 hours

---

## Level 6: Advanced Features

*You understand MCP, profiles, credential pools, and multi-agent coordination.*

### MCP (Model Context Protocol)

Connect external tool servers to Hermes:

```bash
# Add an MCP server
hermes mcp add my-server --url https://example.com/mcp
# or stdio-based
hermes mcp add my-server --command "python server.py"

# List configured servers
hermes mcp list

# Test connection
hermes mcp test my-server

# Toggle tools from a server
hermes mcp configure my-server
```

### Profiles

Run independent Hermes instances with isolated configs:

```bash
# Create a profile
hermes profile create work --clone

# Use it
hermes -p work

# Or set as default
hermes profile use work
```

Each profile has its own: config, .env, sessions, skills, memory.

### Credential Pools

Rotate across multiple API keys for rate limit management:

```bash
# Add credentials interactively
hermes auth add

# List pooled credentials
hermes auth list openrouter

# Reset exhausted keys
hermes auth reset openrouter
```

### Multi-Agent Coordination

Run multiple Hermes instances as a team:

```bash
# Spawn agents in separate tmux sessions
tmux new-session -d -s backend -x 120 -y 40 'hermes -w'
tmux send-keys -t backend 'Build the REST API' Enter

tmux new-session -d -s frontend -x 120 -y 40 'hermes -w'
tmux send-keys -t frontend 'Build the React dashboard' Enter

# Check progress
tmux capture-pane -t backend -p | tail -30
```

### Kanban

Durable work queue for multi-agent projects:

```bash
# Initialise a board
hermes kanban init

# Create tasks
hermes kanban create "Implement auth" --assignee work-profile

# Monitor
hermes kanban list
hermes kanban tail    # live feed
```

### Practice

- [ ] Connect an MCP server and use its tools in a conversation
- [ ] Create a second profile with different model/config
- [ ] Set up a credential pool with 2+ keys
- [ ] Spawn two Hermes agents in tmux and coordinate them

### Recommended Reading

- [MCP](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles)
- [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban)
- [Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture)

**Time:** ~3-4 hours

---

## Level 7: Contributing & Extending

*You can add tools, fix bugs, and contribute to the project.*

### Project Structure

```
hermes-agent/
├── run_agent.py          # Core conversation loop (AIAgent)
├── model_tools.py        # Tool discovery and dispatch
├── toolsets.py           # Toolset definitions
├── cli.py                # Interactive CLI (HermesCLI)
├── agent/                # Prompt builder, compression, memory, routing
├── hermes_cli/           # CLI subcommands, config, commands registry
├── tools/                # One file per tool
├── gateway/              # Messaging gateway + platform adapters
├── cron/                 # Job scheduler
├── tests/                # ~3000 pytest tests
└── website/              # Docusaurus docs site
```

### Adding a Tool

1. Create `tools/your_tool.py` with a `registry.register()` call
2. Add to `_HERMES_CORE_TOOLS` in `toolsets.py`
3. Auto-discovery handles the rest

### Adding a Slash Command

1. Add `CommandDef` to `COMMAND_REGISTRY` in `hermes_cli/commands.py`
2. Add handler in `cli.py` → `process_command()`

### Testing

```bash
python -m pytest tests/ -o 'addopts=' -q
```

### Recommended Reading

- [Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture)
- [Adding Tools](https://hermes-agent.nousresearch.com/docs/developer-guide/adding-tools)
- [Creating Skills](https://hermes-agent.nousresearch.com/docs/developer-guide/creating-skills)
- [Contributing](https://hermes-agent.nousresearch.com/docs/developer-guide/contributing)

**Time:** Ongoing

---

## Use Case Quick Reference

Don't want to go level-by-level? Jump to what you're building:

| I want to... | Start at |
|-------------|----------|
| Use Hermes as a CLI assistant | Level 1 → Level 2 |
| Run a Discord/Telegram bot | Level 1 → Level 3 |
| Automate recurring tasks | Level 2 → Level 5 |
| Build custom skills | Level 2 → Level 4 |
| Coordinate multiple agents | Level 5 → Level 6 |
| Contribute to the project | Level 6 → Level 7 |
| Use Hermes as a Python library | [Python Library Guide](https://hermes-agent.nousresearch.com/docs/guides/python-library) |
| Train models with RL | [TRL Fine-Tuning](https://hermes-agent.nousresearch.com/docs/user-guide/skills/optional/mlops/mlops-training-trl-fine-tuning) |

---

## Total Time Estimate

| Level | Time | Cumulative |
|-------|------|------------|
| 1. Getting Started | 30 min | 30 min |
| 2. Core Skills | 1-2 hours | ~2 hours |
| 3. Messaging & Gateway | 1-2 hours | ~4 hours |
| 4. Skills & Memory | 2-3 hours | ~6 hours |
| 5. Automation | 2-3 hours | ~9 hours |
| 6. Advanced Features | 3-4 hours | ~13 hours |
| 7. Contributing | Ongoing | — |

Most users are productive at Level 2 (~2 hours). Deep mastery through Level 6 is a weekend project.
