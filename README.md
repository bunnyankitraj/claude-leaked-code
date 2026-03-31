# 🔓 Claude Code — Leaked Source

> **Leaked internal source code of [Claude Code](https://claude.ai/code) by Anthropic** — an AI-powered terminal coding assistant.

---

## 📁 What's Inside

This repository contains the leaked TypeScript/TSX source of Claude Code, Anthropic's agentic coding CLI. Key modules include:

| Module | Description |
|--------|-------------|
| `main.tsx` | Core application entry (~784KB) |
| `query.ts` / `QueryEngine.ts` | LLM query engine and orchestration |
| `tools/` | All built-in tools (bash, file edit, search, etc.) |
| `commands/` | CLI command definitions |
| `utils/` | Extensive utility library (sessions, telemetry, shell, settings, etc.) |
| `swarm/` | Multi-agent / teammate orchestration system |
| `bootstrap/` | App state, initialization and startup logic |
| `context/` | Context management and injection |
| `schemas/` | Zod schemas for validation |
| `voice/` | Voice mode support |
| `vim/` | Vim keybinding motions and operators |
| `keybindings/` | Keyboard shortcut system |
| `plugins/` | Plugin architecture |
| `skills/` | Skills/workflow system |
| `telemetry/` | BigQuery and session tracing |

---

## 🤖 About Claude Code

Claude Code is Anthropic's official agentic coding assistant that runs in the terminal. It can:
- Read, write, and edit code files
- Run shell commands
- Search the web
- Manage multi-agent "swarm" workflows
- Integrate with GitHub, Firebase, and other MCP servers

---

## ⚠️ Disclaimer

This code was obtained from a public source and is shared **for educational and research purposes only**. All intellectual property belongs to **Anthropic, PBC**. This repository is not affiliated with or endorsed by Anthropic.

---

## ⭐ Star this repo if you found it interesting!
