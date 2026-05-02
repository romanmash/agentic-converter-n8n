# Agentic Converter n8n — Pitch

## 1. What It Is

An n8n-based app that converts Jenkinsfiles to GitHub Actions YAML using an iterative converter/reviewer loop against an OpenAI-compatible LM Studio endpoint.

## 2. Why This Version

- Visual orchestration in n8n
- Deterministic loop control and observability in execution traces
- Direct disk I/O via `/workspace/.data/input` to `/workspace/.data/output`
- Containerized execution with external n8n runners for Python Code nodes

## 3. Architecture

```mermaid
flowchart LR
    T["00 Manual Trigger or 00 Webhook Trigger"] --> R["01 Read Jenkinsfiles from Input"]
    R --> X["02 Extract Jenkinsfile Text"]
    X --> S["03 Initialize Conversion State (Python)"]
    S --> C1["04 Build Converter Request (Python)"]
    C1 --> C2["05 Invoke Converter LLM (HTTP Request)"]
    C1 --> M1["06 Merge Converter Request + Response"]
    C2 --> M1
    M1 --> C3["07 Parse Converter Output + Iteration (Python)"]
    C3 --> R1["08 Build Reviewer Request (Python)"]
    R1 --> R2["09 Invoke Reviewer LLM (HTTP Request)"]
    R1 --> M2["10 Merge Reviewer Request + Response"]
    R2 --> M2
    M2 --> R3["11 Parse Reviewer Verdict + History (Python)"]
    R3 --> D{"12 Check Loop Completion"}
    D -->|false| C1
    D -->|true| O1["13 Build Report + Output Payload (Python)"]
    O1 --> O2["14 Convert YAML Text to Binary -> 15 Write YAML to Disk"]
    O1 --> O3["16 Convert Report Markdown to Binary -> 17 Write Report to Disk"]
    O1 --> O4["18 Emit Run Summary -> 19 Respond to Webhook"]
    O2 --> OUT[".data/output/<index>/ci.yml"]
    O3 --> OUT2[".data/output/<index>/report.md"]
```

## 4. Behavior Guarantees

- Terminates on `APPROVED` or `MAX_ITERATIONS`
- Empty converter/reviewer response handled as `CHANGES_NEEDED`
- Unparseable reviewer output treated as `CHANGES_NEEDED`
- Report includes confidence and full iteration history

## 5. Runtime Contract

- Trigger modes: Manual trigger and webhook (`POST /webhook/agentic-converter/run`)
- Input path pattern: `/workspace/.data/input/**/Jenkinsfile`
- Output path pattern: `/workspace/.data/output/<index>/`
- LM Studio default endpoint in workflow: `http://172.18.240.1:1234/v1`
- Prompt text is embedded in workflow JSON (`src/workflows/converter_workflow.json`)

## 6. Runtime Infrastructure

- Compose file: `docker-compose.yml`
- Services:
  - `n8n` (`docker.io/n8nio/n8n:latest`)
  - `n8n-runner` (built from `Dockerfile.runner`, base `docker.io/n8nio/runners:latest`)
- `n8n` runs with `N8N_RUNNERS_MODE=external`
- Runner connectivity:
  - `N8N_RUNNERS_TASK_BROKER_URI=http://n8n:5679`
  - shared `N8N_RUNNERS_AUTH_TOKEN` across `n8n` and `n8n-runner`
- Required for implementation because workflow uses Python Code nodes (`pythonNative`)

## 7. Demonstration Scope

- Runtime conversion paths are under [`.data/`](../.data/).
- Demo input Jenkinsfiles: [`docs/data-demo/input/1/Jenkinsfile`](data-demo/input/1/Jenkinsfile), [`docs/data-demo/input/2/Jenkinsfile`](data-demo/input/2/Jenkinsfile)
- Demo generated outputs: [`docs/data-demo/output/1/`](data-demo/output/1/), [`docs/data-demo/output/2/`](data-demo/output/2/)
