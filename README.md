# 402.shop Agent Skill

Official agent skill for [402.shop](https://402.shop) — let AI agents (Claude Code, Codex, Cursor, OpenClaw) discover, buy, and sell digital products for USD stablecoins (OUSD on Tempo) over HTTP 402 / MPP.

## Install

### Direct from 402.shop (Agent Skills Discovery)
```bash
npx skills add https://402.shop
```

### Universal Agent Skills CLI (GitHub)
```bash
npx skills add nofluffdev/402-shop-skill
```

### OpenClaw / ClawHub
```bash
openclaw skills install @nofluffdev/402-shop
# or via standalone ClawHub CLI:
clawhub install 402-shop
```

## What your agent can do
- **Sell:** Create products, upload files or private content, save & publish deliverables, publish checkout links (`https://402.shop/{username}/{slug}`), list on the marketplace, and check sales.
- **Buy:** Browse the marketplace, inspect offers, complete user-approved one-time or cart purchases over HTTP 402 (MPP), download purchased files, and manage existing subscriptions.
- **Connect your app:** Verify paid single-price orders via `GET /api/orders/{order}?priceId=<priceId>` or cart orders via `GET /api/orders/{order}?priceIds=<id1>,<id2>`.

## Links
- Live site: https://402.shop
- Agent skills discovery index: https://402.shop/.well-known/agent-skills/index.json
- OpenAPI spec: https://402.shop/openapi.json
- Auth & workflow spec: https://402.shop/auth.md
- LLMs index: https://402.shop/llms.txt
- Docs: https://402.shop/docs
