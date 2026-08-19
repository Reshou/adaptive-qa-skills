# Quickstart

## Five-Minute Workflow

1. Choose one core skill and one industry profile.
2. Paste the actual requirement, change, or evidence.
3. Ask the AI agent to use the selected files and keep unknowns explicit.
4. Review the draft; do not treat it as final until a human approves it.

The feature names below are illustrative. They do not assert that any real system has the described behavior.

## Generic Requirement Analysis

```text
Use the requirement-analysis skill.
Industry: generic.
Requirement:
<paste requirement>
```

Open [`qa-core/01-requirement-analysis/SKILL.md`](qa-core/01-requirement-analysis/SKILL.md) and [`industries/generic/PROFILE.md`](industries/generic/PROFILE.md) when the agent needs file context.

## Ecommerce Test Cases

```text
Use the test-case-development skill.
Industry: ecommerce.
Feature:
Apply a discount code during checkout.

Requirements:
<paste actual requirements>
```

The ecommerce profile may prompt consideration of pricing, promotion, cart, payment, and order risks only when relevant. It must not supply missing business rules.

## Banking Test Scenarios

```text
Use the test-scenario-design skill.
Industry: banking.
Feature:
Internal account transfer.

Requirements:
<paste actual requirements>
```

The banking profile may prompt transaction-integrity, duplicate-processing, authorization, and reconciliation questions. Verify every applicable behavior from project evidence.

## Finance Regression Selection

```text
Use the regression-selection skill.
Industry: finance.
Change:
<paste actual change description>
```

Supply known dependencies and the existing test inventory when available. Inferred dependencies must be labeled as possible impacts.

## Review the Draft

Check that the output:

- distinguishes supplied facts from missing information;
- labels every assumption and its impact;
- uses the profile only as a domain risk lens;
- includes source traceability where the artifact supports it;
- contains no fabricated evidence or execution claims;
- ends at the documented human review gate.

Use the [root templates](templates/README.md) to move approved content into another Markdown-compatible tool.
