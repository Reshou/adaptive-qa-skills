# Requirement Analysis Checklist

## Status Key

- `✅ Present`: specific enough to support testing
- `⚠️ Ambiguous`: present but open to more than one material interpretation
- `❌ Missing`: needed for the described scope but not supplied
- `N/A Not Applicable`: demonstrably outside the described scope; include the reason

## Checklist

| Category | Questions to ask |
|---|---|
| Business goal | What user or business outcome is intended? |
| User or actor | Who initiates, receives, administers, or observes the behavior? |
| Preconditions | What state, access, configuration, or data must already exist? |
| Acceptance criteria | Which observable outcomes define success and failure? |
| Happy path | What is the expected primary flow? |
| Negative paths | How should invalid, denied, unavailable, or failed actions behave? |
| Boundaries | Which minimum, maximum, just-inside, and just-outside values are defined? |
| Empty or null states | What occurs when optional or required data is absent? |
| State transitions | Which starting states, events, resulting states, and prohibited transitions exist? |
| Roles and permissions | Which capabilities differ by confirmed role? |
| Dependencies | Which components or services are known to participate? |
| Integrations | Which contracts, ordering, retries, and partial failures are specified? |
| Test data | What data shapes, constraints, and safe sources are known? |
| Environment and configuration | Which settings, flags, versions, or environments affect behavior? |
| Non-functional expectations | Which measurable accessibility, performance, security, usability, or compatibility expectations are supplied? |
| Regression surface | Which existing behavior could be affected? |
| Backward compatibility or migration | What old data, clients, interfaces, or versions must remain supported? |
| Observability or logging | What evidence must be available when relevant and required? |
| Terminology | Are key terms defined and used consistently? |
| Linked sources | Do designs, stories, contracts, and specifications agree? |

## Completion Rule

Turn every ambiguous or missing item into a named question or limitation. Do not resolve it by guessing.
