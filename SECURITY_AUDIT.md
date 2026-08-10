# GraphAura — Security & Readiness Audit

**Scope:** entire repository at commit `40542fb` (backend, frontend, deployment config, git history)
**Date:** 2026-08-10
**Context:** requested before a local installation

---

## Bottom line

**Do not expose this service to a network you don't control, and don't point it at real data yet.**

Two things are true at once:

1. **The backend does not currently start.** `backend/src/api/routes/search.py` still contains unresolved
   git merge-conflict markers, which is a Python `SyntaxError`. `src.main` cannot import. So the app is
   not "running insecurely" today — it isn't running at all.
2. **Once you fix that, the app is wide open.** There is no authentication anywhere in the backend, and
   the frontend's *only* working data path is an endpoint that executes arbitrary attacker-supplied
   Cypher against your Neo4j database.

Running it bound to `127.0.0.1` for local development, against a throwaway database, is reasonable.
Running it on a VPS with the shipped `docker-compose.production.yml` is not.

**Counts:** 3 critical · 6 high · 8 medium · 9 correctness/blocking issues · 94 npm advisories (2 critical, 47 high)

**Good news:** no secrets are committed, and none appear anywhere in git history. That was checked
across all refs.

---

## Remediation status

The findings below are recorded as they were **found**. This section tracks what has since been fixed
on this branch.

### Fixed

| ID | Finding | Verification |
| --- | --- | --- |
| **B1** | Merge conflict markers in `search.py` | `python3.13 -m compileall backend/src` passes; `from src.main import app` succeeds, 31 routes registered |
| **B3** | `R2R_BASE_URL` silently ignored | `base_url` now defaults to `None`, so `settings.r2r_base_url` is reached |
| **B4** | Docker build fails on missing `uv.lock` | lockfile generated and committed; `uv sync --frozen` succeeds |
| **B5** | Vector dimension 512 vs 1536 | `vector_dimension` now 1536, matching `text-embedding-3-small` |
| **H3** | `.env.production` not gitignored | `.gitignore` now uses `.env*` with an `!.env*.example` negation |
| **H6** | 94 npm advisories (2 critical, 47 high) | `next` 15.5.4 → 15.5.23, `axios` 1.12.2 → 1.19.0, `tar` override ≥7.5.19. Now **0 critical, 15 high, 7 moderate**; `pnpm build` passes |
| **M4** | `ZeroDivisionError` in `/graph/visualize` | division guarded; fires on any fresh/empty database |
| **C3** *(partial)* | `cors_origins` defaulted to `["*"]` with credentials | default is now `["http://localhost:3000"]` |

The remaining 15 high npm advisories are all transitive build-chain packages
(`postcss`, `brace-expansion`, `minimatch`, `sharp`, `lodash-es`). None is a runtime dependency of the
shipped bundle.

### Still open — deliberately

| ID | Finding | Why it was not auto-fixed |
| --- | --- | --- |
| **C1** | Unauthenticated arbitrary Cypher | Fixing it means changing how the frontend loads the graph (`lib/api.ts:60`). Needs a design call: fixed `/graph/overview` endpoint vs. a parameterized query API. |
| **C2** | No authentication anywhere | Depends on whether this stays single-user/local or gets hosted. |
| **C3** *(rest)* | nginx reflects `$http_origin` | Pairs with the TLS/deployment decisions in M6–M7. |
| **H1, H2** | R2R admin password; `SECRET_KEY` env name mismatch | Config-surface changes that touch five deployment files. |
| **H4, H5, M3** | Upload limits, error leakage, clustering DoS | Behaviour changes worth reviewing rather than slipping into a fix-up commit. |
| **B2** | Route↔`R2RService` API mismatch | Four missing methods and one signature change — a feature-sized piece of work, not a patch. |

> **Note for local runs:** Postgres is a hard startup dependency — `lifespan` re-raises if
> `postgres_db.connect()` fails. Neo4j, the vector service, and R2R all degrade gracefully. Bring up
> Postgres before starting the API.

