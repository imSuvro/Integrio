# RESUME.md — Integrio

## 1. Snapshot

Integrio is a full-stack SaaS workflow automation platform — an n8n / Zapier competitor. Users build automation pipelines on a drag-and-drop visual canvas; workflows start with triggers (Google Forms, Stripe events, manual) and connect to execution nodes (AI providers, Discord, Slack, etc.). The production architecture calls for a custom execution engine with topological sort, credential encryption, real-time status via webhooks + websockets, and a full SaaS billing layer (free/pro tiers, paywalls).

**Current completion: ~10–15%.** The repo contains infrastructure scaffolding only — Next.js app, tRPC API layer, Prisma schema, and a partially wired better-auth setup. None of the product's core features (canvas, execution engine, node types, billing, webhooks) exist in code yet. The last meaningful commit (`e03d82d`, ~December 2025) added the better-auth Prisma schema but left the generated client and migrations in a stale state. The app requires two Prisma repair steps before it will run (see §7).

---

## 2. Stack Translation for MERN+AWS Devs

These are the non-MERN tools in this stack. Everything below maps to something you already know.

| Tool | MERN/AWS Analogy |
|---|---|
| **tRPC** | Like Express routes, but type-safe end-to-end — the frontend gets TypeScript types of backend responses automatically, no manual API contract or OpenAPI spec needed. |
| **Prisma** | Like Mongoose for SQL. Schema-first ORM: you define models in `schema.prisma`, run `prisma generate`, and get a fully type-safe query client. `prisma migrate dev` = `mongoose` schema push, but with proper SQL migrations. |
| **Neon** | Serverless Postgres hosted on AWS under the hood. Works exactly like RDS Postgres — same connection string, same psql — but scales to zero and has no local Docker requirement. |
| **Better Auth** | Like Passport.js + JWT middleware, but batteries-included: handles sessions, OAuth (Google, GitHub), email/password, and DB session storage via an adapter. You call `auth.api.getSession()` instead of `req.user`. |
| **Inngest** | Like AWS EventBridge + SQS + Step Functions combined in one managed service. You define functions that trigger on events; Inngest handles queueing, retries, fan-out, and long-running multi-step workflows. No infra to provision. *(Not yet in codebase.)* |
| **React Flow** | A React library for building node-edge canvas UIs — like building Figma's canvas yourself. You define custom node types as React components; React Flow handles drag, zoom, pan, and edge connections. *(Not yet in codebase.)* |
| **Polar** | Like Stripe Billing + tax/MoR handling in one integration. Handles subscriptions, usage-based billing, and global tax compliance. *(Not yet in codebase.)* |
| **Sentry** | Like CloudWatch Errors + X-Ray, but with a better UI and built-in LLM cost/token monitoring for AI nodes. *(Not yet in codebase.)* |
| **Shadcn/UI** | Not a component library you install — it's a CLI that copies Radix UI + Tailwind component source directly into your repo (`src/components/ui/`). You own and edit the code; no version lock. |
| **Biome** | ESLint + Prettier replacement. One binary, same config file for both linting and formatting. |

---

## 3. Stack

- **Language**: TypeScript 5, React 19
- **Framework**: Next.js 15.5.4 (App Router, Turbopack)
- **Database**: PostgreSQL via Neon (serverless; no local Docker)
- **ORM**: Prisma 6.18.0 — configured via `prisma.config.ts` (Prisma 6 new-style; no `datasource` block in schema)
- **Auth**: `better-auth` 1.4.6 with `prismaAdapter`
- **API layer**: tRPC v11 + TanStack Query v5
- **UI**: shadcn/ui (~50 components copied into `src/components/ui/`) over Radix UI primitives, Tailwind v4
- **Forms**: React Hook Form + Zod v4
- **Linting/formatting**: Biome 2.2.0
- **Planned (not yet installed)**: React Flow (canvas), Inngest (execution engine), Polar (billing), Sentry (monitoring)

---

## 4. Git State

**Current branch**: `authentication/better-auth-setup` (up to date with remote, clean working tree)

