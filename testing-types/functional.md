# Functional Testing

## Purpose

Assess whether confirmed business behavior produces the specified observable outcomes.

## When It Adds Value

Use for features with business rules, validation, workflows, state changes, permissions, or error handling.

## Inputs Needed

Confirmed requirements, actors, preconditions, rules, inputs, expected outputs, states, permissions, and failure behavior.

## Coverage Heuristics

- Exercise happy, negative, boundary, empty, duplicate, conflicting, and interrupted paths when applicable.
- Verify input/output behavior, state transitions, validation, permissions, errors, and end-to-end workflow continuity.
- Trace each expected result to a supplied source.

## Common Risks

Incorrect rule, missing validation, prohibited transition, unauthorized action, inconsistent state, duplicate effect, or unrecoverable failure.

## Evidence to Capture

Supplied input, starting state, observable output, resulting state, environment, build, and authorized logs or records when required.

## Common Mistakes

Inventing rules, testing only the happy path, asserting implementation detail, or treating a profile heuristic as expected behavior.

## Industry Profile Interaction

Use the profile to identify domain-sensitive functions and risks. Project evidence still defines the function and outcome.
