# Contributing

## Contribution Principles

Keep core QA methodology under `qa-core/` and industry-specific risk prompts under `industries/`. Do not duplicate a complete core workflow inside an industry pack.

## Factuality and Safety

- Do not invent product rules, acceptance criteria, expected behavior, regulations, SLAs, schemas, interfaces, or evidence.
- Label assumptions and explain their testing impact.
- Do not use real personal, financial, credential, token, secret, or other sensitive data in test guidance or examples.
- Treat AI-generated artifacts as drafts requiring human review.
- Never represent planned, inferred, or fabricated activity as test execution.

## File Contracts

Preserve required `SKILL.md`, `PROFILE.md`, testing-reference, and artifact-template sections. Keep exactly one H1 in each Markdown file, logical heading levels, useful content, and GitHub-compatible fenced code blocks.

## Change Requirements

1. Keep each file focused on one responsibility.
2. Add or update examples when behavior changes.
3. Update [CHANGELOG.md](CHANGELOG.md).
4. Check every relative Markdown link.
5. Confirm that wording remains understandable to QA practitioners who are not developers.
6. Run the repository structure, empty-file, contract, factuality, duplication, and readability checks described by the project specification.

## Review Standard

A contribution is ready for human review when it preserves the architecture, adds no unsupported universal rules, keeps integrations optional, uses safe synthetic data, and leaves no unresolved drafting markers.
