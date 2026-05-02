# Agentic Converter n8n

n8n-based workflow app that converts Jenkinsfiles into GitHub Actions workflow YAML using a locally-hosted LLM and an iterative agentic converter-reviewer loop.

## Purpose

Agentic Converter n8n is built for teams migrating CI from Jenkins to GitHub Actions who want:

- fast first-pass workflow conversion
- iterative quality control via an LLM reviewer pass
- an auditable conversion report (`report.md`) per output

## How It Works

- Reads a [Jenkinsfile](docs/data-demo/input/1/Jenkinsfile) (or a directory of Jenkinsfiles from `.data/input/`) as conversion input.
- Converter agent sends Jenkins pipeline content to the LLM and generates GitHub Actions workflow YAML.
- Reviewer agent evaluates the generated workflow output.
- Iterates converter and reviewer until the result is approved or a max iteration count is reached.
- Produces final GitHub Actions YAML ([ci.yml](docs/data-demo/output/1/ci.yml)) and conversion report ([report.md](docs/data-demo/output/1/report.md)) for each processed input, including confidence scoring and a manual verification checklist.

```mermaid
flowchart LR
    A[Jenkinsfile] --> B[Converter Agent]
    B --> C[YAML]
    C --> D[Reviewer Agent]
    D -->|Approved| E[ci.yml + report.md]
    D -->|Feedback| B
```

## Architecture Pitch

- High-level technical pitch (deep dive): [`docs/PITCH.md`](docs/PITCH.md)

## Core Workflow Artifact

- `src/workflows/converter_workflow.json`

The workflow includes loop state management, converter/reviewer orchestration, verdict parsing, max-iteration control, report assembly, and disk writes to `.data/output`.

## Tech Stack

- Orchestration runtime: `n8n` (self-hosted)
- Code execution mode: `n8n external runners` (`n8n-runner` sidecar)
- LLM runtime: local OpenAI-compatible endpoint (for example `LM Studio`)
- LLM invocation: n8n `HTTP Request` nodes (`POST /v1/chat/completions`)
- Converter/reviewer logic: embedded Python Code nodes in workflow JSON
- Required for implementation: workflow uses Python Code nodes (`pythonNative`)
- Testing status: no automated test suite is currently included

## Quick Start

```bash
# 1. Configure environment
cp .env.example .env
# Set at minimum:
# N8N_ENCRYPTION_KEY
# N8N_USER_MANAGEMENT_JWT_SECRET
# N8N_RUNNERS_AUTH_TOKEN

# 2. Start stack
docker compose up -d
# or
podman compose up -d

# 3. Open n8n
# http://localhost:5678

# 4. Import workflow artifact
# src/workflows/converter_workflow.json

# 5. Add runtime input files
mkdir -p .data/input/1
cp /path/to/your/Jenkinsfile .data/input/1/Jenkinsfile

# 6. Trigger conversion
# - Manual Trigger node in n8n UI, or
# - POST /webhook/agentic-converter/run
```

Stop stack:

```bash
docker compose down
# or
podman compose down
```

## Container Setup

Defined in `docker-compose.yml`:

- `n8n` service: `docker.io/n8nio/n8n:latest`, exposes `5678:5678`.
- `n8n-runner` service: built from `Dockerfile.runner` (`docker.io/n8nio/runners:latest` base).
- `n8n` runs with `N8N_RUNNERS_MODE=external`.
- Shared auth between both services via `N8N_RUNNERS_AUTH_TOKEN`.
- Broker URI from runner to n8n: `N8N_RUNNERS_TASK_BROKER_URI=http://n8n:5679`.
- The runner image is built via `Dockerfile.runner`, which injects `n8n-task-runners.json`.
- `n8n-task-runners.json` defines runner hardening and allowed Python stdlib modules (`N8N_RUNNERS_STDLIB_ALLOW`).
- Without `n8n-runner`, Python/JS Code node execution will fail or be unavailable in this setup.
- Bind mounts:
  - `./.data/input` -> `/workspace/.data/input`
  - `./.data/output` -> `/workspace/.data/output`
  - `./.data/n8n` -> `/home/node/.n8n` (n8n state persistence)
  - `./` -> `/workspace` (repo workspace)

## Run with Docker or Podman Compose (PowerShell)

1. Optional: create `.env` from `.env.example` and set your values, especially:
`N8N_ENCRYPTION_KEY`, `N8N_USER_MANAGEMENT_JWT_SECRET`, and `N8N_RUNNERS_AUTH_TOKEN`.

