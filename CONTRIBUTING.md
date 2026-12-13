# Contributing to TAG UK

This guide covers the process and the standards for all repositories in
the TAG UK organisation. The unit has one maintainer, who reviews every
change.

## Prerequisites

1. A GitHub account with two-factor authentication.
2. A GPG key that you add to your GitHub account, for commit signatures.
3. A read of the repository `AGENTS.md`, where the repository has one.

## Get started

1. Fork the repository, or make a branch from `main`.
2. Make your change in small commits, each with one purpose.
3. Sign every commit with your GPG key.
4. Open a pull request against `main`.
5. Wait for the maintainer to review the change.

## Commit standards

- **Subject**: imperative mood, under 72 characters, no full stop.
- **Body**: state what changed and why. Wrap at 72 characters.
- **Signature**: every commit carries a GPG signature from your key.
- **Link**: give the issue number where one exists, for example `fixes #123`.

Good and bad subjects:

```
add input validation for user reports
Fixed the bug
Update README.md
```

### Commit format

```
<short summary under 72 characters>

<optional body, wrapped at 72 characters>

<optional footer: fixes #issue, per standard ref>
```

## Pull requests

1. Fill in the pull request template.
2. Make sure that all CI checks pass.
3. The maintainer reviews the change. Answer each comment with a new commit.
4. Do not force-push while the review is open.
5. The maintainer squash-merges the change after approval.

### Requirements

- One logical change per pull request.
- Include tests for new behaviour.
- Update documentation that your change affects.
- Resolve all conflicts with `main` before you ask for a review.

## Code standards

- Write clear code that explains itself.
- Comment why, not what.
- No dead code, commented-out code or debug output.
- No secrets, credentials or API keys in code.

### By repository

| Repository | Language | Checks |
| --- | --- | --- |
| 12ABG-Tools | Rust | cargo fmt, cargo clippy, cargo test |
| 12ABG-Mods | SQF and config | HEMTT build, config audit, SQF validation |
| 12ABG-Maps | SQF and config | HEMTT build, config audit, SQF validation |
| 12ABG-Scripts | SQF and config | HEMTT build, config audit, SQF validation |
| 12ABG-Template | Python and config | Python validation, HEMTT build |

### Documentation

- Use British English spelling (defence, colour, behaviour).
- Write in plain language. Use a simple term where one works.
- Keep a README to three points: what the project does, how to use it and how to contribute.

## Issues

- Use the issue templates.
- Give the steps that reproduce the defect, the expected result and the actual result.
- Add a label: bug, enhancement, documentation or another suitable label.

## Community code

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).
By taking part, you agree to its terms.

## Questions

Open a discussion in the repository, or ask in the TAG UK Discord
development channel.
