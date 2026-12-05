# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Early-stage Bun workspace monorepo for an AI coding assistant that runs as a terminal UI (TUI), built with [OpenTUI](https://github.com/sst/opentui) + React 19. Packages:

- `packages/cli` (`@nicecode/cli`) — the TUI, entry point [src/index.tsx](packages/cli/src/index.tsx).
- `packages/server` (`@nicecode/server`) — Hono API on port 3000 (see below).
- `packages/shared` (`@nicecode/shared`) — Zod schemas, tool contracts and chat models shared by cli and server.
- `packages/database` (`@nicecode/database`) — Prisma 7 + PostgreSQL via `@prisma/adapter-pg`. Schema in [schema.prisma](packages/database/prisma/schema.prisma) (single `Session` model; messages live in a `messages Json` column — no `Message` table or enums); the client is generated into `packages/database/generated/prisma` (**committed** — rerun `bun run db:generate` after schema changes). Exports: `@nicecode/database` (client + generated types), `/client` (`db` instance), `/enums`. Needs `DATABASE_URL` in the repo-root `.env` (see `.env.example`; local Postgres via `bun run db:up`); both [prisma.config.ts](packages/database/prisma.config.ts) and [client.ts](packages/database/src/client.ts) load it from there via `import.meta.dirname`, so cwd doesn't matter. Vars already set in the shell win over `.env` (dotenv doesn't override).

Note the naming drift: repo dir is `nicecode`, root package is `nicecode`, workspace package is `@nicecode/cli`. Don't "fix" one without the others. Some server strings still say "Nightcode"; the Polar event name `nightcode_usage` must match the meter configured in Polar, so don't rename it casually.

## Server, auth, chat & billing

