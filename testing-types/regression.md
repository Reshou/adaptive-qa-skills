# Regression Testing

## Purpose

Detect unintended change in behavior that should remain stable.

## When It Adds Value

Use after code, data, configuration, interface, environment, or dependency changes.

## Inputs Needed

Change description, direct scope, known dependencies, shared components, configuration, integration surfaces, existing inventory, and supplied historical defects.

## Coverage Heuristics

- Cover direct impact, verified dependency impact, shared components, configuration, integration surfaces, migration, and backward compatibility.
- Include historical defect paths only when supplied.
- Rank selection by evidence-supported risk and feedback value.

## Common Risks

Hidden consumer, incomplete inventory, configuration drift, shared-state break, interface version mismatch, or over-broad low-value execution.

## Evidence to Capture

Change source, dependency evidence, selected/excluded tests, rationale, run result, and residual uncertainty.

## Common Mistakes

Claiming inferred dependencies as facts, running everything without risk analysis, or excluding tests without rationale.

## Industry Profile Interaction

Use the profile to ask whether a domain-critical path is affected; do not assume impact without change evidence.
