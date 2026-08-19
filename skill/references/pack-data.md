# Data Pack (D)

Active when there is a database, a managed backend (Supabase, Firebase), object storage or file-based storage.

---

## PHASE 3: Access control

### D3.1 Data access rules `[F]`
**Risk:** critical
**Why:** projects built on a managed backend usually start in test mode: anyone can read and write everything. That setting is silent, and the app keeps working perfectly.
**FIND:** extract the rules in force (Supabase RLS policies, Firestore and Storage rules, database roles and grants) and explain them in plain language: who can read what, who can write what. **Flag every table, collection and bucket that is publicly readable or writable.** Is row-level security actually **enabled** on each table (writing a policy is not enough, the feature has to be on). Have the rules ever been tested.
**FIX:** make the default DENY, then open exactly what is needed. The right rule per table: a user reaches only their own rows, and writable columns are restricted. Show the proposed rule set before applying it.
**VERIFY:** **try reading data with an unauthenticated client.** If data comes back, there are no rules. Then, as user A, try to read and write user B's row. Test every table separately.

### D3.2 Admin key exposure `[F]`
**Risk:** critical
**Why:** an admin key (`service_role`, an admin SDK credential file) bypasses every access rule. If it reaches the client, the database is wide open.
**FIND:** search client code and build output for admin keys. Confirm the client only uses the public key. List every server-side use of the admin key and ask whether each is genuinely necessary; work done with the admin key skips the access rules, so authorization has to be enforced by hand there.
**FIX:** remove the admin key from the client entirely, then revoke and reissue it. Add explicit authorization checks on every server path that uses it.
**VERIFY:** search the build output for the first six characters of the key; nothing should match. Confirm at the provider that the old key no longer works.

---

## PHASE 4: Silent leaks

### D4.1 Query injection `[F]`
**Risk:** critical
**Why:** putting user input into query text gives that user the ability to run commands against your database.
**FIND:** every query built by string concatenation: template literals, `+` concatenation, dynamic column and table names, dynamic sort fields, and raw-query escape hatches even when an ORM is in use. On the NoSQL side, places where a user body is passed straight into a query object (operator injection: `$ne`, `$gt`, `$where`). For each, which input is user-supplied and what a malicious value would do.
**FIX:** convert everything to parameterized queries. Where parameters are impossible (column, table, sort direction) use an allowlist. In NoSQL, validate types before the body reaches the query.
**VERIFY:** put classic injection payloads into search fields; all records must not come back and no error may leak. In NoSQL, send a body like `{"$ne":null}`; it must be rejected.

### D4.2 Path traversal and file-based storage
**Risk:** critical
**Why:** if data is kept as files and a user-controlled value reaches the filename, it becomes possible to read or write outside the data directory.
**FIND:** every place a file path is built. Where the value comes from, whether it is validated, and whether the resolved path is checked to stay inside the root. Also file locking: does concurrent writing to the same record corrupt it, and are writes atomic (temp file plus rename).
**FIX:** validate every value that enters a path against a narrow pattern. Check that the resolved path starts with the root. Make writes atomic.
**VERIFY:** send an identifier containing `../` and its encoded variants; it must be rejected. Fire twenty concurrent writes at the same record; the file must not corrupt.

### D4.3 Sensitive data at rest
**Risk:** high
**Why:** in a breach, which fields are plain text determines the size of the damage.
**FIND:** build an inventory of the personal and sensitive fields we store: identity numbers, phone, address, health data, payment details, location, children's data. For each: do we genuinely need to store it, is it encrypted, is it masked when displayed, who can read it. Is encryption at rest enabled in the storage layer. Are payment details held by us (they should sit with the provider).
**FIX:** stop collecting what is not needed. Encrypt the sensitive fields that remain. Do not hold payment details yourself.
**VERIFY:** read one record from the data store and write into the report which fields are plain text.

---

## PHASE 6: Launch day

### D6.1 Backup and restore drill `[F]`
**Risk:** high
**Why:** you find out there is no backup on the day you need to restore. A backup that has never been tested is not a backup.
**FIND:** is automated backup on, how often, how far back does it reach. Do backups sit in the same account and region as the database. Are uploaded files backed up too. Do backups contain secrets (environment files, signing keys). Has a restore ever been performed. Where destructive commands (`drop`, `truncate`, bulk deletes, reset scripts) appear in the codebase.
**FIX:** set up or complete the backup. Exclude files containing secrets. Keep a copy outside production. Write down the restore steps.
**VERIFY:** **actually restore a backup once**, into a temporary target without touching production, and compare record counts. An untested backup is not a backup.

### D6.2 Account and data deletion
**Risk:** high
**Why:** marking a record deleted does not delete data; the user's request goes unmet and the data is still there in a breach. Mobile stores also require in-app account deletion.
**FIND:** trace every deletion path (user deletes their own account, an operator deletes it). For each: is the record really deleted or just flagged, is the session revoked, does the record get recreated when the user signs in again (is there a tombstone), is related data deleted. **List how many separate places hold data belonging to a user:** primary store, file storage, mailing list, analytics, third-party services, logs, backups, caches.
**FIX:** build a complete deletion flow: a reasonable grace period, then permanent deletion from every system. List separately what cannot be deleted (legal retention, backups); those belong in the privacy notice.
**VERIFY:** create a test account, generate data, delete it. Then search the data store for that user's id and email; nothing should match. Make a sync request with the deleted account's session; the record must not be recreated.

### D6.3 Data inventory and retention
**Risk:** medium
**Why:** GDPR and KVKK both expect a written account of what you collect, why, and for how long. That question arrives on audit day, not launch day.
**FIND:** the list of every personal data field collected, with a purpose and a retention period for each. The third parties data flows to (analytics, email, SMS, payments, cloud) and the contractual status of each. Does the privacy notice match this list. Is there a data export (portability) path.
**FIX:** write the inventory, set retention periods, and schedule a job that deletes expired data. Reconcile the notices with the inventory.
**VERIFY:** the inventory table goes into the report. Compare the list in the privacy notice against the fields actually collected, one by one.
