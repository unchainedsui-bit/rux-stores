# RUX PayPal checkout

Live PayPal Orders v2 integration, disabled by default. No sandbox transactions or simulated receipts. No payment or automatic Robux delivery has been activated. The existing catalogue is retained with example EUR prices; confirm pricing and authorization before launch. Unauthorized third-party Robux resale violates Roblox terms. Do not enable this for unauthorized sales. Use only with documented permission and a reliable, legitimate fulfillment method; alternatively change the catalogue to authorized goods. PayPal individual account holders must be 18+; an eligible adult or business must manage the merchant account.

## Run locally
Node.js 22+. Run `npm start`, then open http://localhost:3000. Checkout will remain disabled locally without the configuration below.

## Deploy (for an authorized merchant only)
1. Deploy this folder as a Node service with HTTPS. Start command: `npm start`.
2. Set `PUBLIC_ORIGIN` to the exact public HTTPS origin (no path). Set `DATA_DIR` to a persistent private volume. Run only one instance: the JSON ledger is not a multi-instance database.
3. Use your eligible PayPal Business account at https://developer.paypal.com/dashboard/ and create a live REST app. Configure `PAYPAL_CLIENT_ID` and `PAYPAL_CLIENT_SECRET` as private server environment variables, never in HTML or chat.
4. Only after confirming documented permission to sell and deliver the catalogue, actual prices, refund/support terms, privacy notice and applicable merchant obligations, set `AUTHORIZED_FULFILLMENT=yes`. This setting is a merchant declaration, not verification of Roblox permission.
5. Before public release, conduct a full end-to-end test with PayPal sandbox in a separate test environment (change API base and approval host to sandbox, with sandbox credentials). This project is configured for live endpoints, not a test environment. No live payment was tested by the author. For production, add signed webhook verification and reconciliation, database backups, rate limits, admin authentication, refund procedures, and consumer disclosures. A customer who closes the browser before capture will not have their payment captured by this implementation.

## Orders
The server calculates totals from its own catalogue, creates a PayPal order, redirects the buyer, and captures only after buyer confirmation on return. It records PAID only after verifying completed capture, order reference, amount and currency. The private `orders.json` stores order status and recipient. Do not publish or share this file. Fulfillment is manual and not provided. REVIEW_REQUIRED means reconcile in the PayPal merchant dashboard before taking any further payment or fulfilling. No card data or Roblox passwords are collected. This is an integration starter, not an audited production system.
