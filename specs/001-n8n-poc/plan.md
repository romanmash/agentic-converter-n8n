# Implementation Plan: n8n PoC — AgenticConverter (As-Built)

**Branch**: `001-n8n-poc` | **Date**: 2026-03-06 (updated 2026-03-07) | **Spec**: `specs/001-n8n-poc/spec.md`
**Input**: Feature specification from `specs/001-n8n-poc/spec.md`

## Summary

This repository implements a PoC/MVP of the AgenticConverter converter↔reviewer loop using **n8n** as orchestrator and **LM Studio** as the OpenAI-compatible backend.

As implemented, the n8n workflow handles:
- Manual and webhook triggers
- Disk-batch input from `/workspace/.data/input/**/Jenkinsfile`
- Converter/reviewer request assembly in Python Code nodes
- LLM calls via HTTP Request nodes (`POST /v1/chat/completions`)
- Iterative loop control (`APPROVED` / `MAX_ITERATIONS`)
- Report assembly and disk write to `/workspace/.data/output/<index>/`

## Technical Context

**Platform**: n8n Community Edition (self-hosted via Podman/Podman Compose)
**LLM Backend**: LM Studio (OpenAI-compatible API)
**Project Type**: Workflow automation PoC (importable n8n workflow JSON + docs)

## Project Structure

```text
AgenticConverter_n8n/
├── docs/
│   └── PITCH.md
├── src/
│   └── workflows/
│       └── converter_workflow.json   # Runtime artifact imported into n8n
├── specs/
│   └── 001-n8n-poc/
│       ├── spec.md
│       ├── plan.md
│       └── tasks.md
├── .env.example
├── docker-compose.yml
├── Dockerfile.runner
└── README.md
```

## Architecture

```mermaid
flowchart LR
    T["Manual Trigger / Webhook Trigger"] --> R["Read Jenkinsfiles"]
    R --> E["Extract Jenkinsfile Text"]
    E --> S["Initialize State (Python)"]
    S --> C1["Prepare Converter Prompt (Python)"]
    C1 --> C2["Call Converter LLM (HTTP Request)"]
    C2 --> C3["Extract YAML + Iteration (Python)"]
    C3 --> R1["Prepare Reviewer Prompt (Python)"]
    R1 --> R2["Call Reviewer LLM (HTTP Request)"]
    R2 --> R3["Parse Verdict + History (Python)"]
    R3 --> D{"Done?"}
    D -->|No| C1
    D -->|Yes| O1["Assemble Output (Python)"]
    O1 --> F1["Convert YAML to File"]
    O1 --> F2["Convert Report to File"]
    F1 --> W1["Write YAML to Disk"]
    F2 --> W2["Write Report to Disk"]
```

## Key Design Decisions

1. **Python-first workflow logic**: state handling, prompt construction, parsing, loop control, and report assembly are done in Python Code nodes.
2. **HTTP-based LLM calls**: converter/reviewer use HTTP Request nodes to an OpenAI-compatible endpoint.
3. **Embedded runtime prompts**: workflow uses prompts embedded in `Initialize State (Python)` inside `src/workflows/converter_workflow.json`.
4. **Deterministic termination**: loop ends only on `APPROVED` or `MAX_ITERATIONS`.
5. **Disk-based IO contract**: `/workspace/.data/input` -> `/workspace/.data/output/<index>/`.

## Verification Plan

1. Start stack (`podman compose up -d`).
2. Import `src/workflows/converter_workflow.json`.
3. Ensure LM Studio endpoint/model in `Initialize State (Python)` are valid for current host.
4. Trigger workflow and verify:
   - Each input Jenkinsfile yields `.data/output/<index>/ci.yml` and `report.md`
   - Iteration history is recorded
   - Final status is `APPROVED` or `MAX_ITERATIONS`
