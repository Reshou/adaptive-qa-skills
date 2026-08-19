---
name: requirement-analysis
description: >-
  Use when requirements, user stories, acceptance criteria, designs, or change descriptions need a testability review and explicit gap analysis before test planning.
version: 1.0.0
category: qa
---

# Requirement Analysis

## Purpose

Evaluate whether supplied requirements are testable, identify gaps and contradictions, and turn every ambiguous or missing item into a question or testing limitation. Do not create missing acceptance criteria.

## When to Use

Use before planning or test design when requirements are new, incomplete, changed, inconsistent, or distributed across multiple sources.

## Required Inputs

- Requirement, story, change description, or specification text
- Source identifier or document name when available

## Optional Inputs

- Acceptance criteria, designs, API or data contracts, business rules, linked defects, migration notes, non-functional expectations, and selected industry profile

## Industry Profile Usage

Read the chosen `industries/*/PROFILE.md` as a risk lens. Add relevant domain questions without treating profile heuristics as confirmed behavior. Use `generic` when no industry is selected.

## Workflow

1. Inventory supplied sources and state what was received.
2. Check every category in [requirement-checklist.md](requirement-checklist.md).
3. Mark each category `✅ Present`, `⚠️ Ambiguous`, `❌ Missing`, or `N/A Not Applicable`; explain any `N/A` decision.
4. Compare linked sources for terminology, scope, behavior, and design inconsistencies.
5. Convert every `⚠️` and `❌` item into an explicit stakeholder question or testing limitation.
6. Add applicable profile risk prompts as questions, never as requirements.
7. Summarize testability, assumptions, and blocked downstream work.

## Output Contract

Produce a draft with: source inventory; requirement summary; checklist table; contradictions; questions; testing limitations; industry considerations; missing information; assumptions if work must continue; impact; and human review gate.

Use this structure for missing inputs:

```markdown
### Missing Information
- [Specific missing item]

### Assumption if Work Must Continue
- [Clearly labeled draft assumption]

### Impact
- [What cannot be conclusively tested or verified]
```

## Guardrails

- Never invent acceptance criteria, roles, boundaries, workflows, messages, interfaces, regulations, or expected behavior.
- Keep supplied facts distinct from interpretations and assumptions.
- Do not call a requirement testable when material expected outcomes remain unknown.
- Do not fabricate source links, screenshots, logs, or evidence.

## Human Review Gate

Label the analysis `Draft — requires human review`. Require a product owner, analyst, or other authorized reviewer to answer open questions and approve interpretations before downstream artifacts are treated as final.

## Related References

- [Requirement checklist](requirement-checklist.md)
- [Examples](examples.md)
- [Testing-type references](../../testing-types/README.md)
- [Industry profiles](../../industries/README.md)

## Example Requests

- `Use requirement-analysis with the generic profile to assess this user story.`
- `Compare these acceptance criteria and API notes for testability without inventing missing behavior.`
