---
name: automation-generation
description: >-
  Use when reviewed manual tests or confirmed behaviors need an automation-readiness assessment and conditional Playwright, Selenium, or API automation guidance.
version: 1.0.0
category: qa
---

# Automation Generation

## Purpose

Assess whether automation is appropriate before suggesting a framework or generating draft code from confirmed contracts.

## When to Use

Use after expected behavior is known and a team wants to evaluate or draft Playwright, Selenium, or API automation.

## Required Inputs

- Reviewed test case or confirmed behavior
- Known expected result

## Optional Inputs

- Selected framework, application stack, selectors, API contracts, environment, data setup, existing project conventions, execution layer, and maintenance constraints

## Industry Profile Usage

Use profile risks to consider valuable coverage and safe data. The profile does not select a framework or supply selectors, endpoints, contracts, credentials, or expected behavior.

## Workflow

1. Inventory supplied behavior, contracts, framework choices, and missing inputs.
2. Complete [automation-readiness-checklist.md](automation-readiness-checklist.md).
3. Compare value, repeatability, stability, control, existing lower-layer coverage, and maintenance cost.
4. Recommend `Ready`, `Conditionally Ready`, or `Not Ready` with reasons.
5. Use project-selected framework guidance; do not force one when no choice is supplied.
6. If code is requested and defensible, generate a draft using only confirmed selectors, endpoints, schemas, and assertions; mark unresolved values as required inputs rather than guessing.
7. Request technical and QA review before adoption.

## Output Contract

Produce: Input Inventory; Readiness Assessment; Recommended Layer / Framework; Coverage Mapping; Required Data and Environment; Assumptions / Unknowns; Draft Automation only when requested and supported; Maintenance Risks; and Human Review Gate.

## Guardrails

- Do not invent selectors, endpoints, methods, payloads, fields, status codes, credentials, setup, or assertions.
- Do not automate unstable or unknown behavior merely to produce code.
- Do not force Playwright, Selenium, or API automation without project context.
- Never claim generated code was run, passed, or integrated unless evidence is supplied.

## Human Review Gate

Require QA and technical review of readiness, layer choice, contracts, security, data, maintainability, and actual execution evidence before code is adopted.

## Related References

- [Automation readiness checklist](automation-readiness-checklist.md)
- [Playwright guidance](playwright-guidance.md)
- [Selenium guidance](selenium-guidance.md)
- [API automation guidance](api-automation-guidance.md)
- [Examples](examples.md)

## Example Requests

- `Assess whether these reviewed cases are ready for automation.`
- `Generate draft Playwright code using only the selectors and expected behavior supplied here.`
