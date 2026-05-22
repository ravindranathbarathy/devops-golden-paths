# Pipeline Template

## Purpose

Use this template to document a CI/CD pipeline pattern. Fill in the sections below for each pipeline you define as part of a golden path.

## Pipeline Metadata

| Field | Value |
|-------|-------|
| Pipeline name | |
| Golden path | |
| Trigger events | |
| Language / runtime | |
| Build system | |
| Package type | |
| Deployment target | |

## Stages

| Stage | Tool | Description | Failure behavior |
|-------|------|-------------|------------------|
| 1. Lint | | | |
| 2. Build | | | |
| 3. Unit Test | | | |
| 4. SAST | | | |
| 5. SCA | | | |
| 6. Integration Test | | | |
| 7. Container Build | | | |
| 8. Container Scan | | | |
| 9. Deploy (dev) | | | |
| 10. Deploy (staging) | | | |
| 11. Deploy (prod) | | | |

## Environment Promotion

```
dev: [trigger: branch push]
  ↓ (manual approval gate)
staging: [trigger: merge to main]
  ↓ (manual approval gate)
prod: [trigger: release tag]
```

## Configuration

```
# pipeline.yaml — minimal config for this golden path
language: <language>
build-tool: <maven/gradle/npm/go>
test-command: <test-command>
deployment-strategy: <blue-green/canary/rolling>
```

## Artifacts

| Artifact | Location | Retention |
|----------|----------|-----------|
| Build artifact | | |
| Container image | | |
| SBOM | | |
| Test results | | |
| Security scan report | | |

## Pipeline Variables

| Variable | Description | Source |
|----------|-------------|--------|
| | | |
| | | |

## Known Limitations

- 

## Next related topics

- [CI/CD Golden Path](../golden-paths/ci-cd-golden-path.md)
- [Common CI/CD Stages](../reference/common-ci-cd-stages.md)
- [Service Template](./service-template.md)

## Status

**Draft.**
