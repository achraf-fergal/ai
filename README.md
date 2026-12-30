# RenderStudio — AI-Powered Architectural Visualization

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=next.js&logoColor=white) ![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-Media_Processing-007808)

RenderStudio is an AI-assisted architectural visualization workspace. It brings a web application together with a dedicated Python service to orchestrate image, video, and audio generation workflows for architectural and interior-design use cases.

The repository is organized around a clear separation between the product interface, AI/media processing, and shared persistence.

## Product capabilities

- **Image workflows:** transform architectural screenshots, plans, and reference images into visualization outputs.
- **Scene variations:** explore alternative moods and visual directions for an existing scene.
- **Video workflows:** generate short motion outputs and perform basic video editing and upscaling.
- **Multi-provider integration:** route generation tasks through configured external AI providers.
- **Project and asset organization:** keep generated outputs associated with user projects.
- **Usage-aware processing:** track generation jobs and application credit usage.

Availability and output quality depend on provider configuration, model support, and the current implementation of each workflow.

## Architecture

```text
.
├── web/       # Next.js application: UI, authentication, billing and product API routes
├── worker/    # FastAPI service: AI providers, generation workflows and media processing
└── db/        # PostgreSQL schema and database migrations
```

### Web application

- Next.js 14, React 18 and TypeScript
- Supabase integration for authentication and platform services
- PostgreSQL access for application data and job state
- Stripe integration for billing-related workflows

### AI and media worker

- Python and FastAPI
- Provider adapters for image, video, upscaling and voice workflows
- FFmpeg-based media processing
- Asynchronous job execution and status updates

### Data layer

- PostgreSQL schema shared by the web application and worker
- Project, asset, and generation-job persistence

## Local development

### Requirements

- Node.js 20+
- Python 3.11+
- PostgreSQL
- FFmpeg and FFprobe for video-related workflows
- Docker (optional, for the provided local database setup)

### 1. Start the database

If using the included Docker Compose configuration:

```bash
docker compose up -d db
```

Apply the database schema using the instructions in the repository's database configuration.

### 2. Configure and start the worker

```bash
cd worker
python -m venv .venv
```

Activate the virtual environment, install dependencies, and configure the required provider credentials using `worker/.env.example`.

```bash
python -m pip install -r requirements.txt
python -m uvicorn main:app --port 8000
```

### 3. Configure and start the web application

```bash
cd web
npm install
```

Configure the local environment variables using `.env.example`, then run:

```bash
npm run dev
```

Do not commit real API keys, database passwords, payment secrets, or other credentials. Use separate development credentials and environment variables.


## High-level architecture

```mermaid
flowchart LR
    U[User] --> W[Next.js web app]
    W --> DB[(PostgreSQL)]
    W --> Q[Generation job]
    Q --> API[FastAPI worker]
    API --> P[AI provider adapters]
    API --> M[FFmpeg media processing]
    P --> O[Generated output]
    M --> O
    O --> DB
```

## Engineering focus

RenderStudio demonstrates work across:

- Full-stack product architecture
- Integration of multiple AI service providers
- Separation of web application and media-processing workloads
- Job lifecycle and persistence design
- Image, video, and audio processing pipelines
- Billing and usage-related application logic

## Project status

An evolving project and engineering portfolio piece. It should not be interpreted as a production-readiness or security certification; deployment, provider configuration, operational safeguards, and infrastructure requirements must be evaluated for the target environment.

---

Built by [Achraf Fergal](https://github.com/achraf-fergal).
