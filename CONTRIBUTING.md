# Contributing

Thanks for considering contributing to this knowledge base. This is a personal project, but community input is welcome.

## How to propose changes

1. Open an issue describing what you want to add or change.
2. Fork the repo and create a branch.
3. Submit a pull request referencing the issue.

For small fixes (typos, broken links), feel free to open a PR directly.

## Markdown style expectations

- Use ATX headings (`##`, `###`, not `__` or underlined).
- One H1 per file. Use H2 for major sections, H3 for subsections.
- Use fenced code blocks with language tags when showing code or config.
- Use `-` for unordered lists, `1.` for ordered lists.
- Use `- [ ]` and `- [x]` for task lists (checklists).
- Wrap lines at ~100 characters for readability.
- Use **bold** for emphasis, `backticks` for inline code, and [links](./) for cross-references.

## How to add new docs

1. Choose the correct section folder for the content.
2. Follow the naming convention: lowercase-hyphenated.md.
3. Copy an existing file's structure (H1 → Purpose → Why it matters → Key ideas → Questions to answer → Next related topics → Status).
4. Add the file link to the section's `README.md` and to `docs/README.md`.

## Naming conventions

- All lowercase.
- Hyphenated (not underscores).
- Descriptive but concise: `what-is-devops.md`, not `devops-definition-and-concepts.md`.
- Prefix decision guides with `when-`, `what-`, `how-`, or `why-` when appropriate.

## Linking

- Use **relative links** between docs files whenever possible.
- Root-relative links like `/docs/principles/` are acceptable.
- Never link to external sites as the primary reference without also providing context in the doc.
- Check links before committing — broken links will be rejected.

## Keeping it honest

- Mark incomplete sections explicitly with `**Status:** Draft`.
- If you are unsure about something, add it to [open-questions.md](./docs/notes/open-questions.md).
- Do not pad content. Short and honest is better than long and speculative.

## Code of conduct

Be respectful. This is a learning space. Assume good faith.
