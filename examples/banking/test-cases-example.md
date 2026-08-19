> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Banking Test Cases Example

## Test Case TC-BANK-001

| Field | Value |
|---|---|
| Test Case ID | TC-BANK-001 |
| Title | Transfer the confirmed minimum amount once |
| Requirement / Source | BANK-TR-1 |
| Priority | P0 Critical |
| Preconditions | Two active fictional accounts owned by the signed-in demo customer; source available balance is 10.00 Demo Dollars. |
| Test Data | Amount 1.00; fictional request token `DEMO-REQ-001` |
| Industry Risk Covered | Amount boundary and paired balance consistency |
| Automation Candidate | Needs assessment; interfaces are not supplied. |
| Notes / Assumptions | History and receipt behavior are outside the confirmed outcome. |

### Steps

1. Submit the confirmed transfer from the source to the destination using the fictional amount and token.
2. Observe both authoritative balances and the returned transaction identifier.

### Expected Result

The source decreases by 1.00, the destination increases by 1.00, and one transaction identifier is returned.

### Postconditions

- Both fictional account balances reflect the one confirmed transfer.

## Test Case TC-BANK-002

| Field | Value |
|---|---|
| Test Case ID | TC-BANK-002 |
| Title | Repeat a transfer with the same fictional request token |
| Requirement / Source | BANK-TR-1 |
| Priority | P0 Critical |
| Preconditions | TC-BANK-001 completed; both resulting balances and transaction identifier are recorded. |
| Test Data | The identical transfer request and token `DEMO-REQ-001` |
| Industry Risk Covered | Duplicate processing and balance integrity |
| Automation Candidate | Needs assessment; the request interface and evidence source are not supplied. |
| Notes / Assumptions | Exact response format is unknown; only the confirmed result and balance behavior are asserted. |

### Steps

1. Record both balances and the transaction identifier returned by TC-BANK-001.
2. Submit the identical transfer using `DEMO-REQ-001` again.
3. Observe the returned result and both authoritative balances.

### Expected Result

The first result and transaction identifier are returned, and neither balance changes again, as stated by `BANK-TR-1`.

### Postconditions

- The fictional accounts reflect exactly one transfer effect.

## Human Review Gate

Confirm the interface, authoritative balance evidence, and cleanup before execution.
