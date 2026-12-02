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
- `.github/DISCUSSION_TEMPLATE/help.yml`, `ideas.yml` — discussion forms when a repo enables Discussions
- `.github/PULL_REQUEST_TEMPLATE.md` — PR summary, testing, checklist
- `CONTRIBUTING.md` — workflow, commits, PR standards, AI-assisted contributions
- `SECURITY.md` — private vulnerability reporting
- `SUPPORT.md` — where to ask for help
