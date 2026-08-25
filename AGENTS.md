# AGENTS.md

This file applies to the entire repository. It is the working guide for coding
agents making changes to Recall.

## What this project is

Recall is a private, local-first search app for exported ChatGPT, Claude, and
Gemini conversations. It is a Next.js App Router application backed by a single
SQLite database. Search combines SQLite FTS5 keyword ranking with sqlite-vec
semantic ranking and reciprocal rank fusion (RRF).

This repository handles highly sensitive personal conversation data. Treat data
safety and test isolation as correctness requirements, not optional cleanup.

## Technology and runtime

- Node.js 24.x and npm; `package-lock.json` is authoritative.
- Next.js 15 App Router, React 19, strict TypeScript.
- `better-sqlite3`, SQLite FTS5, and `sqlite-vec` for storage/search.
- `@huggingface/transformers` with `Xenova/bge-small-en-v1.5` for local
  384-dimensional embeddings.
- Vitest + Testing Library for unit/integration tests.
- Playwright Chromium for browser tests.
- Path alias: `@/*` maps to `src/*`.

Use npm commands. Do not introduce another package manager or lockfile.

## Repository map

- `src/app/`: Next.js pages, API routes, and global styles.
- `src/app/search-app.tsx`: client-side search UI, URL state, debouncing, filters,
  and result links.
- `src/app/c/[id]/`: server-rendered conversation view and target scrolling.
- `src/lib/db.ts`: SQLite connection, schema, FTS triggers, and source cleanup.
- `src/lib/search.ts`: FTS + vector search and RRF result hydration.
- `src/lib/embedder.ts`: production and deterministic test embeddings, plus
  passage chunking.
- `src/lib/ingest.ts`: normalized inserts, chunks, and vector generation.
- `src/lib/importers/`: provider export adapters to `UnifiedConversation`.
- `scripts/import.ts`: local source-wise index rebuild.
- `scripts/export-deployment-db.ts`: WAL-safe SQLite backup for deployment.
- `scripts/deploy-hostinger.ts`: guarded manual production release.
- `tests/unit/`, `tests/integration/`, `tests/e2e/`: risk-layered coverage.
- `docs/hostinger-deployment.md`: production setup and operating runbook.

## Non-negotiable data-safety rules

- Never read, print, inspect, upload, stage, or commit personal contents from
  `data/`, `.deploy/`, `.env*`, or `.model-cache/` unless the user explicitly
  asks for a narrowly scoped operation that requires it.
- Never include real conversation text, real credentials, or a real database in
  fixtures, logs, screenshots, commits, issues, or pull requests.
- Keep `data/`, `.deploy/`, `.env*` (except `.env.example`), `.model-cache/`, and
  generated test artifacts ignored by Git.
- Do not run `npm run import` casually. Importing clears and rebuilds each
  selected provider's database slice. Run it only when the task concerns the
  user's local index and the user has authorized that data operation.
- Tests must use in-memory, temporary, mocked, or seeded synthetic data. Never
  point tests at `data/app.db`.
- Do not change Playwright to reuse an existing dev server. That could attach
  tests to a developer process backed by the personal archive.

Before committing, check `git status` and the staged diff for private or
generated files.

## Architecture invariants

### Database and ingestion

- Development defaults to `data/app.db`; production requires an explicit
  `CHAT_SEARCH_DB_PATH` whose file already exists.
- `getDb()` is cached on `globalThis` for Next.js development HMR. Tests that
  exercise it must clean up that global state.
- `createDb()` owns schema initialization and loads sqlite-vec. Use it for test
  databases rather than recreating schema in tests.
- `messages_fts` is an external-content FTS5 table synchronized by insert,
  delete, and text-update triggers. Preserve those triggers and write through
  `messages`; do not update the FTS table independently.
- The normalized rows for a source are cleared and reinserted in one
  transaction; passage embeddings are then generated and inserted in batches.
  `clearSource()` must delete vectors, chunks, messages, and conversations in
  dependency order without affecting other providers. Account for the embedding
  phase if changing import availability or failure behavior.
- Conversation IDs are provider-prefixed (`source:nativeId`). Message IDs append
  the message position. Keep IDs deterministic so re-imports remain stable.
- Embedding vectors are 384-dimensional. Any model/dimension change requires a
  deliberate schema migration and a complete reindex.
- SQLite is intended for one application instance. Do not imply multi-host or
  multi-writer support without replacing the storage design.

### Provider importers

All importers return `UnifiedConversation` and milliseconds-since-epoch dates.
Keep provider quirks covered by unit tests.

- ChatGPT: accept a legacy `conversations.json` or sorted sharded
  `conversations-NNN.json` files; walk parent links from `current_node` to keep
  the canonical branch; exclude system/hidden messages and non-string content.
- Claude: index text blocks, retain attachment/file metadata, and do not index
  non-text thinking blocks as visible message text.
- Gemini: Takeout is a newest-first flat activity log with no conversation IDs;
  sort it and cluster turns using the existing 30-minute gap rule. IDs derive
  from the cluster start time.

When export formats evolve, add small synthetic fixtures that cover both the
old and new shape before changing parsing behavior.

### Search

- Search has two independent candidate legs: quoted-token FTS/BM25 and vector
  KNN. Filters must apply to both legs before candidate limits.
- RRF currently uses `K = 60`, takes 80 candidates per leg, and caps results to
  three messages per conversation. Treat these as ranking behavior; add
  integration coverage before changing them.
- Production uses the BGE query prefix for queries and no prefix for passages.
  Deterministic embeddings are test-only and must not become a production
  default.
