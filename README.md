![cover](img/img.png)

<h1 align="center">Claim Society</h1><p align="center">
    <a href="https://github.com/Absolute-Martial/Claim-Society/graphs/commit-activity" target="_blank">
        <img alt="Commits last month" src="https://img.shields.io/github/commit-activity/m/Absolute-Martial/Claim-Society?labelColor=%20%2332b583&color=%20%2312b76a"></a>
    <a href="https://github.com/Absolute-Martial/Claim-Society/" target="_blank">
        <img alt="Issues closed" src="https://img.shields.io/github/issues-search?query=repo%3AAbsolute-Martial%2FClaim-Society%20is%3Aclosed&label=issues%20closed&labelColor=%20%237d89b0&color=%20%235d6b98"></a>
    <a href="https://github.com/Absolute-Martial/Claim-Society/releases" target="_blank">
        <img alt="Release" src="https://img.shields.io/github/v/release/Absolute-Martial/Claim-Society?style=flat&label=Release&color=limegreen"></a>
    <a href="https://openai.com/codex" target="_blank">
        <img alt="Built with Codex" src="https://img.shields.io/badge/Built_with-OpenAI_Codex-412991?style=flat&logo=openai&logoColor=white"></a>
</p>

**Claim Society** is an open-source security investigation platform, enabling teams to triage, investigate, enrich, and collaborate on security incidents with AI-assisted decision-making.

---

## Quick Start

Get the platform running in under 5 minutes:

```bash
# 1. Clone the repository
git clone https://github.com/Absolute-Martial/Claim-Society.git
cd Claim-Society

# 2. Launch with Docker Compose
docker compose -f development/docker/compose.yaml up -d

# 3. Run database migrations
docker compose -f development/docker/compose.yaml exec backend python manage.py migrate

# 4. Create an admin account
docker compose -f development/docker/compose.yaml exec backend bash -c "DJANGO_SUPERUSER_PASSWORD=admin123 python manage.py createsuperuser --noinput --username admin --email admin@example.com"

# 5. Open the app in your browser
Visit http://localhost:5173

> **Default credentials:** `admin` / `admin123` — change the password after first login.
```

---

## Prerequisites

| Component | Minimum Version | Required For |
|-----------|----------------|--------------|
| Docker & Docker Compose | Docker 24+, Compose 2.24+ | **Recommended** — run everything at once |
| Python | >= 3.14 | Backend (manual setup) |
| Node.js | >= 24 | Frontend (manual setup) |
| pnpm | 10.16.1 (lockfile version) | Frontend dependency management |
| PostgreSQL | 16+ | Database |
| Redis | 7+ | Caching, WebSocket channels, async tasks |

> **Tip:** If you don't have Docker, see [Manual Development Setup](#manual-development-setup) below.

---

## Installation

### Option 1: Docker Compose (Recommended)

The fastest way to run the full stack:

```bash
# Start all services (PostgreSQL, Redis, RustFS S3, Backend, Frontend)
docker compose -f development/docker/compose.yaml up -d

# View logs
docker compose -f development/docker/compose.yaml logs -f
```

The Compose file starts:
- `postgres` — Database (port 5432)
- `redis-stack` — Cache + Queue (ports 6379, 8001)
- `rustfs` — S3-compatible file storage (port 9000)
- `backend` — Django API (port 8000)
- `frontend` — Vite dev server with API proxy (port 5173)

### Option 2: Manual Development Setup

#### Backend

```bash
cd backend

# Create virtual environment and install dependencies
uv sync

# Configure environment
cp .env.example .env  # or set environment variables manually

# Run database migrations
uv run python manage.py migrate

# Start the development server
uv run python manage.py runserver 0.0.0.0:8000

# (Optional) Start WebSocket server
uv run python -m uvicorn asp.asgi:application --host 0.0.0.0 --port 8001
```

**Environment variables** (minimal config):

```bash
export POSTGRES_HOST=localhost
export POSTGRES_PORT=5432
export POSTGRES_DB=asp
export POSTGRES_USER=postgres
export POSTGRES_PASSWORD=your_password
export DJANGO_SECRET_KEY=generate-a-random-secret-key
export DJANGO_DEBUG=true
```

#### Frontend

```bash
cd frontend

# Install dependencies (pnpm required)
pnpm install

# Start the dev server (proxies /api to localhost:8000)
pnpm dev
```

The frontend runs on `http://localhost:5173` by default and automatically proxies API requests to the backend.

### Option 3: Production Deployment

Use the ASP Compose distribution for production:

```bash
cd deploy/asp-compose
bash scripts/init.sh
# Follow the prompts to configure HTTPS, secrets, and custom modules
docker compose up -d
```

See the [deployment documentation](./deploy/asp-compose/README.md) for detailed production configuration.

---

## Supported Platforms

### Operating Systems

| OS | Status | Notes |
|----|--------|-------|
| **Linux** (Ubuntu 22.04+, Debian 12+, RHEL 9+) | ✅ Fully supported | Primary development and deployment target |
| **macOS** (Sonoma 14+) | ✅ Fully supported | Intel and Apple Silicon |
| **Windows** (via WSL2) | ✅ Fully supported | WSL2 with Ubuntu or Debian recommended |
| **Windows** (native) | ⚠️ Partial | Backend runs; some scripts assume Unix paths |

