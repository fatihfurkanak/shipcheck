# Core Checks (C)

Runs in every project. Stack independent.

Shape: **Risk** / **Why** / **FIND** (touch nothing) / **FIX** / **VERIFY**.
`[F]` marked checks also run in `fast` mode.

---

## PHASE 0: Ground truth, detection, gates

### C0.1 Working tree and rollback point `[F]`
**Risk:** medium
**Why:** if you cannot tell a change made during the audit from work that was already half-finished, you have no rollback point.
**FIND:** for every repo: `git status --short`, `git log -1 --oneline`, which branch, how far from the remote. In a monorepo or a multi-repo project, each one separately.
**FIX:** if there is unfinished work, show it to the user and ask what to do with it. The audit starts on a clean tree. If we are on the default branch, branch first.
**VERIFY:** `git status --short` is empty and the commit hashes are in the report.

### C0.2 Automated gates `[F]`
**Risk:** high
**Why:** hunting for broken functions by hand in a codebase that does not typecheck is wasted effort. The compiler is already telling you.
**FIND:** use the gate table in `detect.md` to locate the project's type, lint, test and build commands, then run them.
**FIX:** fix every error that comes out. Do not silence a lint rule to make it pass; fix the code.
**VERIFY:** every gate returns zero errors. Commands and output go into the report. These same commands run at the end of every phase.

### C0.3 Project context `[F]`
**Risk:** medium
**Why:** a project's known risks and the places it has broken before will come back if they are not re-checked on every run.
**FIND:** read, in order: the project's `CLAUDE.md` or `AGENTS.md`, the `.claude/shipcheck.md` overlay, the deploy section of the README, and any security notes in project memory. Pull out the "known risks" and "launch blockers" lists.
**FIX:** if there is no overlay, note that one gets created at the end of this run (`overlay-template.md`).
**VERIFY:** the known-risk list is copied into the report and each item is tied to the check that covers it.

### C0.4 Production health `[F]`
**Risk:** medium
**Why:** if you do not know the state of production when the audit starts, you cannot tell later whether a fault came from the audit.
**FIND:** HTTP status for each live address, the health endpoint if there is one, container or deployment status, the monitoring dashboard.
**FIX:** if it is down, bring it up first. The audit comes after.
**VERIFY:** status codes and deployment state are in the report.

---

## PHASE 1: Correctness

### C1.1 Screen and route inventory `[F]`
**Risk:** high
**Why:** with file-based routing a screen can quietly become unreachable, and that does not raise an error.
**FIND:** list every route, screen or page. For each: which navigation path reaches it, whether any path reaches it at all, whether anything throws on mount. Flag the ones nothing links to.
**FIX:** delete dead routes or wire them up. Fix mount errors.
**VERIFY:** every route has at least one way in. Where possible, walk them all once with an automated driver (Playwright, Maestro).

### C1.2 Interaction inventory `[F]`
**Risk:** high
**Why:** an empty handler, a half-finished function and a placeholder do not raise errors; they simply do nothing. The user finds these, we do not.
**FIND:** pull out every interaction handler (`onClick`, `onPress`, `onSubmit`, `onChange`, form `action`). For each: does it actually do something, or is it an empty function, a bare log, a `TODO`, a "coming soon" alert. Also list every line containing `TODO`, `FIXME`, `HACK`, `placeholder`, `not implemented`, `coming soon`.
**FIX:** make each one work or remove it from the interface. Do not leave a visible control that does nothing.
**VERIFY:** every item on the list is either marked working with a code reference or removed from the UI.

### C1.3 Client and server contract
**Risk:** critical
**Why:** if the client calls an endpoint that does not exist, or a field name has drifted, the failure usually shows up as a silent blank screen.
**FIND:** extract every network call on the client and compare it against the server's endpoint list. For each call: is the path right, is the method right, do the request body fields match what the server expects, do the response fields match what the client reads, are the type definitions identical on both sides.
**FIX:** fix every mismatch. Do not change one side only; update both together.
**VERIFY:** fire a request at each endpoint and confirm the expected shape. A per-endpoint table goes into the report.

### C1.4 State coverage
**Risk:** high
**Why:** without loading, empty, error and offline states the app just sits on a blank screen and the user reports that it "does not open".
**FIND:** for every screen that fetches data, does it handle five states: loading, empty result, failed request, no network, and **permission denied** (camera, notifications, location, photos, microphone). Also what it shows on a slow connection and when the session has expired mid-screen.
**FIX:** add the missing states. On error, leave the user a way to retry.
**VERIFY:** cut the network or stop the server and see all five. Take screenshots.

