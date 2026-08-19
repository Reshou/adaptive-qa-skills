# Core QA Skills

## Purpose

This directory contains the reusable QA methodology. Each numbered folder performs one focused workflow and produces a draft artifact with a human review gate. Industry folders add risk prompts; they never replace these workflows.

## Select a Skill

| Phase | Skill | Use for |
|---|---|---|
| 01 | [Requirement analysis](01-requirement-analysis/SKILL.md) | Testability and gap analysis |
| 02 | [Test planning](02-test-planning/SKILL.md) | Scope, approach, risks, entry, and exit criteria |
| 03 | [Scenario design](03-test-scenario-design/SKILL.md) | Scenario-level coverage |
| 04 | [Test case development](04-test-case-development/SKILL.md) | Detailed executable test instructions |
| 05 | [Test data](05-test-data/SKILL.md) | Safe synthetic data specifications |
| 06 | [Regression selection](06-regression-selection/SKILL.md) | Evidence-based regression scope |
| 07 | [Defect management](07-defect-management/SKILL.md) | Reproducible defect drafts |
| 08 | [Execution reporting](08-test-execution-reporting/SKILL.md) | Reports from supplied execution evidence |
| 09 | [Coverage and traceability](09-coverage-traceability/SKILL.md) | RTM construction and gap analysis |
| 10 | [Test closure](10-test-closure/SKILL.md) | Advisory closure reporting |
| 11 | [Automation generation](11-automation-generation/SKILL.md) | Readiness assessment and conditional code guidance |

## Combine Context

Invoke a skill in plain language and provide an industry profile plus project evidence:

```text
Use the test-case-development skill with the ecommerce profile.
Create draft test cases from the requirements below.
```

The selected skill must identify supplied and missing inputs, apply only relevant profile prompts, label assumptions, follow its output contract, and stop for human review.

## Conflict Resolution

When guidance conflicts, explicit project requirements take precedence, followed by verified project documentation. The core workflow controls artifact structure, while an industry profile only adds risk prompts. Surface any unresolved conflict to the human reviewer; do not silently choose or invent a rule.

## Shared Factuality Rules

Never invent acceptance criteria, expected behavior, UI copy, selectors, endpoints, contracts, schemas, response codes, regulations, SLAs, supported platforms, roles, currency or tax behavior, integrations, execution results, or evidence. Use `Unknown from supplied requirements.` or a clearly labeled draft assumption with its impact.
