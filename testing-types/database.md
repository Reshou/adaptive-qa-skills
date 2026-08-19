# Database Testing

## Purpose

Assess persistence and data integrity against a supplied model and behavior contract.

## When It Adds Value

Use when authorized database evidence is needed to verify persisted outcomes, migrations, reconciliation, or data operations.

## Inputs Needed

Verified schema, relationships, transaction rules, migration design, precision, access method, expected state, and cleanup requirements.

## Coverage Heuristics

- Verify CRUD consistency, persistence, transactionality, duplicate prevention, referential consistency, migration, reconciliation, precision, and required audit records when applicable.
- Compare database state with user, API, report, or integration outcomes only when their relationship is defined.

## Common Risks

Lost update, partial commit, orphaned relation, duplicate record, precision loss, migration mismatch, stale read, or unintended data exposure.

## Evidence to Capture

Sanitized query purpose, controlled fixture, before/after state, transaction outcome, schema version, and authorized result excerpt.

## Common Mistakes

Inventing table or field names, using production data, bypassing authorization, or overfitting tests to internal structure.

## Industry Profile Interaction

Profiles may identify integrity and reconciliation risks; the project must supply actual schemas and expected relationships.
