---
name: test-case-development
description: >-
  Use when reviewed scenarios and confirmed requirements need detailed, traceable manual test cases with observable expected results.
version: 1.0.0
category: qa
---

# Test Case Development

## Purpose

Write clear, repeatable test cases from confirmed behavior while preserving traceability, unknowns, and human ownership of expected results.

## When to Use

Use after scenario review when sufficient preconditions, actions, data, and expected outcomes are known.

## Required Inputs

- Reviewed scenario or requirement source
- Confirmed expected behavior for the case

## Optional Inputs

- Test plan, data rules, environment, roles, interfaces, existing case inventory, automation constraints, and industry profile

## Industry Profile Usage

Map applicable domain risks to `Industry Risk Covered`. Use profile heuristics to ask for missing coverage, not to manufacture expected results.

## Workflow

1. Inventory supplied requirements, scenarios, and missing details.
2. Define one focused objective per case and retain source traceability.
3. Specify confirmed preconditions and safe test data.
4. Write one action per numbered step when possible.
5. Give one observable expected outcome per meaningful step or at final validation.
6. Cover relevant positive, negative, boundary, role, state, integration, data-integrity, and recovery paths.
7. Assess automation candidacy from stability and value; do not promise automation.
8. Record assumptions and cases blocked by unknown outcomes.

## Output Contract

Use [test-case-template.md](test-case-template.md). Every case includes Test Case ID, Title, Requirement / Source, Priority, Preconditions, Test Data, Steps, Expected Result, Postconditions, Industry Risk Covered, Automation Candidate, and Notes / Assumptions.

## Guardrails

- Do not invent UI labels, exact copy, selectors, endpoints, fields, response codes, roles, data limits, or expected behavior.
- Use neutral actions such as `submit the confirmed action` when exact interface text is unavailable.
- Mark a case blocked when no defensible expected result exists.
- Do not use real credentials, secrets, personal data, or usable financial data.

## Human Review Gate

Label cases as drafts. Require a human to confirm expected results, data, priorities, traceability, and automation candidacy before approval or execution.

## Related References

- [Test case template](test-case-template.md)
- [Examples](examples.md)
- [Reusable test case template](../../templates/test-case.md)
- [Test data skill](../05-test-data/SKILL.md)

## Example Requests

- `Write detailed test cases from these reviewed scenarios with the ecommerce profile.`
- `Convert this confirmed API behavior into traceable cases without inventing endpoints or status codes.`
