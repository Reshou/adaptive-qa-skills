> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Requirement Analysis Examples

## Incomplete Requirement

Supplied statement: `A signed-in user can export a report.`

| Category | Status | Finding |
|---|---|---|
| User or actor | ✅ Present | A signed-in user is named, but role differences are not supplied. |
| Happy path | ⚠️ Ambiguous | Export is named; format, content, and completion behavior are unknown. |
| Acceptance criteria | ❌ Missing | No observable success or failure outcomes are supplied. |
| Performance expectation | ❌ Missing | No measurable performance expectation or explicit exclusion is supplied. |

### Questions

- Which export formats, fields, filters, and file naming rules are required?
- Which roles may export, if permissions vary?
- What observable result confirms success, and how are failures communicated?
- Are measurable performance expectations in scope, or can the project explicitly mark them not applicable?

### Testing Limitation

Detailed expected results cannot be written until export content and outcomes are confirmed.

### Industry Consideration

If a selected profile identifies sensitive-record risk, verify whether export authorization and masking requirements are provided. Do not assume them.

### Human Review Gate

Draft only. An authorized reviewer must answer the questions before this analysis supports final test cases.
