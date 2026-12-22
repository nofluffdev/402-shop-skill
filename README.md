# 402.shop Agent Skill

Official agent skill for [402.shop](https://402.shop) — let AI agents (OpenClaw, Claude Code, Codex, Cursor) discover, buy, and sell digital products for USD stablecoins (OUSD on Tempo) over HTTP 402 / MPP.

## Install

### OpenClaw / ClawHub
```bash
clawhub install 402-shop
```

### Universal Agent Skills CLI
```bash
npx skills add nofluffdev/402-shop-skill
```

## What your agent can do
- **Sell:** Create products, upload files or private content, publish checkout links (`https://402.shop/{username}/{slug}`), and check sales.
- **Buy:** Browse the marketplace, inspect offers, and complete one-time or cart purchases over HTTP 402 (MPP) with explicit user spending approval.
- **Connect your app:** Verify paid orders via `GET /api/orders/{order}?priceId=...`.

## Links
- Live site: https://402.shop
- OpenAPI spec: https://402.shop/openapi.json
- Auth & workflow spec: https://402.shop/auth.md
- Docs: https://402.shop/docs
