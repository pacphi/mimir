# Mimir

The control plane for a fleet of Sindri instances: a web dashboard and an API. It is a TypeScript monorepo that uses
pnpm and Turborepo. `docs/CONTRIBUTING.md` has the full guide.

| Path                               | What it is                                     |
| ---------------------------------- | ---------------------------------------------- |
| `apps/api/`                        | The API (Hono, Prisma, WebSocket)              |
| `apps/web/`                        | The dashboard (React, Vite, TanStack Router)   |
| `packages/protocol/`               | The WebSocket contract with the Draupnir agent |
| `packages/shared/`, `packages/ui/` | Shared types and components                    |
| `docs/adr/`                        | Design decisions                               |

## Commands

Use the Node version in `.nvmrc`, and pnpm.

```bash
make install
make infra-up && make db-migrate && make db-seed   # local database, needs Docker
make dev
make ci   # format, lint, types, tests and build
```

Run `make ci` before a pull request. For one test file: `cd apps/api && pnpm vitest run tests/<file>`.

## Rules

- `pnpm db:reset` and `pnpm infra:reset` erase the local database. Ask before running them.
- A new API route uses `authMiddleware`, and `requireRole` if it changes something. A new WebSocket route uses
  `authenticateUpgrade`. Only sign-in and health checks are open. See `docs/RBAC.md`.
- This app holds cloud keys and opens remote terminals. Never log, return or commit a secret. Read the decision records
  on terminals (0009) and deployment secrets (0010, 0014) before changing either.
- `packages/protocol/` is a contract with [Draupnir](https://github.com/pacphi/draupnir). Update
  `docs/WEBSOCKET_PROTOCOL.md` with it, and say which Draupnir change it needs.
- Change the database through a Prisma migration. Never edit one that has already been merged.
- Don't edit generated files: `apps/api/src/generated/` and `apps/web/src/routeTree.gen.ts`.
- Tests must not call real cloud services.

## Changes

Use [Conventional Commits](https://www.conventionalcommits.org/). Work on a branch and open a pull request against
`main`. Don't skip the commit hooks. Tags publish a release, so never push one without asking.
