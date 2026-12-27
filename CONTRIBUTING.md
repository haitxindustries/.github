# Contributing to HAITX

Thanks for your interest in contributing to HAITX projects. This guide applies to every public repository in the `haitxindustries` organization unless a repository provides its own `CONTRIBUTING.md`.

## Before you start

- For significant changes or new features, open an issue first so we can agree on the approach before you invest time in code.
- For security vulnerabilities, follow [SECURITY.md](SECURITY.md) — never open a public issue for a vulnerability.
- By participating in this community, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Issues

- Search existing issues before opening a new one — your question may already be answered.
- Use the provided issue forms and include reproduction steps, environment details, and screenshots or logs where relevant.
- Keep one issue focused on one problem. Feature requests should describe the problem you want solved, not only the solution you have in mind.

## Pull requests

1. Fork the repository and create a focused branch, for example `fix/crash-on-empty-input` or `feat/export-to-csv`.
2. Keep the change scoped to one thing. Avoid unrelated refactors, formatting noise, or dependency bumps.
3. Match the existing code style, naming, and project structure. Run the formatter, linter, and test suite when the project provides them.
4. Update documentation when behavior, configuration, or public APIs change.
5. Fill in the pull request template, link the related issue (`Closes #123`), and describe how you verified the change. Include before/after screenshots for UI changes.
6. Make sure CI is green and resolve review comments before requesting another review.

## Commit messages

- Write clear, imperative messages: `Fix crash on empty repositories`, `Add keyboard navigation to graph view`.
- Group related changes into coherent commits. Free to squash if you prefer a tidy history — maintainers may squash on merge.

## Local development

Each repository documents its setup, test, and build commands in its own `README.md`. If something is missing or wrong there, a pull request improving the setup docs is very welcome.

## Community

Be respectful, assume good faith, and help us keep HAITX projects a great place to build. Community violations can be reported to [haitxindustries@gmail.com](mailto:haitxindustries@gmail.com).