---

## Critical

### C1 — Unauthenticated arbitrary Cypher execution

`backend/src/api/routes/graph.py:431-469`

```python
@router.post("/cypher")
async def execute_cypher_query(query: str, parameters: Optional[Dict[str, Any]] = None, ...):
    forbidden_keywords = ["DROP", "DELETE", "REMOVE", "DETACH"]
    if any(keyword in query.upper() for keyword in forbidden_keywords):
        if settings.environment == "production":
            raise HTTPException(status_code=403, ...)
    results = await neo4j_service.execute_cypher(query, parameters)
```

`query` is a bare `str`, so FastAPI binds it as a **query-string parameter** — the whole payload rides
in the URL. There is no authentication on the route. Proof of concept:

```
curl -X POST 'http://localhost:8000/api/v1/graph/cypher?query=MATCH(n)%20RETURN%20n' -d '{}'
```

The guard fails in three independent ways:

- It only fires when `settings.environment == "production"`. The default is `"development"`
  (`config.py:21`), and nothing in `docker-compose.production.yml`, `render.yaml`, or `fly.toml`
  sets `ENVIRONMENT`. **The guard is inactive in every shipped deployment configuration.**
- The blocklist omits `CREATE`, `MERGE`, `SET`, `CALL`, and `LOAD CSV`. An attacker can rewrite the
  entire graph without touching a blocked keyword.
- If APOC is installed on the Neo4j instance (it is, on Neo4j Aura), `CALL apoc.load.json(...)` turns
  this into server-side request forgery, and `apoc.periodic.iterate` into mass mutation.

The Neo4j credentials are the full-privilege ones from `NEO4J_PASSWORD`. There is no read-only role.

**This is not a stray debug endpoint you can simply delete.** `frontend/lib/api.ts:60` — the only
function that populates the 3D graph — calls it directly:

```ts
await api.post('/graph/cypher?query=' + encodeURIComponent('MATCH (n) OPTIONAL MATCH (n)-[r]-(m) RETURN DISTINCT n, r, m LIMIT 500'), {});
```

**Fix:** delete `/cypher` and add a purpose-built `GET /graph/overview` that runs that exact query
server-side with a bounded `LIMIT`. Point the frontend at it. If a raw-query escape hatch is genuinely
needed, it must be authenticated, restricted to an admin role, and run against a Neo4j user granted
`ACCESS`/`MATCH` only.

### C2 — No authentication or authorization anywhere in the backend

A search for `jwt|oauth|authenticat|authoriz|get_current_user|HTTPBearer|Security(` across
`backend/src` returns only unused config fields. Every route is public, including the destructive ones:

| Method | Route | Effect |
| --- | --- | --- |
| `POST` | `/api/v1/graph/cypher` | arbitrary graph read/write |
| `DELETE` | `/api/v1/graph/entities/{id}` | delete entity + embedding |
| `PUT` | `/api/v1/graph/entities/{id}` | overwrite arbitrary properties |
| `POST` | `/api/v1/documents/upload` | unbounded file ingest |
| `DELETE` | `/api/v1/documents/{id}` | delete document |
| `GET` | `/metrics`, `/docs`, `/redoc` | topology + full API surface disclosure |

The frontend *simulates* an auth system that does not exist: `lib/api.ts` attaches a
`Bearer ${localStorage.auth_token}` header, redirects to `/login` on 401, and exposes
`authApi.login/register/logout/getCurrentUser`. There are no `/auth/*` routes in the backend and no
`/login` page in the app. This is actively misleading — it reads as "auth is handled" during review
when nothing is enforced.

**Fix:** put a real auth dependency on the router, not on individual routes, so new endpoints are
protected by default. Given a personal-memories app holding photos and documents, this is table stakes.

### C3 — Unconditional CORS origin reflection with credentials

`nginx.conf:33-36`

```nginx
add_header 'Access-Control-Allow-Origin' '$http_origin' always;
add_header 'Access-Control-Allow-Credentials' 'true' always;
```

