# shipcheck

An agent-run pre-launch audit protocol for web and mobile apps.

Most security checklists are written for a human to read and then ignore.
`shipcheck` is different: it's a protocol an AI coding agent (Claude Code,
Cursor, etc.) **executes** against your codebase, phase by phase, with a strict
discipline that keeps it honest.

It figures out what your project is first, then runs only the checks that apply,
finds problems, fixes the safe ones, verifies every fix, and hands you a report
with a go / no-go call.

## Why it's not another checklist

Four things make it work where a static list doesn't:

1. **It runs, it isn't read.** The agent executes each check. You get results,
   not homework.
2. **Stack-aware.** Phase 0 detects the stack (web app, mobile app, API, a
   database or managed backend like Supabase/Firebase, infrastructure) and opens
   only the check packs that apply. A static page doesn't get 90 checks; a
   Supabase app gets the row-level-security checks a file-storage app never
   needs.
3. **It can't say "done" without proof.** Every check is *FIND first, FIX
   second, then VERIFY*. A fix isn't closed until the verification command has
   run and its output is in the report. This is the single rule that stops an
   agent from confidently reporting a fix that doesn't hold.
4. **It remembers.** After the first run, everything specific to a project
   (known risks, gate commands, project-specific checks) is written to an
   overlay so the next run doesn't start from zero and the same hole isn't
   hunted twice.

## The phases

```
0  Ground truth, detection, gates    catch a broken baseline first
1  Correctness                       functions that don't work, or work wrongly
2  Leaks                             keys, tokens, secrets, git history, logs
3  Access control                    authorization, rate limits, validation, webhooks
4  Silent leaks                      XSS, sessions, CORS, headers, TLS, injection
5  Performance                       startup, render, network, server, battery
6  Launch day                        dependencies, backups, deletion, cost, stores, privacy
7  Adversarial pass                  do the first six phases hold up together?
8  Decision and ship                 go / no-go, commit, deploy, verify live
```

Order matters. Security work on top of broken code is wasted, so correctness
comes first. Leaks are the most damaging category, so they open the security
work. The adversarial pass is last because it's the only step that measures
whether six phases of individual fixes hold together.

## Check packs

| Pack | Active when |
|---|---|
| Core | always |
| Web client | anything runs in a browser |
| Mobile | Expo, React Native, native iOS/Android |
| API / server | you wrote a server, API route, or edge function |
| Data | a database, a managed backend, or file-based storage |
| Infrastructure | anything that gets deployed |

## Does it actually find things?

Yes. It was validated on two production apps of very different shape before this
was published:

- A bare-Node + file-storage backend with an Expo app. It came back clean apart
  from a few small fixes (an OTP re-entry guard, tightening file permissions on
  personal data at rest) and two known launch-gates it closed live.
- An Expo + Supabase + Firebase app. Here the live row-level-security check
  found a real, critical exposure: a per-user table had a permissive read policy
  (the dashboard's default "enable read for all users") that let **any signed-in
  user read every family's children's personal data**. Row-level security was
  *enabled* on the table, which is why it passed a shallow look; the policy
  itself was the hole. shipcheck caught it, scoped it to the owner, applied the
  fix, and verified it live. Several sibling write policies had the same flaw and
  were fixed in the same pass.

"RLS is on" is not "RLS is correct." That distinction is exactly what a real
audit is for, and it's the kind of thing this protocol is built to surface.

## Install

`shipcheck` is a Claude Code skill. Copy the `skill/` directory into your
skills folder:

```bash
git clone https://github.com/fatihfurkanak/shipcheck.git
cp -R shipcheck/skill ~/.claude/skills/shipcheck
```

Then, in any project:

```
/shipcheck            full protocol
/shipcheck report     find-only, touches nothing, one report
/shipcheck security   phases 0, 2, 3, 4, 7
/shipcheck fast       phase 0 + the high-signal checks
/shipcheck phase 3    one phase
/shipcheck resume     continue from the last report
```

It works in any agent that can read the skill files and run shell commands;
the phase and pack files under `skill/references/` are plain Markdown.

### Model and effort

In Claude Code, the default `high` effort is enough for a full run. The
checklist is fixed, so lower effort does not skip checks; it reasons less
deeply inside each one. For the phases where that depth matters (access
control, silent leaks, the adversarial pass), raise it for that run only:

```
/effort xhigh
/shipcheck security
/effort high
```

Running the whole protocol at `xhigh` costs noticeably more for little gain:
most phases are builds, greps and test runs, not hard reasoning.

## Using it in other tools

The packaging (a `SKILL.md`, the `/shipcheck` command, auto-discovery under
`~/.claude/skills/`) is Claude Code-specific. The **protocol itself is
tool-agnostic Markdown**, so you run it anywhere by pointing the agent at the
files:

| Tool | How to run |
|---|---|
| **Claude Code** | copy `skill/` to `~/.claude/skills/shipcheck`, then `/shipcheck` |
| **Cursor** | keep `skill/` in the repo; `@`-mention `skill/SKILL.md` and say "run the shipcheck protocol", or add a pointer to `.cursorrules` |
| **Windsurf / Cline / Roo** | reference `skill/SKILL.md` as context and ask it to run the protocol |
| **Codex / Aider / other** | tell the agent: "Read skill/SKILL.md and run shipcheck on this project" |
| **Any agent** | it needs two things only: read files, run shell. See [AGENTS.md](AGENTS.md). |

There is an [AGENTS.md](AGENTS.md) at the repo root (the emerging cross-tool
convention that Cursor, Codex, and others read automatically) with the minimal
"read SKILL.md and follow it" contract.

## The rules it won't break

- FIND before FIX; nothing changes until the findings are written out.
- Don't guess: "not sure" is a valid result, and an uncertain item is not a
  clean one.
- A fix is not closed until it's verified.
- Never write a secret value into a report.
- Risky operations (git history rewrites, secret rotation, data-deleting
  scripts, major upgrades, production deploys) require explicit approval.
- The adversarial pass never runs against production.
- This is not a substitute for a professional penetration test. It's the set of
  doors you can close yourself before that audit starts.

## License

MIT. See [LICENSE](LICENSE).
