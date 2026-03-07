# Tasks: n8n PoC — AgenticConverter

**Input**: Design documents from `specs/001-n8n-poc/`
**Prerequisites**: spec.md (required), plan.md (required)

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and repo structure

- [x] T001 Create directory structure per plan.md (`docs/`, `src/workflows/`, `specs/`)
- [x] T002 [P] Create `.gitignore` (.env, .data/)
- [x] T003 [P] Create `.env.example` with LM Studio connection vars
- [x] T004 [P] Define runtime LLM parameters in workflow state and `.env.example`
- [x] T005 [P] Create `AGENTS.md` with project overview and rules
- [x] T006 [P] Create `LICENSE` (MIT)

---

## Phase 2: Core Prompts (Blocking Prerequisites)

**Purpose**: System prompts needed by the n8n workflow

**⚠️ CRITICAL**: Runtime prompts are embedded in workflow state and maintained directly in workflow JSON

- [x] T007 [P] Embed converter system prompt in workflow state (`Initialize State (Python)`).
- [x] T008 [P] Embed reviewer system prompt in workflow state (`Initialize State (Python)`).

**Checkpoint**: Prompts are embedded in the workflow JSON runtime artifact.

---

## Phase 3: User Story 1 + 2 + 3 — n8n Workflow (P1) 🎯 MVP

**Goal**: Importable n8n workflow that converts a Jenkinsfile to GHA YAML via the agentic loop, extracting the verdict natively and generating the report.

**Independent Test**: Import workflow JSON into n8n running in Podman, trigger manually with sample Jenkinsfile, verify YAML + report output visually.

### Implementation

- [x] T009 [US1+US2] Create node setup for initialization (`Code Node` for counter state).
- [x] T010 [US1+US2] Add the Converter LLM call (`HTTP Request` node).
- [x] T011 [US1+US2] Add the extracted YAML code logic (`Code Node`).
- [x] T012 [US1+US2] Add the Reviewer LLM call (`HTTP Request` node).
- [x] T013 [US1+US2] Add the built-in verdict parser (`Python Code` node parsing STATUS output).
- [x] T014 [US1+US2] Add loop logic (`IF Node` branching back to Converter).
- [x] T015 [US3] Add final Markdown report assembly (`Python Code` node + file conversion/write nodes).
- [x] T016 Assemble into an importable `src/workflows/converter_workflow.json` file.

**Checkpoint**: Workflow is importable and shows correct loop structures natively in the n8n UI.

---

## Phase 4: Documentation & Polish

**Purpose**: Professional documentation for the PoC targeting a Podman/local environment

- [x] T017 [P] Create `README.md` — project overview, usage guide mapped to Podman setup
- [x] T018 [P] Create `docs/PITCH.md` — PoC pitch presentation (architecture, rationale, comparison with Python app)
- [x] T019 [P] Create `CONTRIBUTING.md` — contribution guidelines
- [x] T020 [P] Create `CHANGELOG.md` — initial version entry

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Core (Phase 2)**: Depends on Setup
- **Workflow (Phase 3)**: Depends on Core — workflow needs the specific wording of prompts
- **Docs (Phase 4)**: Can start after Phase 3
