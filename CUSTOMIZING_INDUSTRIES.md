# Customizing Industry Profiles

## Purpose

Create a domain risk lens without copying or rewriting the reusable QA methodology in `qa-core/`.

## Copy the Industry Template

From the repository root, run:

```bash
cp -R industries/TEMPLATE industries/<new-industry>
```

Rename `<new-industry>` using lowercase kebab-case, then update these files in order:

1. `PROFILE.md`
2. `domain-checklist.md`
3. `common-risks.md`
4. `test-data-guidance.md`
5. `examples.md`

Adding a new industry must not require editing any `qa-core` skill unless the QA methodology itself is changing.

## Complete the Profile

In `PROFILE.md`, describe domain entities, high-risk workflows, data-integrity considerations, authorization questions, integrations, observability, terminology, and conditional test heuristics. Preserve every required profile section and the regulatory caution.

Use project-neutral language. A profile should help an agent ask better questions, not decide requirements on a project's behalf.

## Add Domain Risks and Data Guidance

In `domain-checklist.md` and `common-risks.md`, use phrases such as `consider`, `verify whether`, `when applicable`, and `when specified`. In `test-data-guidance.md`, recommend fictional, non-sensitive values and describe boundaries only when the project defines them.

## Add Examples

Use clearly fictional examples that show how domain prompts extend a core skill. Start each example file with the repository's example-only notice and keep invented demonstration facts separate from real project guidance.

## Good Profile Versus Bad Profile

Good heuristic:

```markdown
Consider duplicate transaction handling when transaction processing is part of the feature.
```

Bad invented rule:

```markdown
The system must always reject every duplicate transaction.
```

The first statement prompts a risk-based question. The second creates an unsupported business rule and is not allowed.

## Validation Checklist

- The copied folder contains all five useful files.
- `PROFILE.md` preserves the profile frontmatter and section contract.
- Domain content adds risk prompts rather than a second QA workflow.
- No law, standard, control, role, integration, or product behavior is presented as applicable without evidence.
- Examples are fictional and use synthetic data.
- All relative links resolve.
- Switching to the new profile requires no core-skill edit.
