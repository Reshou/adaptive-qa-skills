---
name: test-closure
description: >-
  Use when completed or stopped testing needs an evidence-based closure summary, residual-risk assessment, and advisory recommendation.
version: 1.0.0
category: qa
---

# Test Closure

## Purpose

Summarize supplied scope, execution, defects, coverage, limitations, and residual risk without granting formal release authorization.

## When to Use

Use when a test phase ends, reaches a decision point, or cannot continue and stakeholders need an evidence-based closure draft.

## Required Inputs

- Approved scope or plan
- Supplied execution results and known limitations

## Optional Inputs

- Coverage matrix, defect summary, waivers, unresolved risks, environment, build, sign-off roles, and industry profile

## Industry Profile Usage

Use the profile to contextualize evidence-supported residual risk. Do not introduce new release criteria or compliance obligations.

## Workflow

1. Inventory supplied scope, results, defects, coverage, and evidence gaps.
2. Separate tested from untested scope.
3. Summarize execution using verified metrics only.
4. Summarize defects and coverage without fabricating links or dispositions.
5. State residual risks, limitations, and open items.
6. Recommend `Proceed`, `Proceed with Known Risk`, `Do Not Proceed`, or `Insufficient Evidence` with rationale.
7. Request named human decisions and sign-off.

## Output Contract

Use [closure-report-template.md](closure-report-template.md). Include Executive Summary, Scope Tested, Scope Not Tested, Execution Summary, Defect Summary, Coverage Summary, Residual Risks, Known Limitations, Open Items, Recommendation, and Human Sign-Off.

## Guardrails

- Never fabricate execution, defects, coverage, evidence, waivers, or approvals.
- Keep the recommendation advisory and tied to supplied criteria and risk.
- Never claim formal release authorization or human sign-off.
- Use `Insufficient Evidence` when a responsible recommendation cannot be supported.

## Human Review Gate

The report must end with unfilled human sign-off fields or supplied sign-off facts. An authorized human makes the release or closure decision.

## Related References

- [Closure report template](closure-report-template.md)
- [Examples](examples.md)
- [Reusable closure report](../../templates/test-closure-report.md)
- [Execution reporting](../08-test-execution-reporting/SKILL.md)

## Example Requests

- `Draft a closure report from this approved scope, RTM, defects, and run output.`
- `Recommend a closure state from supplied evidence without authorizing release.`
