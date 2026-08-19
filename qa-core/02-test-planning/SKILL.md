---
name: test-planning
description: >-
  Use when a feature, release, change, or requirement set needs a risk-based test plan with scope, approach, dependencies, criteria, and review decisions.
version: 1.0.0
category: qa
---

# Test Planning

## Purpose

Create a risk-based draft test plan from confirmed scope and explicitly expose gaps that prevent reliable planning.

## When to Use

Use after initial requirement analysis and before detailed scenario or case design, or when a change requires a revised testing strategy.

## Required Inputs

- Feature, requirement set, or change scope
- Available acceptance criteria or expected outcomes

## Optional Inputs

- Requirement analysis, risks, dependencies, environments, schedule, existing tests, defect history, team constraints, and industry profile

## Industry Profile Usage

Use relevant profile heuristics to enrich risks and scenario themes. Do not place unverified domain workflows in scope or convert profile prompts into entry or exit criteria.

## Workflow

1. List supplied inputs and missing planning information.
2. Define objective and evidence-based in-scope and out-of-scope items.
3. Surface requirement gaps as questions or limitations.
4. Select testing types and scenario themes proportionate to confirmed risk.
5. Assign scenarios `P0 Critical`, `P1 High`, `P2 Medium`, or `P3 Low`; explain that project owners may adjust priorities.
6. Define safe data, environments, dependencies, risks, assumptions, entry criteria, and exit criteria from supplied facts.
7. End with explicit review decisions.

## Output Contract

Follow [test-plan-template.md](test-plan-template.md) exactly. Priorities are risk-based recommendations, not immutable project decisions.

For missing information, include named missing items, any draft-only assumption, and the impact on scope or confidence.

## Guardrails

- Do not invent scope, schedules, staffing, environments, data, supported platforms, SLAs, acceptance criteria, or release thresholds.
- Do not claim that a testing type is required solely because a profile mentions a risk.
- Mark possible dependencies and impacts as inferred when evidence is incomplete.
- Keep the plan advisory and separate from execution results.

## Human Review Gate

Label the plan as a draft. Require human approval of scope, priorities, assumptions, risks, entry criteria, and exit criteria before treating it as the agreed test plan.

## Related References

- [Test plan template](test-plan-template.md)
- [Examples](examples.md)
- [Reusable test plan](../../templates/test-plan.md)
- [Testing-type references](../../testing-types/README.md)

## Example Requests

- `Create a draft test plan for these confirmed requirements with the finance profile.`
- `Revise this test plan for the supplied change and list evidence gaps separately.`
