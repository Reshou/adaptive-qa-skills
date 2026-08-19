> Example only. The feature, data, rules, and expected behavior below are fictional and exist only to demonstrate the QA skill format.

# Ecommerce Requirement Analysis Example

## Supplied Requirement

Fictional requirement `SHOP-DC-1`: an active code `DEMO10` gives 10% off eligible fictional merchandise, excluding shipping. One code may be applied per cart. The order summary shows the code and discount. Removing the code restores the prior merchandise total.

## Checklist Extract

| Category | Status | Finding |
|---|---|---|
| Business rule | ✅ Present | Percentage, eligibility basis, single-code rule, display, and removal are stated. |
| Boundaries | ⚠️ Ambiguous | Rounding and zero-value cart behavior are not supplied. |
| State transitions | ✅ Present | Apply and remove outcomes are stated. |
| Integrations | ❌ Missing | No integration involvement or explicit exclusion is supplied. |
| Error behavior | ❌ Missing | Invalid, expired, or ineligible code outcomes are not supplied. |

## Ecommerce Risk Questions

- When and how is the percentage rounded?
- What happens if cart contents change after application?
- Which products are eligible, and how is that evidence supplied?
- How should invalid, expired, or second-code attempts behave?
- Does code application call a promotion, pricing, payment, or other integration, or can integrations be explicitly excluded?

## Testing Limitations

Negative expected results, recalculation, and rounding cases remain blocked.

## Human Review Gate

Draft only. Confirm the questions before approving complete discount coverage.
