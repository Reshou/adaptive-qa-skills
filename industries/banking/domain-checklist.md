# Banking Domain Checklist

## Confirm Applicability

- Which account, balance, transaction, transfer, payment, batch, or reconciliation concepts exist?
- Which amount, currency, date, posting, retry, reversal, and authorization rules are supplied?
- Which upstream and downstream records should agree?

## Risk Prompts

- Verify whether duplicate, missing, double, partial, stale, unauthorized, or concurrent processing is possible.
- Consider amount, currency, account, balance, date, value-date, rounding, and precision consistency when applicable.
- Consider retry, idempotency, rollback, reversal, reconciliation, batch, cut-off, and migration behavior only when specified.
- Compare source and destination states using authoritative project rules.

## Evidence Needed

Obtain confirmed posting rules, status model, balance definitions, interface contracts, dates, precision, permissions, audit expectations, and recovery behavior before defining expected results.
