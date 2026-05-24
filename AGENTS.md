# AGENTS.md

## Cursor Cloud specific instructions

This workspace is a multi-repo environment. The primary runnable application is **n8n** (this repo). Other repos in the workspace are mostly skills/docs or smaller apps.

### n8n quick reference

- **Install:** `pnpm install` (from repo root)
- **Build:** `pnpm build > build.log 2>&1` (redirect output per CLAUDE.md)
- **Lint:** `pnpm lint` (runs across all packages via Turbo)
- **Typecheck:** `pnpm typecheck`
- **Tests:** `pnpm test` (all), or `cd packages/<pkg> && pnpm test` for individual packages
- **Start (production):** `pnpm start` — serves at http://localhost:5678
- **Dev mode:** `pnpm dev` — hot reload across full stack (see caveat below)

### Caveats

- The `pnpm dev` command may fail on `@n8n/node-cli` due to `--onCompilationComplete` tsc-watch option. If this happens, `pnpm build && pnpm start` is a reliable alternative to verify the full application.
- n8n uses SQLite by default for local development (no external DB needed).
- The first time n8n starts, you must set up an owner account via the UI or via `POST /rest/owner/setup`.
- Build output should always be redirected to a file (`pnpm build > build.log 2>&1`) as per project conventions.
- When running tests in a specific package, `cd` into that package directory first.

### Other apps in this workspace

- **founder-cockpit** (`/agent/repos/founder-cockpit`): Simple Vite/React SPA. `npm install && npm run dev` — runs on port 5173 by default.
- Most other repos are skill definitions, documentation, or Python libraries that don't require runtime services.
