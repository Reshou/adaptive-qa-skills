# Automation Readiness Checklist

## Assessment

| Question | Evidence | Status |
|---|---|---|
| Is the behavior stable? | [Supplied source] | Yes / No / Unknown |
| Is the expected result known? | [Supplied source] | Yes / No / Unknown |
| Is the test repeatable? | [Evidence] | Yes / No / Unknown |
| Is test data controllable? | [Setup and cleanup evidence] | Yes / No / Unknown |
| Are selectors or contracts known? | [Supplied selector or contract source] | Yes / No / Unknown |
| Is value greater than likely maintenance cost? | [Frequency, risk, and cost rationale] | Yes / No / Unknown |
| Is the test covered at a cheaper layer? | [Existing coverage] | Yes / No / Unknown |
| Are environment dependencies understood? | [Supplied dependency evidence] | Yes / No / Unknown |

## Decision

- `Ready`: critical inputs are confirmed and value is defensible.
- `Conditionally Ready`: named missing inputs must be resolved before implementation or reliable execution.
- `Not Ready`: behavior, expected result, repeatability, or value is currently inadequate.

An unknown selector, endpoint, contract, or expected result is a missing input, not an invitation to invent one.
