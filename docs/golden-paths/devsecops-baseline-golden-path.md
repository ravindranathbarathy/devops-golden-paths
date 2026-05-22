# DevSecOps Baseline Golden Path

## Purpose

Define a baseline set of security controls that every service should have, delivered as part of the golden path rather than as an afterthought.

## Why it matters

Security is often treated as a separate phase or a separate team's responsibility. Embedding security into the golden path makes it invisible to developers while ensuring baseline coverage.

## Key ideas

- Security controls in the golden path are non-optional by default but have documented override processes.
- The baseline includes: SAST (static analysis), SCA (dependency scanning), container scanning, secret detection, and license compliance.
- Secrets management (never in code, always in a vault) is enforced by the path.
- Access controls follow least-privilege by default.
- Vulnerability findings are categorized: block the build (critical/high), warn (medium/low).
- The path integrates with the organization's vulnerability management and alerting systems.
- Compliance evidence (audit logs, signed artifacts, attestations) is generated automatically.

## Questions to answer

- How strict should the default security gates be?
- How do you handle third-party dependencies with known vulnerabilities?
- What is the escalation path for security exceptions?
- How do you keep security tooling up to date without breaking builds?

## Next related topics

- [CI/CD Golden Path](./ci-cd-golden-path.md)
- [Service Onboarding Golden Path](./service-onboarding-golden-path.md)
- [What to Automate](../decision-guides/what-to-automate.md)
- [Common CI/CD Stages](../reference/common-ci-cd-stages.md)

## Status

**Draft.**
