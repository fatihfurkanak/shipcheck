---
name: shipcheck
description: "Pre-launch audit protocol (8 phases, 90 checks, 26 attacks): correctness, leaks, access control, silent leaks, performance, launch-day readiness, adversarial pass, decision and ship. Detects the project stack on its own (web app, mobile app, API, data layer, infrastructure) and runs only the checks that apply. Use when the user says 'run shipcheck', 'ship check', 'final check', 'pre-launch audit', 'audit before we go live', 'security review before release', or the Turkish equivalents 'son testi yap', 'son test', 'yayin oncesi denetim'. Also use before an App Store or TestFlight submission, before a first production deploy, and after a large feature lands. Applies to EVERY project."
---

# Shipcheck

An end-to-end audit of a project before it goes live. Stack agnostic: it works out what the project is first, then runs only the checks that apply to that stack.

## Modes

| Command | What it does |
|---|---|
| `/shipcheck` | Full protocol, Phase 0 through Phase 8 |
| `/shipcheck report` | FIND steps only. Touches no files, produces one report |
| `/shipcheck security` | Phases 0, 2, 3, 4, 7 |
| `/shipcheck fast` | Phase 0 plus every `[F]` marked check |
| `/shipcheck phase 3` | That phase only |
| `/shipcheck resume` | Reads the latest report and continues from the first unchecked item |
| `/shipcheck <path>` | Scopes the audit to a subdirectory (for monorepos) |

Turkish aliases are accepted: `rapor`, `guvenlik`, `hizli`, `faz 3`, `devam`. No argument means the full protocol.

## Non-negotiable rules

These govern the whole protocol. None of them is optional.

1. **FIND first, FIX second.** Every check is two steps. Not one line of code changes until the findings for that check are written out. Reason: breaking one thing while fixing another is the most common failure mode, and it goes unnoticed when the intermediate step is skipped.
2. **Do not guess.** Where you are not certain, write `not sure`. An uncertain item is not a clean item.
3. **Finding format is fixed:** check code, `file:line`, one sentence on what is wrong, risk (`critical` / `high` / `medium` / `low`), one sentence on the proposed fix.
4. **Clean checks get written down too.** What was examined and found clean matters as much as what was found broken.
5. **A fix is not closed until it is verified.** Every check has a VERIFY step. The check is not marked green until that command has been run and its output written into the report. "I fixed it" is not evidence.
6. **Gates re-run at the end of every phase** (the build, typecheck, lint and test commands found in Phase 0.2). That is where a regression introduced during the phase shows up.
7. **Never write a secret value into the report.** Location and first four characters only. Reports live under `reports/` and stay out of git.
8. **Risky operations require approval.** These are never done automatically:
   - rewriting git history (`filter-repo`, force push)
   - rotating a signing or session secret (drops every session)
   - running scripts that delete data (seed, reset, migration down)
   - major version dependency upgrades
   - moving CSP from report-only to enforcing
   - deploying to production
9. **The adversarial pass never runs against production.** It runs against a local or staging copy.
10. **This does not replace a penetration test.** For a system holding real user data or payments it is not a substitute for a professional audit. These are the doors you can close yourself before that audit starts.

## Phase flow

```
PHASE 0  Ground truth, detection, gates    (read-only; catch a broken baseline first)
PHASE 1  Correctness                       (functions that do not work, or work wrongly)
PHASE 2  Leaks                             (keys, tokens, secrets, git history, logs)
PHASE 3  Access control                    (authorization, rate limits, validation, webhooks)
PHASE 4  Silent leaks                      (XSS, sessions, CORS, headers, TLS, injection)
PHASE 5  Performance                       (startup, render, network, server, battery)
PHASE 6  Launch day                        (dependencies, backups, deletion, cost, stores, privacy)
PHASE 7  Adversarial pass                  (do the first six phases hold up together?)
PHASE 8  Decision and ship                 (go / no-go, commit, deploy, verify live)
```

The order is deliberate. Security work on top of broken code is wasted, so correctness comes first. Leaks are the most damaging security category, so they open the security work. The adversarial pass comes last because it is the only step that measures whether six phases of individual fixes hold together.

## Check library

Checks are split into packs by stack. Detection in Phase 0 decides which packs get read. Packs that do not apply are never opened.

| Code | Pack | File | Active when |
|---|---|---|---|
| `C` | Core (25) | `references/core.md` | Always |
| `W` | Web client (16) | `references/pack-web.md` | Anything runs in a browser |
| `M` | Mobile (15) | `references/pack-mobile.md` | Expo, React Native, native iOS or Android |
| `S` | API and server (16) | `references/pack-api.md` | We wrote a server, API route or edge function |
| `D` | Data (8) | `references/pack-data.md` | A database, a managed backend, or file-based storage |
| `I` | Infrastructure (10) | `references/pack-infra.md` | Anything that gets deployed |

Check codes read `<pack><phase>.<index>`: `S3.2`, `M6.1`, `W4.4`.

## Running it

1. **Detect.** Read `references/detect.md` and run the commands in it. Write the resulting stack profile and active pack list into the report.
2. **Read project context**, in this order, where present:
   - the project's `CLAUDE.md` or `AGENTS.md`
   - **the project overlay:** `.claude/shipcheck.md`. This carries the project's known risks, its gate commands, its endpoint list, its launch blockers and any project-specific checks. Template: `references/overlay-template.md`. Overlay checks are added to the core list; they never replace one.
   - project memory, if any, for known security notes
3. **Open the report:** `reports/shipcheck-<YYYY-MM-DD>.md`, from `references/report-template.md`. A second run on the same day appends `-2`.
4. **Read the active packs** and work the phases in order. For each check: FIND, then FIX if there is a finding, then VERIFY, then mark it.
5. **At the end of each phase** re-run the gates from Rule 6, write the result into the phase summary, and give a short progress line (which phase, how many findings, how many closed) so the user can step in.
6. **Phase 7** follows `references/adversarial-pass.md`, running the attacks that apply to the detected stack.
7. **Phase 8** produces the go / no-go call from the report, then follows the project's own deploy flow (from its `CLAUDE.md` or overlay).

## Output

One file: `reports/shipcheck-<date>.md`. It holds the summary, findings phase by phase, the clean list, the `not sure` list, launch blockers, the attack table and the GO / NO-GO call.

The report is written for the team, not for a client. Plain, `file:line` referenced, no padding.

## After the first run

Once the protocol has run in a project, everything specific to that project (known risks, mistakes that must not repeat, project-specific checks, verification commands) goes into `.claude/shipcheck.md`. The next run then does not start from zero, and the same hole is not hunted twice.
