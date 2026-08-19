---
name: defect-management
description: >-
  Use when supplied observations and evidence need a reproducible defect draft with impact-based severity and separately managed priority.
version: 1.0.0
category: qa
---

# Defect Management

## Purpose

Turn verified observations into a factual, reproducible bug report without fabricating evidence or conflating impact with scheduling urgency.

## When to Use

Use after an observed result differs from a confirmed expected result and enough context exists to draft a defect.

## Required Inputs

- Steps or conditions that produced the observation
- Confirmed expected result
- Actual observed result

## Optional Inputs

- Environment, build, reproducibility, screenshots, logs, traces, test case, requirement, impact, workaround, and industry profile

## Industry Profile Usage

Use the profile to describe a conditional domain risk supported by the observed behavior. Do not elevate severity solely because the product belongs to an industry.

## Workflow

1. Inventory supplied observations and evidence; identify missing reproduction context.
2. Verify that expected behavior has an authoritative source.
3. Write a concise symptom-focused title and minimal reproduction steps.
4. Separate expected and actual results.
5. Describe user or business impact supported by evidence.
6. Recommend severity from impact and priority from urgency using [severity-priority-guide.md](severity-priority-guide.md); label both recommendations.
7. Link supplied requirements, cases, evidence, and workarounds.
8. Mark unverifiable details and stop short of submission.

## Output Contract

Use [bug-report-template.md](bug-report-template.md). Include Bug ID, Title, Environment, Build / Version, Preconditions, Steps to Reproduce, Expected Result, Actual Result, Reproducibility, Severity, Priority, Evidence, Business / User Impact, Industry Risk, Workaround, Related Requirement / Test Case, and Notes.

## Guardrails

- Do not fabricate screenshots, logs, API responses, database records, timestamps, builds, frequency, or reproduction attempts.
- Do not infer expected behavior from preference or profile heuristics.
- Keep severity and priority separate; label recommendations as recommendations.
- Do not claim a defect was submitted to an external system.

## Human Review Gate

Require a human to verify evidence, expected behavior, reproduction, severity, priority, privacy, and destination before approving or submitting the defect.

## Related References

- [Bug report template](bug-report-template.md)
- [Severity and priority guide](severity-priority-guide.md)
- [Examples](examples.md)
- [Reusable bug report](../../templates/bug-report.md)

## Example Requests

- `Draft a bug report from this supplied test result and log excerpt.`
- `Recommend severity and priority separately, showing the evidence for each.`
