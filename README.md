# RealCryptoCap MCP

Live cryptocurrency market data for AI assistants and agents, from [RealCryptoCap](https://realcryptocap.com).

- **Live prices** with HTX as the primary price source: price, real market cap rank, market cap, 24h change, 24h high/low and volume
- **Comparisons** of up to 20 coins in one request
- **Real market cap rankings**: native cryptocurrencies ranked on their own, with stablecoins, wrapped and staked receipts and tokenized assets listed separately
- **Market brief**: RealCryptoCap's AI 24h analysis with bias and key BTC levels, biggest movers and headlines
- **Crypto news** headlines with source and link
- **Pro datasets**: Fear & Greed, derivatives (funding rates, open interest, long/short), spot BTC and ETH ETF flows, RealCryptoCap trading signals, global liquidity, stablecoin supply, real vs reported market cap

| | Free | Pro / Ultra |
|---|---|---|
| Prices, rankings, comparisons | Top 50 | Top 500 |
| Market brief and headlines | ✓ | ✓ |
| Fear & Greed, derivatives, ETF flows, signals, liquidity, stablecoins | | ✓ |
| Requests per minute | 20 | 300 |

Plans: [realcryptocap.com/api](https://realcryptocap.com/api) (card or crypto checkout). Pro and Ultra include the full RealCryptoCap site: Market Data terminal, Quant Agent, REST API and CLI.

## Connect

**Server URL:** `https://realcryptocap.com/mcp` (Streamable HTTP). Works with no sign-in on the free tier. Pro members add the header `Authorization: Bearer <your RealCryptoCap API key>` (from [realcryptocap.com/account](https://realcryptocap.com/account)).

**Sign-in URL:** `https://realcryptocap.com/mcp/auth` asks you to sign in with your RealCryptoCap account (OAuth), used by Claude and ChatGPT.

- **Claude:** add RealCryptoCap from the Connectors directory, or Settings → Connectors → Add custom connector with the sign-in URL.
- **Claude Code / Grok Build:** install this repo as a plugin, or `claude mcp add --transport http realcryptocap https://realcryptocap.com/mcp`.
- **Kiro:** [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=realcryptocap&config=%7B%22url%22%3A%22https%3A//realcryptocap.com/mcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)
- **Antigravity:** `agy plugin install https://github.com/jamesparser/realcryptocap-mcp`
- **Gemini CLI:** `gemini extensions install https://github.com/jamesparser/realcryptocap-mcp`
- **Cursor, VS Code, Windsurf, Hermes, OpenClaw and other MCP clients:**

```json
{
  "mcpServers": {
    "realcryptocap": {
      "url": "https://realcryptocap.com/mcp",
      "headers": { "Authorization": "Bearer rci_YOUR_KEY" }
    }
  }
}
```

Official MCP Registry name: `com.realcryptocap/realcryptocap`.

## Tools (all read-only)

`get_crypto_prices`, `get_top_cryptos`, `get_market_brief`, `get_crypto_news`, `get_fear_greed`, `get_derivatives`, `get_etf_flows`, `get_trading_signals`, `get_global_liquidity`, `get_stablecoin_supply`, `get_real_vs_reported_market_cap`

## Network and credentials

- The only network endpoint is `https://realcryptocap.com/mcp` (or `/mcp/auth`). Requests go to realcryptocap.com only.
- The only credential is your optional RealCryptoCap API key (or OAuth sign-in), sent to realcryptocap.com.
- No local code runs: this repo contains configuration and a usage skill only.

## Support and privacy

- Support: [contact@realcryptocap.com](mailto:contact@realcryptocap.com)
- Privacy policy and terms: [realcryptocap.com/legal](https://realcryptocap.com/legal)

Market data, not financial advice. MIT licensed.
