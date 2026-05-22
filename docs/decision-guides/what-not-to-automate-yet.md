# What Not to Automate (Yet)

## Purpose

Identify scenarios where automation is premature, counterproductive, or actively harmful.

## Why it matters

Every automation effort has a cost. Automating too early or in the wrong areas wastes time and creates maintenance burden. Sometimes the best approach is manual process with good documentation.

## Key ideas

- Do not automate processes that are still changing frequently — you will be constantly rewriting.
- Do not automate processes you do not understand well enough to debug.
- Do not automate decisions that require human judgment (e.g., architectural trade-offs).
- Do not automate processes that happen rarely and have low cost of manual execution.
- Do not automate to compensate for a broken process — fix the process first.
- "Automation sprawl" — too many small automations with different tools — creates its own cognitive load.
- Sometimes a well-written runbook is better than a brittle automation script.

## Questions to answer

- How do you distinguish between "not yet" and "never"?
- What is the threshold for automation worthiness?
- How do you deprecate a bad automation without breaking workflows?

## Next related topics

- [What to Automate](./what-to-automate.md)
- [Build vs Buy](./build-vs-buy.md)
- [When to Standardize](./when-to-standardize.md)

## Status

**Draft.**
