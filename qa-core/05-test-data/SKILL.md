---
name: test-data
description: >-
  Use when tests need safe synthetic data specifications, boundary partitions, state variations, or role-based datasets without using real sensitive information.
version: 1.0.0
category: qa
---

# Test Data

## Purpose

Design safe, traceable synthetic test-data specifications that cover confirmed rules and explicitly identify unknown constraints.

## When to Use

Use during planning, case design, execution preparation, or automation readiness when data categories and expected states must be defined.

## Required Inputs

- Test objective or linked scenario/case
- Confirmed field, state, or business constraints needed for the test

## Optional Inputs

- Data model, validation rules, boundaries, role definitions, environment reset process, masking rules, and industry profile

## Industry Profile Usage

Use `test-data-guidance.md` from the selected profile for domain-safe patterns and risks. Do not infer real formats, identifiers, currencies, or regulatory controls.

## Workflow

1. List supplied constraints and missing data rules.
2. Identify the smallest dataset that supports each linked test objective.
3. Cover valid, invalid, null/empty, minimum, maximum, just-below, just-above, special-character, duplicate, conflicting, role-specific, state-specific, and relevant industry edge categories.
4. Use obviously fictional values and non-routable or reserved examples where appropriate.
5. Define setup, expected state, cleanup, and reuse restrictions when supplied.
6. Map every dataset to its requirement, scenario, or case.

## Output Contract

Use [test-data-template.md](test-data-template.md). Include a data ID, linked test, category, synthetic values or generation rule, expected purpose, preconditions/state, sensitivity classification, cleanup, and assumptions.

## Guardrails

- Never generate real credentials, secrets, tokens, personal data, usable card data, or usable bank-account details.
- Never copy production records into examples.
- Do not invent boundaries, schemas, field names, formats, or referential rules.
- Mark unknown constraints and explain which tests cannot be conclusive.

## Human Review Gate

Require a human to approve data safety, business validity, environment suitability, setup, cleanup, and unknown constraints before use.

## Related References

- [Test data template](test-data-template.md)
- [Examples](examples.md)
- [Reusable test data template](../../templates/test-data.md)
- [Industry profiles](../../industries/README.md)

## Example Requests

- `Create synthetic boundary data for these confirmed validation rules.`
- `Design safe ecommerce order-state data without using real customer or payment information.`
