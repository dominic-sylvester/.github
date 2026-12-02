# Default community health files

Issue forms and the pull request template for every repository under
[dominic-sylvester](https://github.com/dominic-sylvester) that does not define its own.

GitHub uses the files here as defaults: `.github/ISSUE_TEMPLATE/*` appears in the New issue
chooser and `.github/PULL_REQUEST_TEMPLATE.md` prefills new pull requests in those repositories.

A repository overrides a default by adding its own file at the same path.

## Layout

- `.github/ISSUE_TEMPLATE/bug_report.yml` — bug form
- `.github/ISSUE_TEMPLATE/feature_request.yml` — feature proposal with acceptance criteria
- `.github/ISSUE_TEMPLATE/task.yml` — chore/refactor/tech-debt task
- `.github/ISSUE_TEMPLATE/agent_behavior.yml` — agent misfires: scope creep, ignored instructions, inconsistency
- `.github/ISSUE_TEMPLATE/config.yml` — disables blank issues and routes questions to docs or email
- `.github/DISCUSSION_TEMPLATE/q-a.yml`, `ideas.yml` — discussion forms when a repo enables Discussions
- `.github/PULL_REQUEST_TEMPLATE.md` — PR summary, testing, checklist
- `CONTRIBUTING.md` — workflow, commits, PR standards, AI-assisted contributions
- `SECURITY.md` — private vulnerability reporting
- `SUPPORT.md` — where to ask for help

## Reusable workflows

Workflows cannot be inherited; these live here and are called from each repository:

- `.github/workflows/node-ci.yml` — pnpm or npm: install, lint, typecheck, test, build
- `.github/workflows/python-ci.yml` — pip/uv/poetry install, ruff (if configured), pytest (if tests exist)
- `.github/workflows/pr-title.yml` — Conventional Commits PR title check

A caller is a few lines:

```yaml
name: CI
on: [push, pull_request]
jobs:
  ci:
    uses: dominic-sylvester/.github/.github/workflows/node-ci.yml@main
    permissions:
      contents: read
```
