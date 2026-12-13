# TAG UK Development Standards

Technical standards for all TAG UK repositories. This document covers code,
licences, assets and releases. The contribution process is in
[CONTRIBUTING.md](CONTRIBUTING.md) and the security policy is in
[SECURITY.md](SECURITY.md).

## Code standards

- Write clear code that explains itself.
- Comment why, not what.
- No dead code, commented-out code or debug output.
- No secrets, credentials or API keys in code.
- British English in all documentation and comments (defence, colour, behaviour).

### Commits

The maintainer signs every commit with a GPG key. The format is in
[CONTRIBUTING.md](CONTRIBUTING.md):

- Subject: imperative mood, under 72 characters, no full stop.
- Body: what changed and why, not how. Wrap at 72 characters.
- Link the issue where one exists.

### Languages

| Language | Standards |
| --- | --- |
| Rust | cargo fmt, cargo clippy with no warning, cargo test, Cargo.lock in the repository |
| SQF and Arma config | HEMTT build, config style check, SQF validator |
| Python | Type hints, docstrings, ruff formatting, pyproject.toml |
| Web work | WCAG 2.1 AA, semantic HTML, alt text on each image |

## Licensing

TAG UK uses three licence types. Each repository holds a `LICENSE` file in
its root.

### Arma 3 mods and assets

Use the **Arma Public License (APL)** for all Arma 3 mods, maps, templates
and scripts.

- The licence requires attribution.
- Noncommercial use only.
- Applies to 12ABG-Mods, 12ABG-Maps, 12ABG-Scripts and 12ABG-Template.

Reference: https://www.bohemia.net/community/licenses/arma-public-license

### Software and tooling

Use **MIT** for software that is not Arma content: bots, libraries, DevOps
tooling and web services.

- Permissive. It allows reuse by other communities.
- It needs attribution, which the licence text includes.
- Applies to 12ABG-Tools and this `.github` repository.

### Forks

A fork keeps the **original licence**. Do not re-licence a fork.

### New repositories

Choose the licence before you create the repository:

| Content | Licence |
| --- | --- |
| Arma 3 mod, map or asset | APL |
| Software, library or tool | MIT |
| Fork of an existing project | Original licence |

## Asset ownership

### Unit assets

The TAG UK development team owns all code, mods, maps, templates and
scripts that its members create. The repository `LICENSE` file states the
licence terms.

### Third-party assets

Do not commit third-party assets (RHS, CUP, 3CB, BAF) to a TAG repository.
Reference them as dependencies:

- In the README, list each required mod with a link.
- In code, use CfgPatches `requiredAddons` for Arma dependencies.
- Never include third-party PBOs, textures or models.

### Provenance

Document the origin when you add an asset:

- Who created it.
- When they created it.
- Which third-party assets it needs.
- Which licence applies.

## Publishing and releases

### Versioning

Use [Semantic Versioning](https://semver.org/) for all software:

- **MAJOR** (X.0.0): a change that breaks an API or a file format.
- **MINOR** (0.X.0): a new feature that keeps compatibility.
- **PATCH** (0.0.X): a bug fix with no API change.

An Arma mod may use the Arma 3 version scheme where that fits the game
version.

### Release process

1. Make sure that all CI checks pass.
2. Create a GitHub release with:
   - A tag that matches the version number.
   - Release notes that summarise the changes.
   - The built artefacts, where the project has them.
3. Sign the release where the build pipeline supports a signature.

### Changelogs

Keep a `CHANGELOG.md` in each repository that makes releases. Use this
format:

```
## [version] - YYYY-MM-DD

### Added
- New features.

### Changed
- Changes to existing behaviour.

### Fixed
- Bug fixes.

### Removed
- Removed features.
```

## CI expectations

Every repository runs these checks:

- CodeQL analysis, or a similar static analysis, on each push and pull request.
- TruffleHog secret scanning on each push and pull request.
- A GPG signature on every commit to `main`.
- CI checks that pass before a merge.
- A maintainer review of each change before it lands.

Checks by repository:

| Repository | Checks |
| --- | --- |
| 12ABG-Tools | cargo fmt, cargo clippy, cargo test, markdownlint, ShellCheck |
| 12ABG-Mods | HEMTT build, config audit, SQF validation, markdownlint |
| 12ABG-Maps | HEMTT build, config audit, SQF validation, markdownlint |
| 12ABG-Scripts | HEMTT build, config audit, SQF validation, markdownlint |
| 12ABG-Template | Python validation, HEMTT build, markdownlint |

## Documentation

Every repository holds:

- **README.md**: what the project does, how to use it and how to contribute.
- **LICENSE**: the licence file.

Recommended:

- **CHANGELOG.md**: release history.
- **AGENTS.md**: instructions for AI agents that work in the repository.
- **CONTRIBUTING.md**: a local extension of the organisation guide.
- **.github/ISSUE_TEMPLATE/**: issue templates for the project.

## Enforcement

The maintainer enforces these standards with:

- CI pipelines for lint, test and security scan.
- CODEOWNERS, which names the maintainer as owner of each path.
- A review of each pull request.

The maintainer does not merge a pull request that breaks these standards.
Repeated breaches can remove commit access.
