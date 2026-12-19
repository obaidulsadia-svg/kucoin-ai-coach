# KuCoin AI Trading Coach — Final Demo

## What it does
- Reads public KuCoin hourly candle data for BTC, ETH, SOL, XRP and BNB.
- Shows a basic EMA(9)/EMA(21) plus momentum BUY/SELL/HOLD signal.
- Simulates Spot Buy/Sell and Futures Long/Short at 1x.
- Requires confirmation before each simulated trade.
- Tracks open positions, estimated unrealized P/L, realized P/L, Stop Loss and Take Profit.
- Stores demo state in this browser's localStorage.

## Safety and limitations
- **Demo only.** No private KuCoin endpoint or real order placement exists in this app.
- No API key, API secret, passphrase, or withdrawal permission is required.
- Market data uses a third-party CORS relay (`proxy.cors.dev`) to call KuCoin's public API. Relay availability/privacy is outside this app's control; do not send secrets through it.
- Signals are simplistic indicators, not financial advice and not a promise of profit.
- The daily -5 USDT loss lock is a demo guardrail, not an exchange-side risk limit.
- Browser storage can be cleared; do not treat this as a reliable trading ledger.
- Background tabs may pause timers. Stop/Take Profit checks run only when market data refresh succeeds.
- Futures P/L is a simplified 1x simulation and excludes fees, funding, slippage and liquidation mechanics.

## Deploy on GitHub Pages
Upload/replace `index.html`, `manifest.json`, and `sw.js` in the repository root on branch `main`, then commit. GitHub Pages should be configured to deploy `main` / root. Open the existing GitHub Pages URL and refresh. If an old version remains, clear site data or open in a private tab.
