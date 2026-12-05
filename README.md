# nicecode

An AI coding assistant that runs in the terminal: a TUI built with [OpenTUI](https://github.com/sst/opentui) and React, backed by a Hono API, in a Bun workspace monorepo.

## Requirements

- [Bun](https://bun.sh/) 1.3.0 or later
- [Docker](https://www.docker.com/) (for the local PostgreSQL database)
- A [Clerk](https://clerk.com/) application with an OAuth app (login)
- A [Polar](https://polar.sh/) account with a product and a credits meter (billing)
- An API key for at least one model provider (Anthropic, OpenAI or Google)

## Structure

```
nicecode/
├── docker/        # docker-compose for the local dev database
└── packages/
    ├── cli/       # OpenTUI + React terminal application
    ├── server/    # Hono API server
    ├── shared/    # Zod schemas, tool contracts and models shared by cli and server
    └── database/  # Prisma schema, generated client and DB connection
```

## Getting Started

Install dependencies from the repo root:

```bash
bun install
```

Create the root `.env` and fill it in (see [Environment variables](#environment-variables)):

```bash
cp .env.example .env
```

Set up the database (PostgreSQL 17 in Docker, container and database both named `nicecode-dev`):

```bash
bun run db:up                                       # start Postgres and wait until healthy
(cd packages/database && bunx --bun prisma db push) # create the tables from the Prisma schema
```

`DATABASE_URL` for the default Docker setup: `postgresql://postgres:postgres@localhost:5432/nicecode-dev`. Defaults are `postgres` / `postgres` on port `5432`; override with `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_PORT` (and keep `DATABASE_URL` in sync).

Other DB commands:

```bash
bun run db:generate  # regenerate the Prisma client after a schema change (output is committed)
bun run db:studio    # open Prisma Studio
bun run db:down      # stop the database (data kept in the nicecode-dev-data volume)
bun run db:reset     # stop and delete the volume (wipes all data)
```

Run in development mode (from the repo root, in two terminals):

```bash
bun run dev:server   # API server on http://localhost:3000
bun run dev:cli      # TUI (set API_URL to point at another server)
```

The server must be running for the TUI to sign in, list sessions or chat.

To run the TUI as a global `nicecode` command (from any project directory):

```bash
bun run link:cli   # bun link → exposes the `nicecode` bin (packages/cli/bin/nicecode, loads the root .env)
```

## Environment variables

All of them go in the repo-root `.env`.

| Variable                       | Used by          | Notes                                                       |
| ------------------------------ | ---------------- | ----------------------------------------------------------- |
| `DATABASE_URL`                 | server, database | PostgreSQL connection string                                |
| `API_URL`                      | cli              | Default `http://localhost:3000`                             |
| `CLERK_FRONTEND_API`           | cli              | Needed for `/login`                                         |
| `CLERK_OAUTH_CLIENT_ID`        | cli              | Needed for `/login`                                         |
| `CLERK_SECRET_KEY`             | server           | Required; the server does not start without it              |
| `CLERK_PUBLISHABLE_KEY`        | server           | Required; the server does not start without it              |
| `POLAR_ACCESS_TOKEN`           | server           | Billing                                                     |
| `POLAR_PRODUCT_ID`             | server           | Product sold at checkout                                    |
| `POLAR_CREDITS_METER_ID`       | server           | Meter holding the credits balance                           |
| `POLAR_SERVER`                 | server           | `sandbox` (default) or `production`                         |
| `ANTHROPIC_API_KEY`            | server           | For Claude models (not listed in `.env.example`)            |
| `OPENAI_API_KEY`               | server           | For OpenAI models                                           |
| `GOOGLE_GENERATIVE_AI_API_KEY` | server           | For Gemini models (the default model is `gemini-2.5-flash`) |

## Authentication (CLI login)

The CLI signs in through [Clerk](https://clerk.com/) using OAuth 2.0 Authorization Code + PKCE. Register `<API_URL>/auth/callback` as a redirect URI on the Clerk OAuth app.

```
CLI ── starts local server (random port) ── opens browser ──> Clerk /oauth/authorize
Clerk ── redirects ──> API /auth/callback ── forwards ──> http://127.0.0.1:<port>/callback
CLI ── checks nonce, sends code + PKCE verifier ──> Clerk /oauth/token ──> access token
```

1. `/login` starts a temporary local server and opens a browser tab to Clerk, passing `state` = `{ port, nonce }`.
2. After login, Clerk redirects to the API's `/auth/callback`, which reads the port from `state` and forwards the browser to the CLI's local server.
3. The CLI verifies the nonce, exchanges the code for an access token and saves it to `~/.nicecode/auth.json` (owner-only permissions).

Login fails if it is not completed within 5 minutes. `/logout` deletes the token file, and so does any `401` from the API.

## Using the TUI

| Key           | Action                                                 |
| ------------- | ------------------------------------------------------ |
| `Enter`       | Send the message                                       |
| `Shift+Enter` | New line                                               |
| `Tab`         | Switch between build and plan mode                     |
| `/`           | Open the command menu                                  |
| `@`           | Pick a file or folder to mention by path               |
| `Esc`         | Close a menu or dialog, or interrupt a streaming reply |
| `Ctrl+C`      | Close the top menu or dialog, clear the input, or quit |

Commands: `/new`, `/agents` (pick the mode), `/models`, `/sessions`, `/theme`, `/login`, `/logout`, `/upgrade`, `/usage`, `/exit`.

## Chat, tools & billing

- **Chat** — `POST /chat` streams a reply with the Vercel AI SDK. Models and their pricing are listed in [`packages/shared/src/models.ts`](packages/shared/src/models.ts). History is stored per session on the server.
- **Modes** — `build` (default, all tools) and `plan` (read-only tools).
- **Client-side tools** — `readFile`, `listDirectory`, `glob`, `grep`, `writeFile`, `editFile`, `bash`. The server only declares the contracts; the CLI executes them in the current directory. File tools are confined to that directory.
- **Approval** — `writeFile`, `editFile` and `bash` ask first (allow once, allow for this session, or deny). `bash` is not sandboxed: it runs with your user's permissions, only with credential-like environment variables removed.
- **Credits** — token usage is converted to credits (1 credit = $0.01, rounded up per request) and reported to Polar as `nightcode_usage` events with a `credits` field, so the credits meter must be set up to match. Chat and session creation return `402` when the balance is empty and `503` when it cannot be checked. `/upgrade` opens checkout, `/usage` opens the billing portal.

## Quality checks (also run in CI)

```bash
bun run lint          # ESLint (lint:fix to autofix)
bun run format:check  # Prettier (format to write)
bun run typecheck     # tsc --noEmit in every package
```

A separate security workflow runs a secret scan (gitleaks), `bun audit` and CodeQL. Commits must follow [Conventional Commits](https://www.conventionalcommits.org/) (enforced by commitlint via Husky).

## Packages

- **[cli](packages/cli)** — Terminal UI app built with `@opentui/react` and `react-router` (home, new session, session screens; themes, dialogs, toasts, command menu, local tool execution).
- **[server](packages/server)** — Hono API server (`@nicecode/server`) with `/session`, `/chat`, `/auth`, `/billing` routes and Sentry error/log reporting; its route types are consumed by the CLI via `hono/client`.
- **[shared](packages/shared)** — Shared Zod schemas, tool contracts and supported chat models (`@nicecode/shared`).
- **[database](packages/database)** — Prisma 7 schema (a single `Session` model, messages stored as JSON), config and generated client (`@nicecode/database`).
