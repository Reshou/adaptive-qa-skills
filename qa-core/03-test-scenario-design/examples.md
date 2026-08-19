> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Test Scenario Examples

## Scenario-Level Coverage

Confirmed requirement: `An authorized editor can save a draft article and reopen it later.`

| Scenario ID | Requirement / Source | Scenario | Type | Priority | Industry Risk Consideration | Notes / Assumptions |
|---|---|---|---|---|---|---|
| SCN-001 | Requirement sentence | Save and reopen a draft as an authorized editor | Positive | P1 | None identified | Exact retained fields must be confirmed. |
| SCN-002 | Requirement sentence | Attempt draft save as a user whose edit authorization is not established | Role/permission | P1 | None identified | Roles and denial behavior are unknown. |
| SCN-003 | Requirement sentence | Recover from an interrupted save operation | Recovery | P2 | Consider persistence consistency if an interruption is supported | Recovery behavior is not supplied; this is a question, not an expectation. |

These rows state risks to cover. They intentionally do not prescribe clicks, API calls, or expected messages.

## Human Review Gate

Confirm retained fields, roles, and interruption behavior before writing detailed cases.
