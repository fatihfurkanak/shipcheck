# API and Server Pack (S)

Active when we wrote a server, an API route, a server action or an edge function.

---

## PHASE 2: Leaks

### S2.1 Response field filtering `[F]`
**Risk:** critical
**Why:** this is the most commonly missed leak: the endpoint works, authorization is checked correctly, and then the response returns the stored record **as is**. Fields that never appear on screen are in the payload and readable from the network tab.
**FIND:** call every endpoint for real and inspect the response field by field. Flag: password hashes, one-time codes, secret and token fields, internal ids, internal notes and operator-only fields, other users' data, contact details belonging to other users, `createdBy` and internal status fields, debug fields. On list endpoints: how many fields come back per record and is every one of them used on screen. On relation expansions (join, include, populate): what extra comes along.
**FIX:** define an explicit output shape per endpoint and build the response from it. Never return the stored record directly; put the selected fields behind an allowlist. Where one resource returns different shapes to different roles, keep those in separate functions.
**VERIFY:** while signed in, call every endpoint and paste the raw response into the report. Not one unused sensitive field may remain. Compare the "my profile" and "user list" endpoints across two different accounts in particular.

---

## PHASE 3: Access control

### S3.1 Endpoint inventory and authorization matrix `[F]`
**Risk:** critical
**Why:** until every endpoint's exposure is in one table, the one that was left open goes unnoticed. The rest of the audit builds on this table.
**FIND:** build the list from the **deployed platform first, the repo second**, then diff the two. For serverless the repo is not the inventory: functions get pushed from a dashboard or a one-off CLI call and never committed, so grepping the codebase silently rates them safe. `supabase functions list`, `firebase functions:list`, `vercel ls`, `wrangler deployments list`, `gcloud functions list`. Anything live that the repo does not have is a finding by itself, and `supabase functions download <slug>` gets you its source to review.

Fill in a row per endpoint: path, method, **who can call it**, role required, rate limited, input validated, which hostname serves it, what it returns, and whether it spends money (SMS, email, model calls, storage). Leave nothing off; flag endpoints left behind from development separately.

Write the "who can call it" column from what the code checks, never from a platform flag. Supabase's `verify_jwt = true` is satisfied by the anon key, which ships in every app bundle, so on its own it means unauthenticated. The same trap exists for Firebase callable functions and for Vercel deployment protection: only a token resolved to a user, or a verified webhook signature, counts as a control.
**FIX:** add the missing control wherever the table has a gap. Close development endpoints in production; a one-off migration or import function that has already run should be deleted, not left deployed. Commit the source of anything that stays.
**VERIFY:** the table goes into the report. Every endpoint gets at least one unauthorized-request attempt in Phase 7, sent with the anon or public key rather than a session token, since that is what a real attacker has.

### S3.2 Horizontal privilege escalation (IDOR) `[F]`
**Risk:** critical
**Why:** if the user id comes from the client, reading someone else's data is a matter of changing a number. It is the most common and cheapest vulnerability there is.
**FIND:** on every endpoint that touches user data, trace where the identity comes from. Is there a user id arriving in the body, a query parameter or a path segment. When a record id is supplied (order, message, file), is ownership checked. Are ids predictable (incrementing integers).
**FIX:** identity comes only from the verified session. Collect ownership checks into one helper rather than rewriting them per endpoint.
**VERIFY:** using A's session, send B's id. B's data must never come back. Try it for every resource type.

### S3.3 Vertical privilege escalation and the role surface
**Risk:** critical
**Why:** hiding a button is not an authorization check. An action invisible in the UI still runs when the endpoint is called directly.
**FIND:** for everything hidden by role in the UI, does the endpoint behind it enforce the same check. Where does the role come from (a session claim, or a data lookup per request). **Is there any endpoint that assigns or changes a role**, and who can call it. Among the fields a user can write on their own record, are there privilege fields: role, plan, balance, verified flag.
**FIX:** enforce roles on the server, in one helper. Privilege fields are not user-writable; use an allowlist on write paths. If a role-granting endpoint is not needed, delete it.
**VERIFY:** call an admin endpoint with a normal user's session; it must be refused. Try writing a `role` or plan field to your own record; it must not persist.

