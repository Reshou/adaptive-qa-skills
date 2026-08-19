> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Ecommerce Test Plan Example

## 1. Objective

Evaluate the fictional `DEMO10` apply, display, single-code, and removal behavior in `SHOP-DC-1`.

## 2. Scope

### In Scope

- Confirmed 10% eligible-merchandise calculation excluding shipping
- One-code rule, order-summary display, and removal restoration

### Out of Scope

- Proposed exclusion requiring human approval: payment, tax, currency conversion, external promotion systems, and unspecified invalid-code behavior. The supplied requirement does not confirm these exclusions.

## 3. Requirement Gaps and Questions

- Confirm eligibility, rounding, cart-change recalculation, and negative outcomes.

## 4. Test Approach

Use functional, calculation, state-transition, and ecommerce cart-consistency coverage.

## 5. Test Scenarios

| Priority | Scenario | Requirement Source | Risk basis |
|---|---|---|---|
| P1 High | Apply `DEMO10` to confirmed eligible merchandise | SHOP-DC-1 | Primary pricing behavior |
| P1 High | Remove the code and restore merchandise total | SHOP-DC-1 | State consistency |
| P1 High | Attempt a second code | SHOP-DC-1 | Confirmed one-code rule; exact handling unknown |
| P2 Medium | Change cart contents after application | Ecommerce profile risk prompt | Expected behavior is unknown and requires confirmation. |

## 6. Test Data

Use fictional products with project-confirmed eligibility and prices.

## 7. Environment and Dependencies

Unknown from supplied requirements.

## 8. Risks

- Unknown rounding and recalculation rules prevent complete monetary assertions.

## 9. Assumptions

- None used to create expected results.

## 10. Entry Criteria

- Approved rules and controllable fictional cart data.

## 11. Exit Criteria

- Requires project definition.

## 12. Human Review Gate

Approve calculation, scope, data, priorities, and criteria before execution.
