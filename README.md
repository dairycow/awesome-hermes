<div align="center">

# awesome-hermes

A curated list of resources, tools, skills, guides, and community projects for [Hermes Agent](https://github.com/NousResearch/hermes-agent) — the open-source AI agent that grows with you.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[Getting Started](#getting-started) · [Learning Pathway](#learning-pathway) · [Resources](#resources) · [Community](#community) · [Contributing](#contributing)

</div>

---

## Getting Started

New to Hermes? Start here:

1. **Install** — `curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash`
2. **Setup** — `hermes setup`
3. **First chat** — `hermes`
4. **Learn** — Follow the [Learning Pathway](learning-pathway.md) or open the [Visual Roadmap](roadmap.html)

---

## Learning Pathway

A structured, progressive guide from first install to advanced multi-agent systems.

**→ [Learning Pathway](learning-pathway.md)** — the human-friendly guide to mastering Hermes, based on the [official learning path](https://hermes-agent.nousresearch.com/docs/getting-started/learning-path) but expanded with practical exercises and community tips.

**→ [Visual Roadmap](roadmap.html)** — interactive node-graph roadmap (like roadmap.sh) showing the full learning journey. Open in any browser.

---

## Resources

### Official Documentation

- [Docs Home](https://hermes-agent.nousresearch.com/docs/) — complete reference
- [Installation](https://hermes-agent.nousresearch.com/docs/getting-started/installation) — install on Linux, macOS, Windows
- [Quickstart](https://hermes-agent.nousresearch.com/docs/getting-started/quickstart) — first conversation in 2 minutes
- [Configuration](https://hermes-agent.nousresearch.com/docs/user-guide/configuration) — config.yaml, .env, all options
- [CLI Reference](https://hermes-agent.nousresearch.com/docs/reference/cli-commands) — every command and flag
- [Slash Commands](https://hermes-agent.nousresearch.com/docs/reference/slash-commands) — in-session commands
- [Tools Reference](https://hermes-agent.nousresearch.com/docs/reference/tools-reference) — every tool available
- [Skills Catalog](https://hermes-agent.nousresearch.com/docs/reference/skills-catalog) — browse all skills

### Core Concepts

- [Sessions](https://hermes-agent.nousresearch.com/docs/user-guide/sessions) — conversation management, resumption, history
- [Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory) — persistent cross-session memory
- [Skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) — reusable knowledge packages
- [Context Files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files) — AGENTS.md, CLAUDE.md, project context
- [Cron](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron) — scheduled agent tasks
- [Delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation) — subagent spawning and parallel work
- [MCP](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp) — Model Context Protocol integration
- [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban) — multi-agent work queues
- [Curator](https://hermes-agent.nousresearch.com/docs/user-guide/features/curator) — automatic skill lifecycle management

### Messaging Platforms

- [Messaging Overview](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/) — platform comparison
- [Telegram](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram)
- [Discord](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord)
- [Slack](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/slack)
- [WhatsApp](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/whatsapp)
- [Signal](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/signal)
- [Matrix](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/matrix)
- [Email](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/email)
- And 10+ more platforms

### Guides & Tutorials

- [Tips & Tricks](https://hermes-agent.nousresearch.com/docs/guides/tips) — power user patterns
- [Daily Briefing Bot](https://hermes-agent.nousresearch.com/docs/guides/daily-briefing-bot) — automated morning briefing
- [Team Telegram Assistant](https://hermes-agent.nousresearch.com/docs/guides/team-telegram-assistant) — multi-user bot
- [GitHub PR Review Agent](https://hermes-agent.nousresearch.com/docs/guides/github-pr-review-agent) — automated code review
- [Build a Hermes Plugin](https://hermes-agent.nousresearch.com/docs/guides/build-a-hermes-plugin) — extending Hermes
- [Voice Mode](https://hermes-agent.nousresearch.com/docs/guides/use-voice-mode-with-hermes) — voice conversations
- [Python Library](https://hermes-agent.nousresearch.com/docs/guides/python-library) — programmatic integration
- [Delegation Patterns](https://hermes-agent.nousresearch.com/docs/guides/delegation-patterns) — multi-agent coordination
- [Local LLM Setup](https://hermes-agent.nousresearch.com/docs/guides/local-ollama-setup) — run with Ollama
- [Local LLM on Mac](https://hermes-agent.nousresearch.com/docs/guides/local-llm-on-mac) — macOS-specific guide

### Providers & Models

- [Providers Guide](https://hermes-agent.nousresearch.com/docs/integrations/providers) — all 20+ providers
- [OpenRouter](https://openrouter.ai/) — recommended default, access to every model
- [Anthropic Claude](https://docs.anthropic.com/) — Claude models direct
- [OpenAI](https://platform.openai.com/) — GPT models
- [Google Gemini](https://ai.google.dev/) — free tier available
- [DeepSeek](https://platform.deepseek.com/) — cost-effective reasoning
- [xAI Grok](https://x.ai/) — Grok models
- [Local Models](https://hermes-agent.nousresearch.com/docs/guides/local-ollama-setup) — Ollama, llama.cpp

### Developer Guide

- [Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture) — how Hermes works internally
- [Adding Tools](https://hermes-agent.nousresearch.com/docs/developer-guide/adding-tools) — create new tools
- [Creating Skills](https://hermes-agent.nousresearch.com/docs/developer-guide/creating-skills) — author SKILL.md files
- [Contributing](https://hermes-agent.nousresearch.com/docs/developer-guide/contributing) — contribute to Hermes

### Security & Privacy

- [Security Overview](https://hermes-agent.nousresearch.com/docs/user-guide/security) — security model and configuration
- Secret redaction — `hermes config set security.redact_secrets true`
- PII redaction — `hermes config set privacy.redact_pii true`
- Command approval — `hermes config set approvals.mode smart`
- Tirith scanner — built-in security scanner for shell commands
- [FinShield](https://github.com/finogeeks/finsafe) — Windows x64 sandbox launcher for Hermes Desktop that runs the execution Host in AppContainer while keeping the desktop UI outside the sandbox (binary distribution).

---

## Skills

Curated selection of notable skills from the [bundled collection](https://hermes-agent.nousresearch.com/docs/reference/skills-catalog) and community:

### Development
- **claude-code** — delegate coding to Claude Code CLI
- **codex** — delegate to OpenAI Codex CLI
- **github-code-review** — PR review via `gh` CLI
- **github-pr-workflow** — full PR lifecycle
- **plan** — markdown planning mode
- **test-driven-development** — enforce RED-GREEN-REFACTOR
- **systematic-debugging** — 4-phase root cause analysis
- **subagent-driven-development** — parallel subagent execution

### Creative & Media
- **excalidraw** — hand-drawn diagrams
- **p5js** — generative art and interactive sketches
- **manim-video** — 3Blue1Brown-style math animations
- **pixel-art** — pixel art with retro palettes
- **comfyui** — image/video generation
- **songwriting-and-ai-music** — Suno AI music prompts
- **baoyu-infographic** — 21×21 infographic layouts

### Research & Data
- **arxiv** — search and summarise papers
- **jupyter-live-kernel** — interactive Python via Jupyter
- **youtube-content** — transcripts to summaries
- **llm-wiki** — Karpathy-style linked markdown KB
- **crypto-quant-research** — crypto quant methodology

### Infrastructure & DevOps
- **server-vpn-policy-routing** — full-tunnel VPN with policy routing
- **webhook-subscriptions** — event-driven agent triggers
- **kanban-orchestrator** / **kanban-worker** — multi-agent work queues

### Productivity
- **google-workspace** — Gmail, Calendar, Drive, Docs
- **notion** — Notion API pages and databases
- **obsidian** — read/search/create Obsidian vault notes
- **powerpoint** — create and edit presentations
- **nano-pdf** — edit PDFs with natural language

---

## Community

- [GitHub](https://github.com/NousResearch/hermes-agent) — source, issues, discussions
- [Discord](https://discord.gg/hermes) — community chat
- [Twitter/X](https://x.com/NousResearch) — news and updates

---

## Contributing

Contributions welcome! This list covers Hermes Agent resources — if you've written a guide, built a skill, or created a tool, submit a PR.

**How to contribute:**
1. Fork this repo
2. Add your resource in the right section
3. Keep descriptions concise (one line)
4. Submit a PR

---

## License

[CC0](LICENSE) — public domain. Use however you want.

<div align="center">

Built for the Hermes Agent community

</div>
