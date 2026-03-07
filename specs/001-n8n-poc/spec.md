# Feature Specification: n8n PoC — AgenticConverter

**Feature Branch**: `001-n8n-poc`
**Created**: 2026-03-06
**Status**: Implemented (as-built alignment updated 2026-03-07)
**Input**: User description: "Build a PoC/MVP that demonstrates the same Jenkins→GitHub Actions agentic converter loop (converter↔reviewer) using n8n as the visual workflow orchestrator and LM Studio as the local LLM backend."

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Disk-Based Jenkinsfile Conversion via n8n (Priority: P1)

As a DevOps engineer, I want to trigger an n8n workflow that converts Jenkinsfiles from `.data/input/**/Jenkinsfile` to GitHub Actions YAML using a local LLM, so that I can prove the agentic loop pattern works inside n8n.

**Why this priority**: Core functionality — the entire PoC exists to demonstrate this.

**Independent Test**: Import the workflow JSON into n8n, place one or more Jenkinsfiles in `.data/input/**/Jenkinsfile`, trigger manually (or via webhook), and verify outputs in `.data/output/<index>/`.

**Acceptance Scenarios**:

1. **Given** n8n is running with the imported workflow and LM Studio is serving a model, **When** I trigger the workflow, **Then** the workflow produces GitHub Actions YAML files at `.data/output/<index>/ci.yml`
2. **Given** LM Studio is not running, **When** I trigger the workflow, **Then** the workflow fails with a clear HTTP error in the n8n execution log
3. **Given** no files match `/workspace/.data/input/**/Jenkinsfile`, **When** I trigger the workflow, **Then** the workflow fails fast with a clear "No Jenkinsfiles found" error

---

### User Story 2 — Iterative Converter↔Reviewer Loop (Priority: P1)

As a DevOps engineer, I want the n8n workflow to implement an iterative agentic loop (converter → reviewer → fix → reviewer → …) so that conversion quality improves automatically.

**Why this priority**: The agentic loop is the architecture's differentiator — must ship with US1.

**Independent Test**: Trigger the workflow and inspect execution data/history to verify multiple iterations when reviewer feedback requires changes.

**Acceptance Scenarios**:

1. **Given** a Jenkinsfile, **When** the reviewer approves on the first try, **Then** the loop exits after 1 iteration with status `APPROVED`
2. **Given** a Jenkinsfile, **When** the reviewer returns `CHANGES_NEEDED`, **Then** the converter re-runs incorporating feedback and the iteration counter increments
3. **Given** `max_iterations` is `3`, **When** the reviewer never approves, **Then** the loop exits at iteration 3 with status `MAX_ITERATIONS`

---

### User Story 3 — Report Generation (Priority: P2)

As a DevOps engineer, I want a conversion report alongside the YAML output, so that I can review the agentic loop's decision history and confidence level.

**Why this priority**: Adds transparency but not strictly needed for the core PoC.

**Independent Test**: After conversion, verify `report.md` in `.data/output/<index>/` contains status, confidence, and iteration history.

**Acceptance Scenarios**:

1. **Given** a completed conversion, **When** I inspect `.data/output/<index>/report.md`, **Then** I see a structured markdown report with iteration history, final status, and confidence

---

### Edge Cases

- If converter returns an empty response: mark as `CHANGES_NEEDED`, add feedback, continue loop until done/max
- If reviewer returns empty or unparseable output: treat as `CHANGES_NEEDED` with fallback feedback text
- If iteration limit is reached without approval: keep last generated YAML and terminate as `MAX_ITERATIONS`
- If multiple Jenkinsfiles are processed in one run: each item must write to its own `.data/output/<index>/` paths

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The workflow MUST support both `Manual Trigger` and `Webhook Trigger` (`POST /agentic-converter/run` in n8n webhook node)
- **FR-002**: The workflow MUST read Jenkinsfiles from `/workspace/.data/input/**/Jenkinsfile` (disk-based batch input)
- **FR-003**: The workflow MUST call an OpenAI-compatible LLM endpoint using HTTP `POST` to `/chat/completions` for converter requests
- **FR-004**: The workflow MUST call the same endpoint for reviewer requests with a separate reviewer request payload
- **FR-005**: The workflow MUST implement iterative loop control: converter → reviewer → (done or loop)
- **FR-006**: The loop MUST terminate on reviewer approval (`APPROVED`)
- **FR-007**: The loop MUST terminate on max iteration count (`MAX_ITERATIONS`, default `3`)
- **FR-008**: Converter and reviewer MUST use distinct parameter profiles (temperature/top_p/top_k/max_tokens)
- **FR-009**: The workflow MUST output final YAML to `.data/output/<index>/ci.yml`
- **FR-010**: The workflow MUST output a markdown conversion report to `.data/output/<index>/report.md`
- **FR-011**: Prompts are embedded in workflow state and MUST be maintained directly in `src/workflows/converter_workflow.json`
- **FR-012**: Final summary output MUST include source path, status, confidence, iterations, and output file paths

### Key Entities

- **Workflow State**: Tracks `jenkinsfile`, `workflow_yaml`, `review_feedback`, `iteration`, `max_iterations`, `status`, `done`, `history`, and output paths
- **Conversion Report**: Markdown artifact containing final status, confidence, iteration table, and generated workflow block

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `src/workflows/converter_workflow.json` is importable into a fresh n8n instance
- **SC-002**: For each input Jenkinsfile under `.data/input`, the run generates a corresponding `.data/output/<index>/ci.yml`
- **SC-003**: The loop demonstrates multi-iteration behavior when reviewer feedback is `CHANGES_NEEDED`
- **SC-004**: Converter and reviewer requests use separate parameter profiles in state configuration
- **SC-005**: Documentation allows a new developer to run the stack and produce outputs within 30 minutes
