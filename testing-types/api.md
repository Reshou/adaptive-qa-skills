# API Testing

## Purpose

Assess a supplied API contract and its observable business effects.

## When It Adds Value

Use when an authoritative API specification or verified interface behavior is in scope.

## Inputs Needed

Method and path, request/response schema, authentication, permissions, error contract, status codes, state effects, limits, retries, rate behavior, and idempotency only as supplied.

## Coverage Heuristics

- Exercise valid, invalid, missing, null, boundary, unauthorized, forbidden, duplicate, and conflicting inputs when defined.
- Verify schema, business outcome, permissions, error contract, and persistence.
- Consider retries, rate limits, idempotency, concurrency, and version compatibility when relevant and known.

## Common Risks

Contract mismatch, incorrect authorization, silent partial effect, incompatible schema, unsafe retry, or transport success with business failure.

## Evidence to Capture

Sanitized request, response, status, headers when relevant, correlation identifier, timing, resulting state, and contract version.

## Common Mistakes

Inventing paths, methods, fields, status codes, limits, or credentials; asserting only status without business outcome.

## Industry Profile Interaction

Use domain prompts to identify sensitive operations and integrity checks, while the supplied contract defines the API.
