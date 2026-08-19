# Adaptive QA Skills

## What This Repository Is

Adaptive QA Skills is a Markdown-first collection of reusable software quality-assurance workflows. It helps an AI agent prepare draft QA artifacts from project evidence without replacing human judgment.

## Why It Exists

QA methods such as requirement analysis, test planning, traceability, and defect reporting should remain consistent across products. Industry context changes the risks to consider, not the underlying method. This repository keeps those concerns separate so teams can reuse one QA discipline with different domain lenses.

## How It Works

Choose one [core QA skill](qa-core/README.md), one [industry profile](industries/README.md), and supply the actual project requirement or evidence. The agent combines them to produce a draft artifact and stops for human review.

```text
core QA skill + industry profile + project context = draft QA artifact
```

Project requirements and verified project documentation take precedence. Core skills define artifact structure, industry profiles add risk prompts, and unresolved conflicts must be surfaced to a human.

## Architecture

```mermaid
flowchart LR
    R[Project Requirements] --> C[Core QA Skill]
    I[Industry Profile] --> C
    C --> O[Draft QA Artifact]
    O --> H[Human Review]
```

The reusable software testing life cycle is:

```mermaid
flowchart LR
    A[Requirement Analysis] --> B[Test Planning]
    B --> C[Test Scenario Design]
    C --> D[Test Case Development]
    D --> E[Test Data]
    E --> F[Test Execution]
    F --> G[Defect Management]
    G --> H[Coverage / Traceability]
    H --> I[Test Closure]
```

Automation generation supports suitable tests after an automation-readiness check; it is not a required final STLC stage.

## Available Core QA Skills

1. Requirement analysis
2. Test planning
3. Test scenario design
4. Test case development
5. Synthetic test data design
6. Regression selection
7. Defect management
8. Test execution reporting
9. Coverage and traceability analysis
10. Test closure reporting
11. Automation readiness and generation guidance

See [the core skill guide](qa-core/README.md) for selection and invocation details.

## Available Industry Profiles

- `generic` for industry-neutral workflows
- `banking` for banking risk prompts
- `ecommerce` for commerce risk prompts
- `finance` for non-bank and general financial risk prompts
- `TEMPLATE` for adding another industry

Profiles provide questions and heuristics only. They do not assert that a product implements a workflow or that a law, standard, or business rule applies.

## Quick Example

```text
Use the test-case-development skill with the ecommerce profile.

Feature: Apply a discount code during checkout.
Requirements:
- Customers may apply one active code before placing an order.
- The order summary displays the confirmed discount amount.
```

The agent should use the confirmed statements, label unknowns, consider relevant ecommerce risks, and return draft test cases for review. See [QUICKSTART.md](QUICKSTART.md) for four ready-to-use workflows.

## How to Use With an AI Agent

1. Open the required `qa-core/*/SKILL.md` file or name the skill in plain language.
2. Select an industry profile; use `generic` when no domain profile applies.
3. Paste the real requirements and any verified supporting evidence.
4. Ask for the documented output.
5. Review questions, assumptions, coverage, and expected behavior before approving or importing the artifact.

No runtime router or connector is required. Manual pasted input is fully supported.

## How to Add an Industry

Follow [CUSTOMIZING_INDUSTRIES.md](CUSTOMIZING_INDUSTRIES.md). Copy `industries/TEMPLATE/`, then add domain entities, risks, safe synthetic data guidance, and examples. Adding an industry must not require changes to core skills unless the QA methodology itself changes.

## Human Review and Factuality Rules

All generated artifacts are drafts until a human approves them. The skills must surface missing or ambiguous information and must not invent acceptance criteria, product behavior, UI copy, selectors, endpoints, schemas, response codes, user roles, regulations, SLAs, supported platforms, integrations, evidence, defects, or execution results.

Use `Unknown from supplied requirements.` when evidence is absent. If draft work must continue, use `Assumption for draft coverage only; requires confirmation.` and explain the impact. Never convert an assumption into a requirement or claim that an unperformed test was executed.

## Repository Map

- [`qa-core/`](qa-core/README.md): reusable QA workflows and local artifact formats
- [`industries/`](industries/README.md): domain risk lenses
- [`testing-types/`](testing-types/README.md): testing-type reference guidance
- [`templates/`](templates/README.md): tool-agnostic artifact templates
- [`integrations/`](integrations/README.md): optional, documentation-only input guidance
- [`examples/`](examples/README.md): clearly fictional end-to-end examples

## Current Limitations

Version 1 contains documentation only. It does not implement live integrations, production test execution, regulatory research, release approval, issue creation, a web application, a database, an MCP server, or framework scaffolding. Users must supply authoritative project evidence and validate every draft.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Contributions must preserve the core/profile separation, factuality controls, file contracts, beginner readability, and plain-Markdown portability.
