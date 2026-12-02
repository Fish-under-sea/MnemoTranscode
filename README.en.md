<div align="center">

# MTC — Memory To Code

[简体中文](README.md) · **English**

![Status](https://img.shields.io/badge/Status-Archived%20%7C%20%E5%B7%B2%E5%BD%92%E6%A1%A3%20%C2%B7%20%E5%AE%9E%E9%AA%8C%E7%8F%AD%E9%A1%B9%E7%9B%AE-6e7681?style=flat-square) ![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square) ![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-009688?style=flat-square) ![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**Memory Transcoding Project (MTC): extracting and structuring memory fragments from chat logs — from a biological hard drive to a digital one**

</div>

> [!WARNING]
> **Maintenance Status: Archived · 25IFIEC Coursework** — Archived coursework / competition project from the Class of 2025 Smart Creator Experimental Class (25IFIEC), kept read-only for reference. For flagship projects, visit [Fish-under-sea](https://github.com/Fish-under-sea).

---

> Human memory is an unreasonable storage medium. The point of this project is to extract those lopsided memory fragments and complete the format conversion from a biological hard drive to a digital one.
>
> — The full manifesto is in [`docs/MnemoTranscode.txt`](docs/MnemoTranscode.txt)

---

## 📌 What this is

MTC (**M**nemo**T**ranscode — Memory To Code) is a **general-purpose AI relationship archive and life-story platform**: it brings sound, photos, text, and emotions through **digital archiving, intelligent organisation, and multimodal restoration**.

### Six archive types

```
family  ·  lover  ·  friend
relative  ·  celebrity  ·  nation
```

## ✨ Feature list

> The table below separates **implemented** from **planned** items — planned entries keep their label, so please do not mistake them for existing capability.

### Implemented

| Feature | Notes |
|---------|-------|
| **Relationship archive library** | Archive and member management, supporting the 6 types above |
| **Memory entries** | Time / place + **Plutchik's 32 emotion labels** (normalised on the backend by `normalize_emotion_label`) |
| **Plutchik emotion wheel** | 8 families × 3 intensities + 8 compound emotions, with SVG hotspot calibration (reference image `frontend/public/emotion-wheel.png`) |
| **Media upload** | **Two-phase presigned upload** to a private MinIO bucket |
| **Mnemo memory graph** | Dialogue consolidation / Engram / conscious recall, asynchronous via Celery (`GET /api/v1/memories/mnemo-graph`) |
| **Memory relation network canvas** | `react-force-graph-2d` force-directed layout, with anchor alignment on `onEngineStop` |
| **Same-origin streaming** | Member avatars / national memory covers, served through `exp+sig` signatures |
| **AI character dialogue** | The server returns the complete reply in one response; the **typewriter effect is simulated on the frontend (not SSE)** |
| **Storybook generation** | 4 styles, exportable to PDF |
| **Interactive timeline** | Three-dimensional filtering by emotion / member / time |
| **Memory capsules** | Timed unsealing + encryption |
| **Semantic search** | Based on the Qdrant vector store |
| **Chat log import** | A synchronous endpoint plus `/stream` SSE streaming |
| **Model settings** | Vendor presets / API keys / `llm-probe` connectivity checks |
| **Subscription and usage** | Tiers `free/lite/pro/max`, usage statistics `GET /usage/stats`, storage quotas |
| **WeChat integration** | KouriChat mounted read-only into the container (`kourichat/` + `/api/v1/kourichat`) |

### Planned (not implemented)

| Feature | Status |
|---------|--------|
| Restoring Ta's voice | 📋 Planned |
| QQ channel | 📋 To be built (noted in the architecture document) |

## 🏗️ Architecture and service topology

```
┌──────────┐    ┌───────────────┐    ┌──────────────────────────────┐
│ Browser  │───►│  Nginx(front) │───►│  FastAPI (backend)           │
│          │    │  :5173 → :80  │    │  :8000                       │
└──────────┘    └───────────────┘    └───────┬──────────────────────┘
                                              │
                    ┌─────────────────────────┼─────────────────────────┐
                    ▼                         ▼                         ▼
            ┌──────────────┐         ┌──────────────┐         ┌──────────────┐
            │ PostgreSQL16 │         │  Redis 7     │         │  Qdrant      │
            │   :5432      │         │   :6379      │         │  :6333/6334  │
            └──────────────┘         └──────┬───────┘         └──────────────┘
                                            │
                                    ┌───────▼────────┐        ┌──────────────┐
                                    │ Celery Worker  │        │   MinIO      │
                                    │  (concurrency  │        │ :9000/:9001  │
                                    │      4)        │        └──────────────┘
                                    └────────────────┘
```

**Seven containers (verbatim from `infra/docker-compose.yml`)**:

| Service | Port mapping | Notes |
|---------|--------------|-------|
| `mtc-backend` | `8000:8000` | FastAPI, healthcheck `/healthz`; mounts `../backend` and a read-only `../kourichat` |
| `mtc-frontend` | `5173:80` | Nginx serving the frontend build, `API_UPSTREAM=backend:8000` |
| `postgres` | `5432` | `postgres:16-alpine`, database `mtc_db` |
| `redis` | `6379` | `redis:7-alpine`, broker db1 / result db2 |
| `qdrant` | `6333` / `6334` | Collection `mtc_memories`, size 1536 / Cosine |
| `minio` | `9000` / `9001` | Object storage + console |
| `celery-worker` | — | `--concurrency=4`, consuming the Redis queue |
| `pgadmin` | `5050:80` | `profiles: dev`, enabled only for development |

**Entry points**: frontend `5173` · API `8000` · Swagger `/docs` · ReDoc `/redoc` · MinIO console `9001` · Qdrant Dashboard `6333`

## 🛠️ Tech stack

| Layer | Implementation |
|-------|----------------|
| **Frontend** | React 18 · TypeScript 5.4 · Vite 5 · Tailwind 3.4 · Zustand 4.5 · TanStack Query 5 · Radix UI primitives · `react-force-graph-2d` · `@dnd-kit` |
| **Backend** | Python **3.11** · FastAPI ≥0.109 · Uvicorn · SQLAlchemy 2 (async) · asyncpg · Alembic · Celery 5 · Pydantic Settings |
| **Storage** | PostgreSQL 16 · Redis 7 · Qdrant · MinIO |
| **Auth** | `python-jose[cryptography]` · `passlib[bcrypt]` · `bcrypt==3.2.2` |
| **LLM** | OpenAI-compatible multi-vendor presets (`openai>=1.12`), with probing and dynamic switching |
| **Containers** | Docker Compose (7 services, `restart: unless-stopped`) |

> Architecture document §3.2 recommends `GPT-4o` / `Qwen3` as dialogue models, `text-embedding-3-small` / `BGE` for embeddings, `Whisper` / `SenseVoice` for speech, and `CosyVoice` / `ElevenLabs` for synthesis — these are **suggested choices** and not all of them have landed.

## 🚀 Quick start

### One-click start (recommended)

```bash
cp backend/.env.example backend/.env     # Fill in environment variables as needed first
make start-services                      # = bash scripts/start-services.sh
```

Windows one-click script:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\start-stable.ps1 -KillPort8000
# Or the full stack: -FullStack
```

### Manual start

```bash
cd infra && docker compose up -d
```

### Local development (without containers)

```bash
make install          # Install dependencies
make backend          # cd backend && uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
make frontend         # Frontend dev server
```

### Database

```bash
make db-migrate          # cd backend && alembic upgrade head
make db-migrate-docker   # Run migrations inside the container
make db-shell            # docker compose exec postgres psql -U mtc -d mtc_db
make qdrant-init         # Initialise the Qdrant collection
```

## 📋 Common commands (Makefile)

> 30 targets in total. `make help` lists only 20 of them; the table below is the **complete list**.

| Category | Commands |
|----------|----------|
| **Environment** | `install` · `clean` |
| **Development** | `dev` · `backend` · `frontend` · `dev-hot` · `dev-hot-rebuild` |
| **Test and check** | `test` · `test-watch` · `lint` |
| **Containers** | `docker-up` · `docker-down` · `docker-logs` · `docker-restart` · `docker-rebuild-frontend` · `docker-rebuild-backend` · `docker-watch-frontend` |
| **Startup** | `start-services` · `stable-backend` · `stable-full` |
| **Database** | `db-migrate` · `db-migrate-docker` · `db-reset` · `db-shell` · `qdrant-init` |
| **Build** | `build-backend` · `build-frontend` · `build` |
| **Deploy** | `deploy` |

> ⚠️ **Two known pitfalls**:
> 1. `make clean` / `dev` / `start-services` **depend on bash** — on Windows you need Git Bash or WSL
> 2. The `docker-compose.prod.yml` that `make deploy` references **is not in `infra/`** — it is a dangling reference

## 📁 Directory structure

```text
MnemoTranscode/
├── backend/                  FastAPI application
│   ├── app/                  Business code (workers/ is referenced by compose)
│   ├── alembic/              Database migrations
│   ├── tests/                pytest tests
│   ├── Dockerfile  entrypoint.sh  requirements.txt  pytest.ini
├── frontend/                 React + Vite application
│   ├── src/  public/         Source and static assets (including emotion-wheel.png)
│   ├── nginx-snippets/       Nginx configuration snippets
│   ├── Dockerfile  default.conf.template
├── infra/                    Docker Compose orchestration
│   ├── docker-compose.yml
│   ├── docker-compose.hybrid-frontend.example.yml
│   └── postgres/
├── scripts/                  20 operations scripts
│   ├── start-services.sh  start-stable.ps1  dev-vite-hybrid.ps1
│   ├── rebuild-*.ps1  alembic-upgrade.ps1
│   ├── fix-docker-desktop-windows-context.ps1
│   ├── pg_dump_snapshot.sh  calibrate_emotion_wheel_public.py
├── kourichat/                WeChat integration (mounted read-only into the container)
├── docs/                     Design and interface documents
│   ├── ARCHITECTURE.md  SPEC.md  API.md  USAGE_AND_SUBSCRIPTION.md
│   ├── design-system.md  memory-relation-network.md  stable-dev-windows.md
│   └── MnemoTranscode.txt     Project manifesto
└── Makefile
```

## 📚 Documentation index

| Document | Contents |
|----------|----------|
| [`docs/SPEC.md`](docs/SPEC.md) | Product specification and archive type definitions |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System architecture |
| [`docs/API.md`](docs/API.md) | Interface list |
| [`docs/USAGE_AND_SUBSCRIPTION.md`](docs/USAGE_AND_SUBSCRIPTION.md) | Usage and subscription tiers |
| [`docs/design-system.md`](docs/design-system.md) | Design system |
| [`docs/memory-relation-network.md`](docs/memory-relation-network.md) | Memory relation network design |
| [`docs/stable-dev-windows.md`](docs/stable-dev-windows.md) | A stable Windows development environment |
| [`docs/MnemoTranscode.txt`](docs/MnemoTranscode.txt) | Full project manifesto |

## ⚠️ Known limitations

| Item | Notes |
|------|-------|
| **License** | An **MIT LICENSE** has been added (root `LICENSE`), copyright `Fish-under-sea` |
| **Internal documentation contradictions** | The component library ("in-house base A" vs "shadcn/ui", while the code actually uses Radix primitives) and the backend directory (`app/workers/` vs `app/tasks/`) are described differently across documents — **trust what the code actually does** |
| **`make deploy` is dangling** | The `docker-compose.prod.yml` it references does not exist |
| **Plaintext weak passwords** | The database and object-storage passwords in compose are weak development credentials, and `CORS_ALLOW_PRIVATE_LAN=true` — **for local development only, do not expose directly to the internet** |
| **`docs/superpowers/` references** | Some paths referenced in the docs do not exist in the repository (`.cursor/rules/*.mdc`, and others) |

## 🙏 Acknowledgements

This project is an entry in the [Skill Festival](https://github.com/magymeng/skill-festival-submissions) (team **MnemoTranscode**). The official submissions repository: [magymeng/skill-festival-submissions](https://github.com/magymeng/skill-festival-submissions) (the `MnemoTranscode/` directory).

---

<sub>MTC — using AI to safeguard every relationship worth keeping · a Skill Festival entry · code and docs kept for demonstration and reference</sub>
