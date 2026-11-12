# Shipcheck Report: <project> / <YYYY-MM-DD>

**Mode:** full / report / security / fast
**Codebase:** <repo> `<commit>` (all of them if more than one)
**Start:** <time>  **End:** <time>

## Stack and scope

```
Stack:
Active packs:
Disabled:
Gates:
Project overlay: present / absent
Checks to run:
```

---

## Summary

| | Count |
|---|---|
| Total findings | |
| critical | |
| high | |
| medium | |
| low | |
| Closed | |
| Left open | |
| `not sure` | |
| Clean | |
| `not applicable` | |

**Decision:** GO / NO-GO
**Reasoning:** <one paragraph>
**If NO-GO:** it becomes GO once: <one sentence>

---

## Launch blockers

| # | Check | Problem | How it closes | Status |
|---|---|---|---|---|

---

## Findings

Format: check code, `file:line`, one sentence on the problem, risk, one sentence on the fix.
Never write a secret value; location and first four characters only.

### PHASE 0: Ground truth, detection, gates
- [ ] C0.1 Working tree and rollback point
- [ ] C0.2 Automated gates
- [ ] C0.3 Project context
- [ ] C0.4 Production health
- [ ] I0.1 Environment variable inventory

**End-of-phase gates:** <result>

### PHASE 1: Correctness
- [ ] C1.1 Screen and route inventory
- [ ] C1.2 Interaction inventory
- [ ] C1.3 Client and server contract
- [ ] C1.4 State coverage
- [ ] C1.5 Automated test run
- [ ] C1.6 Business logic and calculation correctness
- [ ] C1.7 Boundary cases and malformed input
- [ ] C1.8 Concurrency and double submission
- [ ] C1.9 Persistence and recovery
- [ ] C1.10 Implicit state machines

**Calculation verification table (C1.6):**

| Calculation | Input | Expected | Actual | Result |
|---|---|---|---|---|

**State table (C1.10):**

| Machine (fields) | States | Allowed transitions | Triggered by | Guard at | Timeout / sweeper |
|---|---|---|---|---|---|

**End-of-phase gates:** <result>

### PHASE 2: Leaks
- [ ] C2.1 Secrets in client-bound code
- [ ] C2.2 Secret files in the repo
- [ ] C2.3 Git history sweep
- [ ] C2.4 Burned keys and rotation state
- [ ] C2.5 Sensitive data in logs
- [ ] C2.6 Internal detail in error messages
- [ ] W2.1 Public-prefixed variables
- [ ] W2.2 Source maps and build output
- [ ] W2.3 Server data bleeding into the client
- [ ] M2.1 Secrets in the app binary
- [ ] M2.2 Signing material
- [ ] S2.1 Response field filtering
- [ ] I2.1 Files exposed on the server

**Exposed-file sweep (I2.1):**

| Path | Status code |
|---|---|

**End-of-phase gates:** <result>

### PHASE 3: Access control
- [ ] S3.1 Endpoint inventory and authorization matrix
- [ ] S3.2 Horizontal privilege escalation (IDOR)
- [ ] S3.3 Vertical privilege escalation and the role surface
- [ ] S3.4 Administrative surface
- [ ] S3.5 Rate limiting
- [ ] S3.6 Server-side input validation
- [ ] S3.7 File upload
- [ ] S3.8 Webhook signatures
- [ ] S3.9 Payment and entitlement flow
- [ ] D3.1 Data access rules
- [ ] D3.2 Admin key exposure

**Authorization matrix:**

| Endpoint | Method | Auth | Role | Limit | Validation | Host |
|---|---|---|---|---|---|---|

**End-of-phase gates:** <result>

### PHASE 4: Silent leaks
- [ ] W4.1 XSS
- [ ] W4.2 Cookies and session storage
- [ ] W4.3 CSRF
- [ ] W4.4 Security headers and CSP
- [ ] W4.5 Clickjacking and open redirect
- [ ] W4.6 CORS
- [ ] M4.1 On-device storage
- [ ] M4.2 Network security
- [ ] M4.3 Deep links and URL schemes
- [ ] M4.4 Screen, clipboard and notification leaks
- [ ] S4.1 Session management
- [ ] S4.2 Credential storage and comparison
- [ ] S4.3 Injection surfaces
- [ ] D4.1 Query injection
- [ ] D4.2 Path traversal and file-based storage
- [ ] D4.3 Sensitive data at rest
- [ ] I4.1 HTTPS and certificates
- [ ] I4.2 Where headers are set

**End-of-phase gates:** <result>

### PHASE 5: Performance
- [ ] C5.1 Measure first
- [ ] W5.1 Bundle size and code splitting
- [ ] W5.2 Loading metrics
- [ ] W5.3 Images, fonts and third-party scripts
- [ ] W5.4 Render strategy and caching
- [ ] M5.1 Cold start and bundle size
- [ ] M5.2 Render and lists
- [ ] M5.3 Animation thread
- [ ] M5.4 Image and media assets
- [ ] M5.5 Timers, subscriptions and battery
- [ ] S5.1 Query and I/O profile
- [ ] S5.2 Caching, compression and connections
- [ ] S5.3 Memory and resource leaks

**Measurements:**

| Metric | Before | After | Conditions |
|---|---|---|---|

**End-of-phase gates:** <result>

### PHASE 6: Launch day
- [ ] W6.1 Privacy and consent
- [ ] W6.2 Accessibility baseline
- [ ] W6.3 SEO and sharing
- [ ] M6.1 Store compliance
- [ ] M6.2 Purchases and entitlement
- [ ] M6.3 Versioning and the OTA rule
- [ ] M6.4 Device and OS matrix
- [ ] D6.1 Backup and restore drill
- [ ] D6.2 Account and data deletion
- [ ] D6.3 Data inventory and retention
- [ ] I6.1 Dependency audit
- [ ] I6.2 Unused dependencies and dead code
- [ ] I6.3 Monitoring and alerting
- [ ] I6.4 Cost ceilings and budget alerts
- [ ] I6.5 Secret management

**End-of-phase gates:** <result>

### PHASE 8: Decision and ship
- [ ] C8.1 Closing the report
- [ ] C8.2 Ship
- [ ] C8.3 Verify live
- [ ] C8.4 Update the overlay
- [ ] I8.1 Deploy and rollback

**Live verification output:** <list>

### PHASE 7: Adversarial pass

| # | Attack | What was sent | What came back | Hole? |
|---|---|---|---|---|

**Result:** holds / does not hold

### Project-specific checks (from the overlay)
- [ ] P...

---

## Clean checks

<list of codes>

## Not applicable

| Code | Why not applicable |
|---|---|

## `not sure` items

| Code | Why it could not be settled | What is needed |
|---|---|---|

## Knowingly accepted risks

| Code | Risk | Why accepted | Who decided |
|---|---|---|---|

## To add to the overlay

Learned in this run, to be written into `.claude/shipcheck.md`.

- 
