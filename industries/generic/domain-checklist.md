# Generic Domain Checklist

## Context

- Which users or actors are confirmed?
- Which records, workflows, states, and transitions exist?
- Which validations, permissions, dependencies, and configurations are supplied?

## Risk Prompts

- Verify create, read, update, delete, search, filter, import, export, notification, and reporting behavior only when present.
- Consider valid, invalid, empty, boundary, duplicate, concurrent, stale, and conflicting input.
- Consider allowed and denied actions for confirmed roles.
- Consider loading, empty, success, error, interruption, retry, and recovery states when applicable.
- Verify consistency across user views, persisted data, reports, and integrations when their relationship is defined.

## Evidence Needed

- Source requirements, expected outcomes, role matrix, state model, interface contracts, data constraints, environment, and non-functional expectations as applicable
