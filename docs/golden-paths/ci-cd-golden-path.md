# CI/CD Golden Path

## Purpose

Define a standardized CI/CD pipeline golden path that teams can adopt with minimal configuration.

## Why it matters

CI/CD is the most common golden path starting point. Every service needs it, and most teams would rather not design it from scratch.

## Key ideas

- The CI/CD golden path provides a default pipeline that covers build, test, security scan, and deploy.
- Teams configure the path via a minimal config file (e.g., `pipeline.yaml`), not by editing pipeline code.
- The path should support multiple deployment strategies (blue/green, canary, rolling).
- Security scanning (SAST, SCA, container scan) is non-optional in the default path.
- The path must integrate with the organization's artifact registry and deployment infrastructure.
- Environment promotion follows a defined progression: dev → staging → production (with gates).
- Rollback must be a first-class operation, not an afterthought.

## Questions to answer

- How do you handle monorepos vs. multi-repo setups?
- What is the right level of abstraction — templates, shared libraries, or generated pipelines?
- How do you version and test the pipeline itself?
- How do teams customize the pipeline without forking it?

## Next related topics

- [What is a Golden Path](./what-is-a-golden-path.md)
- [Service Onboarding Golden Path](./service-onboarding-golden-path.md)
- [DevSecOps Baseline Golden Path](./devsecops-baseline-golden-path.md)
- [Common CI/CD Stages](../reference/common-ci-cd-stages.md)
- [Pipeline Template](../templates/pipeline-template.md)

## Status

**Draft.**
