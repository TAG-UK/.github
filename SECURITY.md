# Security Policy

## Supported versions

The unit supports the current release of each project. An older release
gets critical fixes only.

| Project | Support |
| --- | --- |
| 12ABG-Tools | Current release |
| 12ABG-Mods | Current release |
| 12ABG-Maps | Current release |
| 12ABG-Scripts | Current release |
| 12ABG-Template | Current release |

## Report a vulnerability

Do not open a public issue for a security defect.

### Where to report

1. **GitHub security advisory** (preferred): select "Report a vulnerability" on the Security tab of the affected repository.
2. **Direct contact**: message TAG UK Leadership on Discord or GitHub.

### What to include

- A summary of the defect.
- The steps that reproduce the defect.
- The effect on users or data.
- A suggested fix, where you have one.

### Response timeline

- **Acknowledgement**: within 48 hours.
- **Triage**: within 7 days.
- **Fix or mitigation**: within 30 days for most defects, and sooner for a severe defect.

### Disclosure policy

We follow coordinated disclosure. We work with you to understand and
correct the issue before public disclosure. We ask for 90 days from the
report date to release a fix.

## Security measures

The organisation uses these controls:

- A GPG signature on every commit to `main`.
- CI checks that must pass before a merge.
- A maintainer review of each change before it lands.
- Automated scanning with CodeQL and TruffleHog.
- Dependabot updates for dependencies.

## Scope

This policy covers all repositories in the [TAG UK](https://github.com/TAG-UK)
organisation. For a defect in the Arma 3 server environment, contact
leadership directly.
