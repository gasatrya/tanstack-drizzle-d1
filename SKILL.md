---
name: tanstack-drizzle-d1
description: Integrate or scaffold a TanStack Start app with Drizzle ORM and Cloudflare D1, deployed to Cloudflare Workers. Use this whenever the user is wiring up a database for TanStack Start on Cloudflare, mentions D1 with TanStack/Drizzle, asks how to access bindings in server functions, hits "env is undefined" errors, is confused about local vs remote database state, or is setting up Drizzle migrations against D1 — even if they don't name all three technologies explicitly. Covers binding setup, per-request DB initialization, the local/remote migration split, and the common failure modes.
---

# TanStack Start + Drizzle + Cloudflare D1

Integration plan for a full-stack TanStack Start app backed by Drizzle ORM and Cloudflare D1, deployed to Cloudflare Workers.

## Verify versions first

This ecosystem moves fast and older guidance goes stale quickly (the Vinxi → Vite plugin migration already invalidated many guides). Before relying on specifics below, confirm the current `@tanstack/react-start` and `@cloudflare/vite-plugin` versions and APIs — web-search the official Cloudflare TanStack framework guide if anything looks off. The canonical pattern as of early 2026 is the `cloudflare:workers` env import with per-request initialization; if you see Vinxi/Nitro configs, they're outdated.

## Mental model (internalize before writing code)

Three facts prevent almost every problem with this stack:

1. **D1 is a binding, not a connection string.** You declare it in `wrangler.jsonc` and it arrives as `env.DB`. There is no host, port, or password.
2. **`env` from `cloudflare:workers` only exists during a request.** Never initialize Drizzle at module top-level — build the `db` instance *inside* each server function handler. Initializing at module scope is the cause of `env is undefined`.
3. **Local and remote are two separate databases.** Local dev uses a SQLite file in `.wrangler/`; production uses real D1 at the edge. They never sync automatically. Migrations and seed data must be applied to each target explicitly with `--local` or `--remote`.

These three are the whole game. Most errors trace back to violating one of them.

## Execution sequence

Follow this order — later steps depend on earlier ones. Full code for each step is in `references/setup-code.md`; read that file when you reach implementation.

1. **Scaffold.** Fresh: `npm create cloudflare@latest -- my-app --framework=tanstack-start`. Existing project: `npm i -D @cloudflare/vite-plugin wrangler` and add the plugin to `vite.config.ts`.
2. **Install Drizzle.** `npm i drizzle-orm` and `npm i -D drizzle-kit`.
3. **Configure Vite.** Add `tanstackStart()` then `cloudflare({ viteEnvironment: { name: "ssr" } })` — order matters.
4. **Create the D1 database.** `npx wrangler d1 create my-app-db`, then copy the returned `database_id`.
5. **Configure Wrangler.** Add the `d1_databases` block with `binding: "DB"`, set `main` to `@tanstack/react-start/server-entry`, and include the `nodejs_compat` flag.
6. **Generate binding types.** `npx wrangler types` (add a `cf-typegen` script). Re-run after any binding change.
7. **Write the schema** in `src/db/schema.ts`.
8. **Configure Drizzle Kit** in `drizzle.config.ts` using the `d1-http` driver. Note: this driver targets the *remote* database — it is separate from local migration handling.
9. **Generate and apply the first migration** to BOTH local and remote (see migrations workflow below).
10. **Add the per-request `getDb()` helper** and a first server function.
11. **Seed local data and test** with `npm run dev`.
12. **Deploy:** apply remote migrations, then `npm run build && wrangler deploy`.

## Migrations workflow (most error-prone step)

The single rule that matters: **apply migrations to each target explicitly.** Forgetting the flag silently hits the wrong database and is the #1 cause of "my schema change didn't work."

```bash
npx drizzle-kit generate                                  # generate SQL from schema
npx wrangler d1 migrations apply my-app-db --local        # apply to dev
npx wrangler d1 migrations apply my-app-db --remote       # apply to production
```

Wire these as `db:generate`, `db:migrate:local`, and `db:migrate:remote` scripts.

## Tooling split (a subtle trap)

There are two distinct paths to the database, and conflating them pushes schema to the wrong place:

- `drizzle-kit` with the `d1-http` driver → talks to **remote** D1 over the HTTP API (needs account ID, database ID, scoped API token).
- `wrangler d1 ... --local` → touches the **local** `.wrangler/` SQLite file.

For routine work, prefer `wrangler d1 migrations apply` with an explicit `--local`/`--remote` flag for both targets rather than mixing `drizzle-kit push` (which hits remote) into the dev loop.

## Local development reality

`npm run dev` points `env.DB` at a local SQLite file under `.wrangler/state/v3/d1/`. This file persists between sessions but should be gitignored — each developer has their own, and wiping `.wrangler/` resets it. There is no automatic mirror of remote data; to match production locally you must export from remote and import to local by hand. Inspect either DB with `wrangler d1 execute my-app-db --local|--remote --command "..."`.

## Pitfalls checklist

| Symptom | Cause / Fix |
|---|---|
| `env is undefined` | Drizzle initialized at module top level. Move it inside the handler. |
| Schema change "didn't apply" | Missing `--local` vs `--remote`. Apply to both. |
| `nodejs_compat` errors | Add the flag to `wrangler.jsonc`. |
| Types missing on `env.DB` | Run `npx wrangler types` after binding changes. |
| `drizzle-kit push` hit production unexpectedly | `d1-http` driver = remote. Use `wrangler --local` for dev. |
| Bindings unavailable in local dev | Confirm `@cloudflare/vite-plugin` is in `vite.config.ts`. |
| Local data gone after cleanup | `.wrangler/` was wiped — re-run local migrations + seed. |

## Reference files

- `references/setup-code.md` — Complete, copy-pasteable code for every step: `vite.config.ts`, `wrangler.jsonc`, schema, `drizzle.config.ts`, the `getDb()` helper, server functions, route loaders, package.json scripts, seed SQL, and `.gitignore`. Read it when you reach implementation.
