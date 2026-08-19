# Jira Guidance

## Optional Use

Jira is optional. A user can copy and paste an authorized issue, acceptance criteria, comment, attachment context, or linked defect into a manual prompt.

Future agent environments may provide Jira or Atlassian tools, but this repository does not assume that a connector exists.

## Context to Supply

- Issue key, summary, type, status, version, and authoritative description
- Acceptance criteria and linked requirements
- Relevant comments with author/date context when needed
- Attachments described and sanitized
- Known discrepancies between fields or linked sources

## Safety and Factuality

Never store Jira credentials, API tokens, cookies, or secrets in Markdown. Version 1 includes no authentication script and performs no live issue read or modification. Do not claim that an issue was created, updated, transitioned, or commented on unless an authorized tool supplies evidence.

## Human Review

Review the draft QA artifact before copying it back to Jira. Confirm formatting, permissions, sensitive-data handling, issue relationships, and project workflow requirements.
