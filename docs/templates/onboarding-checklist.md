# Onboarding Checklist

## Purpose

A task checklist for onboarding a new service onto the platform. Use this to track progress and ensure nothing is missed.

## How to use

Copy this checklist into the service's onboarding ticket or issue. Check off items as they are completed.

---

### Source Control

- [ ] Repository created in the correct organization
- [ ] Repository configured with branch protection rules
- [ ] CODEOWNERS file added
- [ ] Default branch set to `main`
- [ ] Webhooks configured for CI/CD
- [ ] `README.md` and `CONTRIBUTING.md` added

### CI/CD Pipeline

- [ ] Pipeline configuration added to repo
- [ ] Build stage passing
- [ ] Test stage passing
- [ ] Security scanning stage configured (SAST, SCA)
- [ ] Container image build configured
- [ ] Deployment configured for dev environment
- [ ] Deployment configured for staging environment
- [ ] Deployment configured for production environment
- [ ] Manual approval gates configured for production
- [ ] Pipeline triggers configured (push, PR, tag)

### Environments

- [ ] Development environment provisioned
- [ ] Staging environment provisioned
- [ ] Production environment provisioned
- [ ] Network policies configured
- [ ] TLS certificates provisioned
- [ ] DNS records created
- [ ] Load balancers configured (if applicable)

### Secrets and Access

- [ ] Secrets stored in vault (no plaintext secrets in repo)
- [ ] Service account created with least-privilege permissions
- [ ] Database credentials provisioned and rotated
- [ ] API keys provisioned for dependent services
- [ ] SSH keys or tokens configured for git operations

### Observability

- [ ] Metrics instrumentation added (request rate, errors, latency)
- [ ] Logging configured (structured logs, shipping to central system)
- [ ] Tracing configured (distributed tracing instrumentation)
- [ ] Monitoring dashboard created
- [ ] Alerts configured for key metrics (paging, non-paging)
- [ ] Health check endpoint implemented
- [ ] SLI/SLO definitions documented

### Security and Compliance

- [ ] SAST scan passing without critical/high findings
- [ ] SCA scan passing without critical/high findings
- [ ] Container scan passing without critical/high findings
- [ ] Secret scan configured (pre-commit or pipeline)
- [ ] SBOM generation configured
- [ ] Compliance labels/tags applied to resources

### Documentation

- [ ] Architecture diagram added to repo
- [ ] Runbook added (common incidents and remediation)
- [ ] On-call rotation configured
- [ ] Dependencies documented
- [ ] API documentation published

### Go-Live

- [ ] Load test completed
- [ ] Security review completed
- [ ] Architecture review completed
- [ ] Rollback procedure tested
- [ ] Stakeholders notified
- [ ] Service registered in service catalog
- [ ] Post-launch monitoring review scheduled

## Next related topics

- [Service Template](./service-template.md)
- [Service Onboarding Golden Path](../golden-paths/service-onboarding-golden-path.md)
- [Architecture Review Template](./architecture-review-template.md)

## Status

**Draft.**
