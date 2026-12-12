<!-- Art: made by routerhouse-sdk tools/brand/github.mjs (brand/github), copied into ./art. -->
<a href="https://routerhouse.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./art/org-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="./art/org-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./art/org-dark.svg">
    <img alt="RouterHouse by Gully Core. One swap API. Every venue compared. Quotes, unsigned orders and webhooks on six chains. Your user signs in their own wallet." src="./art/org-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://routerhouse.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/website-dark.svg"><img alt="Website: routerhouse.xyz" src="./art/buttons/website-light.svg" height="40"></picture></a>
  <a href="https://app.routerhouse.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/app-dark.svg"><img alt="Open the app" src="./art/buttons/app-light.svg" height="40"></picture></a>
  <a href="https://docs.routerhouse.xyz/"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/docs-dark.svg"><img alt="Docs" src="./art/buttons/docs-light.svg" height="40"></picture></a>
  <a href="https://docs.routerhouse.xyz/api-reference/"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/api-dark.svg"><img alt="API reference" src="./art/buttons/api-light.svg" height="40"></picture></a>
  <a href="https://status.routerhouse.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/status-dark.svg"><img alt="Status" src="./art/buttons/status-light.svg" height="40"></picture></a>
  <a href="https://x.com/RouterHouse"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/x-dark.svg"><img alt="RouterHouse on X" src="./art/buttons/x-light.svg" height="40"></picture></a>
  <a href="https://t.me/Router_House"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/telegram-dark.svg"><img alt="Telegram channel" src="./art/buttons/telegram-light.svg" height="40"></picture></a>
  <a href="https://t.me/routerhousebot"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/bot-dark.svg"><img alt="Telegram bot" src="./art/buttons/bot-light.svg" height="40"></picture></a>
  <a href="https://discord.gg/nN5ZBJpZVm"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/discord-dark.svg"><img alt="RouterHouse on Discord" src="./art/buttons/discord-light.svg" height="40"></picture></a>
  <a href="https://medium.com/@routerhouse"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/medium-dark.svg"><img alt="RouterHouse on Medium" src="./art/buttons/medium-light.svg" height="40"></picture></a>
  <a href="https://www.facebook.com/routerhouseapp/"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/facebook-dark.svg"><img alt="RouterHouse on Facebook" src="./art/buttons/facebook-light.svg" height="40"></picture></a>
  <a href="https://github.com/routerhouse"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/github-dark.svg"><img alt="RouterHouse on GitHub" src="./art/buttons/github-light.svg" height="40"></picture></a>
  <a href="https://www.npmjs.com/org/routerhouse"><picture><source media="(prefers-color-scheme: dark)" srcset="./art/buttons/npm-dark.svg"><img alt="npm: soon, nothing is published yet" src="./art/buttons/npm-light.svg" height="40"></picture></a>
</p>

**RouterHouse is a swap router for developers.** Send one request and get a route that compares every venue we serve on that chain, ranked on what you receive after network fees, plus an order your user signs in their own wallet.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./art/how-it-works-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="./art/how-it-works-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./art/how-it-works-dark.svg">
  <img alt="How RouterHouse works: 1 your app asks for a quote, 2 RouterHouse compares every venue on the chain ranked after fees, 3 you get one unsigned order simulated first, 4 your user signs in their own wallet." src="./art/how-it-works-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./art/chains-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="./art/chains-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./art/chains-dark.svg">
  <img alt="Live on six chains: Base, BNB Chain, Robinhood Chain, Kinetiq Elysium, Solana, Anubis." src="./art/chains-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="./art/features-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="./art/features-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./art/features-dark.svg">
  <img alt="What RouterHouse does today: every venue compared, ranked on what you receive after fees, price and token checks, your user signs, webhooks, free to integrate." src="./art/features-light.svg" width="100%">
</picture>

### Quick start

Ask for a quote. No key is needed to try it (keyless calls are rate limited per IP address).

```bash
# 0.01 ETH to USDC on Base
curl "https://api.routerhouse.xyz/v1/quote?chainId=8453&inputToken=0x0000000000000000000000000000000000000000&outputToken=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913&amount=10000000000000000"
```

The answer holds the chosen route, `venues[]` (every venue compared, sorted on `netOutAmount`), a fair-price check and a token safety check. Build the transaction with `GET /v1/order` and the same parameters plus `taker`. Your user's wallet signs it; RouterHouse never holds keys or funds.

```bash
# The chains and venues served today
curl https://api.routerhouse.xyz/v1/chains
```

SDKs, CLI, widget and starters: [routerhouse-sdk](https://github.com/routerhouse/routerhouse-sdk) (npm packages: soon, nothing is published yet). Swap apps you can copy (template repo): [examples](https://github.com/routerhouse/examples). The OpenAPI 3.1 spec is at [api.routerhouse.xyz/openapi.json](https://api.routerhouse.xyz/openapi.json).

Also today: tokenised stock quotes and orders on Robinhood Chain, BNB Chain and Base with a reference-price guard, and the [Telegram bot](https://t.me/routerhousebot) for quotes. Venues can apply to be routed: [list your venue](https://app.routerhouse.xyz/list/). Paying never changes routes.

---

<a href="https://gullylabs.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./powered-by-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./powered-by-light.svg">
    <img alt="Built by Gully Labs" src="./powered-by-light.svg" height="44">
  </picture>
</a>

Built by [Gully Labs](https://gullylabs.xyz). Security reports: [team@gullylabs.xyz](mailto:team@gullylabs.xyz).
