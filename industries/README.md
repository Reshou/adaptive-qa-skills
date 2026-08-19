# Industry Profiles

## Purpose

Industry profiles add a domain risk lens to a reusable core QA skill. They describe entities, workflow risks, data concerns, terminology, and questions to consider. They do not define the artifact workflow and do not create project requirements.

## Available Profiles

- [Generic](generic/PROFILE.md): industry-neutral product and workflow risks
- [Banking](banking/PROFILE.md): account and transaction risk prompts
- [Ecommerce](ecommerce/PROFILE.md): catalog-through-fulfillment risk prompts
- [Finance](finance/PROFILE.md): monetary calculation and financial-record risk prompts outside a banking-only scope
- [Industry template](TEMPLATE/PROFILE.md): copyable starting point for another domain

## Use With Core Skills

```text
Use the requirement-analysis skill with the ecommerce profile.
Use the defect-management skill with the banking profile.
Use the test-case-development skill with the generic profile.
```

No runtime router is required. Read the chosen profile alongside the selected core skill and actual project evidence.

## Conflict Resolution

Explicit project requirements take precedence, followed by verified project documentation. Core skills define QA workflow and artifact structure. Profiles add risk prompts only. Surface unresolved conflicts to a human; never let a profile silently override confirmed behavior or create a requirement.

## Domain Caution

Profile statements use conditional language such as `consider`, `verify whether`, `when applicable`, and `when specified`. Applicability must be established from the project. A profile must not assert regulations, roles, integrations, data formats, calculations, controls, or expected outcomes without authoritative evidence.

## Add Another Industry

Follow [CUSTOMIZING_INDUSTRIES.md](../CUSTOMIZING_INDUSTRIES.md) and copy `TEMPLATE/`. Adding an industry must not require changes to `qa-core/` unless the QA methodology itself changes.
