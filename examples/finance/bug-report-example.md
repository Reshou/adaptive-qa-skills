> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Finance Bug Report Example

| Field | Value |
|---|---|
| Bug ID | Not assigned |
| Title | Monthly summary displays an unrounded fictional fee instead of the stored value |
| Environment | Demo finance QA environment |
| Build / Version | `fin-demo-5` |
| Preconditions | Fictional amount 1.00 produced stored fee 0.01. |
| Reproducibility | 3 of 3 supplied attempts |
| Severity | Medium — draft recommendation based on an inconsistent displayed fee |
| Priority | Unknown from supplied project context |
| Evidence | Fictional storage/result comparison `FIN-RUN-9` |
| Business / User Impact | Demonstration summary disagrees with the stored fee. |
| Industry Risk | Precision and report consistency |
| Workaround | None supplied |
| Related Requirement / Test Case | FIN-FEE-1 / TC-FIN-002 |
| Notes | The example does not represent a real financial product or record. |

## Steps to Reproduce

1. Calculate the fictional fee for 1.00 Demo Dollar.
2. Confirm the supplied fictional stored value is 0.01.
3. Generate the fictional monthly summary.

## Expected Result

The summary displays the stored rounded fee of 0.01.

## Actual Result

The supplied fictional result shows 0.005 in the summary.

## Human Review Gate

Verify the demonstration evidence and classifications before submission.
