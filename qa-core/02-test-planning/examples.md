> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Test Planning Examples

## Scenario Prioritization

Confirmed change: a supplied requirement adds a new optional report filter and states that existing unfiltered reports must remain unchanged.

| Priority | Scenario theme | Basis |
|---|---|---|
| P1 High | Existing report without the new filter | Explicit regression expectation |
| P1 High | Report with a valid supported filter | Primary changed behavior |
| P2 Medium | Empty optional filter | Boundary between changed and existing behavior; expected outcome requires confirmation |

Priority is a risk-based draft. The project may adjust it using business impact, usage, and release context.

## Missing Planning Information

### Missing Information

- Supported filter values and invalid-value behavior
- Target environment and test-data availability

### Assumption if Work Must Continue

- Assume only that the filter is optional for draft scenario grouping; do not define its accepted values.

### Impact

- Detailed negative cases, data preparation, and entry readiness cannot be confirmed.

## Human Review Gate

Approve the scope and resolve the missing information before execution planning.
