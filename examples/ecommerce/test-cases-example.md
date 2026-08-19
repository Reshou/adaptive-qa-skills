> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Ecommerce Test Cases Example

## Test Case TC-SHOP-001

| Field | Value |
|---|---|
| Test Case ID | TC-SHOP-001 |
| Title | Apply the fictional code to eligible merchandise |
| Requirement / Source | SHOP-DC-1 |
| Priority | P1 High |
| Preconditions | Fictional cart has eligible merchandise total 100.00 Demo Dollars and shipping 5.00. |
| Test Data | Code `DEMO10` |
| Industry Risk Covered | Price calculation and cart summary consistency |
| Automation Candidate | Needs assessment; selectors and application interface are unknown. |
| Notes / Assumptions | Tax and rounding are not involved in this exact fictional value. |

### Steps

1. Submit `DEMO10` using the confirmed code action.
2. Observe the order summary.

### Expected Result

The order summary shows `DEMO10`, a 10.00 discount, merchandise after discount of 90.00, and unchanged shipping of 5.00.

### Postconditions

- The fictional cart has one applied code.

## Test Case TC-SHOP-002

| Field | Value |
|---|---|
| Test Case ID | TC-SHOP-002 |
| Title | Remove the fictional code and restore the prior merchandise total |
| Requirement / Source | SHOP-DC-1 |
| Priority | P1 High |
| Preconditions | The fictional cart from TC-SHOP-001 has `DEMO10` applied and shows merchandise 90.00, discount 10.00, and shipping 5.00. |
| Test Data | Existing fictional cart and code `DEMO10` |
| Industry Risk Covered | Cart recalculation and order-summary consistency |
| Automation Candidate | Needs assessment; selectors and removal interface are unknown. |
| Notes / Assumptions | No tax, payment, or currency behavior is asserted. |

### Steps

1. Remove `DEMO10` using the confirmed code-removal action.
2. Observe the order summary.

### Expected Result

The code and discount disappear, merchandise returns to 100.00, and shipping remains 5.00 according to `SHOP-DC-1`.

### Postconditions

- The fictional cart has no applied discount code.

## Human Review Gate

Confirm the fictional arithmetic, interface actions, and authoritative summary fields before execution.
