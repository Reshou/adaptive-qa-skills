> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Ecommerce Bug Report Example

| Field | Value |
|---|---|
| Bug ID | Not assigned |
| Title | Removing `DEMO10` leaves the fictional discount in the order summary |
| Environment | Demo commerce QA environment |
| Build / Version | `shop-demo-3` |
| Preconditions | Fictional 100.00 merchandise cart has `DEMO10` applied. |
| Reproducibility | 1 supplied attempt |
| Severity | Medium — draft recommendation; cart total is incorrect in the demonstration |
| Priority | Unknown from supplied project context |
| Evidence | Fictional result `SHOP-RUN-4` |
| Business / User Impact | Demonstration total remains discounted after code removal. |
| Industry Risk | Cart recalculation inconsistency |
| Workaround | None supplied |
| Related Requirement / Test Case | SHOP-DC-1 / TC-SHOP-002 |
| Notes | Exact interface copy and production behavior are not represented. |

## Steps to Reproduce

1. Apply `DEMO10` to the fictional eligible cart.
2. Remove the code using the confirmed removal action.
3. Observe the fictional order summary.

## Expected Result

The code and discount disappear and the prior merchandise total is restored.

## Actual Result

The supplied fictional result says the code disappeared but the 10.00 discount remained.

## Human Review Gate

Verify the demonstration evidence and classifications before submission.
