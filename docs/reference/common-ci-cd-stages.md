# Common CI/CD Stages

## Purpose

Document the typical stages in a CI/CD pipeline and what each stage should accomplish.

## Why it matters

A shared understanding of pipeline stages helps teams design, debug, and improve their delivery pipelines. It also makes the golden path CI/CD template easier to adopt.

## Stages

### 1. Lint

Check code style and basic correctness. Fast feedback — runs in seconds.

- Tools: ESLint, Prettier, RuboCop, golangci-lint
- Failure: Block build

### 2. Build

Compile or package the application. Verify that the code compiles.

- Tools: Language-specific (Maven, Gradle, npm, go build)
- Failure: Block build

### 3. Unit Test

Run fast, isolated tests. No external dependencies.

- Tools: Language-specific (Jest, pytest, JUnit, Go test)
- Failure: Block build

### 4. SAST (Static Analysis)

Scan source code for security vulnerabilities and anti-patterns.

- Tools: SonarQube, Semgrep, CodeQL
- Failure: Block on critical/high, warn on medium/low

### 5. SCA (Dependency Scan)

Scan dependencies for known vulnerabilities.

- Tools: Snyk, Dependabot, OWASP Dependency-Check, Trivy (fs mode)
- Failure: Block on critical/high

### 6. Integration Test

Run tests that require external services (databases, APIs). Slower than unit tests.

- Tools: Testcontainers, Docker Compose, ephemeral environments
- Failure: Block build

### 7. Container Build

Build the container image for deployment.

- Tools: Docker, Podman, Kaniko, Buildpacks
- Artifact: Container image pushed to registry

### 8. Container Scan

Scan the container image for OS-level vulnerabilities and misconfigurations.

- Tools: Trivy, Grype, Harbor scanner
- Failure: Block on critical/high

### 9. Deploy (Dev)

Deploy to the development environment. Automatically triggered.

- Strategy: Direct deploy or blue/green
- Approval: None (automatic)

### 10. Deploy (Staging)

Deploy to staging for pre-production validation.

- Strategy: Blue/green or canary
- Approval: Manual or automated smoke tests

### 11. Deploy (Production)

Deploy to production.

- Strategy: Canary or blue/green with gradual rollout
- Approval: Manual + automated gates (metrics, error budget)
- Rollback: Automated on failure detection

## Pipeline Optimization Tips

- Fail fast — run cheap checks before expensive ones.
- Use pipeline caching to speed up repeated stages.
- Parallelize independent stages (lint + unit tests + SAST).
- Keep pipeline configuration in code, not in UI.
- Monitor pipeline duration and flakiness as team KPIs.

## Next related topics

- [CI/CD Golden Path](../golden-paths/ci-cd-golden-path.md)
- [Pipeline Template](../templates/pipeline-template.md)
- [Metrics That Matter](./metrics-that-matter.md)

## Status

**Draft.**
