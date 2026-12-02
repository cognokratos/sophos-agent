# 7) Developer Experience (DX)

## 7.1 Repository Layout

```
src/        (SvelteKit + Agent)
config/     (mcp.json + system.md for `pnpm dev`)
infra/      (compose, Dockerfiles, container config)
data/       (db/sophos.db and memory/ — local state, git-ignored)
scripts/    (Compose smoke test)
docs/       (Documentation)
```

**Why:** simple onboarding; one package, no workspace packages.

## 7.2 Setup

Prerequisites: Node 24, Docker, and [Ollama](https://ollama.com) with the model pulled (`ollama pull qwen3`). `pnpm dev` additionally needs `npx` and [`uv`](https://docs.astral.sh/uv/) for the stdio MCP servers.

```sh
corepack enable                 # uses pnpm@<version> from package.json#packageManager
pnpm install --frozen-lockfile

cp .env.example .env            # local: pnpm dev
pnpm dev

cp infra/.env.example infra/.env
make start                      # Docker: http://127.0.0.1:5173
make inspector                  # + MCP Inspector on http://127.0.0.1:6274
make stop
```

## 7.3 Testing & QA

- **Unit:** Vitest — `server` project (durable graph behaviour with a scripted model and a real SQLite file, persistence, runs, API, MCP service and config loader) and `client` project (Svelte components in Chromium). `pnpm test:unit --run`.
- **Integration:** Playwright against `pnpm preview` with real Ollama + MCP servers. `pnpm test:e2e`.
- **Compose smoke:** `scripts/test.sh` — builds the stack, waits for all healthchecks, asserts the MCP services publish no host ports, then waits for `/api/readyz`.
- **Static:** `pnpm check` (svelte-check, TS strict), `pnpm lint` (Prettier + ESLint).
- **Docs:** `make docs-check` — relative links, heading anchors, referenced repository paths (gitignored local files, such as env files, are not required to exist), `make` targets and `pnpm` scripts in all Markdown files (`scripts/verify-docs.mjs`, with negative tests in `scripts/verify-docs.test.mjs`). Offline; needs only Node and git.

GitHub Actions runs the offline checks on every pull request and on pushes to `main`: `pnpm lint`, `pnpm check`, `pnpm test:unit --run`, `pnpm build` and `make docs-check`. Playwright e2e and the Compose smoke test are not in that workflow; they need Ollama. `make test` still runs the docs check, unit tests, e2e and smoke locally.

---
