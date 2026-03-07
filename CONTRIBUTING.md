# Contributing to AgenticConverter_n8n

## Project Principles

1. Local-first runtime: n8n + LM Studio on developer hardware.
2. Prompt parity: embedded converter/reviewer prompts in `src/workflows/converter_workflow.json` should stay aligned with expected behavior.
3. Keep workflow file I/O explicit: read from `.data/input`, write to `.data/output`.
4. Maintain deterministic loop semantics (`APPROVED` or `MAX_ITERATIONS`).
5. Preserve report quality: include status, confidence, and full iteration history.

## Commit Convention

Use Conventional Commits:

```
<type>(<scope>): <description>
```

Examples:

- `feat(workflow): add output write to .data/output/<index>/report.md`
- `docs(readme): update Podman mount and n8n import steps`
- `fix(reviewer): treat unparseable verdict as CHANGES_NEEDED`

## Local Validation Checklist

- Import `src/workflows/converter_workflow.json` into n8n.
- Execute one run with `.data/input/1/Jenkinsfile`.
- Execute one run with `.data/input/2/Jenkinsfile`.
- Confirm `.data/output/**/ci.yml` and `.data/output/**/report.md` are generated.
- Verify report includes status, iterations, confidence, and iteration history.

## Pull Request Checklist

- [ ] Spec alignment verified against `specs/001-n8n-poc/spec.md`
- [ ] `README.md` updated if setup or runtime behavior changed
- [ ] `CHANGELOG.md` updated for user-visible changes
- [ ] If workflow prompt text changed, embedded prompt text in `src/workflows/converter_workflow.json` was updated accordingly
