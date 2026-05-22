# Central Platform vs Team Ownership

## Purpose

Provide a framework for deciding which capabilities should be owned by a central platform team and which should be owned by individual delivery teams.

## Why it matters

Getting this wrong leads to either a bloated platform team that is a bottleneck, or fragmented tooling that makes cross-team work impossible.

## Key ideas

- Central platform teams own: infrastructure, shared tooling, golden paths, compliance baselines, and cost optimization.
- Delivery teams own: application code, service-specific configuration, and their chosen golden path deviations.
- The platform should provide paved roads, not blockades. Teams can go off-road if needed.
- Use Team Topologies concepts: stream-aligned teams, enabling teams, complicated-subsystem teams, platform teams.
- A good platform team measures success by team throughput and satisfaction, not by how much they build.
- Avoid the "platform trap" — building generic solutions for problems nobody has.
- Shared services (logging, monitoring, secrets) are almost always better centralized.

## Questions to answer

- How small can a platform team be and still be effective?
- How do you prevent the platform team from becoming a ticket-based bottleneck?
- What is the right handoff pattern between platform teams and delivery teams?
- How do you handle platform teams in a cost-charging model?

## Next related topics

- [What is Platform Engineering](../principles/what-is-platform-engineering.md)
- [Platform Engineering vs DevOps](../principles/platform-engineering-vs-devops.md)
- [Build vs Buy](./build-vs-buy.md)
- [When to Standardize](./when-to-standardize.md)

## Status

**Draft.**
