# AGENTS.md

Compact context for OpenCode sessions working in the GraphAura repo.

## Monorepo layout

- `backend/` — FastAPI app (Python 3.13, `uv` package manager)
- `frontend/` — Next.js app (React 19, Tailwind CSS v4, `pnpm`)
- `r2r-config/config.yaml` — R2R ingestion/RAG configuration
- `docker-compose.production.yml` — full production stack
- No root package manager or workspace file; each half is independent

## Backend

### Tooling

- Package manager: `uv`. Do not use `pip` directly.
- No `uv.lock` is committed; dependencies resolve from `pyproject.toml`.
- Python 3.13 is required (`requires-python = ">=3.13"`).
- Format/lint/type: `black`, `ruff`, `mypy` (strict). Line length is 88.

### Common commands (run from `backend/`)

```bash
uv sync
uv run uvicorn src.main:app --reload --port 8000
uv run pytest
uv run black src/
uv run ruff check --fix src/
uv run mypy src/
```

### Configuration

- Settings load from `backend/.env` via Pydantic Settings (`src/config.py`).
- There is no `backend/.env.example`; use root `.env.production.example` as the reference for variables.
- Required external services: PostgreSQL with `pgvector`, Neo4j, Redis, and R2R on `http://localhost:7272`.
- `postgres_url` is built from individual `POSTGRES_*` vars, not `DATABASE_URL`.
- `statement_cache_size=0` is set in `PostgresDB` for PgBouncer/Supabase compatibility.

### Architecture

- Entry point: `src/main.py`. Lifespan initializes Postgres, Neo4j, vector service, and R2R; failures are logged and degraded rather than fatal.
- Routes: `src/api/routes/{documents,graph,search}.py`, mounted under `/api/v1`.
- Services: `src/services/{r2r_service,neo4j_service,vector_service}.py`.
- `src/database/postgres.py` auto-creates schema on connect: `pgcrypto`, `vector`, `metadata`, and `audit_log` tables.

## Frontend

### Tooling

- Package manager: `pnpm` (lockfile is `pnpm-lock.yaml`).
- Next.js 15 with App Router; dev and build use `--turbopack`.
- Tailwind CSS v4 is configured via `@tailwindcss/postcss` in `postcss.config.mjs`.
- No test, lint, or typecheck scripts are defined in `package.json`.

### Common commands (run from `frontend/`)

```bash
pnpm install
pnpm dev        # localhost:3000, Turbopack
pnpm build      # production build, Turbopack
```

### Configuration

- API base URL: `process.env.NEXT_PUBLIC_API_URL` defaults to `http://localhost:8000/api/v1` (`lib/api.ts`).
- Path alias `@/*` maps to `./*`.

### Architecture

- Entry page: `app/page.tsx`.
- 3D graph component: `components/Graph3D.tsx`, dynamically imported with `ssr: false`.
- State: `stores/graphStore.ts` (Zustand).
- API client: `lib/api.ts`.

## Frontend / backend API mismatch

The frontend API client calls endpoints that do not exist in the current backend:

- Frontend uses `/graph/nodes`, `/graph/links`, `/r2r/*`, `/auth/*`.
- Backend exposes `/graph/entities`, `/graph/relationships`, `/documents`, `/search`, `/health`, `/metrics`.

Do not assume paths in `frontend/lib/api.ts` match the backend router. Verify against `backend/src/api/routes/*.py` before implementing or debugging.

## Deployment configs

- Backend: `backend/Dockerfile`, `backend/railway.json`, `backend/fly.toml`, `backend/vercel.json`.
- Frontend: `frontend/vercel.json` (builds with `pnpm build`, outputs `.next`).
- Render stack: `render.yaml`.
- Docker production stack: `docker-compose.production.yml` includes Postgres (pgvector), R2R, backend, and nginx.

## R2R notes

- R2R config is in `r2r-config/config.yaml`.
- Embedding dimension is 1536 (`text-embedding-3-small`); backend default `vector_dimension` is 512, so keep these aligned.
- KG extraction provider is Neo4j; extraction prompt is `graphaura_kg_extraction`.
