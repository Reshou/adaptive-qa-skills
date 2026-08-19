---
name: test-execution-reporting
description: >-
  Use when user-supplied, CI-produced, or test-runner-produced results need an evidence-based execution report and calculated metrics.
version: 1.0.0
category: qa
---

# Test Execution Reporting

## Purpose

Summarize supplied execution evidence without claiming that planned, estimated, or absent results were executed.

## When to Use

Use only when actual user-supplied results, CI output, or test-runner output is available, or to report explicitly that execution evidence is missing.

## Required Inputs

- Test inventory or result set
- Authoritative status evidence for any test reported as executed

## Optional Inputs

- Run identifier, timestamps, environment, build, executor, defects, logs, scope, prior run, and industry profile

## Industry Profile Usage

Use the profile only to contextualize evidence-supported impact or risk. It cannot change statuses or create results.

## Workflow

1. Identify each supplied evidence source and reporting scope.
2. Normalize only supported statuses to `PASS`, `FAIL`, `BLOCKED`, `NOT RUN`, or `SKIPPED`.
3. Reject estimates as execution facts. Use `NOT RUN` only when evidence establishes that status; otherwise list unsupported values as data-quality exceptions outside the status and metric tables.
4. Calculate totals using [execution-report-template.md](execution-report-template.md).
5. Link supplied failures, blockers, and defects without fabricating associations.
6. State environment, evidence, data-quality limitations, trends, and residual unknowns.
7. End with review decisions; never issue release authorization.

## Output Contract

Use [execution-report-template.md](execution-report-template.md). `Executed = PASS + FAIL + BLOCKED`. `Execution completion percentage = Executed / Total × 100`. `Pass rate = PASS / Executed × 100`. If a denominator is zero, report `N/A`. `NOT RUN` and `SKIPPED` remain visible but are not executed.

## Guardrails

- Never pretend that tests were executed.
- Never estimate pass/fail outcomes, logs, evidence, defects, timestamps, or environments.
- Distinguish planned scope from evidence-backed status.
- Treat conclusions and risk statements as advisory drafts.

## Human Review Gate

Require a human to verify evidence sources, status mapping, calculations, exclusions, defects, and conclusions before distribution or release use.

## Related References

- [Execution report template](execution-report-template.md)
- [Examples](examples.md)
- [Reusable execution report](../../templates/test-execution-report.md)
- [Defect management](../07-defect-management/SKILL.md)

## Example Requests

- `Summarize this CI output without inferring results for omitted tests.`
- `Calculate completion and pass rate from these supplied statuses.`
