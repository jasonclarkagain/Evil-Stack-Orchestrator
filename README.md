# Evil Stack Orchestrator

A Replit-built TypeScript monorepo for a stack-orchestration project: a dashboard artifact, an API server, shared libraries, and a written threat model.

## What's inside

- `artifacts/dashboard/` — the dashboard web app.
- `artifacts/api-server/` — the API server.
- `artifacts/mockup-sandbox/` — the mockup preview harness.
- `lib/db/`, `lib/api-client-react/`, `lib/api-spec/`, `lib/api-zod/` — shared workspace libraries.
- `threat_model.md` — the project's threat model.
- `attached_assets/` — screenshots from the build sessions.
- `replit.md` — the Replit project notes.

## Tech

TypeScript, pnpm workspaces, Node.js (with Go and Python toolchains available in the Replit environment).

## Run

```sh
pnpm install
pnpm build   # typecheck + build all packages
```

## Status

Working Replit project snapshot.
