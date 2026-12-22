---
name: 402-shop
description: "Use when the user wants to browse, buy, or sell digital products (files, private content, subscriptions, or app checkout links), check sales/deliveries, or pay HTTP 402 / MPP offers on 402.shop using USD stablecoins (OUSD) on Tempo. Supports zero-SDK sign-in via first-party RFC 8628 Device Flow and autonomous purchases via Tempo CLI."
license: MIT
compatibility: "Requires HTTPS network access. Optional Tempo CLI (tempo wallet / tempo request) for autonomous HTTP 402 MPP payments."
metadata:
  author: "402.shop"
  version: "0.2.0"
  homepage: "https://402.shop"
---

# 402.shop

Browse, buy, and sell digital products on [402.shop](https://402.shop) using USD stablecoins (OUSD) on Tempo over HTTP 402 / MPP.

- **OAuth metadata (RFC 8414):** `https://402.shop/.well-known/oauth-authorization-server`
- **API specification:** `https://402.shop/openapi.json`
- **Authentication & agent workflow:** `https://402.shop/auth.md`
- **API reference:** `https://402.shop/docs`
- **Pricing:** 5% per sale, no monthly fee, gas sponsored on Tempo (chain 4217, OUSD).

## Safety Rules

1. **Explicit spending approval:** Always preview the price first (`GET /api/prices/{priceId}` or `tempo request --dry-run`) and obtain explicit user approval of the exact item(s) and USD amount before paying.
2. **Protect bearer tokens:** Send `Authorization: Bearer <token>` only to `https://402.shop`. Never print tokens, log them, or put them in URLs.
3. **Revoke when done:** Revoke temporary agent sessions with `POST https://402.shop/api/auth/logout`.
4. **Subscriptions:** Starting a subscription currently requires the browser flow; agents handle one-time purchases, carts (2–20 one-time prices of one seller), and can list, cancel, or resume existing subscriptions.

## 1. Sign In (First-Party RFC 8628 Device Flow — No SDK Needed)

Required to sell, manage products, check sales, or read purchased deliveries.

1. Start device authorization (`application/x-www-form-urlencoded`):
   - `POST https://402.shop/api/agent/device` with `client_id=<stable-agent-id>&label=<human-readable-name>`.
2. Show `verification_uri_complete` and `user_code` to the user. They open it on `402.shop`, sign in with Tempo ID (which verifies their email and creates an account if needed), verify the code, and click Approve.
3. Poll `POST https://402.shop/api/agent/device/token` (`application/x-www-form-urlencoded`) with:
   - `grant_type=urn:ietf:params:oauth:grant-type:device_code`
   - `device_code=<device_code>`
   - `client_id=<same-client-id>`
   - Wait at least `interval` seconds between polls; on `slow_down`, add 5 seconds. Stop on `access_denied`, `expired_token`, or `invalid_grant`.
4. Read the bearer token from `access_token` in the `200` response. Confirm the session with `GET https://402.shop/api/me` (`canSell`, `storage`).
5. Revoke when finished: `POST https://402.shop/api/auth/logout` (or manage sessions via `GET /api/sessions` / `DELETE /api/sessions/{publicId}`).

## 2. Discover & Buy Digital Products

- **Browse marketplace:** `GET https://402.shop/api/marketplace/products` (optional `?seller=<username>`, `?tag=<tag>`).
- **Inspect offer:** `GET https://402.shop/api/offers/{username}/{slug}` or `GET https://402.shop/api/prices/{priceId}`.
- **Help a person buy in browser (no agent wallet needed):** Send them `https://402.shop/{username}/{slug}` (or cart `https://402.shop/cart/{username}?items=<slug1>&items=<slug2>`). Once paid, your signed-in session immediately sees the purchase in `GET /api/purchases` and delivery at `GET /api/products/{productId}/delivery`.
- **Buy programmatically over HTTP 402 / MPP (one-time or cart):**
  - `POST /api/prices/{priceId}/purchase` (or `POST /api/cart/purchase?priceIds=<id1>,<id2>`) returns `402` with a Tempo MPP challenge (fee-payer sponsored via `methodDetails.feePayer`; self-paid transactions are refused).
  - Sign and retry with `Payment-Authorization`. Paying wallet must already have a 402.shop account with verified email (`403 email_required` before payment otherwise). Poll `202` processing states with the same credential before submitting anything new.

### Autonomous Agent Purchase via Tempo CLI (Verified)

Install the official Tempo CLI (`curl -fsSL https://tempo.com/install | bash`; full wallet setup and diagnostics at `https://tempo.com/skills/wallet/SKILL.md`). Sign in first with the same Tempo ID via RFC 8628 above, set `TOKEN_402` to its `access_token` (ensuring the wallet has a verified-email account on 402.shop), and ensure the wallet holds OUSD so an OUSD-limited key does not attempt a token swap:

1. Authorize a bounded access key once:
   ```bash
   tempo wallet login --no-browser --network mainnet --limit 5:OUSD/1d --expiry 7d --name 402-shop-agent
   ```
   - If this returns `status: existing`, the existing key's limits remain in force and `--limit` was not applied; ask the user before replacing the key with `--force`.
2. Preview cost without spending:
   ```bash
   tempo request --dry-run --network mainnet --payment-intent charge -X POST "https://402.shop/api/prices/<priceId>/purchase"
   ```
3. After explicit user approval, execute the paid HTTP 402 purchase (pass `?order=<id>` when buying for a specific order):
   ```bash
   tempo request --bearer "$TOKEN_402" --max-spend "<approvedAmount>" --network mainnet --payment-intent charge -X POST "https://402.shop/api/prices/<priceId>/purchase"
   ```
   - On HTTP 202 (`processing`), poll the same endpoint with `Authorization: Bearer` (without `Payment-Authorization`) until confirmed.
   - When paid without a valid session, the response carries `deliveryWithheld: true`; sign in with the paying wallet via RFC 8628 and call `GET /api/products/{productId}/delivery` to read the private content and files.

## 3. Sell Digital Products & Check Sales

1. Choose seller handle (once): `PUT /api/me/username` (optional bio: `PUT /api/me/bio`).
2. Create product: `POST /api/products`, then `PATCH /api/products/{productId}` with `descriptionRevision` from `GET`.
3. Upload deliverable files (optional): `POST /api/products/{productId}/files` -> complete upload -> `POST /api/products/{productId}/deliverable`.
4. Add & publish price: `POST /api/products/{productId}/prices` -> `PUT /api/products/{productId}/prices/{priceId}/publication`.
   - Buyers reach `https://402.shop/{username}/{slug}`.
   - Price name, amount, and billing lock on first publication (add a new price to change them).
5. Check sales & orders: `GET /api/sales`, `GET /api/sales/summary`, or `GET /api/orders/{order}?priceId=<priceId>` (when fulfilling from your own app).
