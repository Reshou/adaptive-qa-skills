---
industry: banking
version: 1.0.0
type: qa-industry-profile
---

# Banking QA Profile

## Purpose

Add banking-oriented risk prompts to core QA skills without claiming that a project implements any particular banking product, rule, or control.

## Domain Focus

Consider customer and account records, balances, transaction posting and history, transfers, payments, reversals, duplicate prevention, idempotency, reconciliation, value dates, downstream consistency, batch behavior, authorization, migration, and business-date behavior when supplied.

## Common Business Entities

- Customers, accounts, balances, transactions, transfers, payments, batches, reconciliation records, and interface messages when confirmed by the project

## High-Risk Workflows

- Monetary posting, source-to-destination movement, retry and reversal, reconciliation, migration, batch processing, and partial integration states when applicable

## Data Integrity Considerations

Consider duplicate or missing transactions, double posting, incorrect amount/currency/account, stale balance, failed rollback, mismatched records, rounding, precision, retry, and concurrency conflicts. Verify expected atomicity and ledger behavior from supplied requirements.

## Roles and Authorization Considerations

Verify confirmed permissions, separation of actions, and access boundaries. Do not invent customer, teller, approver, operations, or auditor roles.

## Integration Considerations

When interfaces exist, consider partial downstream updates, duplicate messages, ordering, retry, timeout, idempotency, reconciliation, and source/destination consistency.

## Auditability and Observability

Verify supplied audit trail, traceability, business-date, monitoring, and reconciliation expectations. Do not assume retention, immutability, or required event fields.

## Common Failure Modes

- Duplicate or missing transaction
- Double posting or mismatched debit/credit
- Incorrect amount, currency, account, date, or balance
- Partial downstream update or failed rollback
- Unauthorized access, migration mismatch, precision loss, retry duplication, or concurrency conflict

## Domain-Specific Test Heuristics

- Consider whether transaction identity, ordering, posting state, retry, and reconciliation are defined.
- Verify whether cut-off, value-date, business-date, batch, reversal, and multi-currency behavior applies before designing related tests.
- Compare source and destination records when the project supplies both.

## Terminology

Use project definitions for available/current balance, posting, value date, reversal, settlement, reconciliation, idempotency, and business date.

## Regulatory and Compliance Caution

This profile provides QA risk prompts only. It must not assume that a specific law, regulation, security standard, contractual control, or compliance requirement applies to a project unless that requirement is provided by the project or verified from an authoritative source.

## What This Profile Must Not Assume

Do not assume account types, overdraft behavior, fees, limits, posting speed, currencies, cut-offs, roles, approvals, authentication, audit controls, or applicable regulations.
