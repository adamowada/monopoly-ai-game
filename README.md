# monopoly-ai-game

## Retired on December 19, 2026

Development has ended. This local board game was meant to pit a human against an AI rival who would initiate surprising deals and remember their consequences. In practice, automatic trading excluded human players, accepted deals could leave balances unchanged, and routine turns spent too much time waiting for model calls and animations. The interface often put the next move below the board, out of view.

The project grew into a research platform before the game was fun to play. A separate mock game also let browser tests exercise behavior that the real backend lacked. We retired this version and kept the code for reference, especially the deterministic rules, event replay and regression cases.

- [Retirement assessment](reports/retirement-assessment-bc804f1.md) gives the verdict, scorecard and a smaller experiment worth trying if the idea is revisited.
- [Detailed code and product review](reports/code-review-bc804f1.md) documents the defects, reproducible scenarios, performance measurements and test results.

The setup instructions and runbook below are historical. Before running tests, read the review's [database and runtime precautions](reports/code-review-bc804f1.md#before-running-it-again).

The detailed operator runbook is [docs/runbook.md](docs/runbook.md).

## Project Control

`AGENTS.md` and `PLANS.md` describe the original development workflow. The project-control branch marker was `feature/phase-0-project-control`. Supervised work used local, uncommitted `codex-supervisor` state under `.codex-supervisor/`.

## Quick Start

Prerequisites:

- Docker Desktop with Docker Compose.
- Node.js `24.x` and pnpm `11.7.0`.
- uv with Python `3.14.6`.
- Codex CLI available as `codex` for live AI turns.

Install dependencies from Windows PowerShell:

```powershell
pnpm install
uv python install 3.14.6
uv sync --python 3.14.6
```

Start the local product stack:

```powershell
$env:CODEX_HOST_HOME = "$env:USERPROFILE\.codex"
docker compose up --build
```

Open the app:

```powershell
Start-Process http://localhost:3000
```

The API is available at `http://localhost:8000`, with health at `http://localhost:8000/health`.

Shut down the stack:

```powershell
docker compose down
```

To also remove the local Postgres volume:

```powershell
docker compose down -v
```

## Test And Review

Run the full test suite:

```powershell
pnpm run test
```

Run lint, typecheck, and tests:

```powershell
pnpm run review
```

Run the product smoke test:

```powershell
pnpm run test:smoke
```

The repository still keeps the phase 1 stage 1.1 scaffold gates as compatibility checks:

```powershell
pnpm run test:scaffold
pnpm run test:web
pnpm run test:api
pnpm --filter @monopoly-ai-game/web run dev
pnpm --filter @monopoly-ai-game/api run dev
```

Run the live Codex AI smoke. This launches real `codex exec --json` with schema validation, `gpt-5.4-mini`, and light reasoning; the smoke is skipped unless `RUN_LIVE_CODEX_AI=1` is set.

```powershell
$env:RUN_LIVE_CODEX_AI = "1"
pnpm run test:smoke:live
Remove-Item Env:\RUN_LIVE_CODEX_AI
```

More test commands are listed in the [runbook test command reference](docs/runbook.md#test-command-reference).

## Architecture

The product is a local 3-tier app:

- `apps/web`: Next.js App Router frontend on `http://localhost:3000`.
- `services/api`: FastAPI backend on `http://localhost:8000`.
- `postgres`: Postgres with pgvector from `pgvector/pgvector:pg17`.

The frontend does not decide game legality. It renders backend state and backend-generated legal actions, then submits selected actions to FastAPI. All legal and illegal action decisions are enforced by the backend deterministic rules engine before events, rejections, contracts, obligations, AI audit rows, or state snapshots are persisted.

## AI Runtime

AI players use real Codex CLI subprocesses through `codex exec --json`. The backend builds the command with `--ephemeral`, `--model gpt-5.4-mini`, `--output-schema services/api/app/ai/schemas/agent_decision.schema.json`, `-c 'model_reasoning_effort="light"'`, `-a never`, and an isolated AI sandbox directory. Outputs are parsed from Codex JSON events, validated against the decision schema, and then audited.

There are no fallback moves. Malformed output, invalid schema output, invalid actions, process errors, and timeouts are rejected or can place the game in `AI_BLOCKED` when a mandatory AI action cannot proceed.

AI memory and AI audit records live in Postgres. Important tables include:

- `ai_decisions`: Codex attempts, prompt context, raw output, parsed output, validation results, status, and accepted/rejected links.
- `ai_self_dialogue`: schema-valid AI self-dialogue attached to decisions.
- `ai_memory_entries`: trusted memory updates, compacted summaries, and source links.
- `retrieval_records`: RAG and context retrieval audit rows linked to decisions where applicable.

The app exposes an AI audit panel, and the API exposes audit endpoints under game-specific routes.

## Negotiations And Contracts

Negotiations are server-owned deal flows. Players can create structured deals and exchange negotiation messages; backend validation checks participants, terms, payload shape, timing, and action legality.

Accepted eligible deals can create durable `contracts` and scheduled or pending `obligations`. Complex instruments include future payments, rent-share style promises, debt terms, property transfers, and other structured obligations implemented by the backend contracts and settlement engine. Obligations are settled through backend rules paths and produce auditable outcomes rather than frontend-side bookkeeping.

## RAG And MCP

Local RAG indexes rules, house rules, contract examples, visible AI memory, negotiation history, and past AI decisions. Retrieval combines Postgres full-text search with pgvector-backed deterministic local embeddings. Retrieval evidence is persisted in `retrieval_records`.

Local MCP is stdio-only and implemented in `services/api/app/mcp`. It exposes tools such as `get_game_state`, `get_legal_actions`, `search_rules`, `search_memory`, `inspect_contract`, `validate_deal_draft`, and `submit_action`. Only `submit_action` mutates state, and it still goes through the FastAPI action endpoint and backend rules validation.

## Troubleshooting

- Port conflict on `3000`, `8000`, or `5432`: stop the conflicting process or override `WEB_PORT`, `API_PORT`, or `POSTGRES_PORT` in `.env`.
- Database state looks stale: run `docker compose down -v`, then `docker compose up --build`.
- Live AI fails in Docker: confirm `CODEX_HOST_HOME` in `.env.example` points at a host Codex auth directory and `CODEX_AI_EXECUTABLE=codex`.
- Live AI smoke skips: set `RUN_LIVE_CODEX_AI=1` in the same PowerShell session before running `pnpm run test:smoke:live`.
- RAG/MCP search has no game-specific memory: run migrations, create/play a game, then refresh the RAG index as described in [docs/runbook.md](docs/runbook.md#rag-and-mcp).

## Useful Commands

```powershell
pnpm install
uv sync --python 3.14.6
docker compose up --build
pnpm run test
pnpm run review
pnpm run test:smoke
$env:RUN_LIVE_CODEX_AI = "1"; pnpm run test:smoke:live
docker compose down
```
