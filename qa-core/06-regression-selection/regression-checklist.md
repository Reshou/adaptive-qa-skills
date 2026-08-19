# Regression Selection Checklist

## Change Evidence

- What user-visible, interface, data, configuration, or dependency behavior changed?
- Which changed files or components are verified, if supplied?
- Which old behavior must remain compatible?

## Impact Surfaces

- Direct feature paths
- Verified upstream and downstream dependencies
- Shared components and data
- Configuration and feature flags
- Integration contracts and retries
- Migration or backward compatibility
- Historical defects when supplied
- Relevant industry risks

## Selection Decisions

For every selected or excluded test, record the test identifier if supplied, area, risk rank, evidence, and rationale. Mark unsupported relationships as possible impacts.

## Confidence Limits

State whether the test inventory, architecture, dependency map, production usage, and defect history were available. Missing context lowers confidence and must not be hidden.