- **Routes** ([index.ts](packages/server/src/index.ts)): `/session`, `/chat`, `/auth`, `/billing`, validated with `@hono/zod-validator`. The CLI imports `AppType` for the typed `hono/client` ([api-client.ts](packages/cli/src/lib/api-client.ts), base URL from `API_URL`, default `http://localhost:3000`).
- **Auth**: `/session`, `/chat` and `/billing/{checkout,portal}` sit behind the Clerk OAuth `requireAuth` middleware ([require-auth.ts](packages/server/src/middleware/require-auth.ts)), which sets `userId`; all session queries are scoped by it. The server throws on startup without `CLERK_SECRET_KEY`/`CLERK_PUBLISHABLE_KEY`. The CLI logs in via `/login` ([oauth.ts](packages/cli/src/lib/oauth.ts): PKCE through the API's `/auth/callback`, token in `~/.nicecode/auth.json`, needs `CLERK_FRONTEND_API`/`CLERK_OAUTH_CLIENT_ID`); `api-client.ts` sends it as a Bearer token and deletes it on 401.
- **Chat** ([chat.ts](packages/server/src/routes/chat.ts)) streams via the AI SDK. History persists in `Session.messages` (JSON); the server copy wins over client resends, except the trailing assistant message that carries tool outputs.
- **Tools are client-side**: contracts live in `@nicecode/shared` [schemas.ts](packages/shared/src/schemas.ts) (`getToolContracts(mode)`: `PLAN` = read-only, `BUILD` = all). The CLI executes them in [local-tools.ts](packages/cli/src/lib/local-tools.ts) (file tool paths confined to cwd; `bash` is not sandboxed, only credential-like env vars are stripped). `writeFile`/`editFile`/`bash` need approval via `use-tool-approval` / `tool-approval-dialog`. Adding a tool means updating the contracts, `local-tools.ts` (including its PLAN-mode allowlist and `TOOLS_REQUIRING_APPROVAL`) and [system-prompt.ts](packages/server/src/system-prompt.ts).
- **Models**: ids and pricing in [models.ts](packages/shared/src/models.ts) (`SUPPORTED_CHAT_MODELS`, `DEFAULT_CHAT_MODEL_ID`), resolved server-side in [lib/models.ts](packages/server/src/lib/models.ts). Provider keys: `ANTHROPIC_API_KEY` (missing from `.env.example`), `OPENAI_API_KEY`, `GOOGLE_GENERATIVE_AI_API_KEY`.
- **Billing**: Polar ([polar.ts](packages/server/src/lib/polar.ts), [credits.ts](packages/server/src/lib/credits.ts), 1 credit = $0.01, needs `POLAR_*`). `requireCreditsBalance` guards chat and session creation: 402 on empty balance, 503 if the balance can't be checked.
- **Errors**: reported through Sentry (`@sentry/hono/bun`, hardcoded DSN in `index.ts`); `app.onError` returns `{ error }` JSON, which the CLI reads via [http-error.ts](packages/cli/src/lib/http-error.ts).

## Path alias

`@/*` maps to `packages/cli/src/*`, declared in [packages/cli/tsconfig.json](packages/cli/tsconfig.json) (only the cli package has it). Always import via `@/...`, not relative paths across dirs. Cross-package imports use workspace names (`@nicecode/shared`, ...).

## App architecture

`src/index.tsx` creates a `createMemoryRouter` (routes: `/` Home, `/session/new` NewSession, `/session/:id` Session; screens in `screens/`) and renders it. The root route element is [root-layout.tsx](packages/cli/src/layouts/root-layout.tsx), which nests providers around a themed root: `KeyboardLayerProvider > ThemeProvider > ToastProvider > DialogProvider > PromptConfigProvider > ThemedRoot > <Outlet />`. Order matters — `DialogProvider`/`ToastProvider` read `useTheme`, `DialogProvider` reads `useKeyboardLayer`, and `ToastProvider` must wrap `DialogProvider` because dialog contents are rendered by `DialogProvider` itself (outside its `children`) and may call `useToast`. For the same reason dialog contents can't call `usePromptConfig`; pass values in as props.

- `providers/keyboard-layer` — a layer stack (`push`/`pop`/`isTopLayer`) so ctrl+c and other global keys route to the topmost UI layer (dialog, command menu, etc.) instead of always quitting. Layers register an optional `Responder` that can intercept ctrl+c and return `true` to stop it propagating.
- `providers/theme` — `THEMES`/`DEFAULT_THEME`/`ThemeColors` live in [theme.ts](packages/cli/src/theme.ts). Preference persists to `~/.nicecode/preferences.json` (`setTheme` persists, `previewTheme` doesn't — used for live preview while navigating the theme dialog).
- `providers/dialog` — generic modal host (`useDialog().open({ title, children })`); renders full-screen overlay, closes on escape or backdrop click, registers itself as a keyboard layer.
- `providers/prompt-config` — current `mode` (`BUILD` default / `PLAN`, toggled with Tab) and `model`, read by the input bar, status bar and screens, which pass them to [use-chat.ts](packages/cli/src/hooks/use-chat.ts).
- `providers/toast` — toast notifications, types in `providers/toast/types.ts`.
- `dialogs/` — concrete dialog contents (e.g. `theme-dialog.tsx`) that get passed into `useDialog().open(...)`.
- `components/command-menu/` — slash-command-style menu (commands, filtering, types split into separate files).
- `components/ui/primitives.tsx` — PascalCase wrappers (`Box`, `Text`, `Textarea`, `Input`, `Scrollbox`, `AsciiFont`) over OpenTUI intrinsics; use these instead of the lowercase tags, which `eslint-plugin-react` mistakes for DOM elements.

When adding a new provider, follow the existing pattern: `createContext` + a `use*` hook that throws if used outside its provider.

## Runtime & commands

Bun (>= 1.3.0) is both runtime and package manager — `bun.lock` is the lockfile. Do not introduce npm/yarn/pnpm commands or lockfiles.

```bash
bun install                 # from repo root; workspaces are hoisted here
bun run dev:cli             # root: watch-run the TUI
bun run dev:server          # root: hot-run the API server
bun run link:cli            # root: expose the `nicecode` bin globally (bin/nicecode loads root .env)
bun run typecheck           # tsc --noEmit in every package (bun --filter)
bun run db:up               # start local PostgreSQL 17 (docker/docker-compose.yml) and wait until healthy
bun run db:down             # stop it (data kept in the nicecode-dev-data volume)
bun run db:reset            # stop and delete the volume (wipes data)
bun run db:generate         # prisma generate in packages/database
bun run db:studio           # prisma studio
(cd packages/database && bunx --bun prisma db push)  # apply schema to the DB (no migrations dir)
```

- **No test framework is configured.** There is no test script, runner, or test file. If tests are needed, `bun test` is the natural fit — ask before adding a framework.
- Lint: `bun run lint` / `bun run lint:fix`; format: `bun run format` / `format:check`. CI runs lint, format check and `typecheck` (all packages); a separate security workflow runs gitleaks, `bun audit` and CodeQL.
- Each package has its own `tsconfig.json` extending [tsconfig.base.json](tsconfig.base.json); the root [tsconfig.json](tsconfig.json) is an empty shell (`files: []`). `typescript` lives in root `devDependencies`.

## OpenTUI JSX — the main gotcha

This is **not** react-dom. `jsxImportSource` is `@opentui/react` (set in [packages/cli/tsconfig.json](packages/cli/tsconfig.json); other packages don't use JSX). Intrinsic elements are OpenTUI's terminal primitives — `<box>`, `<text>`, `<textarea>`, etc. — not HTML tags. `<div>`/`<span>`/`className` do not exist; layout is flexbox props (`flexGrow`, `alignItems`, `justifyContent`) passed directly to the components.

Entry point pattern: `createCliRenderer()` from `@opentui/core` (top-level `await`), then `createRoot(renderer).render(<App />)` from `@opentui/react`.

`eslint-plugin-react` is configured with `react.version: "detect"`, but its DOM-oriented rules assume web React — treat DOM-specific lint complaints skeptically here.

## TypeScript config notes

Strict mode with `noUncheckedIndexedAccess`, `noImplicitOverride`, and `noFallthroughCasesInSwitch` on. `verbatimModuleSyntax` is on — use `import type { ... }` for type-only imports or `tsc` will fail. `allowImportingTsExtensions` is on, `module: "Preserve"`, `moduleResolution: "bundler"`, `noEmit` (Bun runs sources directly; there is no build step).

## Style & commits

Prettier ([.prettierrc](.prettierrc)) — **no semicolons**, double quotes, 100 col, `trailingComma: "none"`, 4-space indent. `eslint-config-prettier` is last in the ESLint chain, so formatting is Prettier's job, not ESLint's.

Husky enforces [commitlint](commitlint.config.js) with `@commitlint/config-conventional` on `commit-msg`, so commits **must** be conventional (`feat:`, `fix:`, `chore:`, …). `.husky/pre-commit` is empty — nothing runs before commit.

Main branch is `master`.
