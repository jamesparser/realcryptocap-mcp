# Installing RealCryptoCap MCP (for AI agents such as Cline)

RealCryptoCap is a hosted remote MCP server. There is nothing to clone, build or install.

- Endpoint: `https://realcryptocap.com/mcp` (Streamable HTTP)
- Authentication: none for the free tools. RealCryptoCap Pro/Ultra members can optionally add the header `Authorization: Bearer <RealCryptoCap API key>` (key from https://realcryptocap.com/account) to unlock the Top 500 and the Pro datasets.

## Cline

Add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "realcryptocap": {
      "type": "streamableHttp",
      "url": "https://realcryptocap.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

For Pro, add `"headers": { "Authorization": "Bearer YOUR_API_KEY" }` to the server entry. Ask the user for the key; never invent one.

## Check it works

Call `get_crypto_prices` with `{"coins": ["BTC", "ETH"]}` or `get_top_cryptos` with `{"limit": 10}`. Both return live data without a key.

Free tools: get_crypto_prices, get_top_cryptos, get_market_brief, get_crypto_news, get_fear_greed. Pro tools: get_derivatives, get_etf_flows, get_trading_signals, get_global_liquidity, get_stablecoin_supply, get_real_vs_reported_market_cap. All tools are read-only. Market data, not financial advice.
