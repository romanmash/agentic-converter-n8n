# Contributing to Agentic Converter n8n

## Project Principles

These principles govern implementation and reviews:

1. **Local-first execution**: The workflow targets self-hosted n8n and a local OpenAI-compatible endpoint.
2. **Workflow as runtime artifact**: `src/workflows/converter_workflow.json` is the canonical implementation and must stay importable.
3. **Runtime contract over abstractions**: Preserve `/workspace/.data/input/**/Jenkinsfile` -> `/workspace/.data/output/<index>/` behavior.
4. **Deterministic loop behavior**: Loop termination and statuses remain explicit (`APPROVED` or `MAX_ITERATIONS`).
5. **Prompt and report consistency**: Keep converter/reviewer prompt intent aligned and preserve report structure/history fields.

## Commit Convention

This project uses [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <description>

[optional body]
```

### Types

| Type | When to use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `test` | Adding or fixing tests |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `chore` | Build process, tooling, dependencies |

### Examples

```text
feat(workflow): add payload override for lm_studio_model
fix(loop): keep max-iteration termination deterministic
docs: align README with n8n runtime and data-demo policy
chore(compose): tune n8n-runner environment defaults
```

## Development Workflow

1. **Read** the Project Principles section in this file.
2. **Check** `specs/001-n8n-poc/tasks.md` for current work items.
3. **Implement** following `specs/001-n8n-poc/plan.md`.
4. **Validate** by importing the workflow and running a local conversion.
5. **Commit** using conventional commit format.

## Setup

```bash
cp .env.example .env
# fill required secrets and runtime values

docker compose up -d
# or podman compose up -d

# import src/workflows/converter_workflow.json in n8n
# add sample input under .data/input/
# run manual trigger or webhook trigger
```

## Validation

- Import `src/workflows/converter_workflow.json` into n8n before validating runtime behavior.
- Run at least one local conversion against runtime input under `.data/input/`; for sample coverage, use both demo Jenkinsfiles from `docs/data-demo/input/`.
- Confirm generated outputs are written to `.data/output/<index>/ci.yml` and `.data/output/<index>/report.md`.
- Verify each generated report includes status, iteration count, confidence, and full iteration history.
- If embedded converter or reviewer prompt text changes, revalidate prompt behavior against the intended workflow semantics.

## Pull Request Checklist

- [ ] Spec alignment verified against `specs/001-n8n-poc/spec.md`
- [ ] Runtime paths remain rooted in `/workspace/.data/*`
- [ ] Workflow remains importable on a fresh n8n instance
- [ ] Deterministic status semantics preserved (`APPROVED` / `MAX_ITERATIONS`)
- [ ] If embedded prompt text changed, converter/reviewer behavior was revalidated
- [ ] Conventional commit message
- [ ] `CHANGELOG.md` updated (if user-facing change)
- [ ] `README.md` updated when setup/runtime behavior changes
