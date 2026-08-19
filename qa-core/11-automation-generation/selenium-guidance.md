# Selenium Guidance

## Use When Selected by the Project

Consider Selenium when it matches the project's language, browser matrix, grid or driver setup, and existing maintenance practices.

## Design Guidance

- Use stable, project-approved locators and explicit condition-based waits.
- Keep driver lifecycle and cleanup consistent with the existing suite.
- Separate test intent from repetitive interface mechanics when the project uses that pattern.
- Assert confirmed user-visible outcomes and relevant persisted state.
- Keep synthetic data isolated and repeatable.

## Required Before Code Generation

Supply language and test framework, browser scope, driver management, application entry point, locators, expected behavior, data setup, and authentication. Unknown inputs remain named readiness gaps.