`$http_origin` echoes back **whatever origin the request claims**, paired with
`Allow-Credentials: true`. Any website a victim visits can make credentialed cross-origin requests to
the API and read the responses. This is the textbook CORS misconfiguration.

Reinforced at the application layer: `config.py:24` defaults `cors_origins` to `["*"]`, and
`main.py:104-110` combines it with `allow_credentials=True`. `docker-compose.production.yml` passes
`CORS_ORIGINS: ${CORS_ORIGINS}` — if the variable is unset, that resolves to an empty string, not to
your intended allowlist.

There is also a functional bug here: nginx and FastAPI both add `Access-Control-Allow-Origin`, so
successful requests carry the header twice, which browsers reject outright.

**Fix:** drop the CORS headers from nginx entirely and let FastAPI own them, with an explicit origin
allowlist and no `*` fallback.

---

## High

### H1 — Committed default admin credentials for the R2R service

`r2r-config/config.yaml:44-45`

```yaml
default_admin_email: "admin@graphaura.com"
default_admin_password: "change-me-in-production"
```

`docker-compose.production.yml:35` mounts this file into the R2R container. Anyone who deploys as
shipped has a publicly-known admin account on the service that holds every ingested document. Since
`require_authentication: true` is set, this password *is* the security boundary.

**Fix:** read both from environment variables.

### H2 — Hardcoded JWT secret default, and the env var doesn't reach it anyway

`config.py:28` defaults `secret_key` to `"your-secret-key-change-in-production"`. Unused today (no
auth exists), but it is a landmine for whoever implements C2.

Worse, the environment plumbing is broken three different ways. Pydantic reads this field from
`SECRET_KEY`, but the deployment configs set:

- `.env.production.example` → `JWT_SECRET_KEY`
- `render.yaml:16` → `JWT_SECRET_KEY` (with `generateValue: true`)
- `backend/vercel.json` → `JWT_SECRET`
- `docker-compose.production.yml:55` → `JWT_SECRET_KEY`

**None of these map to `SECRET_KEY`.** Because `config.py` sets `extra="ignore"`, they are silently
discarded and the hardcoded default wins in every environment. Auth built on this would be trivially
forgeable in production while appearing correctly configured.

**Fix:** make `secret_key` mandatory with no default (`Field(...)`) so the app refuses to boot without
it, and align the env var name across all five files.

### H3 — `.env.production` is not gitignored

The root `.gitignore` lists `.env` but not `.env.production`. `deploy.sh:11-17` instructs you to create
`.env.production` **at the repository root** containing your Postgres password, Neo4j password, and
Anthropic API key. Verified:

```
$ git check-ignore -v .env.production
(no match — the file is committable)
```

One `git add -A` publishes every production secret. Since this repo is on GitHub, that is a
credential-rotation event, not a cleanup.

**Fix:** add `.env*` with a `!.env*.example` negation to the root `.gitignore`. Do this before you
create the file, not after.

### H4 — Unbounded file upload

`documents.py:42-45`

```python
with tempfile.NamedTemporaryFile(delete=False, suffix=file.filename) as tmp_file:
    content = await file.read()
```

`await file.read()` pulls the entire upload into memory with no size cap, no content-type check, and
no authentication. `POST /documents/batch/upload` loops this over an unbounded list of files.
`fly.toml:14` provisions a 512 MB VM — a single upload OOMs it.

