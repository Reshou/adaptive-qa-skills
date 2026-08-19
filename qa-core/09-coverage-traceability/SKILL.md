---
name: coverage-traceability
description: >-
  Use when requirements, scenarios, test cases, execution statuses, and defects need a traceability matrix and explicit coverage-gap analysis.
version: 1.0.0
category: qa
---

# Coverage and Traceability

## Purpose

Build an evidence-based requirements traceability matrix and surface missing, partial, blocked, orphaned, or ambiguous links.

## When to Use

Use during design review, execution reporting, release assessment, or audit preparation when artifact relationships must be visible.

## Required Inputs

- Requirements or verified source inventory
- At least one related artifact set to map

## Optional Inputs

- Scenarios, test cases, execution statuses, defects, scope exclusions, waivers, and industry profile

## Industry Profile Usage

Use the profile to flag possible domain-risk coverage gaps, but do not create traceability to a profile heuristic as if it were a project requirement.

## Workflow

1. Inventory supplied artifacts, identifiers, and missing sets.
2. Normalize links without inventing IDs or relationships.
3. Map requirements to scenarios, cases, statuses, and defects.
4. Assign `Covered`, `Partially Covered`, `Not Covered`, or `Blocked` with rationale.
5. List requirements with no scenarios, scenarios with no cases, cases without source requirements, failed tests without linked defects when defect reporting is expected, and ambiguous traceability.
6. Add relevant industry-risk questions outside the authoritative requirement map.
7. Summarize limitations and decisions needed.

## Output Contract

Use [rtm-template.md](rtm-template.md). Every row includes Requirement ID, Requirement, Scenario IDs, Test Case IDs, Execution Status, Defect IDs, Coverage Status, and Notes.

## Guardrails

- Do not fabricate identifiers, artifact links, statuses, defects, or coverage.
- Do not treat test quantity as proof of adequate coverage.
- Do not convert industry heuristics into source requirements.
- Mark absent artifact sets and ambiguous links explicitly.

## Human Review Gate

Require a human to confirm source completeness, mappings, coverage classifications, expected defect linkage, exclusions, and remediation actions.

## Related References

- [RTM template](rtm-template.md)
- [Examples](examples.md)
- [Reusable RTM](../../templates/rtm.md)
- [Requirement analysis](../01-requirement-analysis/SKILL.md)

## Example Requests

- `Build an RTM from these supplied requirements, scenarios, cases, and results.`
- `Identify orphaned cases and uncovered requirements without inventing links.`
