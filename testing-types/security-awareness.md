# Security-Awareness Testing

## Purpose

Apply defensive QA checks to confirmed authentication, authorization, session, input, error, data, and audit behavior.

## When It Adds Value

Use when a feature handles identity, roles, sessions, sensitive data, inputs, privileged actions, or required audit events.

## Inputs Needed

Verified security requirements, roles, data classification, session behavior, validation, error contract, audit expectations, environment authorization, and escalation path.

## Coverage Heuristics

- Verify supplied authentication, authorization, role separation, session behavior, input validation, sensitive-data handling, secure errors, and auditability.
- Exercise allowed and denied paths with safe, authorized inputs.
- Escalate suspected vulnerabilities through the project's approved process.

## Common Risks

Unauthorized action, privilege confusion, session misuse, sensitive-data exposure, unsafe error detail, missing validation, or absent required audit evidence.

## Evidence to Capture

Sanitized context, role, action, observed outcome, environment, build, and minimally necessary authorized evidence.

## Common Mistakes

Inventing controls, exposing secrets, testing without authorization, providing offensive instructions, or claiming a formal security assessment.

## Industry Profile Interaction

Profiles can highlight sensitive assets and workflows. Applicable controls and standards must come from authoritative project sources.
