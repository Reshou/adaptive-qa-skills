# Playwright Guidance

## Use When Selected by the Project

Consider Playwright for supported browser workflows when the project provides its language, runner, configuration, selectors, environment, and conventions.

## Design Guidance

- Prefer user-visible roles, names, or stable project-approved test identifiers.
- Keep assertions tied to confirmed observable behavior.
- Isolate synthetic data and cleanup.
- Reuse project fixtures and page abstractions only when they already exist or are approved.
- Avoid fixed waits; synchronize on confirmed observable state.
- Capture traces, screenshots, or videos only when project policy permits.

## Required Before Code Generation

Supply the target URL or navigation contract, selectors or accessible names, expected outcomes, data setup, authentication approach, and existing test conventions. If any are unknown, return a readiness gap instead of fictional code.
