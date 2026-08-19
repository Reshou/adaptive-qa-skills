> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Banking Bug Report Example

| Field | Value |
|---|---|
| Bug ID | Not assigned |
| Title | Repeated fictional request token changes both balances a second time |
| Environment | Demo QA environment |
| Build / Version | `demo-1.0` |
| Preconditions | TC-BANK-001 completed with supplied token `DEMO-REQ-001`. |
| Reproducibility | 2 of 2 supplied attempts |
| Severity | High — draft recommendation based on duplicate monetary effect |
| Priority | Unknown from supplied project context |
| Evidence | Fictional result record `RUN-DEMO-7` |
| Business / User Impact | The demonstrated balance effect occurred twice for one repeated token. |
| Industry Risk | Duplicate processing |
| Workaround | None supplied |
| Related Requirement / Test Case | BANK-TR-1 / TC-BANK-002 |
| Notes | All data and evidence identifiers are fictional. |

## Steps to Reproduce

1. Complete the fictional minimum transfer with `DEMO-REQ-001`.
2. Submit the identical request again with the same token.
3. Observe both fictional balances.

## Expected Result

The first result is returned and balances do not change again, according to `BANK-TR-1`.

## Actual Result

The supplied fictional run shows a second source decrease and destination increase.

## Human Review Gate

Verify the fictional evidence, impact, and classifications before any demonstration submission.
