# DeskForge

DeskForge is a multi-tenant helpdesk platform for agencies and small SaaS companies.
Each tenant (company) gets an isolated workspace: agents manage support tickets,
customers submit requests, and an AI layer suggests knowledge-base articles for
incoming tickets. Tenants are isolated at the PostgreSQL schema level — one
application, one database, N schemas.

> **Status:** Phase 0 — foundation skeleton only. No business logic, database code,
> or auth yet. See [`docs/roadmap.md`](docs/roadmap.md) for the full build plan.

## Monorepo layout

```
apps/
  api-gateway/   # NestJS 11 — single entry point (bootstrap only for now)
  web/           # Next.js 16 — placeholder page
services/
  auth/          # NestJS 11 — auth service (bootstrap only for now)
packages/
  config/        # shared strict tsconfig base + shared ESLint flat config
  contracts/     # shared DTOs / event schemas / types (empty for now)
turbo.json       # build / lint / test / dev pipelines
```

The build tooling is a [TurboRepo](https://turbo.build/) monorepo driven by
[pnpm workspaces](https://pnpm.io/workspaces).

## Prerequisites

| Tool | Version |
|---|---|
| Node.js | `>=24` (see [`.nvmrc`](.nvmrc)) |
| pnpm | `11.x` |

```bash
# use the pinned Node version
nvm use

# install pnpm if you don't have it
corepack enable && corepack prepare pnpm@11.12.0 --activate
```

## Setup

```bash
# install all workspace dependencies
pnpm install
```

## Common tasks

All tasks run through Turbo with correct dependency ordering (shared packages
build before the apps and services that consume them).

```bash
pnpm build   # build every package (turbo run build)
pnpm lint    # lint every package (turbo run lint)
pnpm test    # run tests across the workspace (turbo run test)
pnpm dev     # run all apps/services in watch mode (turbo run dev)
```

You can scope a task to a single workspace with a filter:

```bash
pnpm build --filter=@deskforge/api-gateway
pnpm dev   --filter=@deskforge/web
```

### Default dev ports

| Workspace | Port |
|---|---|
| `@deskforge/api-gateway` | 3000 |
| `@deskforge/auth` | 3001 |
| `@deskforge/web` | 3002 |

## Shared configuration

- **TypeScript** — every package extends the strict base from
  `@deskforge/config/tsconfig.base.json` (`strict`, `noUncheckedIndexedAccess`,
  `exactOptionalPropertyTypes`, and more).
- **ESLint** — every package uses the shared flat config from
  `@deskforge/config/eslint`, which enforces
  `@typescript-eslint/no-explicit-any` as an **error**.
