# API Automation Guidance

## Use When Selected by the Project

Consider API automation when a verified contract exists and the behavior can be tested more directly and cheaply than through a user interface.

## Design Guidance

- Use only supplied methods, paths, schemas, authentication, headers, and status expectations.
- Validate contract shape, business outcome, permissions, invalid input, boundaries, error contracts, and relevant persistence.
- Control setup, cleanup, retries, and idempotency according to confirmed behavior.
- Keep secrets outside source and examples.
- Distinguish transport success from the business result.

## Required Before Code Generation

Supply the authoritative API contract, base environment, authentication mechanism, safe credentials delivery approach, request examples, expected responses, and data lifecycle. Do not infer missing endpoints or response codes.
