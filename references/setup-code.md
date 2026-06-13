# Setup Code Reference

Complete code for every step of the TanStack Start + Drizzle + D1 integration. Snippets are ordered to match the execution sequence in SKILL.md.

## Table of contents

1. Vite configuration
2. Create D1 database (CLI)
3. Wrangler configuration
4. Binding types
5. Schema definition
6. Drizzle Kit configuration + env vars
7. Per-request DB helper
8. Server functions
9. Route loader (consuming a server function)
10. Migrations workflow
11. Local seed data
12. package.json scripts
13. .gitignore
14. Deployment

---

## 1. Vite configuration

`vite.config.ts` — plugin order matters (`tanstackStart` before `cloudflare`):

```ts
import { defineConfig } from "vite";
import { tanstackStart } from "@tanstack/react-start/plugin/vite";
import { cloudflare } from "@cloudflare/vite-plugin";

export default defineConfig({
  plugins: [
    tanstackStart(),
    cloudflare({ viteEnvironment: { name: "ssr" } }),
  ],
});
```

The Cloudflare plugin mirrors production bindings into local dev, so `env.DB` works locally against the emulated SQLite file.

## 2. Create D1 database (CLI)

```bash
npx wrangler d1 create my-app-db
```

Copy the returned `database_id` into `wrangler.jsonc`.

## 3. Wrangler configuration

`wrangler.jsonc`:

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-app",
  "main": "@tanstack/react-start/server-entry",
  "compatibility_date": "2026-01-21",
  "compatibility_flags": ["nodejs_compat"],
  "observability": { "enabled": true },
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "my-app-db",
      "database_id": "<paste-your-database-id-here>"
    }
  ]
}
```

`binding: "DB"` is what makes `env.DB` exist. The `nodejs_compat` flag is required.

## 4. Binding types

```bash
npx wrangler types
```

Re-run after any binding change to keep `env.DB` typed.

## 5. Schema definition

`src/db/schema.ts`:

```ts
import { sqliteTable, text, integer } from "drizzle-orm/sqlite-core";

export const users = sqliteTable("users", {
  id: integer("id").primaryKey({ autoIncrement: true }),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: integer("created_at", { mode: "timestamp" })
    .notNull()
    .$defaultFn(() => new Date()),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

## 6. Drizzle Kit configuration + env vars

`drizzle.config.ts` — the `d1-http` driver targets the **remote** database for CLI generate/push:

```ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  dialect: "sqlite",
  driver: "d1-http",
  schema: "./src/db/schema.ts",
  out: "./drizzle",
  dbCredentials: {
    accountId: process.env.CLOUDFLARE_ACCOUNT_ID!,
    databaseId: process.env.CLOUDFLARE_DATABASE_ID!,
    token: process.env.CLOUDFLARE_D1_TOKEN!,
  },
});
```

`.env` (gitignored):

```
CLOUDFLARE_ACCOUNT_ID=...
CLOUDFLARE_DATABASE_ID=...
CLOUDFLARE_D1_TOKEN=...     # create a scoped D1 API token in the Cloudflare dashboard
```

## 7. Per-request DB helper

`src/db/index.ts` — call inside a handler, never at module top level:

```ts
import { drizzle } from "drizzle-orm/d1";
import { env } from "cloudflare:workers";
import * as schema from "./schema";

export function getDb() {
  return drizzle(env.DB, { schema });
}
```

## 8. Server functions

`src/fn/users.ts`:

```ts
import { createServerFn } from "@tanstack/react-start";
import { getDb } from "../db";
import { users, type NewUser } from "../db/schema";

export const listUsers = createServerFn().handler(async () => {
  const db = getDb();
  return await db.select().from(users);
});

export const addUser = createServerFn()
  .inputValidator((data: NewUser) => data)
  .handler(async ({ data }) => {
    const db = getDb();
    return await db.insert(users).values(data).returning();
  });
```

## 9. Route loader

`src/routes/index.tsx`:

```tsx
import { createFileRoute } from "@tanstack/react-router";
import { listUsers } from "../fn/users";

export const Route = createFileRoute("/")({
  loader: () => listUsers(),
  component: Home,
});

function Home() {
  const users = Route.useLoaderData();
  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

## 10. Migrations workflow

```bash
npx drizzle-kit generate                            # generate SQL from schema
npx wrangler d1 migrations apply my-app-db --local  # apply to dev
npx wrangler d1 migrations apply my-app-db --remote # apply to production
```

Always apply to both targets. The flag is mandatory; omitting it hits the wrong database.

## 11. Local seed data

`seed.sql`:

```sql
INSERT INTO users (name, email) VALUES ('Ada', 'ada@example.com');
```

```bash
npx wrangler d1 execute my-app-db --local --file ./seed.sql
```

Inspect either database:

```bash
npx wrangler d1 execute my-app-db --local  --command "SELECT * FROM users"
npx wrangler d1 execute my-app-db --remote --command "SELECT * FROM users"
```

## 12. package.json scripts

```jsonc
"scripts": {
  "dev": "vite dev",
  "build": "vite build",
  "deploy": "npm run build && wrangler deploy",
  "cf-typegen": "wrangler types",
  "db:generate": "drizzle-kit generate",
  "db:migrate:local": "wrangler d1 migrations apply my-app-db --local",
  "db:migrate:remote": "wrangler d1 migrations apply my-app-db --remote",
  "db:studio": "drizzle-kit studio"
}
```

## 13. .gitignore

```
node_modules
.output
.wrangler
.dev.vars
.env
dist
.DS_Store
```

## 14. Deployment

```bash
npm run db:migrate:remote   # ensure remote schema is current first
npm run build
npx wrangler deploy
```
