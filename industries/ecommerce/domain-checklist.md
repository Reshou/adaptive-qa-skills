# Ecommerce Domain Checklist

## Confirm Applicability

- Which catalog, product, variant, inventory, price, promotion, cart, checkout, payment, order, fulfillment, shipping, return, refund, tax, or marketplace concepts exist?
- Which customer, guest, seller, support, or operations roles are supplied?
- Which external systems and synchronization contracts are verified?

## Risk Prompts

- Consider recalculation after relevant product, quantity, address, shipping, promotion, tax, currency, or inventory changes.
- Verify whether overselling, duplicate orders, partial fulfillment, and payment/order split outcomes can occur.
- Consider mapping, webhook, retry, delay, ordering, and status synchronization when integrations exist.
- Verify cancellation, refund, return, and fulfillment rules only when included in scope.

## Evidence Needed

Obtain authoritative pricing, promotion, inventory, payment, order, tax, shipping, currency, and status rules before defining expected results.