### S3.4 Administrative surface
**Risk:** critical
**Why:** assuming nobody knows the address is not security; admin paths are found by scanning.
**FIND:** every administrative path and endpoint: panels, database UIs, queue dashboards, metrics endpoints, debug endpoints, diagnostics beyond a health check. For each: is there authentication, is the role checked server-side, does it need to be reachable in production at all, is it on a separate hostname. If authentication is password based, is the comparison constant-time and is there a failed-attempt lockout.
**FIX:** add server-side role checks everywhere, close what is unnecessary in production, make comparisons constant-time, add the lockout.
**VERIFY:** sign out and open the admin address; it must land on sign-in. Exceed the lockout threshold with a wrong password; it must block. Attempt to reach an admin path from the public hostname; it must 404.

### S3.5 Rate limiting `[F]`
**Risk:** high
**Why:** with no limit one person can make hundreds of attempts a second, and every attempt bills you for an SMS, an email or a model call. A badly written limiter does damage of its own on top of not protecting anything.
**FIND:** list the endpoints with no rate limit. In particular: sign-in, sign-up, password reset, verification code sending, anything that triggers email or SMS, anything expensive (model calls, file processing, report generation), and search. Then check the existing limiter's behaviour: does it keep adding timestamps after the limit is hit (which extends the window indefinitely), does it clear everything when full (which resets everyone's counter), is the IP key a single address or a block on IPv6, is there a per-account counter, and if it runs distributed is the counter shared.
**FIX:** add limits to the missing endpoints, collect every limit into one configuration, count per IP and per account, and tell a blocked user how long to wait.
**VERIFY:** exceed the threshold locally; it must block. Send a request from a second source at the same time; its counter must be unaffected.

### S3.6 Server-side input validation `[F]`
**Risk:** high
**Why:** required flags and length limits in a form are a courtesy. None of them apply when the request goes straight to the API.
**FIND:** extract the body and parameter fields of every endpoint. For each field: are type, length and range validated, or is whatever arrives accepted as is. Flag in particular: fields that should never come from the client (price, quantity, role, identity, creation time, status), fields accepting unbounded text, numeric fields accepting negative or enormous values, type confusion where an array or object is expected. Is there a total size limit on the request body.
**FIX:** add schema validation to every endpoint and keep the schemas in a shared validation layer. Take the allowlist approach: unknown fields are dropped. Set a body size limit.
**VERIFY:** send each endpoint, in turn: an empty body, `null`, a wrong type, very long text, negative and enormous numbers, and an extra privilege field. Everything must be rejected or dropped, and the server must not crash.

### S3.7 File upload
**Risk:** high
**Why:** unbounded uploads take down your storage bill and your server; the wrong file type turns you into a host for malicious content.
**FIND:** for each upload point: is the size limit enforced on the server (not the client), does the allowed-type list check the extension or the real content type, is the filename used as the user supplied it (path traversal), are uploaded files served from the application root, what `Content-Type` is returned, can one user reach another user's file.
**FIX:** server-side size and type limits, randomly generated filenames, serving from a separate hostname or bucket, re-encoding images, signed and expiring access URLs.
**VERIFY:** try a very large file, an image whose content is HTML, and a filename containing `../`. All three must be rejected. Try guessing another user's file URL.

### S3.8 Webhook signatures
**Risk:** critical
**Why:** anyone can post to a payment webhook that does not verify signatures and grant themselves free access.
**FIND:** every webhook endpoint (payments, email, storage, store notifications, third-party integrations). For each: is the signature verified or is the body trusted as is, **is the raw body signed or a parsed object** (parsing first breaks verification), is there replay protection, is the timestamp checked, is the event source identity verified.
**FIX:** verify signatures using the provider's official method, record event ids to block replays, and on failed verification return 400 without processing the event.
**VERIFY:** send a hand-written unsigned event; it must return 400 with no side effect. Send a valid event twice; the second must be ignored.

### S3.9 Payment and entitlement flow
**Risk:** critical
**Why:** if entitlement follows what the client says, the product is free.
**FIND:** where access entitlement comes from: a verified payment record or a client-supplied field. Is the price set on the server or sent by the client. Are discounts and coupons validated server-side. Does access close on refund, cancellation and failed payment. Can the trial period be abused by repeatedly creating accounts.
**FIX:** price and entitlement are always decided server-side. Amount and plan fields from the client are ignored.
**VERIFY:** send a modified price from the client; the server must use its own. Simulate a cancellation event; access must close.

