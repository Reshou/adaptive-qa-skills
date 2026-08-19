# GitHub Guidance

## Optional Use

GitHub context may include authorized issues, pull requests, repository files, diffs, commits, CI results, and defect tracking. A user may paste the relevant content manually.

Do not assume a GitHub connector is available in every agent environment.

## Context to Supply

- Repository and source revision
- Issue or pull request identifier
- Requirement or change description
- Relevant diff or file context
- CI/check output with run identity
- Linked defects, tests, and review decisions when supplied

## Safety and Factuality

Never store credentials, tokens, private keys, cookies, or secrets in Markdown. Confirm authorization before sharing private code or logs. Version 1 does not read, create, update, label, or close GitHub items and does not alter CI.

## Human Review

Verify source revision, result freshness, sensitive data, traceability, and repository conventions before posting a draft artifact to GitHub.
