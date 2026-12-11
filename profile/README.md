<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="RouterHouse. One order. Every venue compared." src="./banner-dark.svg" width="100%">
</picture>

**RouterHouse is a swap router for developers.** Send one request and get a route that compares every venue we serve on that chain, ranked on what you receive after network fees, plus an order your user signs in their own wallet.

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

npm packages and hosted SDK builds: coming soon. The OpenAPI 3.1 spec is at [api.routerhouse.xyz/openapi.json](https://api.routerhouse.xyz/openapi.json).

### Links

| | |
|---|---|
| <img src="./icons/site.svg" width="16" height="16" alt=""> [routerhouse.xyz](https://routerhouse.xyz) | <img src="./icons/app.svg" width="16" height="16" alt=""> [App and dashboard](https://app.routerhouse.xyz/dashboard/) |
| <img src="./icons/docs.svg" width="16" height="16" alt=""> [Docs](https://docs.routerhouse.xyz/) | <img src="./icons/api.svg" width="16" height="16" alt=""> [API reference](https://docs.routerhouse.xyz/api-reference/) |
| <img src="./icons/venues.svg" width="16" height="16" alt=""> [Venues](https://app.routerhouse.xyz/venues/) | <img src="./icons/list.svg" width="16" height="16" alt=""> [List your venue](https://app.routerhouse.xyz/list/) |
| <img src="./icons/pricing.svg" width="16" height="16" alt=""> [Pricing](https://app.routerhouse.xyz/pricing/) | <img src="./icons/status.svg" width="16" height="16" alt=""> [Status](https://status.routerhouse.xyz/) |

### Community

<p>
  <img src="./social/telegram.svg" width="16" height="16" alt=""> <a href="https://t.me/Router_House">Telegram: news</a> &nbsp;
  <img src="./social/telegram.svg" width="16" height="16" alt=""> <a href="https://t.me/routerhousebot">Telegram bot</a>
</p>

<!--
X: switch on once the account exists and is confirmed as RouterHouse's own.
-->


### Chains

<p>
  <img src="./chains/base.svg" width="20" height="20" alt=""> Base ·
  <img src="./chains/bnb.svg" width="20" height="20" alt=""> BNB Chain ·
  <img src="./chains/robinhood.svg" width="20" height="20" alt=""> Robinhood Chain ·
  <img src="./chains/elysium.svg" width="20" height="20" alt=""> Kinetiq Elysium ·
  Anubis ·
  <img src="./chains/solana.svg" width="20" height="20" alt=""> Solana
</p>

### What it does today

- **Every venue compared.** Each quote lists the venues it checked and how each one compares with the chosen route.
- **Ranked on what you receive.** Routes are ranked on the amount out minus that route's network fee.
- **Fair-price check.** Each quote is compared with an independent price, and a route too far from it is refused.
- **Token safety check.** Transfer tax, blocked sells and thin liquidity are flagged before signing.
- **Your user signs.** Orders come back as unsigned transactions, simulated first. Approvals are exact and end with the swap.
- **Webhooks.** Signed `order.filled`, `order.failed` and `order.expired` events.
- **Tokenised stocks.** Stock token quotes and orders on Robinhood Chain, BNB Chain and Base, with a reference-price guard.
- **Free to integrate.** One Gully RPC key for RPC, the Chain API and the router.
- **Telegram bot.** Quotes and alerts (opening soon).

Venues can apply to be routed: [list your venue](https://app.routerhouse.xyz/list/). Paying never changes routes.

---

<a href="https://gullylabs.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./powered-by-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./powered-by-light.svg">
    <img alt="Built by Gully Labs" src="./powered-by-light.svg" height="44">
  </picture>
</a>

Built by [Gully Labs](https://gullylabs.xyz). Security reports: [team@gullylabs.xyz](mailto:team@gullylabs.xyz).
