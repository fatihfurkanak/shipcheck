# AGENTS.md

This repository **is** an audit protocol, not an app. It is meant to be *run by
an AI coding agent* against a target project.

## Run it

To run shipcheck against the current project:

1. Read `skill/SKILL.md` — it is the entry point (rules, phase flow, how to run).
2. Follow it starting at Phase 0 (detection + gates), then work the phases in
   order, reading only the pack files under `skill/references/` that Phase 0
   says apply to this stack.
3. Obey the non-negotiable rules in SKILL.md: FIND before FIX, verify every fix
   before closing it, never write a secret value into the report, get explicit
   approval before risky or destructive operations, and never run the
   adversarial pass against production.

That is the whole contract. The protocol is plain Markdown; any agent that can
read files and run shell commands can execute it.

## Install into your own project

- **Claude Code:** copy `skill/` to `~/.claude/skills/shipcheck`, then run
  `/shipcheck`.
- **Cursor / Windsurf / Cline / Codex / Aider / any other agent:** keep `skill/`
  in or beside your repo and tell the agent: *"Read skill/SKILL.md and run the
  shipcheck protocol on this project."* Or copy the three steps under **Run it**
  into your own `AGENTS.md` / `.cursorrules` / rules file.