- API queries are trimmed and limited to 500 characters. API failures return a
  generic response; do not expose database paths, raw SQL, or conversation data.

### UI and routing

- The home page is dynamic because counts and date range come from SQLite.
- Search query and selected sources live in `q` and `sources` URL parameters.
  Preserve them in result links and the “back to search” link so navigation
  restores the active search. The clear button removes both.
- Search is debounced by 250 ms and cancels stale requests with
  `AbortController`. Avoid race conditions where an older response overwrites a
  newer query.
- Conversation IDs and message IDs contain colons and other reserved
  characters. Encode links with `encodeURIComponent` and defensively decode the
  route parameter. Malformed IDs should produce not-found behavior, not a 500.
- The `m` query parameter identifies and scrolls to the matching message.
- Preserve the current restrained editorial visual system in `globals.css`,
  including provider colors, long-token wrapping, mobile input sizing, and
  accessible keyboard/touch behavior.
- `next.config.ts` intentionally hides dev indicators and externalizes native
  server packages. Do not remove those settings without validating development
  and production behavior.

## Authentication and production behavior

- Local development may run without authentication.
- Production must fail closed when `RECALL_AUTH_USERNAME` or
  `RECALL_AUTH_PASSWORD` is missing. Do not weaken this to a warning or fallback.
- Basic Auth is acceptable here only behind HTTPS. Never log supplied or
  expected credentials.
- `/api/health` is protected by the same middleware and returns only readiness
  plus conversation count. Keep it free of secrets and private content.
- Production database and model-cache paths must be private, writable,
  persistent, outside Hostinger's replaceable `nodejs` deployment directory,
  and outside `public_html`.

## Development commands

```bash
npm ci                         # clean dependency install
npm run dev                    # local app on http://localhost:3000
npm run typecheck              # strict TypeScript check
npm test                       # unit + integration tests
npm run test:unit              # unit tests only
npm run test:integration       # integration tests only
npm run test:coverage          # V8 coverage report
npm run test:e2e               # seeded Chromium E2E suite on port 3100
npm run test:all               # unit/integration + E2E
npm run build                  # production Next.js build
npm run export:deployment-db   # authorized data task; ignored backup at .deploy/app.db
```

There is currently no lint script. Do not claim lint passed or add unrelated
lint tooling as part of another task.

## Testing expectations

Match tests to the changed risk:

- Pure parsing, chunking, middleware, API contracts, and React behavior belong
  in `tests/unit/`.
- Schema, FTS synchronization, source replacement, ingest, filters, vector
  ranking, and RRF behavior belong in `tests/integration/` using `:memory:` or a
  temporary database.
- User navigation and cross-layer regressions belong in `tests/e2e/` using the
  synthetic file-backed database seeded by `tests/e2e/seed.ts`.

Additional rules:

- Keep `CHAT_SEARCH_EMBEDDING_MODE=deterministic` in E2E. It exercises KNN
  without downloading the production model.
- Keep Playwright's `reuseExistingServer: false` and dedicated
  `CHAT_SEARCH_DB_PATH`.
- Seed before the Playwright web server starts, as configured now; Playwright
  starts `webServer` before `globalSetup`.
- Prefer stable `Date.UTC(...)` fixtures away from date boundaries. Avoid tests
  that depend on the developer's locale, timezone, wall clock, or network.
- Use Testing Library queries based on accessible roles, names, and visible
  behavior.
- Use `vi.hoisted` when a Vitest mock factory needs shared state, because mock
  factories are hoisted.
- A raw malformed URL such as `/c/100%` can be rejected by the HTTP layer with
  400 before Next.js routing. Use browser-valid encoded paths in E2E and test
  defensive route handling at the page/unit layer.

Minimum validation before handing off code:

- Documentation-only: `git diff --check` and verify referenced commands/paths.
- Logic or tests: `npm test`, `npm run typecheck`, and `git diff --check`.
- UI, routing, database, search, or production changes: also run
  `npm run build` and `npm run test:e2e`.
- Dependency changes: use `npm install` so both package files stay synchronized,
  then run the full relevant suite and review `npm audit --omit=dev`. Do not use
  breaking audit fixes blindly.

## Git and pull requests

- Start by checking the branch, worktree, and existing user changes. Preserve
  unrelated work.
- Use focused branches named `tron1k/<short-topic>` for nontrivial changes when
  branch creation or publishing is in scope.
- Keep commits cohesive and inspect the staged diff before committing.
- Pull requests should explain behavior, privacy/data impact, validation, and
  any deployment implications.
- CI runs typecheck, Vitest, production build, and Playwright on pull requests
  and pushes to `main`.

## Hostinger release rules

Hostinger watches `hostinger-production`, not `main`. Ordinary pushes and merges
to `main` must not deploy the site.

- Never push directly to `hostinger-production`.
- Never run a real deployment unless the user explicitly asks to deploy.
- The only supported terminal release is `npm run deploy:hostinger` from a clean
  local `main` exactly matching `origin/main`.
- The release command runs typecheck, tests, build, and E2E, refetches
  `origin/main`, and only then advances `hostinger-production`.
- `npm run deploy:hostinger -- --check` performs validation without pushing, but
  it still fetches GitHub and requires clean synchronized `main`.
- Do not bypass the script's branch, cleanliness, synchronization, or validation
  guards.
- Follow `docs/hostinger-deployment.md` for database snapshots, environment
  variables, persistent storage, restart, health check, and rollback steps.

## Definition of done

A change is ready when it preserves private-data isolation, follows the
architecture invariants above, adds or updates the appropriate risk-layered
tests, passes proportional validation, contains no unrelated/generated/private
files, and leaves clear handoff notes about behavior and any remaining risks.
