# Strategy

Conservative trend following across ETH, SOL and RAY against BTC.

- Wait for enough 15-minute history, then compare fast and slow exponential averages.
- Require positive 48-candle momentum and a volatility-adjusted trend score before buying.
- Buy only 25–35% of total holdings and cap total exposure.
- Simulate next-open fills and the 0.3% fee internally because the protocol sends candles only.
- Exit on a trailing stop, an entry stop, or a clear fast/slow trend break.
- Cool down after an exit before re-entering the same asset.

The aim is to keep BTC and limit worst drawdown rather than trade every move.
