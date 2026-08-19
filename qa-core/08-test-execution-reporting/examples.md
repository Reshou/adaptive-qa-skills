> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Test Execution Reporting Examples

## Metric Calculation

Supplied results contain 10 tests: 5 PASS, 2 FAIL, 1 BLOCKED, 1 NOT RUN, and 1 SKIPPED.

- Executed: `5 + 2 + 1 = 8`
- Execution completion: `8 / 10 × 100 = 80%`
- Pass rate: `5 / 8 × 100 = 62.5%`

## No Execution Evidence

If only a planned list of 20 tests is supplied:

- Total planned: 20
- Evidence-backed executed: 0
- Pass rate: N/A
- Reported limitation: no execution results, logs, or CI output were supplied

Do not estimate a pass rate or mark the planned tests as passed.

## Human Review Gate

Verify the source result set and status mapping before sharing the report.
