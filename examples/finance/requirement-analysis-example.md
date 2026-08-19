> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Finance Requirement Analysis Example

## Supplied Requirement

Fictional requirement `FIN-FEE-1`: a demonstration reporting service calculates a service fee as `amount × 0.005`, rounds once to two decimals using half-up rounding, stores the rounded fee, and displays the stored value in the monthly summary. Amounts are Demo Dollars with two-decimal inputs.

## Checklist Extract

| Category | Status | Finding |
|---|---|---|
| Business rule | ✅ Present | Formula, rounding stage/mode, storage, and display source are supplied. |
| Boundaries | ⚠️ Ambiguous | Allowed minimum and maximum input amounts are unknown. |
| Negative paths | ❌ Missing | Invalid and negative amount handling is not supplied. |
| Data consistency | ✅ Present | Monthly summary displays the stored rounded fee. |
| Roles and permissions | ❌ Missing | No actor, access behavior, or explicit not-applicable decision is supplied. |

## Finance Risk Questions

- What amount boundaries and invalid-input behavior apply?
- Can a fee be recalculated, reversed, or adjusted?
- What should occur if storage succeeds but summary generation fails?
- Which roles may calculate, view, or change the fee, or can authorization be explicitly marked not applicable?

## Testing Limitations

Negative, boundary, recovery, and adjustment expected results cannot be finalized.

## Human Review Gate

Draft only. Confirm open behaviors before approving full coverage.
