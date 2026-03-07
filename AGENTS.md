# AGENTS.md

Instructions for AI coding assistants working on this repository.

## Project Overview

This repository is an n8n-based Jenkinsfile-to-GitHub-Actions converter using an iterative converter↔reviewer loop with LM Studio as backend.

## Architecture

```text
src/workflows/converter_workflow.json   -> importable n8n workflow (runtime artifact)
.data/input/**/Jenkinsfile              -> runtime input files
.data/output/<index>/ci.yml             -> generated workflow file
.data/output/<index>/report.md          -> generated conversion report
```

## Rules

1. Keep embedded prompts in `src/workflows/converter_workflow.json` aligned with intended converter/reviewer behavior.
2. Keep converter and reviewer parameter profiles separate and explicit.
3. Preserve loop safety: explicit max-iteration stop and deterministic status values.
4. Keep disk paths rooted in `/workspace/.data/*` for container execution.
5. Keep workflow importable on a fresh n8n instance.
6. Document workflow/doc changes in `CHANGELOG.md`.

## Working Agreement

- Use concise, reversible changes.
- Prioritize n8n runtime behavior over optional side artifacts.
- Update `README.md` whenever workflow setup/runtime changes.
