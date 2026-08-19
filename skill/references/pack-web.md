# Web Client Pack (W)

Active when anything runs in a browser: Next.js, Nuxt, Astro, Remix, SvelteKit, a Vite/React SPA, admin panels, static pages.

---

## PHASE 2: Leaks

### W2.1 Public-prefixed variables `[F]`
**Risk:** critical
**Why:** `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `REACT_APP_` and `NUXT_PUBLIC_` expose the value to the browser by definition. A key gets moved behind that prefix to make an error go away, and nothing complains.
**FIND:** list every variable using those prefixes (`.env*`, code, CI config). For each, one question: would it be a problem if this value were public?
**FIX:** take anything that must stay secret out of the prefix, move it server-side, and reach it from the client through an endpoint. Revoke and reissue every key that was exposed by accident.
**VERIFY:** the full list goes into the report with a one-sentence justification for each: "safe to expose because ...". Any value without a justification does not stay.

### W2.2 Source maps and build output
**Risk:** high
**Why:** a production source map hands over the entire source, comments included, and comments are where notes live.
**FIND:** are `.map` files served in production, what is the sourcemap setting, are they uploaded to the error tracker and then withheld from the public. Does the build output still contain comments and internal identifiers.
**FIX:** do not serve source maps in production; upload them to the error tracker separately. Turn minification on.
**VERIFY:** requesting the `.map` next to a live `.js` file returns 404.

### W2.3 Server data bleeding into the client
**Risk:** critical
**Why:** when SSR or server components serialize a whole record to the client (hydration payload, loader data), it is in the page source even if it never appears on screen.
**FIND:** extract everything that crosses from server to client: the hydration payload, loader returns, `getServerSideProps`, props passed from server components into client components. What is in there: password hashes, emails, phone numbers, internal ids, other users' records, the full user object.
**FIX:** send only the fields the screen needs. Narrow records before they cross the boundary.
**VERIFY:** while signed in, view the page source and search for your own email, your hash and internal ids. Nothing should match.

---

## PHASE 4: Silent leaks

### W4.1 XSS `[F]`
**Risk:** high
**Why:** user-written content rendered without escaping can steal other users' sessions. Not just your own scripts read it; any third-party script on the page can.
**FIND:** `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `{@html}`, template syntax that disables escaping, markdown or HTML embedding, user-supplied URLs placed into `href` or `src`, user data injected into a JSON blob inside a `<script>` tag. For each, where the content comes from and whether it is sanitized.
**FIX:** if plain text is enough, use `textContent`. If HTML is genuinely required, add a trusted sanitizer (DOMPurify) with a narrow allowlist. Check the scheme on user URLs and block `javascript:` and `data:`. Escape the `</script>` sequence in injected JSON.
**VERIFY:** put `"><img src=x onerror=alert(1)>` into every field that accepts user content and look at the output. No alert, and the text renders literally. Repeat for values that land inside HTML attributes.

### W4.2 Cookies and session storage
**Risk:** high
**Why:** a session cookie without `HttpOnly` can be read by any script on the page. So can a token in `localStorage`.
**FIND:** where the session lives (cookie, `localStorage`, `sessionStorage`, memory). Whether cookies carry `HttpOnly`, `Secure` and `SameSite`. Token lifetime, whether refresh exists, and whether signing out actually invalidates it server-side.
**FIX:** move the session into an `HttpOnly` + `Secure` + `SameSite=Lax` cookie. Set a sensible lifetime. Invalidate server-side on sign-out.
**VERIFY:** type `document.cookie` in the console; the session cookie must not be listed. After signing out, make a request with the old token; it must be rejected.

### W4.3 CSRF
**Risk:** high
**Why:** if the session travels in a cookie, another site can make the user's browser call your API and the cookie goes along automatically.
**FIND:** for every state-changing endpoint (POST/PUT/PATCH/DELETE): does the session come from a cookie, is there a CSRF token or `SameSite` protection, is `Origin` or `Referer` checked. Is the framework's built-in protection enabled (server actions, form actions).
**FIX:** use `SameSite=Lax` or `Strict`, plus a token or `Origin` check on state-changing endpoints. An API that only accepts an `Authorization` header is not exposed to CSRF; note that in the report rather than adding machinery.
**VERIFY:** simulate a cross-origin form submission; it must be rejected.

### W4.4 Security headers and CSP `[F]`
**Risk:** medium
**Why:** these are one-line settings that make the browser defend you. No framework adds the full set on its own.
**FIND:** `curl -sI <address>` and check for `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options` (or CSP `frame-ancestors`), `X-Content-Type-Options: nosniff`, `Referrer-Policy` and `Permissions-Policy`. Note which layer sets them (proxy or application) and whether the two collide. Check every subdomain separately.
**FIX:** add what is missing. **Deploy CSP in report-only mode first** (`Content-Security-Policy-Report-Only`) so you can see what it would block without breaking the site. Sweep the project's third-party scripts (fonts, analytics, payments) into the policy and list which ones you added. Switching to enforcing **requires approval**.
**VERIFY:** all headers appear in `curl -sI`. After a few days of report-only observation, switch to enforcing.

### W4.5 Clickjacking and open redirect
**Risk:** medium
**Why:** a page that can be framed can be clicked through invisibly. An unvalidated redirect parameter becomes a phishing tool.
**FIND:** is `frame-ancestors` or `X-Frame-Options` set. Find every redirect: `?next=`, `?redirect=`, `?returnTo=` style parameters, whether they are validated, and whether post-login redirect can leave your origin.
**FIX:** block framing. Route redirect targets through one helper backed by an allowlist; permit only relative paths on your own origin.
**VERIFY:** sign in with `?next=https://evil.example`; you must land back on your own site.