### C1.5 Automated test run `[F]`
**Risk:** high
**Why:** manual checking is not repeatable. If the existing test setup is not used, the audit leaves nothing behind for next time.
**FIND:** run every test suite in the project (unit, integration, E2E). Flag new features that no test covers. Read any findings files left by earlier runs and check whether those findings still hold.
**FIX:** fix broken tests. Add a test for every critical path touched in this run.
**VERIFY:** all tests pass; output goes into the report.

### C1.6 Business logic and calculation correctness
**Risk:** critical
**Why:** the screen opens, the button works, the request goes out, and the answer is wrong. This kind of bug never surfaces as an error; it just shows a wrong number. It is the most expensive category because it destroys user trust directly.
**FIND:** extract every calculation and conversion point and write it out as input and expected output. In particular:
- **Dates and time:** where the timezone is applied, whether the server is UTC or local, which timezone day boundaries use, daylight-saving transitions, "days remaining" arithmetic, durations and countdowns.
- **Money and numbers:** rounding direction and precision, decimal separators, the order of tax and discount, whether totals reconcile with their parts, floating point used for money.
- **Percentages and progress:** can the denominator be zero, can it exceed 100, can it go negative.
- **Sorting and filtering:** is locale-aware sorting correct, what happens on ties, are combined filters using the intended and/or logic.
- **Counters and streaks:** what happens when a day is skipped, can the same day count twice, is retroactive correction possible.
- **States and transitions** are not covered here; they have their own check, C1.10.
**FIX:** collect each calculation into a single helper and write tests against that helper. Apply the timezone in exactly one place. Store money as integer minor units.
**VERIFY:** run at least three cases per calculation: normal, boundary, invalid. Put the results next to the expected values in a report table. Check one by hand as well.

### C1.7 Boundary cases and malformed input `[F]`
**Risk:** high
**Why:** the app gets tested with good data and meets users with bad data. Empty lists, single items, very long strings and special characters are four states development never sees.
**FIND:** for every place that accepts or displays user data, try: empty, one item, very many items, very long text (overflow), whitespace only, special characters and emoji, non-ASCII letters, pasted rich text, very large and negative numbers, past and far-future dates, the same name entered twice.
**FIX:** truncate or wrap overflowing text, wire empty states to a container, and enforce the same limits on the server (see S3.6).
**VERIFY:** capture the empty and the full extreme of every screen. No overflowing text and no broken layout may remain.

### C1.8 Concurrency and double submission `[F]`
**Risk:** high
**Why:** a double-clicked button produces two records, two charges or two notifications. On a slow connection the user will click twice.
**FIND:** for every state-changing interaction: is the control locked while the request is in flight, what does the server do if the same request arrives twice (is it idempotent), can the user go back and resubmit, what happens when two screens write the same record at once, does background sync collide with the user's action, is an optimistic update rolled back on failure.
**FIX:** lock the control while in flight, block repeats server-side with a client-generated operation id, and roll optimistic updates back on error.
**VERIFY:** double-click every critical button quickly and inspect the data. Exactly one record should exist. Repeat from two tabs or two devices simultaneously.

### C1.9 Persistence and recovery
**Risk:** high
**Why:** an app that forgets where the user was, or a half-finished flow that gets stuck, is a fault that raises no error and still loses trust.
**FIND:** what survives closing and reopening the app or tab, and what does not. Where multi-step flows (onboarding, forms, checkout) resume from. What happens if the session expires mid-flow and whether the user loses their input. Whether returning from the background refreshes data or shows stale data. Whether an action taken offline is sent once the connection returns.
**FIX:** persist progress in multi-step flows. On session expiry send the user to sign-in but keep their input. Refresh critical data on foreground.
**VERIFY:** close and reopen the app in the middle of every multi-step flow. It must either resume cleanly or restart cleanly; it must not end up in between.

### C1.10 Implicit state machines
**Risk:** high
**Why:** most of an app's state is never declared as a state machine. It lives in a status string, a few booleans that are read together, nullable timestamps and behaviour flags, and the rules for moving between them are scattered across handlers. Nothing errors when those fields disagree: the record quietly lands in a state nobody designed, or stays stuck in one forever. The same fault in another shape is one question ("is this live?", "is this paid?") answered from different fields in different places, so two screens give two answers.
**FIND:** list every place that carries state:
- status, stage, phase, step and type fields, in the data store and in client state
- booleans that are read together (`isLoading` + `error` + `data`, `isOpen` + `isSubmitting`)
- nullable timestamps that mark progress (`sentAt`, `paidAt`, `cancelledAt`, `publishedAt`)
- flags that change behaviour (maintenance, archived, trial, custom domain, feature toggles)
- background work: jobs, queues, crons, webhooks, anything that writes a `running` or `pending` value

