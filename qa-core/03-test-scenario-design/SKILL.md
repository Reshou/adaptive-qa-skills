---
name: test-scenario-design
description: >-
  Use when confirmed requirements need risk-based scenario-level coverage before detailed test cases are written.
version: 1.0.0
category: qa
---

# Test Scenario Design

## Purpose

Produce traceable scenario-level coverage without prescribing detailed steps or inventing expected behavior.

## When to Use

Use after requirements are sufficiently testable and before detailed case development, especially to review breadth, risk, and omissions.

## Required Inputs

- Requirement or verified source
- Feature or change scope

## Optional Inputs

- Requirement analysis, test plan, risks, known states, roles, integrations, existing regression inventory, and industry profile

## Industry Profile Usage

Use the profile to add relevant domain-risk considerations to otherwise core scenario design. Omit irrelevant prompts and label uncertain applicability.

## Workflow

1. Record supplied sources and missing information.
2. Decompose confirmed behavior into independently reviewable scenario themes.
3. Consider positive, negative, boundary, state-transition, role/permission, integration, data-integrity, recovery, regression, usability, accessibility-awareness, and compatibility categories when applicable.
4. Assign a risk-based `P0` through `P3` priority and retain source traceability.
5. Add a conditional industry-risk consideration without asserting new behavior.
6. Consolidate duplicates while preserving distinct risks.
7. Surface questions, assumptions, and coverage limitations.

## Output Contract

Use [scenario-template.md](scenario-template.md). Every row contains Scenario ID, Requirement / Source, Scenario, Type, Priority, Industry Risk Consideration, and Notes / Assumptions. Keep scenarios at coverage level, not numbered execution steps.

## Guardrails

- Do not invent requirements, expected messages, roles, interfaces, limits, supported devices, or failure behavior.
- Do not turn a possible profile risk into a confirmed scenario expectation.
- Do not disguise detailed test cases as scenarios.
- Mark unknown outcomes and their impact explicitly.

## Human Review Gate

Label the scenario set as a draft and request human review of coverage, priorities, applicability, questions, and assumptions before test-case development.

## Related References

- [Scenario template](scenario-template.md)
- [Examples](examples.md)
- [Reusable scenario template](../../templates/test-scenario.md)
- [Industry profiles](../../industries/README.md)

## Example Requests

- `Design scenario-level coverage for these requirements using the banking profile.`
- `Find scenario gaps in this change without writing detailed test steps.`