| Branch | Last Commit | Purpose |
|---|---|---|
| `main` | `fad9c15` | Merge target; reflects both merged PRs — effectively same state as current branch |
| `authentication/better-auth-setup` | `e03d82d` | better-auth schema + lib setup (current working branch) |
| `TRPC-INITIALIZATION` | `80c492c` | tRPC scaffold (merged into main via PR #1) |

All three branches are present on `origin`. No uncommitted changes.

> `.env` is covered by `.env*` in `.gitignore` — credentials are not committed.

---

## 5. What's Done

**Infrastructure**
- Next.js 15 App Router scaffold with Turbopack
- Biome 2.2.0 configured for linting + formatting (replaces ESLint + Prettier)
- Tailwind v4 + shadcn/ui: ~50 components installed into `src/components/ui/`
- Path alias `@/` → `src/` in `tsconfig.json`

**Database**
- Prisma 6 configured via `prisma.config.ts` (new config-file style; datasource URL from `DATABASE_URL`)
- Singleton `PrismaClient` in [`src/lib/db.ts`](src/lib/db.ts) (global singleton pattern, hot-reload safe)
- Schema defines `User`, `Session`, `Account`, `Verification` models (better-auth shape, String IDs)

**tRPC**
- Full tRPC v11 setup: server caller, React client provider, API route at `/api/trpc`
- Server-side prefetch + `HydrationBoundary` pattern wired in [`src/app/page.tsx`](src/app/page.tsx)
- One working procedure: `trpc.getUsers` → `prisma.user.findMany()`
- `TRPCReactProvider` in [`src/app/layout.tsx`](src/app/layout.tsx)

**Auth**
- `better-auth` installed and initialized in [`src/lib/auth.ts`](src/lib/auth.ts) with `prismaAdapter`
- Prisma schema has the correct better-auth model shape

---

## 6. What's Incomplete or Broken

| Area | State |
|---|---|
| [`src/generated/prisma/`](src/generated/prisma/) | Stale — generated from the **old** schema (Int `id`, `Post` model). `prisma generate` not re-run after schema rewrite. `Post.ts` and `User.ts` in `models/` are wrong. |
| [`prisma/migrations/`](prisma/migrations/) | One migration (`20251026135651`) creates old `User`/`Post` tables. No migration for the new better-auth tables (`session`, `account`, `verification`). |
| [`src/trpc/init.ts`](src/trpc/init.ts) | Context returns hardcoded `{ userId: 'user_123' }` — better-auth session not wired in. |
| [`src/app/client.tsx`](src/app/client.tsx) | Renders raw JSON of users — throwaway placeholder, not product UI. |
| Auth API route | `better-auth` requires a catch-all route at `src/app/api/auth/[...all]/route.ts`. Does not exist. |
| Auth UI | No sign-in, sign-up, or account pages. |
| **Canvas** | React Flow not installed. No canvas page, node types, or edge logic. |
| **Execution engine** | Inngest not installed. No workflow runner, topological sort, or node execution logic. |
| **Billing** | Polar not installed. No subscription tiers, paywalls, or webhook handlers. |
| **Monitoring** | Sentry not installed. |
| App metadata | `layout.tsx` title still reads "Create Next App". |

---

## 7. Architectural Decisions Worth Knowing

**`prisma.config.ts` instead of `datasource` block in schema**
- Decision: Prisma 6 new-style config; `schema.prisma` has only model definitions, no `generator` or `datasource` blocks.
- Assessment: Non-obvious — the Prisma VS Code extension and some CLI commands may not detect the datasource automatically. Ensure `DATABASE_URL` is in `.env`. If Prisma tooling behaves strangely, this is the first thing to check.

**Neon as sole DB (no local Postgres / Docker Compose)**
- Decision: All dev hits the remote serverless Postgres directly.
- Assessment: Acceptable early on, fragile long-term. Schema migrations run against the live shared DB. No offline mode. Worth adding a `docker-compose.yml` with a local Postgres before building the execution engine, which will hit the DB heavily.

**tRPC v11 adapter pattern**
- Decision: Uses `createTRPCOptionsProxy` + `useTRPC()` — the v11 API, not the v10 hooks (`trpc.foo.useQuery()`).
- Assessment: Correct, but breaking-change territory vs. most tutorials online. Don't follow any tRPC guide written before mid-2024.

**Biome over ESLint + Prettier**
- Decision: Single binary handles both linting and formatting.
- Assessment: Good choice — faster, no config conflicts. Run `npm run lint` and `npm run format` instead of the usual ESLint/Prettier commands.

**shadcn/ui component ownership**
- Decision: Components are copied into `src/components/ui/` — you own the source.
- Assessment: Correct pattern for a product. Means you can customize freely but can't `npm update` component changes — you pull updates manually from the shadcn registry.

---

## 8. How to Run Locally

> Prerequisites: Node.js 20+, npm. DB is on Neon — no local Docker needed.

```bash
# 1. Install dependencies
npm install

# 2. Confirm .env at repo root contains:
#    DATABASE_URL=<neon pooled connection string>
#    BETTER_AUTH_SECRET=<32+ char random string>
#    BETTER_AUTH_URL=http://localhost:3000

# 3. Setup hygiene — run once to fix stale state:
npx prisma migrate dev --name add_better_auth_schema  # creates migration for new schema
npx prisma generate                                    # regenerates client from current schema

# 4. Start dev server
npm run dev
# → http://localhost:3000
```

> **Before step 3**: Check the Neon console (or run `npx prisma studio`) to see what tables currently exist. The old migration created `"User"` and `"Post"` tables (quoted, PascalCase). The new schema maps to `user`, `session`, `account`, `verification` (lowercase). Prisma will attempt to drop the old tables — verify there's no data you need.

---

## 9. Where to Resume

**Setup hygiene first** (do once, not feature work):
1. `npx prisma migrate dev --name add_better_auth_schema`
2. `npx prisma generate`

**Auth completion** (prerequisite for any protected routes):
1. Create `src/app/api/auth/[...all]/route.ts` — the better-auth catch-all handler. [better-auth Next.js docs](https://www.better-auth.com/docs/installation#mount-handler).
2. Wire `auth.api.getSession()` into the tRPC context in [`src/trpc/init.ts`](src/trpc/init.ts) to replace the `userId: 'user_123'` stub.
3. Build sign-in / sign-up pages.

**First product features** (the actual Nodebase build begins here):
1. **Canvas page** — install `react-flow` (now `@xyflow/react`), create `src/app/canvas/page.tsx`, define the initial `ReactFlow` provider and empty canvas. This is the product's primary UI.
2. **First node type** — define a manual trigger node component; establish the pattern for how node types are registered and rendered.
3. **Execution engine scaffold** — install `inngest`, define an Inngest client and a first workflow function. Map to your AWS mental model: Inngest function = Lambda triggered by EventBridge event, with built-in SQS-style retry.
4. **Auth + tRPC integration** — once auth is wired, add a `protectedProcedure` to [`src/trpc/init.ts`](src/trpc/init.ts) that validates session before executing (like Express middleware on a route).

---

## 10. Open Questions

1. **Neon DB current state**: Unknown whether the live DB still has the old `User`/`Post` tables or has already been manually updated. Check before running `prisma migrate dev`.

2. **`better-auth` auth API route**: Was the missing `api/auth/[...all]/route.ts` intentionally deferred, or missed? If deferred, what was the blocker?

3. **`Post` model removal**: The old `Post` model was in the original schema and migration but is gone in the current schema. Was this intentional (Nodebase has no blog/post concept) or an accidental overwrite when the better-auth schema template was pasted in?

4. **`VERCEL_URL` env var**: Referenced in [`src/trpc/client.tsx`](src/trpc/client.tsx) for production URL construction. Not in `.env`. Only needed on Vercel deployments — but worth documenting if you deploy elsewhere.

5. **Execution engine design**: Topological sort + credential encryption are mentioned as planned features. No ADR or design doc exists in the repo. Where is that design captured?
