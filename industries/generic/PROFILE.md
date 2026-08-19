---
industry: generic
version: 1.0.0
type: qa-industry-profile
---

# Generic QA Profile

## Purpose

Provide an industry-neutral risk lens when no specialized profile applies or domain evidence is limited.

## Domain Focus

Consider user roles, CRUD behavior, workflows, state transitions, permissions, validation, integrations, notifications, reporting, errors, consistency, usability, accessibility awareness, supplied performance expectations, and supplied observability expectations.

## Common Business Entities

- Users, roles, records, forms, configurations, notifications, reports, attachments, and integration messages when present in project evidence

## High-Risk Workflows

- State-changing actions, authorization boundaries, multi-step flows, bulk operations, import/export, configuration changes, and external handoffs when applicable

## Data Integrity Considerations

Verify whether create, update, delete, retry, concurrent action, migration, and partial-failure behavior preserves the supplied data rules.

## Roles and Authorization Considerations

Identify confirmed actors and verify allowed and denied actions. Do not invent administrator, owner, reviewer, or customer roles.

## Integration Considerations

When integrations are supplied, consider contract consistency, ordering, duplicates, timeouts, retries, partial failure, recovery, and observability.

## Auditability and Observability

Verify logging, audit, notification, and monitoring evidence only when the project defines those expectations.

## Common Failure Modes

- Invalid or empty input, stale state, lost update, duplicate action, incorrect transition, unauthorized access, inconsistent views, partial update, unclear error, and unavailable dependency

## Domain-Specific Test Heuristics

- Consider happy, negative, boundary, permission, state, integration, recovery, regression, usability, and accessibility-awareness coverage where relevant.
- Verify whether reported and persisted state remain consistent.

## Terminology

Use the project's own entity, role, status, and action names. Define ambiguous terms before using them in expected results.

## Regulatory and Compliance Caution

This profile provides QA risk prompts only. It must not assume that a specific law, regulation, security standard, contractual control, or compliance requirement applies to a project unless that requirement is provided by the project or verified from an authoritative source.

## What This Profile Must Not Assume

Do not assume roles, fields, states, integrations, notifications, audit events, SLAs, supported platforms, or business rules.
