# What to Automate

## Purpose

Provide heuristics for identifying which processes and tasks are worth automating.

## Why it matters

Automation is not free. It has an upfront cost and ongoing maintenance burden. Deciding what *not* to automate is as important as deciding what to automate.

## Key ideas

- Automate tasks that are: frequent, error-prone when done manually, time-consuming, and well-understood.
- Apply the "rule of three" — if you have done the same manual task three times, automate it.
- Prioritize automation that unblocks other teams (e.g., CI/CD, environment provisioning).
- Automate compliance and security checks — they are easy to forget and hard to do consistently.
- Do not automate unstable processes. Automating chaos just gives you faster chaos.
- Consider the automation lifecycle: who will maintain it, how will it be tested, how will it be deprecated?
- Automate the boring stuff first: builds, tests, deployments, secrets rotation.

## Questions to answer

- How do you calculate the ROI of automation?
- What is the maintenance cost of a typical automation?
- How do you know when a process is stable enough to automate?

## Next related topics

- [What Not to Automate (Yet)](./what-not-to-automate-yet.md)
- [Build vs Buy](./build-vs-buy.md)
- [CI/CD Golden Path](../golden-paths/ci-cd-golden-path.md)

## Status

**Draft.**
