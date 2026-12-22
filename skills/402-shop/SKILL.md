---
name: 402-shop
description: "Use when browsing, buying, or selling digital products, checking sales/deliveries, or paying HTTP 402/MPP offers on 402.shop (OUSD on Tempo)."
license: MIT-0
compatibility: "Requires HTTPS network access. Optional Tempo CLI (tempo wallet / tempo request) for user-approved HTTP 402 MPP payments."
metadata:
  author: "402.shop"
  version: "0.3.0"
  homepage: "https://402.shop"
---

# 402.shop

Browse, buy, and sell digital products on [402.shop](https://402.shop) using USD stablecoins (OUSD) on Tempo over HTTP 402 / MPP.

- **OAuth metadata (RFC 8414):** `https://402.shop/.well-known/oauth-authorization-server`
- **API specification:** `https://402.shop/openapi.json`
- **Authentication & agent workflow:** `https://402.shop/auth.md`
- **API reference:** `https://402.shop/docs`
- **Pricing:** 5% per sale, no monthly fee, gas sponsored on Tempo (chain `4217`, OUSD `0x20c0000000000000000000006a37da5c996874be`).

## Safety Rules

1. **Explicit spending approval:** Always preview the price first (`GET /api/prices/{priceId}` or `tempo request --dry-run`) and obtain explicit user approval of the exact item(s) and USD amount before paying.
2. **Protect bearer tokens:** Send `Authorization: Bearer <token>` only to `https://402.shop` — never to presigned file upload/download URLs, never print or log tokens, and never place them in URLs.
3. **Revoke long-lived sessions when done:** Agent bearer tokens remain valid for up to 400 days. Revoke temporary sessions with `POST https://402.shop/api/auth/logout` when finished.
4. **Subscriptions:** Starting a subscription requires the browser flow; agents handle one-time purchases, carts (2–20 one-time prices of one seller), and can manage existing subscriptions (`GET /api/subscriptions`, `DELETE /api/subscriptions/{subscriptionId}`, `POST /api/subscriptions/{subscriptionId}/resume`).

## 1. Sign In (First-Party RFC 8628 Device Flow — No SDK Needed)

Required to sell, manage products, check sales/deliveries, or provision an account with a verified email before a wallet's first purchase.

1. Start device authorization (`Content-Type: application/x-www-form-urlencoded`):
   - `POST https://402.shop/api/agent/device` with `client_id=<stable-agent-id>&label=<human-readable-name>`.
2. Show `verification_uri_complete` and `user_code` to the user. They open it on `402.shop`, sign in with Tempo ID (which verifies their email and creates an account if needed), verify the code, and click Approve.
3. Poll `POST https://402.shop/api/agent/device/token` (`Content-Type: application/x-www-form-urlencoded`) with:
   - `grant_type=urn:ietf:params:oauth:grant-type:device_code`
   - `device_code=<device_code>`
   - `client_id=<same-client-id>`
   - Wait at least `interval` seconds between polls. Continue polling on `authorization_pending`. On `slow_down`, increase the polling interval by 5 seconds (or obey the returned `interval` / `Retry-After`). Stop on `access_denied`, `expired_token`, or `invalid_grant`.
4. Read the bearer token from `access_token` in the `200` response. Confirm the session with `GET https://402.shop/api/me` (`canSell`, `storage`, `username`, `address`).
5. Revoke when finished: `POST https://402.shop/api/auth/logout` (or list/revoke selectively via `GET /api/sessions` and `DELETE /api/sessions/{publicId}`).

## 2. Discover & Buy Digital Products

- **Browse marketplace:** `GET https://402.shop/api/marketplace/products` (optional `?q=`, `?seller=<username>`, `?tag=<tag>`, `?payment=once|subscription|all`, `?sort=popular|rated|newest|relevance`, `?content=non-mature|all|mature`, `?page=1`).
  - Each offer's `prices[].id` is the `priceId`; its slug is the last path segment of `prices[].checkoutPath`.
- **Inspect offer:** `GET https://402.shop/api/offers/{username}/{slug}`, `GET https://402.shop/api/prices/{priceId}`, or `GET https://402.shop/api/marketplace/products/{productId}` (full public description).
- **Help a person buy in browser (no agent wallet needed):** Send `https://402.shop/{username}/{slug}` or cart `https://402.shop/cart/{username}?items=<slug1>&items=<slug2>` (optional `&order=<id>&return_url=<url>`). Once paid, your signed-in session immediately sees the purchase in `GET /api/purchases`.
- **Read purchased content & download files:**
  1. `GET https://402.shop/api/products/{productId}/delivery` returns `deliveryHtml`, `versions`, and `files[]` (`id`, `filename`, `size` — metadata only).
  2. For each file, request a 60-second download grant: `GET https://402.shop/api/products/{productId}/delivery/file?fileId=<fileId>` (optional `&versionId=<versionId>`), then `GET <url>` **without** `Authorization: Bearer`.
- **Manage existing subscriptions:** `GET /api/subscriptions`, `DELETE /api/subscriptions/{subscriptionId}` (stops future renewals; access continues through the paid period), `POST /api/subscriptions/{subscriptionId}/resume`.
- **Buy over raw HTTP 402 / MPP (one-time or cart):**
  - `POST /api/prices/{priceId}/purchase` or `POST /api/cart/purchase?priceIds=<id1>,<id2>` (optional `?order=<id>` / `&order=<id>`) returns `402` with a Tempo MPP challenge (fee-payer sponsored via `methodDetails.feePayer`; self-paid transactions are refused).
  - Sign and retry with `Payment-Authorization`. Paying wallet must already have a 402.shop account with verified email (`403 email_required` before payment otherwise).
  - For carts without `order`, if any items are already owned, the server returns `409` with `code: "already_owned"` and `ownedPriceIds` — remove those IDs and re-request (or use `/api/prices/{priceId}/purchase` if 1 remains).
  - Poll `202` processing states before submitting anything new (with a bearer session: POST without `Payment-Authorization`; without a session: resend the exact same `Payment-Authorization`).

### Buying via Tempo CLI

Install the official Tempo CLI (`curl -fsSL https://tempo.com/install | bash`; inspect local flags with `tempo wallet --llms` and `tempo request --help`).

1. **Ensure the buyer has a 402.shop account first:** Sign in via RFC 8628 (Section 1) so the paying wallet has a verified email (prevents `403 email_required`) and confirm the token with `GET /api/me` (an invalid bearer token on `/purchase` is silently treated as anonymous).
2. **Authorize a bounded Tempo access key (non-blocking):**
   - If not logged in yet:
     ```bash
     tempo wallet login --no-browser --no-wait --format json --limit 5:OUSD/1d --expiry 7d --name 402-shop-agent
     ```
     Send `verificationUriComplete` and `userCode` to the user, then finish with `tempo wallet login status --format json`.
   - If already logged in (`login` returns `status: "existing"` and ignores `--limit`/`--expiry`/`--name` unless `--force` is passed), create a dedicated key instead (or check `tempo wallet keys list`; note `keys create` waits for user approval on the device page):
     ```bash
     tempo wallet keys create 402-shop-agent --no-browser --limit 5:OUSD/1d --expiry 7d --format json
     ```
     (Adjust the limit if the approved purchase exceeds `$5`.)
3. **Check OUSD balance (and fund if needed):**
   ```bash
   tempo wallet balance --token OUSD --format json
   # If insufficient, direct the user to fund via: tempo wallet fund
   ```
4. **Preview cost without spending:**
   ```bash
   tempo request --dry-run -X POST "https://402.shop/api/prices/<priceId>/purchase"
   # Or cart (2-20 one-time prices of one seller):
   tempo request --dry-run -X POST "https://402.shop/api/cart/purchase?priceIds=<id1>,<id2>"
   ```
5. **After explicit user approval**, execute the paid HTTP 402 purchase (pass `--bearer "$SHOP_TOKEN"` from an environment variable when signed in with the same wallet to avoid shell history exposure and receive delivery inline with `deliveryWithheld: false`; append `?order=<id>` or `&order=<id>` for a seller order):
   ```bash
   tempo request --key 402-shop-agent --bearer "$SHOP_TOKEN" --max-spend <approved-amount> --network mainnet --payment-intent charge -X POST "https://402.shop/api/prices/<priceId>/purchase"
   # Or cart:
   tempo request --key 402-shop-agent --bearer "$SHOP_TOKEN" --max-spend <approved-amount> --network mainnet --payment-intent charge -X POST "https://402.shop/api/cart/purchase?priceIds=<id1>,<id2>"
   ```
   - Without `--bearer`, the `200` response returns `purchaseId`, `paymentReference`, and `deliveryWithheld: true`; sign in with the paying wallet (Section 1) and read `/api/products/{productId}/delivery` + `/delivery/file?fileId=...`.
   - **On `202` processing or `E_PAYMENT_OUTCOME_UNKNOWN`:** `tempo request` cannot replay an identical `Payment-Authorization` credential. Do **not** blindly rerun a paid `tempo request`; sign in if needed and poll the **same purchase URL** (`/api/prices/{priceId}/purchase` or `/api/cart/purchase?...`) with `Authorization: Bearer $SHOP_TOKEN` and **no** `Payment-Authorization` until it settles. (A purchase missing from `GET /api/purchases` does **not** mean the payment failed — `GET /api/purchases` only lists confirmed purchases.)

## 3. Sell Digital Products & Check Sales

1. **Verify seller eligibility & set handle (once):** Confirm `canSell: true` in `GET /api/me`, then `PUT /api/me/username` with `{"username":"<handle>"}` (locked after first price publication; optional `PUT /api/me/bio` with `{"bio":"..."}`).
2. **Create product:** `POST /api/products` with:
   ```json
   {
     "title": "My Digital Product",
     "description": [{ "type": "paragraph", "content": "What buyers receive." }]
   }
   ```
   - `description` is a BlockNote block array (not a string). To edit later, `GET /api/products/{productId}` and `PATCH /api/products/{productId}` with `title`, `description`, and `descriptionRevision`.
3. **Upload deliverable files (optional, up to 20 per version; upload one at a time — at most 3 pending uploads are allowed at once):**
   - Reserve & get upload URL: `POST /api/products/{productId}/files` with `{"filename": "guide.pdf", "size": 12345}`.
   - Upload exact bytes: `PUT <upload.url>` with all headers from `upload.headers` and **no** `Authorization: Bearer`.
   - Finalize: `POST /api/products/{productId}/files/{fileId}/complete` (empty body for non-images, or `{"width": 1200, "height": 800}` for images).
4. **Save and publish deliverable** (required for buyers to receive content/files on 402.shop; skip only if fulfilling externally):
   - Read current draft revision: `GET /api/products/{productId}/deliverable`.
   - Save draft: `POST /api/products/{productId}/deliverable` with:
     ```json
     {
       "intent": "save",
       "content": [{ "type": "paragraph", "content": "Thanks for buying!" }],
       "fileIds": ["<fileId>"],
       "revision": 0
     }
     ```
   - Publish the exact saved draft using the `revision` returned by save:
     ```json
     {
       "intent": "publish",
       "content": [{ "type": "paragraph", "content": "Thanks for buying!" }],
       "fileIds": ["<fileId>"],
       "revision": 1
     }
     ```
5. **Add & publish price:**
   - Create draft price: `POST /api/products/{productId}/prices` with `{"label": "Standard", "amount": "9.99"}` (`amount` is a decimal string; minimum `"0.25"` one-time, `"1"` recurring with `interval: {"unit": "day" | "week", "count": 1}`).
   - Publish: `PUT /api/products/{productId}/prices/{priceId}/publication` with `{"published": true}`.
   - Buyers reach `https://402.shop/{username}/{slug}`. Name, amount, and billing lock on first publication (add a new price to change them).
6. **List on the marketplace & add tags (optional):** `marketplace` defaults to `false` on new prices. To list publicly or set `tags`/`nsfw`, read `GET /api/products/{productId}/editor` and send back the **entire** `GET` body to `PUT /api/products/{productId}/editor` with your edits (including `title`, `description`, `delivery`, `fileIds`, all revisions, and the complete `prices` array), removing only the read-only `locked` and `checkoutPath` fields on each price. **Any never-published price omitted from `prices` is deleted.**
7. **Check sales & verify external orders:**
   - `GET /api/sales` and `GET /api/sales/summary`.
   - Single-price order: `GET /api/orders/{order}?priceId=<priceId>`.
   - Cart order: `GET /api/orders/{order}?priceIds=<id1>,<id2>` (`?priceId=` on a cart order returns `409`).
