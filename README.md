# Ghost Coach

**Paused prototype, June 2026.** This was my first attempt at turning a written
product specification into working software with AI coding tools. It includes a
planning engine, mock integrations and a review dashboard. The real integrations
remain unfinished.

I keep it here as an early example of the method behind
[MeetingIntel](https://github.com/St-Gonne/meeting-intelligence-system): write down
the constraints, test with synthetic inputs, and record what failed. ChatGPT,
Replit's agent and Claude helped with implementation. The phase review and known
limitations below describe the published baseline; this is not an active release.
Codex prepared the docs-only scope update in [PR #1](https://github.com/St-Gonne/ghost-coach/pull/1).
It later verified the checks for Dependabot's grouped dependency updates in
[PR #3](https://github.com/St-Gonne/ghost-coach/pull/3) and
[PR #6](https://github.com/St-Gonne/ghost-coach/pull/6) before they merged;
Dependabot authored both dependency changes.

Ghost Coach is a personal movement-planning prototype. Phase 1 provides a
deterministic planning engine, mock integrations, an Express API, and a React
dashboard for reviewing and acting on a daily plan.

The planner evaluates calendar availability, location capabilities, weather,
activity requirements, physio approval, and recent completion history. It
produces a primary plan, a materially different backup, and a shorter
minimum-win option. The dashboard includes Today, Week, Activities, Routines,
Locations, Settings, and Debug pages.

Codex also prepared the [esbuild](https://github.com/St-Gonne/ghost-coach/pull/9)
and [lockfile](https://github.com/St-Gonne/ghost-coach/pull/10) maintenance changes.

See [license and usage](LICENSE.md) for the terms on the original code and
documentation. Each web build includes the [shadcn/ui MIT notice](THIRD_PARTY_NOTICES.md)
in `THIRD_PARTY_NOTICES.txt`.

## Phase 1 Mock Mode

Set `MOCK_INTEGRATIONS=true` to use deterministic mock adapters for:

- Calendar availability
- Weather
- Telegram delivery
- LLM-assisted candidate selection

Mock mode supports local planning, candidate rejection inspection, plan actions
(`Done`, `Partial`, and `Skip`), and scenario previews. Physio instructions are
not seeded, and an unapproved physio routine is never scheduled.

Real Google Calendar, Telegram, Health Connect, and live weather integrations
are not active in Phase 1.

## Technology Stack

- Node.js 24.16.0
- pnpm 10.34.3 workspaces
- TypeScript 5.9
- Express 5
- PostgreSQL with Drizzle ORM and Drizzle Kit
- React 19, Vite 8, Tailwind CSS, and shadcn/ui
- TanStack Query and wouter
- Zod and an OpenAPI-generated client
- Vitest
- esbuild

## Prerequisites

- Node.js `24.16.0` (also recorded in `.node-version`)
- pnpm `10.34.3`
- A reachable PostgreSQL database

The required package-manager versions are also pinned in the root
`package.json`.

## Install Dependencies

From the repository root:

```bash
pnpm install --frozen-lockfile
```

## Environment Setup

Create a local environment file:

```bash
cp .env.example .env
```

Update `DATABASE_URL` for your PostgreSQL instance. Phase 1 local development
requires `MOCK_INTEGRATIONS=true`.

The application does not load `.env` automatically. Export it into each shell
before running database or API commands:

```bash
set -a
source .env
set +a
```

Do not commit `.env` or any file containing credentials.

## Database Setup

After loading `.env`, apply the schema:

```bash
pnpm --filter @workspace/db run push
```

This repository uses Drizzle `push` for Phase 1 development schema changes.
`push-force` exists but is intentionally not part of the normal setup because
it can apply destructive changes.

## Seed Data

There is no standalone seed script. The API calls `seedIfEmpty()` when it
starts. It inserts the Phase 1 user, settings, locations, activity templates,
and inactive unapproved physio placeholder only when the seed user is absent.

Run the API development command after applying the schema to trigger seeding:

```bash
pnpm --filter @workspace/api-server run dev
```

## Local Development

Load `.env` in both terminals.

Terminal 1, API server on `PORT` (the example uses port 8080):

```bash
pnpm --filter @workspace/api-server run dev
```

Terminal 2, React dashboard (`WEB_PORT` defaults to 3000 and must differ from the API `PORT`):

```bash
pnpm --filter @workspace/ghost-coach-web run dev
```

The Vite development server proxies `/api` to `API_PROXY_TARGET`, which defaults
to `http://127.0.0.1:8080`.

The API `dev` script rebuilds before starting; it does not provide API
hot-reload.

## Verification Commands

Type checking:

```bash
pnpm typecheck
```

Linting:

```bash
pnpm lint
```

Complete API test suite:

```bash
pnpm --filter @workspace/api-server run test
```

Production build:

```bash
pnpm build
```

The root build runs type checking and then builds every workspace package that
defines a build script.

## Project Structure

```text
artifacts/api-server/       Express API, planner, mock adapters, seed, tests
artifacts/ghost-coach-web/  React/Vite dashboard
artifacts/mockup-sandbox/   Standalone UI mockup workspace
lib/api-spec/               OpenAPI source contract and codegen config
lib/api-client-react/       Generated React Query client and fetch wrapper
lib/api-zod/                Generated API validation schemas
lib/db/                     Drizzle database client and 13-table schema
scripts/                    Workspace utility scripts
attached_assets/            Product specification supplied with the project
```

Architecture decisions and test coverage are documented in `DECISIONS.md`,
`IMPLEMENTATION_PLAN.md`, `TEST_PLAN.md`, and
`PHASE1_INDEPENDENT_REVIEW.md`.

## Known Phase 1 Limitations

- Authentication is only a Phase 1 local prototype boundary; real calendar
  data must not be connected before Phase 2 authentication and authorization.
- Google OAuth and Google Calendar read/write are not implemented.
- Telegram delivery and scheduled background nudges are not live.
- Health Connect is not implemented.
- Weather is simulated in mock mode; live weather is not active.
- The LLM adapter is mocked and may only select from deterministic,
  prevalidated candidate IDs.
- Concurrent identical replan requests do not have a database advisory lock.
- PostgreSQL must be provided separately.
- Seed data intentionally contains no medical exercise instructions.
- The frontend production bundle currently emits a non-failing large-chunk
  warning.

Phase 2 integrations are intentionally out of scope for this baseline.
