> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Finance Test Cases Example

## Test Case TC-FIN-001

| Field | Value |
|---|---|
| Test Case ID | TC-FIN-001 |
| Title | Round a half-cent fictional fee using half-up |
| Requirement / Source | FIN-FEE-1 |
| Priority | P0 Critical |
| Preconditions | Demonstration fee calculation is available with rate 0.005. |
| Test Data | Amount 1.00 Demo Dollar; literal calculation `1.00 × 0.005 = 0.005` |
| Industry Risk Covered | Rounding stage and precision |
| Automation Candidate | Yes in principle; interface contract remains required. |
| Notes / Assumptions | No minimum fee or additional rate rule is assumed. |

### Steps

1. Submit the fictional amount to the confirmed fee calculation interface.
2. Read the stored fee using the authorized test evidence source.

### Expected Result

The fee is rounded once to 0.01 using half-up rounding and the stored value is 0.01.

### Postconditions

- The fictional record contains the rounded fee.

## Test Case TC-FIN-002

| Field | Value |
|---|---|
| Test Case ID | TC-FIN-002 |
| Title | Display the stored rounded fee in the monthly summary |
| Requirement / Source | FIN-FEE-1 |
| Priority | P1 High |
| Preconditions | TC-FIN-001 completed and the fictional record stores fee 0.01. |
| Test Data | The fictional fee record created by TC-FIN-001 |
| Industry Risk Covered | Stored/report value consistency |
| Automation Candidate | Needs assessment; reporting and storage evidence interfaces are unknown. |
| Notes / Assumptions | No summary layout, label, or additional aggregation is asserted. |

### Steps

1. Generate the monthly summary containing the fictional record.
2. Observe the fee value in the summary.
3. Compare it with the authorized evidence for the stored fee.

### Expected Result

The summary displays the stored 0.01 fee rather than a separately recalculated value, according to `FIN-FEE-1`.

### Postconditions

- The fictional stored fee remains unchanged.

## Human Review Gate

Confirm the interface, evidence source, cleanup, and independent arithmetic before execution.
