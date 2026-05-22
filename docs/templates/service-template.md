# Service Template

## Purpose

Use this template to document a service onboarding pattern. Fill in the sections below for each service type or archetype that follows this golden path.

## Service Metadata

| Field | Value |
|-------|-------|
| Service name | |
| Golden path | |
| Team | |
| Language / runtime | |
| Owner | |

## Prerequisites

- [ ] Source control access
- [ ] CI/CD permissions
- [ ] Cloud environment access
- [ ] Secrets management access
- [ ] Monitoring and alerting access
- [ ] Artifact registry access

## Onboarding Steps

| Step | Owner | Automation | Estimated time |
|------|-------|------------|----------------|
| Create repository | | | |
| Configure CI/CD | | | |
| Provision environments | | | |
| Set up secrets | | | |
| Configure observability | | | |
| Set up alerts | | | |
| Configure DNS / ingress | | | |
| First deploy | | | |
| Enable monitoring dashboard | | | |

## Service Template Variables

```
# service-config.yaml
service-name: <name>
language: <language>
team: <team-name>
environment-type: <standard/compliant>
deployment-strategy: <blue-green/canary/rolling>
```

## Health Checks

- [ ] Build pipeline passes
- [ ] Tests pass
- [ ] Security scans pass
- [ ] Health endpoint responds
- [ ] Metrics are reporting
- [ ] Logs are shipping
- [ ] Alerts are configured

## Day 2 Operations

- Deployment process
- Rollback procedure
- On-call rotation
- Logging access
- Backup and recovery

## Next related topics

- [Service Onboarding Golden Path](../golden-paths/service-onboarding-golden-path.md)
- [Onboarding Checklist](./onboarding-checklist.md)
- [CI/CD Golden Path](../golden-paths/ci-cd-golden-path.md)

## Status

**Draft.**
