> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Finance Test Plan Example

## 1. Objective

Evaluate the fictional fee formula, half-up rounding, one-time rounding stage, persistence, and monthly-summary consistency in `FIN-FEE-1`.

## 2. Scope

### In Scope

- Confirmed calculation for valid two-decimal Demo Dollar inputs
- Rounding boundaries, stored fee, and displayed stored value

### Out of Scope

- Proposed exclusion requiring human approval: taxes, currencies other than Demo Dollars, rates other than 0.005, adjustments, and unspecified invalid inputs. The supplied requirement does not confirm these exclusions.

## 3. Requirement Gaps and Questions

- Confirm amount bounds, invalid input, recalculation, failure, and adjustment behavior.

## 4. Test Approach

Use functional, boundary, independent calculation, persistence, and report-consistency coverage.

## 5. Test Scenarios

| Priority | Scenario | Requirement Source | Risk basis |
|---|---|---|---|
| P0 Critical | Calculate and store a fee at a half-cent rounding boundary | FIN-FEE-1 | Precision and rounding |
| P1 High | Display the stored rounded value in the monthly summary | FIN-FEE-1 | Cross-view consistency |
| P2 Medium | Invalid or negative amount | Requirement gap from FIN-FEE-1 | Expected behavior unknown; blocked |

## 6. Test Data

Use literal fictional amounts with hand-derived expected fees.

## 7. Environment and Dependencies

Storage and reporting interfaces are unknown.

## 8. Risks

- Unknown bounds and failure behavior limit negative and recovery coverage.

## 9. Assumptions

- No additional fee rules are assumed.

## 10. Entry Criteria

- Approved formula and controllable fictional storage/reporting data.

## 11. Exit Criteria

- Requires project confirmation.

## 12. Human Review Gate

Approve calculations, data, interfaces, priorities, and criteria before execution.
