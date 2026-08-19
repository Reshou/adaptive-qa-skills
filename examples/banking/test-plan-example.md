> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Banking Test Plan Example

## 1. Objective

Evaluate fictional internal-transfer behavior in `BANK-TR-1`, including amount boundaries, ownership, sufficient balance, paired balance updates, and repeated request tokens.

## 2. Scope

### In Scope

- Confirmed same-customer, active-account transfer behavior and supplied limits
- Confirmed success consistency and duplicate-token behavior

### Out of Scope

- Proposed exclusion requiring human approval: fees, currencies other than Demo Dollars, scheduled/external transfers, and unconfirmed recovery behavior. The supplied requirement does not confirm these exclusions.

## 3. Requirement Gaps and Questions

- Confirm failure states, concurrency, history, observability, and environment setup.

## 4. Test Approach

Use functional, boundary, permission, data-integrity, and repeat-request coverage. Add integration testing only if an interface contract is supplied.

## 5. Test Scenarios

| Priority | Scenario | Requirement Source | Risk basis |
|---|---|---|---|
| P0 Critical | Both balances update once for a confirmed successful transfer | BANK-TR-1 | Financial data integrity |
| P0 Critical | Same request token does not repeat the balance change | BANK-TR-1 | Duplicate processing |
| P1 High | Minimum and maximum confirmed amounts | BANK-TR-1 | Boundary behavior |
| P1 High | Insufficient available balance | BANK-TR-1 | Confirmed validation |

## 6. Test Data

Use fictional accounts, balances, amounts, and request tokens in a non-production environment.

## 7. Environment and Dependencies

Unknown from supplied requirements.

## 8. Risks

- Unconfirmed concurrency and failure behavior limit recovery coverage.

## 9. Assumptions

- No assumptions are converted into expected results.

## 10. Entry Criteria

- Approved requirement and safe fictional accounts with controllable balances.

## 11. Exit Criteria

- Project-approved criteria are not supplied and require confirmation.

## 12. Human Review Gate

Approve scope, priorities, data, environment, and criteria before execution.
