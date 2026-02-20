# RSI Divergence Scanner (TradingView)

Pine Script indicator that automatically detects and draws regular and hidden RSI divergences on your chart with visual lines and labels.

## Features

- **Regular Divergences** - Bullish (price lower low, RSI higher low) and bearish (price higher high, RSI lower high)
- **Hidden Divergences** - Optional hidden bullish and bearish divergence detection
- **Pivot-Based Detection** - Uses configurable pivot lookback for accurate swing detection
- **RSI Info Table** - Displays current RSI value, zone (overbought/oversold) and scan mode
- **Customizable Colors** - Separate colors for bullish and bearish signals with transparency control

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| RSI Period | 14 | RSI calculation period |
| RSI Source | close | Price source for RSI |
| Pivot Lookback | 5 | Bars to look back for pivot detection |
| Max Bars Between Pivots | 100 | Maximum distance between two pivots |
| Show Bullish | true | Enable bullish divergence detection |
| Show Bearish | true | Enable bearish divergence detection |
| Show Hidden | false | Enable hidden divergence detection |
| Hidden Transparency | 40 | Transparency for hidden divergence lines |

## Installation

1. Open TradingView
2. Go to Pine Script Editor
3. Copy the contents of `rsi-divergence-scanner.pine` and paste it
4. Click "Add to Chart"

## License

MIT License - Free to use, modify and distribute.

## Author

[KruegerAlgorithms](https://kruegeralgorithms.com)
