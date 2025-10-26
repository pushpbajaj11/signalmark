# Trading Strategies Integration

This project now includes 7 trading strategies converted from PineScript to TypeScript:

## Available Strategies

### 1. PPT (Pivot Point Trading) - Long
- **Entry**: First 5-min candle (9:15-9:20) that is bullish AND (marubozu OR paper-umbrella)
- **Conditions**: Candle low >= bottom CPR, close > top CPR, gap <= 24 pts
- **Stop**: Top CPR
- **Target**: Entry + 3x risk

### 2. PPT Short
- **Entry**: First 5-min candle (9:15-9:20) that is bearish AND (marubozu OR inverted paper umbrella)
- **Conditions**: Candle high <= top CPR, close < bottom CPR, gap <= 24 pts
- **Stop**: Bottom CPR
- **Target**: Entry - 3x risk

### 3. Entry/Exit Signal Block
- **Entry**: After finding first bullish candle (>50 pts), retrace to first low + tolerance, then small bullish confirmation
- **Conditions**: Retrace within 10 pts of first candle low, confirmation candle <= 24 pts range
- **Stop**: Confirmation candle low - 2 pts buffer
- **Target**: Entry + 3x risk

### 4. GCR-EMA20 (Long)
- **Entry**: After 10:15 high breakout, bullish candle with low <= EMA20 + 0.5 pts
- **Conditions**: First candle bullish, breakout confirmed, candle range <= 24 pts
- **Stop**: Entry candle low - 2 pts buffer
- **Target**: Entry + 3x risk

### 5. GCR-EMA20 Short
- **Entry**: After 10:15 low breakdown, bearish candle with high >= EMA20 - 0.5 pts
- **Conditions**: First candle bearish, breakdown confirmed, re-entry after exit
- **Stop**: Entry candle high + 2 pts buffer
- **Target**: Entry - 3x risk
- **Special**: Late long entry after 2:00 PM if bullish close > EMA + 12 pts

### 6. G4 Range Breakout
- **Entry**: Breakout of 9:15-10:15 range (if range < 60 pts)
- **Conditions**: Close > range high (long) or close < range low (short)
- **Stop**: Range low - 2 pts (long) or range high + 2 pts (short)
- **Target**: Entry + 3x risk (long) or Entry - 3x risk (short)

### 7. GCR-OVERDRIVE-LONG
- **Entry**: First 5-min candle (9:15-9:20) that is bullish AND (marubozu OR paper umbrella)
- **Conditions**: Close > previous day high, close > R1 level, gap to R1 <= 24 pts
- **Stop**: R1 level - 4 pts buffer
- **Target**: Entry + 3x risk

## How to Use

1. **Load Data**: Upload your CSV file with OHLCV data
2. **Enable Strategies**: Click the "Strategies" button in the toolbar
3. **Configure**: Adjust parameters for each strategy (reward multiplier, stop buffer, etc.)
4. **Monitor**: View real-time signals and statistics in the strategy panel
5. **Analyze**: Check signal performance and adjust settings as needed

## Strategy Panel Features

- **Real-time Analysis**: Strategies run automatically on your data
- **Configurable Parameters**: Adjust risk/reward ratios, stop buffers, and entry limits
- **Signal Statistics**: Track total signals, active trades, targets hit, and stops hit
- **Recent Signals**: View the latest 10 signals with entry/exit details
- **Strategy Toggle**: Enable/disable individual strategies

## Data Requirements

- **OHLCV Data**: Open, High, Low, Close, Volume
- **Time Series**: Data should be in chronological order
- **Timeframe**: Optimized for 5-minute candles
- **CPR Data**: Automatically calculated from daily OHLC

## Technical Notes

- All strategies use IST timezone (GMT+5:30)
- Entry windows are typically 9:15-9:20 for first candle strategies
- Exit monitoring continues throughout the trading session
- Risk management is built into each strategy
- Signals are generated in real-time as data is processed

## Future Enhancements

- Chart integration for visual signal display
- Backtesting capabilities
- Performance analytics
- Custom strategy builder
- Alert system for new signals