Note also that `suffix=file.filename` passes an attacker-controlled string into the temp filename.
Directory traversal is not reachable here (the random prefix means the traversal path component
doesn't resolve), but it is an unnecessary sink. The `SUPPORTED_FORMATS` allowlist that *does* exist
in `R2RService.ingest_document` is never reached, because this route calls that method with the wrong
signature (see B2).

**Fix:** stream to disk in chunks with a hard byte ceiling, validate the extension before writing, and
generate the temp name yourself.

### H5 — Internal error details returned to unauthenticated callers

Roughly fifteen handlers across `documents.py`, `graph.py`, and `search.py` do:

```python
raise HTTPException(status_code=500, detail=str(e))
```

asyncpg and neo4j exceptions embed the failing query text, table and column names, hostnames, and
sometimes connection URIs. The global handler (`main.py:113-129`) additionally leaks
`type(exc).__name__`. `/docs` and `/redoc` are served unconditionally, so an attacker gets the full
API surface for free and can then farm these messages for internal topology.

**Fix:** log the exception server-side, return a generic message plus a correlation ID. Gate
`/docs`/`/redoc` behind `settings.debug`.

### H6 — 94 npm advisories: 2 critical, 47 high

From `pnpm audit`. The two that matter most:

| Package | Installed | Issue | Fixed in |
| --- | --- | --- | --- |
| `next` | 15.5.4 | **RCE in React flight protocol** (critical); plus middleware/proxy bypass, SSRF via rewrites, and multiple DoS advisories | **≥ 15.5.21** |
| `axios` | 1.12.2 | Header injection via prototype pollution; `Proxy-Authorization` leaks to redirect target | **≥ 1.16.0** |

Others (`tar`, `postcss`, `form-data`, `brace-expansion`, `minimatch`, `nanoid`, `sharp`, `lodash-es`)
are transitive build-chain dependencies — real, but lower priority than the two direct ones.

```bash
cd frontend && pnpm up next@^15.5.21 axios@^1.16.0 && pnpm audit
```

---

## Medium

### M1 — SQL string interpolation in vector search

`vector_service.py:193-204`

```python
WHERE 1 - (embedding <=> $1::vector) >= {threshold}
```

`threshold` is f-string-interpolated into SQL while every other value in the same query uses proper
`$n` placeholders. It is currently typed `float`, so FastAPI coerces it and injection is **not
reachable today** — but the safety depends entirely on a type annotation two files away
(`search.py:195`, `graph.py:247`). Widen that to `str` or `Any` and this becomes SQL injection.
Same pattern with `{self.dimension}` at line 67-77.

### M2 — Cypher string interpolation in the graph service

Four sites in `neo4j_service.py` build Cypher via string concatenation:

- `:70` — `"SET e:" + entity.type.value.capitalize()`
- `:176` — `CREATE (source)-[r:{relationship.type.value.upper()} $props]->(target)`
- `:222` — `f"any(label in labels(e) WHERE label IN {type_labels})"` (a Python list repr injected into a query)
- `:268,292` — `rel_filter` and `max_depth` interpolated into the traversal pattern

All are currently constrained by Pydantic enums and bounded ints, so none is exploitable as written.
They are listed because they are the same anti-pattern that produced C1, and each is one loosened type
annotation away from being a live injection. Label and relationship-type names genuinely cannot be
parameterized in Cypher — validate them against an explicit allowlist instead.

### M3 — Algorithmic DoS in entity clustering

`vector_service.py:260-296`, reachable unauthenticated via `GET /api/v1/search/clusters`.

`find_clusters` issues `SELECT entity_id, embedding FROM entity_embeddings` with **no `LIMIT`**, loads
every embedding into a NumPy array, and computes a full pairwise `cosine_similarity` matrix — O(n²)
memory. At 50,000 entities that matrix alone is ~10 GB. One request takes the process down.

### M4 — Division by zero in graph visualization

`graph.py:393`

```python
relationships.extend(rels[:config.max_edges // len(entity_ids)])
```

`len(entity_ids)` is zero whenever the filter matches nothing — including on an empty database, so
this fires on a fresh install. Unauthenticated `ZeroDivisionError` → 500.

### M5 — Container runs as root, build pipes a remote script to shell

`backend/Dockerfile` has no `USER` directive, so the API runs as uid 0. Line 10 also does
`curl -LsSf https://astral.sh/uv/install.sh | sh` — an unpinned remote script executed at build time,
with no checksum. A compromise of that endpoint is a compromise of your image.

**Fix:** add a non-root `USER`; install `uv` by copying from the official
`ghcr.io/astral-sh/uv` image at a pinned tag.

### M6 — The compose file bypasses its own nginx protections

`docker-compose.production.yml` publishes ports directly to the host:

- `postgres` → `5432:5432` — **your database is on 0.0.0.0**, protected only by `POSTGRES_PASSWORD`
- `backend` → `8000:8000` — reachable directly, bypassing nginx's `limit_req zone=api rate=100r/m`
- `r2r` → `7272:7272` — despite `nginx.conf:47` commenting the R2R route as "internal only"

So the rate limit is advisory at best, and the "internal only" claim is false as shipped. This matters
a lot given C1 and C2: the direct `:8000` path has no rate limiting on the Cypher endpoint at all.

**Fix:** remove the `ports:` blocks from `postgres`, `r2r`, and `backend`. Services on the same compose
network reach each other by name without publishing. Only `nginx` should publish.

### M7 — No TLS

`nginx.conf` defines only a `listen 80` server block, with no `listen 443 ssl`, no certificate paths,
and no HTTP→HTTPS redirect — yet compose exposes `443:443` and mounts `./ssl`. All traffic, including
whatever auth you add for C2, is plaintext. `force_https` is set only in `fly.toml`, which is a
different deployment path.

### M8 — Debug mode enables the uvicorn reloader

`main.py:213-220` — `reload=settings.debug`. If `DEBUG=true` is ever set in a deployed environment, the
file watcher runs in production and `workers` is silently forced to 1.

---

## Blocking / correctness (these stop a local install)

**B1 — `search.py` has unresolved merge conflict markers.** Lines 1-5, 137-140, 153-156, 245-249,
350-353 still contain `<<<<<<< HEAD` / `=======` / `>>>>>>> 4123c1f`. Verified:

```
$ python3.13 -m compileall -q backend/src
*** Error compiling 'backend/src/api/routes/search.py'...
  File "backend/src/api/routes/search.py", line 5
    >>>>>>> 4123c1f (new forcegraph3d ui)
SyntaxError: invalid decimal literal
```

`main.py:14` imports `search`, so **the entire backend fails to start.** Every conflict is
whitespace-only — resolving means deleting the marker lines.

**B2 — The routes call R2R methods that don't exist.** Verified by AST comparison against `R2RService`:

| Called from | Method | Status |
| --- | --- | --- |
| `documents.py:55,218` | `extract_entities` | **missing** (actual: `get_document_entities`) |
| `documents.py:92` | `get_document_metadata` | **missing** (actual: `get_document_status`) |
| `documents.py:100` | `get_document_chunks` | **missing** |
| `documents.py:255` | `create_graph_from_documents` | **missing** |
| `search.py` | `search` | **missing** (actual: `hybrid_search`) |
| `search.py` | `rag_completion` | **missing** (actual: `rag_query`) |
| `documents.py:48` | `ingest_document(file_path=...)` | signature is `(file: UploadFile, ...)` → `TypeError` |

Every `/documents/*` route and both R2R-backed `/search/*` routes return 500 unconditionally.

**B3 — `R2R_BASE_URL` is silently ignored.** `r2r_service.py:49-51`:

```python
def __init__(self, base_url: str = "http://localhost:7272"):
    self.base_url = base_url or settings.r2r_base_url
```

The default argument is a non-empty string, so it is always truthy and `settings.r2r_base_url` is
**never** reached. In Docker this means the backend tries to talk to R2R on its own localhost instead
of `http://r2r:7272`. Fix: default the parameter to `None`.

**B4 — The Docker build fails.** `backend/Dockerfile:16` does `COPY pyproject.toml uv.lock README.md ./`,
but `uv.lock` is listed in the root `.gitignore` and is absent from the repo. `uv sync --frozen` also
requires it. Commit the lockfile — that is the point of a lockfile, and gitignoring it also means your
dependency versions are unpinned at build time.

**B5 — Vector dimension mismatch.** `config.py:64` sets `vector_dimension=512`, and the
`entity_embeddings` table is created as `vector(512)`. But `r2r-config/config.yaml:16-18` uses
`text-embedding-3-small` at `base_dimension: 1536`. Every embedding produced by the configured pipeline
raises `ValueError: Embedding dimension mismatch` at `vector_service.py:111`.

**B6 — Frontend calls routes that don't exist.** Beyond `getGraph()`, every function in `lib/api.ts`
targets a non-existent path: `/graph/nodes`, `/graph/links`, `/graph/search`,
`/graph/nodes/{id}/neighbors`, `/r2r/documents`, `/r2r/query`, `/auth/*`. The backend serves
`/graph/entities`, `/graph/relationships`, `/documents/*`, `/search/*`.

**B7 — Silent exception swallowing.** `main.py:135,145,160` use bare `except:` in the health check, so
`/health` reports "unhealthy" identically for a connection failure and a typo. `neo4j.py:50,64` swallow
every constraint and index creation error with `except: pass`, meaning the `entity_id_unique`
constraint can silently fail to exist. Bare `except:` also catches `KeyboardInterrupt` and `SystemExit`.

**B8 — Duplicate and unused dependencies.** The frontend installs both `react-query@3.39.3` and
`@tanstack/react-query@5.90.2` (the same library, two major versions). The backend declares
`python-jose`, `celery`, and `redis` in `pyproject.toml`; none is imported anywhere. Each unused
dependency is attack surface with no benefit.

**B9 — `datetime.utcnow()`** is deprecated as of Python 3.12 and this project requires 3.13
(`entities.py:33-34`, `relationships.py:86-87`). Use `datetime.now(timezone.utc)`.

---

## What I checked and found clean

- **Secrets in git history** — scanned all refs for Anthropic/OpenAI/AWS/GitHub key formats, Neo4j Aura
  URIs, and PEM private keys. Nothing. `.env.production.example` is the only env file ever committed
  and contains only placeholders.
- **XSS in the frontend** — no `dangerouslySetInnerHTML`, no `eval`. Node metadata renders through
  `String(value)` in JSX, which React escapes.
- **Parameterized queries** — the read/write paths in `postgres.py` and most of `vector_service.py`
  correctly use `$n` placeholders. The gaps are M1 and M2.
- **Pydantic validation** — models in `entities.py` and `relationships.py` have sensible bounds
  (`max_depth` 1-5, `limit` 1-1000, coordinate ranges, confidence 0.0-1.0). This is what keeps M2 from
  being exploitable.

---

## Suggested order of work

**Before installing locally** (an hour, and it's what makes the app run at all):

1. B1 — remove the conflict markers from `search.py`
2. H3 — add `.env*` to `.gitignore` **before** creating `.env.production`
3. B4 — commit `backend/uv.lock`
4. B3, B5 — fix the R2R base URL default and the 512↔1536 dimension mismatch
5. Bind to `127.0.0.1`, not `0.0.0.0`, and use a throwaway Neo4j/Postgres instance

**Before it is reachable by anyone else:**

6. C1 — replace `/graph/cypher` with a fixed server-side query; update `lib/api.ts:60`
7. C2 — add authentication at the router level
8. C3 — remove the CORS block from `nginx.conf`; set an explicit `CORS_ORIGINS` allowlist
9. H1, H2 — externalize the R2R admin password; make `secret_key` mandatory and fix the env var name
10. H6 — `pnpm up next@^15.5.21 axios@^1.16.0`

**Before it holds data you care about:**

11. H4, H5, M3, M4 — upload limits, generic error responses, bound the clustering query, fix the div-by-zero
12. M5, M6, M7 — non-root container, unpublish the database and backend ports, terminate TLS
13. B2 — reconcile the route↔service API mismatch so `/documents/*` works at all

---

*Static review of source, configuration, dependency manifests, and git history. No dynamic testing was
performed against a running instance — the app does not currently start (B1). Findings marked "not
reachable today" describe latent risk whose safety depends on a type annotation or default value
elsewhere; they are reported because that safety is incidental rather than designed.*