If you manage n8n through MCP/API tooling, keep `N8N_PUBLIC_API_DISABLED=false` (the compose default).
For Podman demos across different physical networks, keep `LM_STUDIO_BASE_URL=http://172.18.240.1:1234/v1`.

2. Start:

```powershell
docker compose up -d
```

or

```powershell
podman compose up -d
```

3. Stop:

```powershell
docker compose down
```

or

```powershell
podman compose down
```

4. Open `http://localhost:5678`.
5. Import `src/workflows/converter_workflow.json`.
6. Execute workflow.

## Connectivity Note (WSL/Podman)

For Podman/WSL setups where LM Studio runs on the host, allow inbound TCP 1234 from WSL ranges.
Run once in elevated PowerShell:

```powershell
New-NetFirewallRule -DisplayName "LM Studio - WSL" -Direction Inbound -Protocol TCP -LocalPort 1234 -RemoteAddress 172.16.0.0/12 -Action Allow
```

Optional connectivity check from container:

```powershell
podman exec n8n-agentic sh -lc "wget -qO- http://172.18.240.1:1234/v1/models"
```

## Workflow Interface

### Triggers

- Manual trigger in n8n UI
- Webhook trigger: `POST /webhook/agentic-converter/run`

### Optional Webhook Overrides

Request payload may override runtime model settings:

- `lm_studio_base_url`
- `lm_studio_api_key`
- `lm_studio_model`
- `max_iterations`

## Runtime Configuration

Runtime configuration precedence in workflow state:

1. webhook payload overrides
2. environment variables from `.env` / compose
3. workflow defaults in `src/workflows/converter_workflow.json`

If you manage n8n through MCP/API tooling, keep `N8N_PUBLIC_API_DISABLED=false` (compose default).

| Setting | Env Var | Workflow Fallback |
|---|---|---|
| Base URL | `LM_STUDIO_BASE_URL` | `http://172.18.240.1:1234/v1` |
| API key | `LM_STUDIO_API_KEY` | `lm-studio` |
| Model | `LM_STUDIO_MODEL` | `qwen2.5-coder-14b-instruct` |
| Max iterations | `MAX_ITERATIONS` | `3` |

## Working Data

Runtime conversion data lives in `.data/`.
For a versioned demo dataset, see `docs/data-demo/`.

Runtime data layout:

```text
.data/
  input/
    <index>/Jenkinsfile
  n8n/
    ... n8n app state (users, sessions, db, logs)
  output/
    <index>/ci.yml
    <index>/report.md
```

| Directory | Purpose |
|---|---|
| `.data/input/` | Runtime Jenkinsfiles to convert |
| `.data/output/` | Runtime generated `ci.yml` and `report.md` |
| `.data/n8n/` | n8n state (DB, logs, local runtime artifacts) |

Container runtime paths used by workflow nodes:

- `/workspace/.data/input/**/Jenkinsfile`
- `/workspace/.data/output/<index>/`

## Runtime Behavior

- Triggers: Manual and Webhook (`POST /webhook/agentic-converter/run`).
- Both triggers process all matching files from `/workspace/.data/input/**/Jenkinsfile`.
- Outputs are written under `/workspace/.data/output/<index>/`.
- LM Studio call target is resolved from payload override (`lm_studio_base_url`), then environment (`LM_STUDIO_BASE_URL`), then fallback (`http://172.18.240.1:1234/v1`).

## Notes on `src/`

- `src/workflows/converter_workflow.json` is the canonical workflow artifact used for n8n import/export.
- Converter/reviewer prompts are embedded directly in workflow code nodes.

## Repository Structure

```text
agentic-converter-n8n/
├── .data/                         # Runtime conversion data
├── docs/
│   ├── data-demo/                 # Versioned input/output examples
│   ├── CASE.md                    # Original customer case brief
│   └── PITCH.md                   # Architecture/rationale deep dive
├── specs/001-n8n-poc/             # Feature specification, plan, tasks
├── src/workflows/
│   └── converter_workflow.json    # Importable n8n runtime artifact
├── AGENTS.md                      # AI assistant collaboration rules
├── CHANGELOG.md                   # Version history
├── CONTRIBUTING.md                # Contribution guidelines
├── LICENSE                        # MIT License
├── docker-compose.yml             # n8n + runner stack
├── Dockerfile.runner              # Custom runner image
├── n8n-task-runners.json          # Runner env/stdlib policy
├── .env.example                   # Runtime environment template
└── .gitignore                     # Ignore rules
```
