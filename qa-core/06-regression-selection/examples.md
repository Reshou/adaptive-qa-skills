> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Regression Selection Examples

## Evidence and Inference

Supplied change: `The report export service now uses a new date formatter.` Supplied dependency note: `CSV and PDF exports share this formatter.`

### Directly Affected Areas

- Report date formatting in the changed service

### Likely Indirect Impact

- CSV and PDF export date output, supported by the supplied dependency note
- Possible impact to locale-specific output; locale support and shared configuration were not supplied

### Selected Regression Tests

| Area | Risk | Rationale |
|---|---|---|
| Confirmed CSV date output | High | Verified shared formatter |
| Confirmed PDF date output | High | Verified shared formatter |
| Existing non-date export fields | Medium | Detect unintended export regression |

### Assumptions / Unknowns

- Existing test IDs, supported locales, and other formatter consumers are unknown.

### Human Review Gate

Confirm the consumer list and test inventory before finalizing the regression set.
