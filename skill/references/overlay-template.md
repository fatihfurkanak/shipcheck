# Project Overlay Template

This file lives at the project root as `.claude/shipcheck.md`. The protocol reads it on every run.

Its purpose is to keep project-specific knowledge in one place without polluting the protocol itself. Overlay checks are **added** to the core list; they never replace one.

Fill it in after the first run and update it on every run afterwards.

---

```markdown
# Shipcheck Overlay: <Project>

## Stack

| Codebase | What it is | Repo | Deploy |
|---|---|---|---|
| | | | |

Active packs: C, ...
Disabled: ... (reason)

## Gates

| Gate | Command |
|---|---|
| Types | |
| Lint | |
| Test | |
| Build | |
| E2E | |

## Live addresses and health

| Environment | Address | Health endpoint | Monitoring |
|---|---|---|---|

## Endpoint list

The Phase 3 authorization matrix starts from this list. A new endpoint gets added here too.

| Endpoint | Method | Auth | Role | Limit | Note |
|---|---|---|---|---|---|

## Known risks

Re-checked on every run. Either it broke once, or it is still open.

| # | What | Why it matters | Related check | Status |
|---|---|---|---|---|

## Mistakes that must not repeat

Things that surfaced in earlier runs and tend to come back. One sentence and one rule each.

- 

## Project-specific checks

Checks that are not in the global library but are meaningful here. Same shape: Risk / Why / FIND / FIX / VERIFY.

### P1.1 <title>
**Risk:**
**Why:**
**FIND:**
**FIX:**
**VERIFY:**

## Launch blockers

Must close before going live.

| # | What | How it closes | Status |
|---|---|---|---|

## Deploy flow

Step by step. Call out any extra step needed when environment variables change.

```bash
```

Rollback:

```bash
```

## Live verification list

Runs after every deploy, in order.

- 

## Risky commands

Never run in this project without approval.

- 
```
