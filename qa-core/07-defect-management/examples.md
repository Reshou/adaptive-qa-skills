> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Defect Management Examples

## Evidence-Bounded Draft

Supplied evidence states that test `TC-14` failed twice in build `2.4.0-test`: submitting a valid fictional reference saved the record, but the new reference was absent after reopening. The confirmed requirement says saved references persist.

### Title

Saved reference is absent after reopening the record

### Expected Result

The saved reference remains available after reopening, according to the supplied requirement.

### Actual Result

The reference was absent after reopening in both supplied attempts.

### Classification Recommendations

- Severity: Medium, because a confirmed field did not persist; broader impact was not supplied.
- Priority: Unknown from supplied project context.

### Evidence

Reference the supplied execution result. Do not claim a screenshot or log exists when none was provided.

### Human Review Gate

Confirm environment details, impact, classification, and evidence before submission.
