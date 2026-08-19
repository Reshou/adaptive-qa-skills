---
industry: template
version: 1.0.0
type: qa-industry-profile
---

# Industry QA Profile Template

## Purpose

Provide a copyable domain-profile structure. After copying, rename the industry and replace the instructional guidance with verified domain risk prompts.

## Domain Focus

Describe major domain areas conditionally. Include only knowledge that helps identify testing risks without prescribing project behavior.

## Common Business Entities

List typical entity categories as prompts and state that project evidence determines which entities exist.

## High-Risk Workflows

Describe workflows worth considering when the feature includes them. Do not duplicate a core skill's workflow.

## Data Integrity Considerations

Identify domain-specific consistency, calculation, lifecycle, duplicate, concurrency, migration, and recovery questions where relevant.

## Roles and Authorization Considerations

Name role categories only as conditional prompts. Require the project to confirm actual roles and permissions.

## Integration Considerations

Describe likely integration surfaces and failure questions without assuming a connector or dependency exists.

## Auditability and Observability

Describe evidence and traceability questions to ask when the project requires them.

## Common Failure Modes

List domain failure patterns using `consider` or `verify whether`, not universal rules.

## Domain-Specific Test Heuristics

Provide concise conditional heuristics that extend core coverage and remain independent of artifact format.

## Terminology

Define domain terms that help interpretation and direct users to project definitions for ambiguous words.

## Regulatory and Compliance Caution

This profile provides QA risk prompts only. It must not assume that a specific law, regulation, security standard, contractual control, or compliance requirement applies to a project unless that requirement is provided by the project or verified from an authoritative source.

## What This Profile Must Not Assume

List behaviors, rules, roles, formats, controls, integrations, and obligations that require project confirmation. After copying, retain this section and make it domain-specific.
