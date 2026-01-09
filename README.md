# Funding Rate Arbitrage Monitor

A real-time dashboard for monitoring funding rate arbitrage opportunities between **Hyperliquid** and **Variational Omni** perpetual exchanges.

![Dashboard Preview](preview.png)

## 🚀 Live Demo

**[Launch Dashboard](https://andyc1050.github.io/funding-rate-arbitrage/)**

## ✨ Features

### Opportunities Tab
- **Real-time funding rates** from both exchanges
- **Arbitrage opportunity detection** with configurable APR threshold
- **Strategy recommendations** (which side to short/long)
- **Daily PnL estimates** per $1,000 position
- **Search & filter** by symbol
- Auto-refresh every 60 seconds

### Portfolio Tab
- **Track arbitrage positions** with position size and direction
- **Live P&L calculations** based on current funding rates
- **Manual rate override** - input actual rates if API data differs
- **Funding collection tracking** - log actual funding received
- **Persistent storage** - positions saved in browser localStorage

## 📊 How Funding Rate Arbitrage Works

Funding rates are periodic payments between long and short traders on perpetual futures. When rates differ between exchanges, you can profit by:

1. **Short** the exchange with the higher funding rate (receive funding)
2. **Long** the exchange with the lower funding rate (pay less funding)
3. **Net profit** = rate difference (delta-neutral, no directional risk)

### Example
| Exchange | BTC Funding Rate (APR) |
|----------|------------------------|
| Hyperliquid | +15% |
| Variational | +5% |

**Strategy:** Short BTC on Hyperliquid, Long BTC on Variational
**Net Yield:** ~10% APR (before fees)

## 🏦 Exchange Details

### Hyperliquid
- Funding paid every **1 hour**
- Max rate: 4% per hour
- Trading fees: ~0.02-0.05%
- [app.hyperliquid.xyz](https://app.hyperliquid.xyz)

### Variational Omni
- Funding varies: **1-8 hours** by asset
- Max rate: 2% per hour
- **Zero trading fees** ✨
- [omni.variational.io](https://omni.variational.io)

## 🛠️ Installation

### Option 1: Use GitHub Pages (Recommended)
Simply visit the live demo link above - no installation needed!

### Option 2: Run Locally
1. Download `index.html`
2. Open in any modern browser
3. That's it! (No server required)

## ⚠️ Risk Warning

Funding rate arbitrage involves risks including:

- **Price divergence** between venues
- **Execution slippage** when entering/exiting
- **Liquidation risk** if using leverage
- **Funding rate changes** between payments
- **Smart contract risk** (Variational is DeFi-based)
- **API data discrepancies** - always verify rates on the actual platforms

**Always use proper position sizing and never risk more than you can afford to lose. This tool is for educational purposes only and is not financial advice.**

## 🔧 Technical Notes

- Built with React (via CDN, no build step required)
- Uses [corsproxy.io](https://corsproxy.io) to handle CORS restrictions
- Data fetched from public APIs:
  - Hyperliquid: `api.hyperliquid.xyz/info`
  - Variational: `omni-client-api.prod.ap-northeast-1.variational.io/metadata/stats`

### Known Limitations
- Variational API rates may not exactly match app display for some assets
- Use the rate override feature in Portfolio to input actual rates when needed

## 📝 License

MIT License - feel free to use, modify, and distribute.

## 🤝 Contributing

Contributions welcome! Please feel free to submit issues or pull requests.

## 📧 Contact

[Your contact info or GitHub profile]

---

**Disclaimer:** This tool is provided as-is for educational purposes. Always do your own research and verify data directly on the exchanges before trading.
