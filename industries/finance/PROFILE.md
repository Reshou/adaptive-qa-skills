---
industry: finance
version: 1.0.0
type: qa-industry-profile
---

# Finance QA Profile

## Purpose

Add risk prompts for monetary and financial-information systems that are not necessarily banking systems.

## Domain Focus

Consider monetary calculations, fees, rates, balances, positions, transactions, ledgers, settlement, reporting, reconciliation, rounding, precision, multi-currency behavior, authorization, and auditability when applicable.

## Common Business Entities

- Amounts, currencies, rates, fees, balances, transactions, positions, portfolios, ledger entries, settlements, reconciliations, and reports when supplied

## High-Risk Workflows

- Calculation, fee/rate application, financial-state transition, aggregation, settlement, reconciliation, reporting, migration, and rollback when present

## Data Integrity Considerations

Consider rounding, precision loss, duplicate processing, stale data, mismatched calculations, incorrect fee/rate/conversion, reconciliation differences, partial states, failed rollback, and time/date boundaries.

## Roles and Authorization Considerations

Verify project-defined access to view, calculate, change, approve, settle, reconcile, or report financial information. Do not invent roles or approval chains.

## Integration Considerations

When external sources or destinations exist, consider timing, freshness, duplicates, ordering, precision, currency, mapping, partial failure, retry, and reconciliation.

## Auditability and Observability

Verify supplied calculation lineage, source timestamps, versioning, audit events, reconciliation evidence, and reporting traceability.

## Common Failure Modes

- Precision loss, incorrect rounding, fee, rate, or conversion
- Duplicate or partial processing
- Stale or inconsistent financial data
- Reconciliation, rollback, time-boundary, or reporting mismatch

## Domain-Specific Test Heuristics

- Independently derive expected calculations from confirmed formulas and literal fixtures.
- Consider boundary dates, precision, aggregation, currency, rate version, and partial-state recovery when specified.
- Compare detail, aggregate, report, and reconciliation views when the project defines their relationship.

## Terminology

Use project definitions for balance, position, portfolio, fee, rate, ledger, settlement, reconciliation, valuation, rounding, and precision.

## Regulatory and Compliance Caution

This profile provides QA risk prompts only. It must not assume that a specific law, regulation, security standard, contractual control, or compliance requirement applies to a project unless that requirement is provided by the project or verified from an authoritative source.

## What This Profile Must Not Assume

Do not add investment, lending, trading, insurance, tax, banking, regulatory, ledger, settlement, or currency behavior unless the project supplies it.
