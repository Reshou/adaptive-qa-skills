# Integration Testing

## Purpose

Assess data and behavior across verified component or system boundaries.

## When It Adds Value

Use when a feature exchanges messages, calls services, shares data, or depends on an external or internal component.

## Inputs Needed

Source/destination roles, authoritative contract, sequencing, timeout, retry, idempotency, recovery, and observability expectations.

## Coverage Heuristics

- Compare source and destination consistency.
- Exercise supplied contract versions, valid/invalid payloads, ordering, timeout, retry, partial failure, duplicates, idempotency, and recovery where relevant.
- Verify evidence supports both transport and business outcome.

## Common Risks

Contract mismatch, lost or duplicated message, stale mapping, wrong order, retry duplication, partial update, silent failure, or unavailable evidence.

## Evidence to Capture

Correlation identifier, supplied request/response or message artifacts, timestamps, component status, resulting records, and authorized logs.

## Common Mistakes

Inventing interfaces, testing a mock instead of the boundary, assuming retries are safe, or checking only one side.

## Industry Profile Interaction

Use profile prompts to identify high-impact handoffs; verify that each handoff exists and obtain its project contract.
