# Metrics That Matter

## Purpose

Define the metrics that matter most for DevOps and platform engineering teams.

## Why it matters

Without metrics, you cannot improve. But measuring the wrong things drives the wrong behaviors. This doc captures the metrics worth tracking.

## DORA Metrics

These four metrics come from the State of DevOps Report and are the most validated measures of DevOps performance.

| Metric | Definition | Elite | High | Medium | Low |
|--------|------------|-------|------|--------|-----|
| Deployment Frequency | How often code is deployed to production | Multiple times/day | Once/day | Once/week | Once/month |
| Lead Time for Changes | Time from commit to production | < 1 hour | < 1 day | 1 week | 1 month |
| MTTR | Time to recover from failure | < 1 hour | < 1 day | 1 day | 1 week |
| Change Failure Rate | % of changes causing failure | < 5% | < 10% | < 15% | > 30% |

## Additional Delivery Metrics

- **Pipeline duration** — Time from trigger to completion
- **Pipeline flakiness** — % of non-deterministic failures
- **Build queue time** — Time a build waits for a runner
- **Deployment rollback rate** — % of deployments rolled back
- **Time to onboard** — Time from repo creation to first production deploy

## Platform Team Metrics

- **Platform adoption** — % of eligible teams using the platform
- **Platform satisfaction** — NPS or equivalent survey score
- **Time to request** — Time to provision a resource or grant access
- **Platform uptime** — Availability of platform services (CI, artifacts, secrets)
- **Ticket volume** — Number of manual requests (lower is better)

## Health Metrics (SLIs)

- **Latency** — Request response time (p50, p95, p99)
- **Error rate** — % of requests returning errors
- **Throughput** — Requests per second
- **Saturation** — Resource utilization (CPU, memory, disk, connections)

## Anti-Patterns

- Measuring deployment frequency without tracking change failure rate
- Measuring uptime without measuring MTTR
- Comparing metrics across teams without adjusting for context
- Using metrics to punish rather than to improve
- Tracking proxy metrics (lines of code, tickets closed) instead of outcomes

## Next related topics

- [Glossary](./glossary.md)
- [Common CI/CD Stages](./common-ci-cd-stages.md)
- [CALMS](../principles/calms.md)

## Status

**Draft.**
