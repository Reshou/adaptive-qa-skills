> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Banking Profile Examples

## Transaction Risk Lens

Confirmed requirement: `A transfer request records a unique project-supplied transaction identifier and updates both confirmed account records.`

Relevant prompts include:

- Verify whether retrying the same identifier can create a duplicate update.
- Compare both records after success and supplied failure conditions.
- Confirm how concurrent requests and partial downstream failure should behave.

Do not assume atomic posting, immediate balances, fees, limits, currencies, rollback, or audit rules unless the project supplies them.

## Safe Data Example

Use fictional references such as `BANK-DEMO-A01` and `BANK-DEMO-B01` only if the test environment accepts that format.