### W4.6 CORS `[F]`
**Risk:** high
**Why:** a wildcard CORS policy lets any site talk to your API. It gets opened during development to make an error go away and never closed; combined with credentialed requests, another site can read your users' data.
**FIND:** locate the CORS configuration (application, proxy or platform layer). State: which origins are allowed right now, whether credentialed requests (cookies or authorization headers) are permitted, which methods and headers are open, whether `Access-Control-Allow-Origin` simply reflects the incoming `Origin` (reflecting is equivalent to a wildcard), and how long preflight responses are cached.
**FIX:** restrict allowed origins to our own domains, with separate lists for production and development. Close unnecessary methods and headers. Note that a wildcard cannot be combined with credentialed requests. Mobile apps are not subject to CORS, so mobile is not a reason to keep it open. List which requests the change might break.
**VERIFY:** make a request from a disallowed origin; the browser must block it. `curl -H 'Origin: https://evil.example' -sI <endpoint>` must not reflect that origin. Walk the panel and the forms once by hand.

---

## PHASE 5: Performance

### W5.1 Bundle size and code splitting `[F]`
**Risk:** medium
**Why:** every kilobyte downloaded and parsed lands directly on time-to-interactive.
**FIND:** per-route bundle sizes in the production build, the shared chunk size, the largest dependencies. Does a heavy library needed on one page get pulled into the whole app. Are two libraries doing the same job (two date libraries, two icon sets).
**FIX:** load heavy components dynamically, drop unused dependencies, consolidate duplicates, fix import styles that defeat tree shaking.
**VERIFY:** before/after per-route size table in the report.

### W5.2 Loading metrics `[F]`
**Risk:** medium
**Why:** LCP, CLS and INP are what the user actually feels, and they also feed search ranking.
**FIND:** run Lighthouse or an equivalent against production (mobile profile, throttled network). What the largest contentful element is and when it arrives, where layout shifts happen, what is occupying the main thread.
**FIX:** shorten the critical path: preload the largest image, give shifting elements explicit dimensions, defer scripts that block the main thread.
**VERIFY:** before/after Lighthouse scores and the three metrics go into the report.

### W5.3 Images, fonts and third-party scripts `[F]`
**Risk:** medium
**Why:** on most pages these are the bulk of the weight and all of them are cheap wins.
**FIND:** file size and intrinsic resolution of every image against the size it is displayed at. Modern formats in use, `loading="lazy"` present, dimension attributes set. Fonts: how many families, how many weights, what `font-display` is, whether there is a preconnect. A list of third-party scripts with the weight and the reason for each.
**FIX:** resize and re-encode images, add lazy loading and dimensions. Drop unused font weights. Delete any third-party script without a reason.
**VERIFY:** total transfer size and request count measured before and after.

### W5.4 Render strategy and caching
**Risk:** medium
**Why:** a page rendered on every request when it could be static is both slow and expensive. The reverse is worse: a personalized page cached by mistake shows one user another user's data.
**FIND:** for every route: static or per-request, how long it is cached, what the `Cache-Control` header says. **No response containing user-specific data may enter a shared cache.** Data-fetching waterfalls: chains of requests waiting on each other.
**FIX:** make unchanging pages static, mark personalized responses `private, no-store`, parallelize waterfalls.
**VERIFY:** check the `Cache-Control` header on a personalized page. Open the same page with two different accounts; the data must not cross over.

---

## PHASE 6: Launch day

### W6.1 Privacy and consent `[F]`
**Risk:** high
**Why:** GDPR applies to EU users, KVKK to Turkish ones. Analytics and marketing scripts running before consent are an enforcement risk.
**FIND:** which third-party scripts run and what they collect. Is there a consent banner, does any analytics or marketing script run before consent, does declining actually work. Are the privacy policy, terms and data-processing notice present, current and linked correctly. Does the notice list what the forms actually collect.
**FIX:** stop pre-consent scripts. Add the missing documents. Reconcile the data list in the notice with what is really collected.
**VERIFY:** open the site in a clean browser and watch the network tab without giving consent. No analytics request should go out.

### W6.2 Accessibility baseline
**Risk:** medium
**Why:** basic accessibility failures lose users, carry legal risk in some markets, and most of them take five minutes to fix.
**FIND:** run an automated audit (Lighthouse accessibility or axe). In particular: alt text on images, labels on form fields, colour contrast, keyboard navigation and visible focus, heading hierarchy, the document language attribute.
**FIX:** fix everything the automated audit reports. Then walk the whole app once with the keyboard only.
**VERIFY:** the audit score and any remaining known exceptions go into the report.

### W6.3 SEO and sharing
**Risk:** low
**Why:** none of this raises an error, but if it is missing on launch day the first impression is spent.
**FIND:** does every page have a title and description, and are they distinct. Does the share image resolve. Are `robots.txt` and the sitemap correct. Is there a stray `noindex` left over from staging (the most common mistake). Are canonical URLs right. Is there a 404 page.
**FIX:** fill the gaps. Remove `noindex` from pages that are going live and confirm it stays on the ones that should keep it (panels, internal pages).
**VERIFY:** paste the URL into a share-preview tool. `curl -s <address> | grep -i noindex` returns what you expect.
