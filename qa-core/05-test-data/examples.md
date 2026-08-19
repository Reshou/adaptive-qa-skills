> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Test Data Examples

## Confirmed Length Boundary

Supplied rule: `Reference name accepts 1 through 40 characters.`

| Data ID | Linked Test | Category | Synthetic Values or Rule | Expected Purpose | Preconditions / State | Sensitivity | Cleanup | Notes / Assumptions |
|---|---|---|---|---|---|---|---|---|
| DATA-001 | TC-REF-001 | Minimum | `A` | Exercise minimum accepted length | New fictional record | Synthetic / non-sensitive | Delete test record if the environment requires it | Character-count method requires confirmation if Unicode is supported. |
| DATA-002 | TC-REF-002 | Just below minimum | Empty value | Exercise required-field behavior | New fictional record | Synthetic / non-sensitive | None expected | Exact validation copy is unknown. |
| DATA-003 | TC-REF-003 | Maximum | Forty ASCII `A` characters | Exercise maximum accepted length | New fictional record | Synthetic / non-sensitive | Delete test record if required | Expected persistence behavior is supplied by the linked case. |
| DATA-004 | TC-REF-004 | Just above maximum | Forty-one ASCII `A` characters | Exercise rejection or prevention behavior | New fictional record | Synthetic / non-sensitive | None expected | Exact failure handling requires confirmation. |

## Safety Note

Names are synthetic and contain no real personal information.

## Human Review Gate

Confirm Unicode counting, failure handling, and cleanup before use.
