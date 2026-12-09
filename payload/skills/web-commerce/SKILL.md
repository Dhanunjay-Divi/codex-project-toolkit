---
name: web-commerce
description: Build or verify web storefronts with real catalog, cart, checkout, order, account, or fulfillment flows. Use for changes spanning commerce UI and backend behavior, or for storefront launch verification.
---

# Web commerce

Start from the existing brief, design references, and repository. Write down the customer journeys and the acceptance evidence for each one before changing their entry points. Keep the implementation compatible with the current stack and with existing carts, orders, and accounts where they exist.

Ground the storefront design in the products and how customers compare them. Use the same variant, currency, availability, and price vocabulary from the product page through order confirmation. Check desktop and mobile layout, keyboard interaction, and clear feedback for loading, empty carts, unavailable variants, rejected checkouts, and successful orders.

Trace checkout from the browser through the server and the payment provider to a stored order. Derive prices, totals, and stock decisions from authoritative server data. Validate payment callbacks using the provider's signing mechanism and current order state. Make duplicate submissions and callback retries safe, and test authorization for customer and admin paths. Use sandbox credentials and synthetic customer data for payment verification.

Run the repository's build, relevant tests, and a browser flow against the running app. Confirm persisted state and record which provider and deployment environments were actually exercised. If an integration is unavailable, finish the checks that can run locally and report the specific live verification still pending.

Read [the upstream reference catalog](references/upstream.md) when selecting a tool, looking up provider documentation, or assessing how to activate a requested connector. The catalog records reviewed source revisions and describes what each tool can verify.
