> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Automation Generation Examples

## Conditionally Ready Assessment

Supplied case has a stable expected result and controlled synthetic data. The project selected Playwright, but no selector or accessible-name contract was supplied.

### Decision

`Conditionally Ready`

### Rationale

- Behavior and expected outcome are known.
- Data is controllable.
- The selected framework is known.
- A stable way to locate the interactive element and result is missing.

### Required Input

Provide project-approved roles, accessible names, or test identifiers and the existing fixture conventions.

### Draft Automation

Do not generate selector-bearing code yet. Generating a fictional locator would create brittle, misleading output.

### Human Review Gate

QA and a technical reviewer must confirm the locator contract and existing suite pattern before implementation.
