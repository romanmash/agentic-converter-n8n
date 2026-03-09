# AgenticConverter_n8n

> n8n-based Jenkinsfile -> GitHub Actions converter with iterative converter/reviewer loop and LM Studio backend.

## What this is

This repository is an n8n app.

- Import one workflow JSON into n8n.
- Read Jenkinsfiles from `.data/input/**/Jenkinsfile`.
- Run converter/reviewer iterations against LM Studio.
- Write `ci.yml` and `report.md` to `.data/output/<index>/`.

## Core workflow artifact

- `src/workflows/converter_workflow.json`

The workflow includes loop state management, converter/reviewer orchestration, verdict parsing, max-iteration control, report assembly, and disk writes to `.data/output`.

## Why we use n8n runners

This project uses Python Code nodes (`pythonNative`) and runs n8n in external runner mode.

- `n8n` service is configured with `N8N_RUNNERS_MODE=external`.
- `n8n-runner` is a separate sidecar service used to execute Code nodes.
- Without `n8n-runner`, Python/JS Code node execution will fail or be unavailable in this setup.
- The runner image is built via `Dockerfile.runner`, which injects `n8n-task-runners.json`.
- `n8n-task-runners.json` defines runner hardening and allowed Python stdlib modules (`N8N_RUNNERS_STDLIB_ALLOW`).

## Container setup

Defined in `docker-compose.yml`:

- `n8n` service: `docker.io/n8nio/n8n:latest`, exposes `5678:5678`.
- `n8n-runner` service: built from `Dockerfile.runner` (`docker.io/n8nio/runners:latest` base).
- Shared auth between both services via `N8N_RUNNERS_AUTH_TOKEN`.
- Broker URI from runner to n8n: `N8N_RUNNERS_TASK_BROKER_URI=http://n8n:5679`.
- Bind mounts:
  - `./.data/input` -> `/workspace/.data/input`
  - `./.data/output` -> `/workspace/.data/output`
  - `./.data/n8n` -> `/home/node/.n8n` (n8n state persistence)
  - `./` -> `/workspace` (repo workspace)

## Runtime data layout

```text
.data/
  input/
    1/Jenkinsfile
    2/Jenkinsfile
  n8n/
    ... n8n app state (users, sessions, db, logs)
  output/
    1/ci.yml
    1/report.md
    2/ci.yml
    2/report.md
```

## Run with Docker or Podman Compose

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

## Windows firewall for WSL virtual network

Run once in elevated PowerShell:

```powershell
New-NetFirewallRule -DisplayName "LM Studio - WSL" -Direction Inbound -Protocol TCP -LocalPort 1234 -RemoteAddress 172.16.0.0/12 -Action Allow
```

Optional runtime connectivity check:

```powershell
podman exec n8n-agentic sh -lc "wget -qO- http://172.18.240.1:1234/v1/models"
```

## Runtime behavior

- Triggers: Manual and Webhook (`POST /webhook/agentic-converter/run`).
- Both triggers process all matching files from `/workspace/.data/input/**/Jenkinsfile`.
- Outputs are written under `/workspace/.data/output/<index>/`.
- LM Studio call target is resolved from payload override (`lm_studio_base_url`), then environment (`LM_STUDIO_BASE_URL`), then fallback (`http://172.18.240.1:1234/v1`).

## Notes on `src/`

- `src/workflows/converter_workflow.json` is the canonical workflow artifact used for n8n import/export.
- Converter/reviewer prompts are embedded directly in workflow code nodes.