Keep the list bounded. A component's local UI toggle that nothing else reads does not belong on it. A piece of state belongs on it when it is persisted, read in more than one place, or decides what a user or the public sees.

For each one, write out its states and its transitions (which code moves it from where to where), then answer four questions:
1. **Dead ends:** is there a state with no way out? If the process dies while a record is `running` or `pending`, what moves it on after a restart, and after how long?
2. **Impossible combinations:** can the fields hold a combination that means nothing (`status: "draft"` with `paidAt` set, `isLoading` and `error` both true, archived and live at once)? What does each screen and query do when they do?
3. **One question, several answers:** is the same question ("is it live", "can the user act on it", "is it paid") answered in more than one place from different fields? List every place and the fields each one reads.
4. **Illegal transitions:** is every transition guarded on the server, or can a client request move a record straight to any state, skip a step or move it backwards? Which transitions must be one-way?
**FIX:** answer each question in exactly one derived helper (`isLive(record)`, `canCancel(order)`) and route every reader through it. Route every write through one transition function that checks the current state and rejects what is not allowed. Give every in-flight state a timeout and something that sweeps it. Make impossible combinations unrepresentable where that is cheap (one status field instead of two booleans, a check constraint). Moving to a state machine library is a refactor and does not belong in a pre-launch audit; record it in the report as a follow-up instead.
**VERIFY:** a state table per machine goes into the report: states, allowed transitions, what triggers each, where the guard lives, what the timeout is. One test per forbidden transition, sent the way a client would send it, must be rejected. Kill the process with a record in each in-flight state, restart it, and confirm the record leaves that state on its own.

---

## PHASE 2: Leaks

### C2.1 Secrets in client-bound code `[F]`
**Risk:** critical
**Why:** everything that reaches the user is public. A browser bundle and a mobile binary can both be opened. Once a key is in there it is not secret any more.
**FIND:** take a production build and search the output for `secret`, `password`, `api_key`, `apiKey`, `private_key`, `Bearer `, `-----BEGIN`, `sk_`, `pk_live`, `service_role`, database connection string shapes and signing key shapes. Also flag internal server paths and admin hostnames if they appear. Searching the source is **not enough**; search the build output.
**FIX:** move every value found to the server and remove it from the client. If the client genuinely needs the capability, expose it through a server-side endpoint.
**VERIFY:** search the build output for the first six characters of the value; nothing should match. **Every key found is revoked and reissued at the provider; deleting it from the code is not enough.**

### C2.2 Secret files in the repo `[F]`
**Risk:** critical
**Why:** having a `.gitignore` is not enough; its coverage goes stale with every new kind of file. Once a secret is pushed, it is out.
**FIND:** search `git ls-files` for `.env*`, `*.p8`, `*.p12`, `*.pem`, `*.key`, `*.keystore`, `*.jks`, `*.mobileprovision`, `credentials`, `serviceAccount`, `settings.local.json`, `*.sqlite`, `*.db`, data files (`*.csv`, `*.jsonl`), test state files and backups. Then use `git check-ignore -v` to confirm each of the project's known secret files really is ignored.
**FIX:** remove tracked secret files with `git rm --cached` and add them to `.gitignore`. Add patterns for new kinds of secret. Keep a `.env.example` with empty values.
**VERIFY:** `git ls-files | grep -E '<pattern>'` returns nothing, and `git check-ignore -v <file>` names a rule for every secret file.

### C2.3 Git history sweep
**Risk:** critical
**Why:** adding a file to `.gitignore` later does not clean the history. If the repo has ever been in someone else's hands, those keys are out.
**FIND:** run `git log --all --diff-filter=A --name-only --pretty=format: | sort -u` to list every file that ever entered history and flag the secret-shaped ones. Then use `git log -p --all -S'<pattern>'` to search for key-shaped strings: `-----BEGIN`, `eyJ` (JWT), `sk_`, `service_role`, `AKIA`, and the project's own secret variable names. Record the commit each one entered in.
**FIX:** two separate jobs, both required:
  1. **Burned key list:** revoke and reissue each one at the provider. This happens whether or not the history is cleaned, and it is the more urgent of the two.
  2. **History rewrite:** `git filter-repo` commands, with the warning that this rewrites the repo and invalidates every clone. **Requires approval; never automatic.**