---

## PHASE 4: Silent leaks

### S4.1 Session management
**Risk:** high
**Why:** a token's lifetime and revocability determine how long a compromise lasts.
**FIND:** how sessions are issued and verified, which signing algorithm is used (is `none` accepted), the lifetime, whether refresh exists, whether sign-out really revokes server-side, whether there is a bulk revocation mechanism and whether its time units are consistent, whether concurrent sessions are capped, and whether a credential change drops old sessions.
**FIX:** pin the signing algorithm, set a sensible lifetime, revoke on sign-out and on credential change.
**VERIFY:** make a request with the old token after signing out; it must be rejected. Tokens with a tampered signature and with `alg: none` must be rejected.

### S4.2 Credential storage and comparison
**Risk:** critical
**Why:** passwords are stored irreversibly. A comparison you wrote yourself leaks timing.
**FIND:** if there are passwords, which algorithm stores them (`bcrypt`, `argon2`, `scrypt`, or `md5`, `sha1` or something hand-rolled), and what the salt and cost settings are. How one-time codes are stored (plain or hashed), their lifetime, and whether they are deleted after use. How fixed secrets are compared (`===` or constant-time). Whether we wrote authentication ourselves or use a provider.
**FIX:** move to a modern hashing algorithm and write the migration plan (re-hash users at their next sign-in). Store one-time codes hashed, single-use and expiring. Use constant-time comparison.
**VERIFY:** read a user row from the data store; if you can read the password, there is a problem. Try the same one-time code twice; the second attempt must be rejected.

### S4.3 Injection surfaces `[F]`
**Risk:** critical
**Why:** placing user input into a command, a query or a template as text hands that user the ability to execute there.
**FIND:** every place user input reaches: shell commands, template substitution, dynamically generated code, regular expressions built from user values (catastrophic backtracking), direct merges after `JSON.parse` (prototype pollution via `__proto__`, `constructor`, `prototype`), and server-side request targets (SSRF: the server fetching a user-supplied URL). Query injection is covered in `pack-data.md` D4.1.
**FIX:** pass shell arguments as an array. Strip dangerous keys from parsed objects and use an allowlist instead of a merge. Bound regular expressions. Put server-side fetch targets behind an allowlist and block internal network addresses.
**VERIFY:** send `{"__proto__":{"role":"admin"}}`; no record may gain privileges. Give a fetching endpoint an internal address such as `http://169.254.169.254`; it must be refused.

---

## PHASE 5: Performance

### S5.1 Query and I/O profile `[F]`
**Risk:** high
**Why:** a single synchronous read or an N+1 query on the request path locks the whole server once user count grows.
**FIND:** for each of the busiest endpoints, what work it does: how many queries, how many file reads, how many outbound calls. Queries running inside loops (N+1). Synchronous file operations on the request path. Large data files re-parsed on every request. Endpoints returning all records with no pagination. Queries missing an index.
**FIX:** collapse N+1s into one query, cache or make synchronous work asynchronous, load large data once at startup, add pagination, create the missing indexes.
**VERIFY:** response time for the slowest endpoint, measured before and after, in the report.

### S5.2 Caching, compression and connections
**Risk:** medium
**Why:** the easy wins live here, and done wrong this is also where data leaks.
**FIND:** is compression on, do static files carry `Cache-Control` and `ETag`, can unchanging responses be cached. **No user-specific response may enter a shared cache.** Database connection pool size and leaks. Timeouts and retry limits on outbound calls.
**FIX:** enable compression, cache static assets aggressively, mark user-specific responses `private, no-store`. Tune the pool, and give every outbound call a timeout and a bounded retry.
**VERIFY:** check the cache headers on a user-specific endpoint. Call the same endpoint with two different accounts; the responses must not cross over.

### S5.3 Memory and resource leaks
**Risk:** high
**Why:** a structure that grows without bound in memory brings the server down within days, and the cause is invisible at deploy time.
**FIND:** everything held in memory: rate-limit maps, code and session maps, caches, queues, event listeners. For each: is there eviction, is there a cap. Unclosed file handles and connections.
**FIX:** give every in-memory structure periodic eviction and an upper bound. Move anything that needs to persist out into the data layer.
**VERIFY:** run the server under load for a while and watch memory; it must not climb indefinitely.
