> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Banking Requirement Analysis Example

## Supplied Requirement

Fictional requirement `BANK-TR-1`: a signed-in demo customer may transfer 1.00–1,000.00 Demo Dollars between two active accounts they own. The source must have sufficient available balance. A successful transfer updates both balances together and records one transaction identifier. Repeating a request with the same supplied request token returns the first result without another balance change.

## Checklist Extract

| Category | Status | Finding |
|---|---|---|
| Business goal | ✅ Present | Move a confirmed amount between owned accounts. |
| User or actor | ✅ Present | Signed-in demo customer. |
| Boundaries | ✅ Present | 1.00–1,000.00 Demo Dollars. |
| State transitions | ⚠️ Ambiguous | Failed and pending states are not defined. |
| Roles and permissions | ⚠️ Ambiguous | Ownership is stated; other roles are not described. |
| Observability | ❌ Missing | No user receipt, history, or log expectation is supplied. |

## Banking Risk Questions

- How should concurrent requests interact with available balance?
- Which failure states can occur, and what confirms that neither balance changed?
- Is transaction history in scope, and which record is authoritative?

## Testing Limitations

Recovery, concurrency, history, and failure-state expected results cannot be finalized.

## Human Review Gate

Draft only. Confirm the open behavior before approving detailed coverage.