**VERIFY:** confirm at the provider that each revoked value no longer works. If the history was cleaned, the same `git log -S` search returns nothing.

### C2.4 Burned keys and rotation state
**Risk:** critical
**Why:** a secret does not only live in code. It lives in backups, logs, CI variables and old screenshots. Without knowing where it is, rotation is incomplete.
**FIND:** for each secret, list everywhere it could be: the environment file, backup archives, CI/CD secrets, log files, git history, local machines, team shares. For signing and session secrets, when they were last rotated.
**FIX:** write the rotation plan: generate a new value, distribute it to every consumer, revoke the old one. Rotating a session secret drops every session, so its timing is agreed first. **Requires approval.**
**VERIFY:** after rotation a request made with the old value is rejected. Search a fresh backup archive for the secret; nothing should match.

### C2.5 Sensitive data in logs `[F]`
**Risk:** high
**Why:** anyone with log access can use a token in there to enter the account. Log aggregation services are third parties too.
**FIND:** extract every logging call (`console.*`, logger, catch blocks, request/response middleware, analytics events). For each, what gets printed: whole request bodies, tokens, verification codes, passwords, card data, national id numbers, phone numbers, emails, addresses, location.
**FIX:** add one masking helper (first four characters plus an ellipsis) and route every logging call through it. Remove the places that dump whole request bodies. Record how long logs are retained.
**VERIFY:** sign in, then search the log output for the first characters of your own token and verification code. Nothing should match. Repeat the search in the production log aggregator.

### C2.6 Internal detail in error messages `[F]`
**Risk:** medium
**Why:** a stack trace on screen shows table names, file paths and sometimes a connection string. That is a free map for an attacker.
**FIND:** inspect the error responses users receive in production: is there a stack trace, are file paths visible, does a query or config value leak, what is in the body of a 500. Also, do authentication errors distinguish "no such user" from "wrong password" (if so, you are open to account enumeration).
**FIX:** plain message to the user, full detail to the server log. Generate a reference code per error so the user can quote it. Collapse authentication errors into one message.
**VERIFY:** trigger an error deliberately in production (invalid body, missing record, corrupt token). The response must contain no file path, no line number and no stack trace.

---

## PHASE 5: Performance (core)

### C5.1 Measure first `[F]`
**Risk:** medium
**Why:** optimizing without measuring makes it impossible to know which change helped, and usually none of them did.
**FIND:** take baseline measurements for the detected stack and write them into the report: bundle size, first meaningful paint or cold start, request count at startup, response time of the slowest endpoint, memory. Record the conditions too (device, network, cold or warm).
**FIX:** nothing to fix here. The pack-level performance checks (W5, M5, S5) build on this baseline.
**VERIFY:** the same measurements are taken again at the end of the phase and a before/after table goes into the report.

---

## PHASE 8: Decision and ship

### C8.1 Closing the report
**FIND:** gather every finding, order the open ones by risk, list the `not sure` items.
**FIX:** each open finding gets one of three labels in the report: closed, launch blocker, or knowingly accepted risk (with the reason and who decided).
**VERIFY:** the report ends with a GO or NO-GO call and its reasoning. If NO-GO, one sentence naming what turns it into a GO.

### C8.2 Ship
**FIND:** read the project's own deploy flow (`CLAUDE.md`, overlay, README). Which repo, which command, in what order, where the build happens, whether an environment change needs an extra step, how to roll back.
**FIX:** commit messages are in English and follow conventional commits. Verification passes before the deploy. **Deploying to production requires approval.**
**VERIFY:** the deploy command completes without error and the shipped commit is confirmed live.

### C8.3 Verify live
**FIND:** build the post-deploy checklist: health endpoint, security headers, HTTPS redirect, the critical user flow (sign in, home, primary action), errors in the logs, monitoring green.
**FIX:** if any of it fails, roll back, find the cause, try again.
**VERIFY:** the whole list passes and the output goes into the report. **Shipcheck does not close until it does.**

### C8.4 Update the overlay
**FIND:** collect everything project-specific learned in this run: known risks, mistakes that must not repeat, project-specific checks, verification commands, blockers left open.
**FIX:** create or update `.claude/shipcheck.md`.
**VERIFY:** reading the overlay shows that the next run will not start from zero.
