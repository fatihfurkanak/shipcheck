# Phase 0: Stack Detection

Purpose: decide which check packs run. Entirely read-only. The result goes into the report.

## Detection commands

Run from the project root. `node_modules` is always excluded.

```bash
# 1. Repo and shape
git rev-parse --is-inside-work-tree 2>/dev/null && git remote -v
find . -maxdepth 3 -name package.json -not -path '*/node_modules/*'
ls -d */ 2>/dev/null            # monorepo? how many sub-projects?

# 2. Client stack
grep -l '"next"\|"nuxt"\|"@remix-run\|"astro"\|"vite"\|"react-scripts"\|"@sveltejs' package.json */package.json 2>/dev/null
grep -l '"expo"\|"react-native"' package.json */package.json 2>/dev/null
ls ios/ android/ 2>/dev/null    # native folders
find . -maxdepth 2 -name '*.html' -not -path '*/node_modules/*' | head

# 3. Server stack
grep -l '"express"\|"fastify"\|"hono"\|"koa"\|"@nestjs' package.json */package.json 2>/dev/null
grep -rl 'http.createServer\|Bun.serve\|Deno.serve' --include='*.js' --include='*.ts' . 2>/dev/null | head
ls requirements.txt pyproject.toml go.mod Gemfile composer.json 2>/dev/null
find . -path '*/app/api/*/route.*' -o -path '*/pages/api/*' 2>/dev/null | head   # Next.js API

# 4. Data layer
grep -l 'prisma\|drizzle\|"pg"\|mysql2\|mongodb\|better-sqlite3\|"knex"' package.json */package.json 2>/dev/null
grep -l '@supabase\|firebase\|"convex"\|@planetscale\|@neondatabase\|"@vercel/postgres"' package.json */package.json 2>/dev/null
ls prisma/ drizzle/ migrations/ supabase/ firestore.rules storage.rules 2>/dev/null
grep -rn 'readFileSync\|writeFileSync' --include='*.js' --include='*.ts' . 2>/dev/null | grep -v node_modules | head   # file-based storage

# 5. Infrastructure
ls Dockerfile docker-compose* vercel.json netlify.toml fly.toml .github/workflows 2>/dev/null
ls .env.example .env.sample 2>/dev/null
```

## Profile table

Mark the active packs from what detection found. More than one profile can apply at once. An Expo app with its own Node API is `C, M, S, D, I`.

| Signal | Profile | Active packs |
|---|---|---|
| Only `.html`, `.css`, `.js`, no server | Static page | C, W (subset), I (subset) |
| `next` / `nuxt` / `astro` / `remix` / `vite` / `sveltekit` | Web app | C, W, I (plus S if it has API routes, D if it has data) |
| `expo` / `react-native` / `ios/` / `android/` | Mobile app | C, M, I (plus S and D if it has its own API) |
| `express` / `fastify` / `hono` / `http.createServer` / Next API routes | Our own server | C, S, I (plus D if it has data) |
| `prisma` / `drizzle` / `pg` / `mongodb` / file-based storage | Our own database | C, D |
| `@supabase` / `firebase` | Managed backend | C, D (managed backend section), I |
| `Dockerfile` / `vercel.json` / CI files | Deployed | C, I |

## Static page subset

This protocol is written for web and mobile **applications**. If the target is only a static page or a slide deck, the full protocol is overkill. Run this short set and mark everything else `not applicable`:

`C0.1`, `C1.1`, `C1.2`, `C2.1`, `C2.2`, `C2.3`, `W4.1`, `W4.4`, `W5.1`, `W5.3`, `W6.1`, `I2.1`, `I4.1`, `I6.3`, `C8.2`, `C8.3`

Also check: where form submissions go and whether that endpoint is protected, which third-party scripts are embedded, and whether internal links resolve.

## Finding the gates

Phase 0.2 and Rule 6 need the project's own commands. Look in this order and use whatever exists:

| Gate | Where to look |
|---|---|
| Types | `package.json` scripts for `typecheck` or `tsc`, otherwise `npx tsc --noEmit` if a tsconfig exists |
| Lint | scripts for `lint`, otherwise `npx eslint .`, `npx expo lint`, `ruff`, `golangci-lint` |
| Test | scripts for `test`, otherwise `vitest`, `jest`, `pytest`, `go test ./...` |
| Build | scripts for `build`, otherwise `npx expo export`, `next build`, `docker build` |
| Syntax | for dependency-free Node, `node --check <file>` |
| E2E | `playwright`, `cypress`, `maestro`, or a `.maestro/` folder |

Write the commands you found into the report. The same commands run at the end of every phase.

## Output

Write this block into the report:

```
Stack: <example: Expo mobile app + bare Node API + file-based storage + Docker>
Active packs: C, M, S, D, I
Disabled: W (no browser client)
Gates: npx tsc --noEmit | npx expo lint | node --check server.js | npx expo export
Project overlay: .claude/shipcheck.md present / absent
Checks to run: <count>
```
