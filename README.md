# devops-golden-paths

A personal knowledge base and public learning project about DevOps, platform engineering, golden paths, automation boundaries, ownership boundaries, and reusable delivery patterns.

## Who this is for

- DevOps engineers and platform engineers looking for structured thinking on golden paths
- Tech leads evaluating platform engineering approaches
- Anyone building internal developer platforms (IDPs)
- Me — this is first and foremost a tool to organize my own learning

## What is a "golden path"?

A golden path is a paved, well-documented, opinionated route that takes a service from idea to production. It is not a rigid mandate — teams can step off the path when they have a good reason. The path reduces cognitive load by encoding defaults, standards, and automation into reusable patterns.

## How the repo is organized

```
docs/
├── principles/          — Foundational concepts (DevOps, platform engineering, CALMS)
├── golden-paths/        — Concrete golden path patterns and definitions
├── decision-guides/     — Frameworks for choosing what and how to automate
├── templates/           — Reusable document templates for pipelines, services, etc.
├── reference/           — Glossary, tool landscape, metrics, common stages
└── notes/               — Unresolved questions, knowledge gaps, content ideas
```

## How to use this

- **New to the topic?** Start with `docs/principles/` to get the foundations.
- **Looking for a pattern?** Browse `docs/golden-paths/` for concrete path definitions.
- **Making a decision?** Check `docs/decision-guides/` for trade-off frameworks.
- **Writing docs?** Use the templates in `docs/templates/`.
- **Quick lookup?** See `docs/reference/glossary.md` or `docs/reference/tool-landscape.md`.

## Roadmap

- [x] Define repository structure and starter content
- [ ] Flesh out principles section with deeper explanations
- [ ] Add real CI/CD golden path examples
- [ ] Add service onboarding golden path with concrete tooling
- [ ] Expand decision guides with real-world case studies
- [ ] Populate reference with actual tool comparisons
- [ ] Add worked examples and decision trees
- [ ] Review and publish first drafts

## Related work

This repo draws inspiration from Team Topologies, the DevOps Handbook, Accelerate, and the platform engineering community. It is not a replacement for those — it is a personal synthesis.

## License

MIT — see [LICENSE](./LICENSE).

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).
