# Contributing

Thanks for contributing. This default applies to every repository that does not
define its own `CONTRIBUTING.md`.

## Before you start

- Read the repository's `README.md` and, if present, `AGENTS.md` or
  `.github/copilot-instructions.md` — tooling and verification commands are
  repo-specific and win over this file.
- Search existing issues and pull requests before opening either.
- For anything security-related, follow `SECURITY.md` instead of opening an issue.

## Workflow

1. Open an issue first for features, large refactors and behaviour changes, so the
   shape can be agreed before code exists. Small bug fixes can go straight to a pull
   request with a linked issue.
2. Branch from the default branch. Keep the branch focused on one change.
3. Make the change with tests where the repository supports them.
4. Run the repository's own gates before pushing — typically the `lint`, `build` and
   `test` scripts named in its `package.json`, `Makefile` or CI workflow.
5. Open a pull request and fill in the template with what changed and how you verified it.

## Commits

Use Conventional Commits: `feat(scope): …`, `fix(scope): …`, `chore: …`,
`docs: …`, `refactor(scope): …`, `test(scope): …`. Keep the subject in the
imperative, under ~72 characters, and explain the why in the body when it is not
obvious.

Never commit secrets, tokens, customer data or generated credentials. Use
`.env.example` for documentation and keep `.env` ignored.

## Pull requests

- One logical change per pull request; no drive-by refactors or reformatting.
- Link the issue (`Closes #123`).
- Include real verification evidence — commands run and their result, or the path
  clicked through in the UI.
- Add screenshots or recordings for visual changes.
- Call out breaking changes and the migration path in the description.
- Match the surrounding code style rather than introducing a new one.

## AI-assisted contributions

AI tools are welcome. The person opening the pull request is accountable for the
change: review every line, understand it, and only claim what you actually ran.
Describe AI assistance in the pull request when it was substantial, and never use it
to generate a description for code you have not read. Do not paste secrets, private
data or customer information into a model.

## Review

A pull request is ready to merge when CI passes, the description states how the change
was verified, and any requested changes are resolved. Maintainers may ask for a
smaller diff or a design discussion before merging.
