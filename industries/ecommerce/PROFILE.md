---
industry: ecommerce
version: 1.0.0
type: qa-industry-profile
---

# Ecommerce QA Profile

## Purpose

Add ecommerce risk prompts from catalog through returns without asserting a store's pricing, payment, tax, fulfillment, or marketplace rules.

## Domain Focus

Consider catalog, products, variants, inventory, pricing, promotions, cart, checkout, accounts, guest checkout, payments, orders, cancellations, refunds, fulfillment, shipping, returns, taxes, marketplaces, and synchronization when applicable.

## Common Business Entities

- Products, variants, inventory records, price lists, promotions, carts, customers, addresses, payments, orders, shipments, returns, refunds, and marketplace mappings when supplied

## High-Risk Workflows

- Price and promotion calculation, inventory reservation, checkout-to-payment-to-order transitions, cancellation/refund, partial fulfillment, returns, and external synchronization when present

## Data Integrity Considerations

Consider overselling, stale inventory, duplicate orders, incorrect price/discount/refund, invalid stacking, cart recalculation, payment/order split outcomes, mapping mismatch, currency mismatch, and status divergence.

## Roles and Authorization Considerations

Verify confirmed customer, guest, support, fulfillment, seller, or administrator permissions only when those roles are supplied.

## Integration Considerations

Consider payment, tax, shipping, fulfillment, marketplace, catalog, inventory, order, and webhook interactions when documented, including retry, duplicate, delay, mapping, and partial failure.

## Auditability and Observability

Verify supplied correlation, status history, calculation detail, retry visibility, and operational evidence expectations. Do not assume mandatory fields or retention.

## Common Failure Modes

- Overselling or stale inventory
- Duplicate or missing order
- Incorrect price, discount, stacking, currency, tax, or refund when those rules apply
- Payment approved without order, or order created without successful payment
- Sync delay, mapping mismatch, failed retry, partial fulfillment, or status mismatch

## Domain-Specific Test Heuristics

- Verify whether recalculation occurs after quantity, address, shipping, promotion, currency, or inventory changes.
- Consider split outcomes across payment, order, inventory, and fulfillment systems.
- Confirm supported guest, account, marketplace, return, tax, and multi-currency behavior before designing cases.

## Terminology

Use project definitions for product, variant, SKU, inventory availability, cart, checkout, authorization, capture, fulfillment, shipment, return, refund, and marketplace order.

## Regulatory and Compliance Caution

This profile provides QA risk prompts only. It must not assume that a specific law, regulation, security standard, contractual control, or compliance requirement applies to a project unless that requirement is provided by the project or verified from an authoritative source.

## What This Profile Must Not Assume

Do not assume promotion rules, payment flow, tax calculation, supported currencies, inventory model, guest behavior, return policy, shipping methods, roles, integrations, or compliance obligations.