### Browsers

| Browser | Minimum Version |
|---------|----------------|
| Google Chrome | 120+ |
| Mozilla Firefox | 120+ |
| Apple Safari | 17+ |
| Microsoft Edge | 120+ |

### Deployment Targets

- **Docker** — Primary deployment method (recommended for all environments)
- **Bare metal / VM** — Linux server with Python 3.14+, PostgreSQL, Redis, and a reverse proxy (nginx)
- **Kubernetes** — Can be containerized for K8s deployments (Helm chart not yet available)

---

## Configuration

Key configuration is managed through environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_HOST` | `localhost` | Database server host |
| `POSTGRES_PORT` | `5432` | Database server port |
| `POSTGRES_DB` | `asp` | Database name |
| `POSTGRES_USER` | `postgres` | Database user |
| `POSTGRES_PASSWORD` | (empty) | Database password |
| `DJANGO_SECRET_KEY` | (dev default) | Secret key for cryptographic signing |
| `DJANGO_DEBUG` | `false` | Enable debug mode (`true`/`false`) |
| `DJANGO_ALLOWED_HOSTS` | `*` | Comma-separated allowed hostnames |
| `REDIS_HOST` | `localhost` | Redis server host |
| `REDIS_PORT` | `6379` | Redis server port |
| `REDIS_PASSWORD` | (empty) | Redis password |

---

## Testing

### Backend Tests

```bash
cd backend

# Run all tests
uv run python manage.py test

# Run tests for a specific app
uv run python manage.py test apps.accounts
uv run python manage.py test apps.alerts
uv run python manage.py test apps.cases

# Run with coverage report (install coverage first)
uv run coverage run --source='.' manage.py test
uv run coverage report
```

Test files are located alongside their respective apps:
```
backend/apps/accounts/tests.py
backend/apps/alerts/tests.py
backend/apps/attachments/tests.py
backend/apps/audit/tests.py
backend/apps/common/tests.py
backend/apps/inbox/tests.py
backend/apps/settings/tests.py
backend/apps/webhook/tests.py
backend/integrations/threat_intel/tests.py
```

### Frontend Checks

```bash
cd frontend

# Lint
pnpm exec eslint .

# Type-check
pnpm exec tsc -b

# Build (includes type-check + production build)
pnpm build
```

> **Note:** Frontend unit tests are being added. For now, run lint and type-check to verify code quality.

### Docker-based Testing

```bash
# Run backend tests inside the Docker container
docker compose -f development/docker/compose.yaml exec backend python manage.py test
```

---

## Architecture

### Alert Floods, Converged into Actionable Cases

Modules stream SIEM / Webhook alerts, extract IOCs, correlate related signals, and generate Cases, Alerts, and Artifacts so massive log volumes converge into a small number of actionable cases.

![Alert Floods, Converged into Actionable Cases](img/img_1.png)

### AI-Powered Investigation, Seconds Not Hours

Compress hours of manual analysis into seconds, automatically producing severity, confidence, impact, priority, verdicts, and structured investigation reports.

![AI-Powered Investigation, Seconds Not Hours](img/img_2.png)

### One Click to Drive Complex Investigations

Launch LLM investigation, knowledge extraction, threat intelligence enrichment, and CMDB enrichment around each Case, orchestrating traditional SOAR workflows and AI analysis in the same Playbook system.

![One Click to Drive Complex Investigations](img/img_3.png)

### Deep Harness Agent Integration

Expose ASP capabilities to Claude Code / Codex / OpenCode and other Harness Agents through the CLI and plugins, enabling agents to operate Cases, search logs, query threat intelligence, and write modules and playbooks directly.

![Deep Harness Agent Integration](img/img_6.png)

### Multi-SIEM Access, One Investigation Entry Point

Support Splunk, ELK configuration, unified log search, and Webhook alert ingestion so LLMs, agents, and analysts all work with the same security context.

![Multi-SIEM Access, One Investigation Entry Point](img/img_4.png)

### Automated Threat Intelligence Enrichment

Automatically enrich IOCs and Artifacts with reputation, pulses, asset, identity, and historical context so every suspicious entity appears with evidence for judgment.

![Automated Threat Intelligence Enrichment](img/img_5.png)

### Knowledge Accumulation, Smarter Over Time

Extract reusable knowledge from closed Case investigation records, response processes, and discussions, allowing organizational experience to grow with every response.

![Knowledge Accumulation](img/img_7.png)

### Collaboration, Audit, and Access Control Built In

Local / LDAP login, user roles, API Keys, Inbox notifications, and Audit Log provide foundational governance so security operations no longer depend on fragmented tools.

![Collaboration, Audit, and Access Control Built In](img/img_9.png)

### Low-Cost Adaptation, Highly Flexible Customization

Use Python Modules to adapt new SIEM rules and alert sources, and use Playbooks to orchestrate LLM analysis and automated actions so the platform grows with your security scenarios.

![Low-Cost Adaptation, Highly Flexible Customization](img/img_10.png)

### Open Source, Private Deployment, Python & Typescript

MIT licensed, fully local deployment supported. Security data stays inside your network, while the backend, frontend, and extension scripts remain clear and controllable.

![Open Source & Private](img/img_8.png)

---

## License

MIT
