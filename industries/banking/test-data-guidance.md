# Banking Test Data Guidance

## Safety

Use synthetic, non-routable account-like references and fictional customers. Never use real account numbers, payment credentials, access tokens, secrets, or production transactions.

## Conditional Data Categories

- Confirmed currencies, precision, positive/negative/zero amounts, and supplied limits
- Distinct synthetic accounts and states that the project defines
- Duplicate identifiers, concurrent requests, retries, partial states, reconciliation differences, and migration records when applicable
- Dates around supplied cut-off, value-date, business-date, or batch boundaries

## Required Confirmation

Obtain formats, check digits, account states, balance definitions, limit values, currency behavior, and cleanup rules rather than inventing them.
