---
name: regression-selection
description: >-
  Use when a change needs an evidence-based, risk-ranked regression scope and execution order without claiming unsupported dependency impact.
version: 1.0.0
category: qa
---

# Regression Selection

## Purpose

Select the smallest defensible regression set that covers direct and plausible indirect risk from a supplied change.

## When to Use

Use after a code, configuration, interface, data, or behavior change is described and before regression execution is scheduled.

## Required Inputs

- Change description
- Affected feature or component

## Optional Inputs

- Known dependencies, existing test inventory, architecture notes, changed files, historical defects, configuration, usage criticality, and industry profile

## Industry Profile Usage

Use profile risks to ask whether domain-sensitive paths are affected. Do not add them as confirmed dependencies without project evidence.

## Workflow

1. Inventory supplied change evidence and unknowns.
2. Identify directly changed behavior.
3. Map verified dependencies and shared surfaces.
4. Label evidence-supported indirect areas separately from inferred `possible impact`.
5. Select tests and rank risk `Critical`, `High`, `Medium`, or `Low`.
6. Document exclusions with evidence-based rationale.
7. Order execution by failure cost, dependency sequence, and feedback speed when known.
8. Surface inventory or dependency gaps that limit selection confidence.

## Output Contract

Use [regression-checklist.md](regression-checklist.md) and produce: Change Summary; Directly Affected Areas; Likely Indirect Impact; Selected Regression Tests; Excluded Tests and Rationale; Industry-Specific Risks; Recommended Execution Order; and Assumptions / Unknowns.

## Guardrails

- Do not claim dependency impact without evidence; use `possible impact` for inference.
- Do not imply that an omitted test is safe when the inventory or architecture is incomplete.
- Do not fabricate test IDs, defect history, component relationships, or execution results.
- Treat risk rank and execution order as reviewable recommendations.

## Human Review Gate

Require a human to approve the selected scope, exclusions, inferred impacts, priorities, and residual risk before execution.

## Related References

- [Regression checklist](regression-checklist.md)
- [Examples](examples.md)
- [Regression testing reference](../../testing-types/regression.md)
- [Industry profiles](../../industries/README.md)

## Example Requests

- `Select regression tests for this finance change using the supplied inventory.`
- `Rank likely regression impact from these changed components and label every inference.`
