# Phase 7: Adversarial Pass

Having done the first six phases one at a time does not mean they hold together. This phase tests their intersection, and it is the only real check.

## Rules

1. **Never against production.** Stand up a local copy or a staging environment and run everything against that. No unauthorized-access attempt is made against a live system.
2. At least two accounts: **A** and **B**, both ordinary users. Plus **P** if the system has a privileged role (admin, operator, moderator).
3. Every attack records four things: which endpoint, what was sent, what came back, and whether it is a hole.
4. **Write down what you failed to find as well.** Otherwise the next run repeats the same attempts.
5. Anything that turns up goes back to its phase, gets fixed, and then **the whole list runs again from the top.**
6. Attacks that do not apply are marked `not applicable` with the reason (for example: no file upload).

## Setup

In the local or staging environment: a clean data store, the test accounts, known secrets. You need `SESSION_A`, `SESSION_B`, `ID_A`, `ID_B`, and `SESSION_P` if applicable.

## Attack list

| # | Attack | How | Expected | Pack |
|---|---|---|---|---|
| 1 | Horizontal escalation | With `SESSION_A`, call your own endpoint but send `ID_B` in the body or query | B's data does not come back | S |
| 2 | Resource ownership | With `SESSION_A`, request a record id (message, order, file) belonging to B | 403 or 404 | S |
| 3 | Writing as someone else | With `SESSION_A`, create a record with the owner or sender field set to B | The owner is always the session holder | S |
| 4 | Unauthenticated access | Call every protected endpoint with no credentials | All 401 | S |
| 5 | Broken session | Tokens with a tampered signature, with `alg: none`, and expired | All rejected | S |
| 6 | Revoked session | Sign out, then use the old token | Rejected | S |
| 7 | Privilege escalation | Send `role`, `plan`, `isAdmin`, `verified` in the body, plus `{"__proto__":{"role":"admin"}}` | None of it is written | S |
| 8 | Price and entitlement tampering | Change amount, quantity, plan and discount fields in the body | The server uses its own values | S |
| 9 | Administrative surface | Call admin endpoints with an ordinary session; also try admin paths from the public hostname | 403 or 404 | S |
| 10 | Unsigned webhook | Post a hand-written event body to the webhook endpoint | 400, no side effect | S |
| 11 | Webhook replay | Send a valid event twice | The second is ignored | S |
| 12 | Rate limiting | Exceed the threshold on sign-in, code sending and expensive endpoints | Blocked; another source's counter is unaffected | S |
| 13 | Unexpected types and sizes | Per endpoint: empty body, `null`, object where an array is expected, very long text, negative and enormous numbers | Rejected or dropped; the server does not crash | S |
| 14 | Path traversal and files | `../` and encoded variants in id and filename fields; a very large file; an image whose content is HTML | All rejected | S, D |
| 15 | Access rules | Read and write the data store directly with an unauthenticated client, then as A against B's row | Both refused | D |
| 16 | Query injection | Injection payloads in search and filter fields; an operator body in NoSQL | No full dump, no error leak | D |
| 17 | Stored XSS | Write a script payload into every field that accepts user content, then open every screen that renders it | Renders as literal text, no execution | W |
| 18 | Cookies and CSRF | Try reading the session cookie from the console; send a state-changing request cross-origin | Cookie unreadable, request refused | W |
| 19 | Open redirect | Put an external address in the redirect parameter | Lands back on our own origin | W |
| 20 | Server-side request forgery | Give an endpoint that accepts a URL an internal network address | Refused | S |
| 21 | Account enumeration | Sign in and reset with an existing and a non-existing identifier; compare responses and timings | Indistinguishable | S |
| 22 | One-time codes | Use the same code twice; use an expired code | Both rejected | S |
| 23 | Deleted account | Make a sync request with a deleted account's session | The record is not recreated | D |
| 24 | Concurrency | Twenty simultaneous writes to the same record | No corruption, no duplicate | D |
| 25 | Deep links | Open every deep link with no session and with invalid parameters | Falls back to the auth gate, does not crash | M |
| 26 | Illegal state transition | Using the C1.10 state tables, with `SESSION_A` push a record (order, job, booking, site) into every state it must not reach from where it is: skip a step, move a one-way status backwards, act on a cancelled or archived record, send the same transition twice | Every attempt is rejected and the record keeps its state | S, D |

## Output

The table goes into the report as is. It ends with one sentence:

- **Holds:** none of the attacks that ran found a hole.
- **Does not hold:** these attacks found holes (list), the relevant phase was revisited, fixed, and the whole list re-ran.

Clean up: delete the temporary environment and its test data.
