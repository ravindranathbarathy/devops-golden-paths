# Tool Landscape

## Purpose

A living overview of tools commonly used in DevOps and platform engineering, organized by category. This is not exhaustive — it reflects tools I have encountered or evaluated.

## CI/CD

| Tool | Type | Notes |
|------|------|-------|
| GitHub Actions | Managed CI/CD | Tight GitHub integration |
| GitLab CI | Managed CI/CD | Built-in with GitLab |
| Jenkins | Self-hosted | Flexible but high maintenance |
| Argo Workflows | Kubernetes-native | Good for complex workflows |
| Tekton | Kubernetes-native | CNCF project, highly customizable |

## Container Orchestration

| Tool | Type | Notes |
|------|------|-------|
| Kubernetes | Orchestration | Industry standard |
| Docker Swarm | Orchestration | Simpler, less ecosystem |
| Nomad | Orchestration | HashiCorp, simpler than K8s |

## Infrastructure as Code

| Tool | Type | Notes |
|------|------|-------|
| Terraform | Provisioning | Industry standard |
| OpenTofu | Provisioning | Terraform fork, Linux Foundation |
| Pulumi | Provisioning | General-purpose languages |
| Crossplane | Provisioning | Kubernetes-native |
| Ansible | Configuration | Agentless |
| Helm | Packaging | Kubernetes package manager |

## Secrets Management

| Tool | Type | Notes |
|------|------|-------|
| HashiCorp Vault | Secrets | Industry standard |
| AWS Secrets Manager | Managed | AWS native |
| Azure Key Vault | Managed | Azure native |
| SOPS | File encryption | Good for gitops |
| External Secrets | Kubernetes | Syncs secrets from external stores |

## Observability

| Tool | Type | Notes |
|------|------|-------|
| Prometheus | Metrics | CNCF graduated |
| Grafana | Dashboards | Visualization |
| Loki | Logs | Grafana Labs |
| OpenTelemetry | Instrumentation | CNCF incubating |
| Datadog | APM | SaaS |
| Honeycomb | Observability | SaaS, high-dimensional |

## Security

| Tool | Type | Notes |
|------|------|-------|
| SonarQube | SAST | Code quality + security |
| Snyk | SCA | Dependency scanning |
| Trivy | Container scan | Aqua, open-source |
| Falco | Runtime security | CNCF, container security |
| OPA / Kyverno | Policy engine | Kubernetes policy |

## Service Mesh

| Tool | Type | Notes |
|------|------|-------|
| Istio | Service mesh | Most feature-rich |
| Linkerd | Service mesh | Simpler, CNCF graduated |
| Consul Connect | Service mesh | HashiCorp |

## Next related topics

- [Glossary](./glossary.md)
- [Common CI/CD Stages](./common-ci-cd-stages.md)
- [Build vs Buy](../decision-guides/build-vs-buy.md)

## Status

**Draft.**
