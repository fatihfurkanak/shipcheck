# Infrastructure Pack (I)

Active in every project that gets deployed.

---

## PHASE 0: Ground truth

### I0.1 Environment variable inventory `[F]`
**Risk:** medium
**Why:** the gap between what the code reads and what the environment defines produces both silent faults and security holes. If a removed feature's variable stays in the environment, the hole comes back when the code does.
**FIND:** extract every environment variable the code reads. For each runtime (local, staging, production, CI) get the list of defined keys, names only, never values. Produce three lists: read by the code but not defined, defined but no longer read, and inconsistent between environments. Is `.env.example` current.
**FIX:** add what is missing, delete what is no longer read, reconcile `.env.example` with the real list (values blank).
**VERIFY:** startup produces no warning about missing or stale variables, and none of the three lists has an open item.

---

## PHASE 2: Leaks

### I2.1 Files exposed on the server `[F]`
**Risk:** critical
**Why:** the code can be spotless and one file sitting in the web root gives everything away. A `.git` directory hands over the entire source and its history; a `.env` backup hands over every key. These are found by scanning, not by guessing.
**FIND:** request these against the live address and record the status code: `/.git/config`, `/.git/HEAD`, `/.env`, `/.env.local`, `/.env.bak`, `/config.json`, `/package.json`, `/docker-compose.yml`, `/Dockerfile`, `/backup.zip`, `/db.sql`, `/.DS_Store`, `/server.js`, source map files. Is directory listing enabled (open a folder URL). Are editor backup files served (`file~`, `.swp`, `.orig`). Can the upload directory be listed. Is the static root the same directory as the application root.
**FIX:** make the static root only the directory meant to be published. Block dotfiles and known risky patterns at the proxy layer. Turn directory listing off. Delete backup files from the server.
**VERIFY:** run the whole list through `curl -s -o /dev/null -w '%{http_code}'` and put the results in the report. None may return 200. If a file did leak, every key inside it counts as burned and gets reissued (see C2.4).

---

## PHASE 4: Silent leaks

### I4.1 HTTPS and certificates `[F]`
**Risk:** high
**Why:** while the cleartext door stays open, someone in the middle can read session material. A certificate on its own is not enough; the redirect is what closes the door.
**FIND:** for every domain and subdomain: does a cleartext request redirect permanently to TLS, is `Strict-Transport-Security` set and for how long, when does the certificate expire and does it renew automatically, does it cover all subdomains, is there mixed content.
**FIX:** set the redirect at the proxy or hosting layer, add HSTS, confirm auto-renewal, fix mixed content.
**VERIFY:** `curl -sI http://<domain>` returns 301. The certificate expiry goes into the report and into monitoring.

### I4.2 Where headers are set `[F]`
**Risk:** medium
**Why:** if headers are added at both the proxy and the application, they collide; a setting changed in one is neutralized by the other, silently.
**FIND:** which layer sets the security headers (proxy, hosting platform, application, CDN). Does any header arrive from more than one place. Does every subdomain get the same policy.
**FIX:** pick one layer as the source and remove the header from the other. Record which layer is the source in the overlay.
**VERIFY:** in `curl -sI`, each header appears exactly once with the expected value.

---

## PHASE 6: Launch day

### I6.1 Dependency audit `[F]`
**Risk:** medium
**Why:** AI sometimes suggests a package name that does not exist, and someone can register that name and publish something malicious under it. Unpinned versions change quietly.
**FIND:** list packages with known vulnerabilities, separating critical and high. Is there a lockfile and are versions pinned. **Check the package names one by one:** do they exist, are they maintained, are download counts plausible, and flag anything that could be a typosquat. Are there install scripts. Do transitive dependencies carry known risk.
**FIX:** produce a safe upgrade plan: non-breaking upgrades first, major jumps separately. **Major upgrades require approval.** Do not update everything at once.
**VERIFY:** the audit command reports zero critical. After upgrading, the Phase 0 gates pass again.

### I6.2 Unused dependencies and dead code
**Risk:** low
**Why:** every extra package is attack surface and every dead file is a source of misunderstanding.
**FIND:** which dependencies are actually imported. Files nothing imports. Pages, templates, scripts and assets no longer in use. Commented-out blocks of code.
**FIX:** remove what is unused. Write one line explaining anything that stays deliberately.
**VERIFY:** after removal the Phase 0 gates pass and the build runs.

### I6.3 Monitoring and alerting `[F]`
**Risk:** medium
**Why:** monitoring can be in place and still miss a new service or domain, in which case the outage is silent and the user reports it.
**FIND:** what is monitored: is every domain and subdomain checked separately, is the health endpoint in there, is certificate expiry watched, are there disk and memory thresholds, is the error rate tracked. Where do alerts go and does that channel actually work. Where are logs written and how long are they kept.
**FIX:** add the missing monitors, set thresholds, test the alert channel.
**VERIFY:** deliberately break one monitor, confirm the alert arrives, put it back.

### I6.4 Cost ceilings and budget alerts `[F]`
**Risk:** high
**Why:** most cloud and messaging services have no upper limit. One runaway loop or a burst of malicious traffic multiplies the bill overnight.
**FIND:** list every usage-priced line item: server and function runtime, database reads and writes, storage, bandwidth, model calls, SMS, email, maps and similar outbound calls. For each, how far a malicious or buggy loop could inflate it. Places in the code that could loop without bound (retry logic, queue handlers, self-triggering jobs, webhook chains).
**FIX:** put a per-user daily cap and a global hourly cap on expensive calls, and decide what happens when the cap is hit. Set budget alerts at the providers (50, 90, 100 per cent). Bound retries and add backoff.
**VERIFY:** try to exceed the cap locally; it must block. Set the budget alert at the provider and confirm the test notification arrives.

### I6.5 Secret management
**Risk:** high
**Why:** you cannot plan rotation without knowing where each secret lives and who can reach it.
**FIND:** for each secret: where it lives (environment file, secret manager, CI variables, team shares), who has access, when it was created, whether there is a rotation plan. Has access been removed for anyone who left. Are CI/CD secrets visible to forked branches.
**FIX:** consolidate secrets into one source, narrow access, and set a rotation period per secret.
**VERIFY:** a secret inventory table goes into the report, each row naming the location, who can reach it, and the last rotation.

---

## PHASE 8: Ship

### I8.1 Deploy and rollback
**Risk:** high
**Why:** if nobody knows how to roll a deploy back, the first problem leaves production broken for a long time.
**FIND:** the deploy flow step by step, where the build happens, whether an environment change needs an extra step (in some setups a restart does not re-read variables and the container must be recreated), whether the deploy waits on a health check, how rollback works and whether it has been tried, whether database migrations are reversible, whether it is zero-downtime.
**FIX:** add the missing steps to the deploy script: health wait, log dump on failure, a rollback command. Record the steps in the project overlay.
**VERIFY:** run a rollback once, in staging or at a safe moment. The post-deploy health check must pass automatically.
