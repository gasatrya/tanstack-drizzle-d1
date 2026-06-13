# TanStack Start + Drizzle ORM + Cloudflare D1 (Agent Skill)

A custom skill for agentic AI coding assistants (such as Antigravity) that provides precise guidelines and reference implementations for integrating TanStack Start, Drizzle ORM, and Cloudflare D1.

## What is this?

AI coding assistants can struggle with the rapid pace of API changes in modern full-stack frameworks and serverless edge environments. This skill equips your agent with a specialized knowledge base and strict guidelines to prevent common integration issues, such as:
- **`env is undefined` errors:** Preventing module-level database initialization by building the Drizzle instance per-request.
- **D1 Binding mismatches:** Correctly declaring bindings in `wrangler.jsonc` and accessing them via `env.DB` under the `cloudflare:workers` entry point.
- **Migration mistakes:** Enforcing the explicit separation of local dev SQLite files and remote D1 databases using correct flags.

## Repository Structure

- [SKILL.md](SKILL.md): The primary agent instruction file, outlining the step-by-step execution sequence, local development realities, and common pitfalls.
- [references/setup-code.md](references/setup-code.md): A comprehensive set of copy-pasteable configuration files (`vite.config.ts`, `wrangler.jsonc`, `drizzle.config.ts`), database schemas, per-request helpers, server functions, route loaders, and package scripts.

## Installation

You can install this skill automatically in your agentic workspace by running:

```bash
npx skills add https://github.com/gasatrya/tanstack-drizzle-d1
```

### Manual Installation

Alternatively, you can install it manually:

1. Copy or clone this folder into your agent's custom skills directory:
   - **Windows:** `%USERPROFILE%\.gemini\config\skills\tanstack-drizzle-d1`
   - **macOS/Linux:** `~/.gemini/config/skills/tanstack-drizzle-d1`
2. Start a new agent session. The agent will automatically load this skill when dealing with TanStack Start, Drizzle ORM, or Cloudflare D1 database connections and deployments.
