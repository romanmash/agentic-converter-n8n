# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/) and this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.1] - 2026-05-01

### Changed

- Updated runtime directory tracking policy for `.data/input` and `.data/output`
- Added versioned demo dataset under `docs/data-demo/` (input Jenkinsfiles + output `ci.yml`/`report.md`)
- Polished `README.md`, `CONTRIBUTING.md`, `docs/PITCH.md`, and `LICENSE` to align runtime-vs-demo data policy
- Simplified `.gitignore` with explicit runtime data rules for n8n project behavior

## [1.1.0] - 2026-03-09

### Changed

- Added `LM_STUDIO_*` and `MAX_ITERATIONS` env propagation to both `n8n` and `n8n-runner` services.
- Updated workflow initialization to resolve LM Studio endpoint/model/key from payload or environment, with `http://172.18.240.1:1234/v1` fallback.
- Updated docs with WSL virtual-network firewall guidance (`172.16.0.0/12`) and container connectivity test using `172.18.240.1`.

## [1.0.0] - 2026-03-07

### Added

- Added official `n8n-runner` sidecar service (`docker.io/n8nio/runners:latest`) for Code node execution
- Added `N8N_RUNNERS_AUTH_TOKEN` configuration to environment templates/runtime settings
- Added `.dockerignore` to exclude `.tmp`, `.data`, and `node_modules` from build context
- Added custom runner configuration file `n8n-task-runners.json` for JS/Python task-runner env overrides
- Added `Dockerfile.runner` to build a custom `n8n-runner` image with `/etc/n8n-task-runners.json`

### Changed

- Updated `docker-compose.yml` to use official `docker.io/n8nio/n8n:latest` + `docker.io/n8nio/runners:latest` images
- Updated compose startup/docs for sidecar runners architecture (`podman compose up -d`)
- Updated runner connection env to `N8N_RUNNERS_TASK_BROKER_URI=http://n8n:5679` and made `N8N_RUNNERS_AUTH_TOKEN` mandatory from `.env`
- Fixed runner broker connectivity by binding broker listener to all interfaces (`N8N_RUNNERS_BROKER_LISTEN_ADDRESS=0.0.0.0`) while using `http://n8n:5679` URI
- Removed deprecated `N8N_RUNNERS_ENABLED` from compose configuration
- Removed unsupported `N8N_API_KEY` from compose/runtime templates to avoid false security assumptions
- Removed deprecated `N8N_BASIC_AUTH_ACTIVE`/`N8N_BASIC_AUTH_USER` env usage from compose/runtime templates
- Reverted `Dockerfile` to plain upstream base image (`FROM docker.io/n8nio/n8n:latest`)
- Updated `n8n-runner` service from registry image to local build (`Dockerfile.runner`) so Python stdlib allowlist is applied via `env-overrides`
- Updated workflow HTTP nodes to use `POST /v1/chat/completions` with JSON request bodies from state
- Kept explicit output write flow via `Convert YAML to File` / `Convert Report to File` followed by disk write nodes
- Added explicit compose bind mounts for `.data/input` and `.data/output` to `/workspace/.data/*`
- Added `n8n-runner` bind mounts for project workspace and `.data/*` so Python Code nodes can create output directories at runtime
- Fixed workflow output naming/pathing to use original-style folders: `.data/output/<index>/ci.yml` and `.data/output/<index>/report.md`
- Fixed converter/reviewer response parsing to prioritize top-level OpenAI-compatible `choices` payloads and avoid false "empty response" reports
- Fixed per-item file write mapping so each item writes its own `ci.yml`/`report.md` instead of reusing the first item path
- Updated documentation to describe the actual runtime wiring (Python Code nodes, disk-batch input scan, webhook/manual triggers)
- Reorganized source tree: moved workflow artifact to `src/workflows/` and removed `src/prompts/` reference folder
- Updated `specs/001-n8n-poc/spec.md` from draft assumptions to implemented/as-built behavior
- Updated `specs/001-n8n-poc/plan.md` and `specs/001-n8n-poc/tasks.md` wording to match Python + HTTP node implementation
- Updated docs and specs to use `src/workflows/converter_workflow.json` as canonical import path
- Finalized pre-commit documentation cleanup for path consistency (`src/workflows`, `<index>`) and removed stale legacy references
- Removed unused `config/config.json`; runtime configuration now lives in workflow state plus `.env.example`

## [0.2.0] - 2026-03-06

### Changed

- Re-centered the repository as n8n-first application runtime
- Updated workflow to write outputs as `.data/output/<index>/ci.yml` and `report.md`
- Updated project docs to n8n-only setup and execution flow
- Removed standalone CLI/LangChain runtime artifacts from project root implementation
- Renamed compose descriptor to `docker-compose.yml` and updated compose file reference in docs
- Added explicit `N8N_API_KEY` runtime configuration for MCP-managed n8n API access
- Enabled n8n Public API in runtime defaults for MCP workflow management (`N8N_PUBLIC_API_DISABLED=false`)

## [0.1.0] - 2026-03-06

### Added

- Initial n8n PoC project scaffold for Jenkinsfile → GitHub Actions conversion
- Importable workflow artifact (current canonical path: `src/workflows/converter_workflow.json`)
- Iterative converter↔reviewer loop with max-iteration termination
- Structured output report including iteration history and confidence level
- Prompt behavior parity with Python AgenticConverter
- Operator documentation (`README.md`, `docs/PITCH.md`, `CONTRIBUTING.md`, `AGENTS.md`)
- Runtime defaults in workflow state and environment template in `.env.example`
- Runtime working-data convention using `.data/input` and `.data/output` (mirrors Python project layout)
- Python-first workflow logic (Python Code nodes) with disk-based batch processing from `.data/input/**/Jenkinsfile` to `.data/output/*`
