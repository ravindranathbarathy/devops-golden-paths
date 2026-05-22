# Service Onboarding Golden Path

## Purpose

Document the end-to-end process of bringing a new service from idea to production using a defined golden path.

## Why it matters

Service onboarding is often manual, inconsistent, and slow. A well-defined golden path reduces time-to-production and ensures every service meets baseline standards.

## Key ideas

- The onboarding path covers: repo creation, CI/CD setup, environment provisioning, secrets, monitoring, and documentation.
- Each step has a clear owner (platform tooling, team, or automated process).
- Self-service is the goal — teams should be able to onboard without filing a ticket.
- The path includes mandatory guardrails (security scan, dependency check, cost estimate).
- Teams can skip guardrails only with explicit approval (documented exception process).
- The path produces a running service with logging, metrics, and alerts configured.
- Onboarding should be measurable: time from repo create to first production deploy.

## Questions to answer

- What is the minimum viable onboarding path?
- How do you handle services with non-standard requirements (e.g., PCI, HIPAA)?
- What is the deprecation and offboarding process?
- How do you collect feedback from teams that have onboarded?

## Next related topics

- [What is a Golden Path](./what-is-a-golden-path.md)
- [CI/CD Golden Path](./ci-cd-golden-path.md)
- [DevSecOps Baseline Golden Path](./devsecops-baseline-golden-path.md)
- [Onboarding Checklist](../templates/onboarding-checklist.md)
- [Service Template](../templates/service-template.md)

## Status

**Draft.**
