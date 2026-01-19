# Grok Prompt Template for Weekly Pair Trades

```
TRADE_ID: [Long_leg]_[Short_leg]_[date]
LONG_SYMBOL: [EXCHANGE]:[Long_pair w/ Stable]
SHORT_SYMBOL: [EXCHANGE]:[Short_pair w/ Stable]
TARGET_SPREAD_PCT: [X]
STOP_SPREAD_PCT: [-Y]
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true
```

## Recommended Grok Prompt

```
Analyze crypto relative-value opportunities for the next 7 days based on [X data].

Return up to 2 pair trades using the following exact format.

Use liquid majors. Include target spread %, stop %, and max hold days.

Do NOT include commentary. Use this format for the output:

TRADE_ID: [Long_leg]_[Short_leg]_[date]
LONG_SYMBOL: [EXCHANGE]:[Long_pair w/ Stable]
SHORT_SYMBOL: [EXCHANGE]:[Short_pair w/ Stable]
TARGET_SPREAD_PCT: [X]
STOP_SPREAD_PCT: [-Y]
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true

Example:

TRADE_ID: SOL_ETH_2026W03
LONG_SYMBOL: BINANCE:SOLUSDT
SHORT_SYMBOL: BINANCE:ETHUSDT
TARGET_SPREAD_PCT: 8.0
STOP_SPREAD_PCT: -4.0
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true
```




## Optional: Enhanced Format (with Position Sizing)

If you want Grok to suggest position sizing allocations (defaults to 50/50 if not provided):

```
TRADE_ID: [Long_leg]_[Short_leg]_[date]
LONG_SYMBOL: [EXCHANGE]:[Long_pair w/ Stable]
SHORT_SYMBOL: [EXCHANGE]:[Short_pair w/ Stable]
TARGET_SPREAD_PCT: [X]
STOP_SPREAD_PCT: [-Y]
MAX_HOLD_DAYS: 7
LONG_LEG_PCT: [optional, default 50.0]
SHORT_LEG_PCT: [optional, default 50.0]
ENABLE_TRADE: true
```

## Field Requirements

### TRADE_ID
- Format: `[Long_leg]_[Short_leg]_[date]`
- Must be unique per trade
- Example: `SOL_ETH_2026W03`, `BTC_ETH_2026W04`
- **Critical**: Must match exactly on both strategy instances (long and short charts)

### LONG_SYMBOL
- Format: `[EXCHANGE]:[SYMBOL]`
- Must be a valid TradingView symbol
- Should be paired with a stablecoin (USDT, USDC, etc.)
- Example: `BINANCE:SOLUSDT`, `COINBASE:BTCUSD`

### SHORT_SYMBOL
- Format: `[EXCHANGE]:[SYMBOL]`
- Must be a valid TradingView symbol
- Should be paired with a stablecoin (USDT, USDC, etc.)
- Example: `BINANCE:ETHUSDT`, `COINBASE:ETHUSD`

### TARGET_SPREAD_PCT
- Type: Float (decimal number)
- Positive value (e.g., `8.0` means 8% spread increase target)
- Represents the % change in spread ratio to take profit
- Example: `8.0`, `10.5`, `12.0`

### STOP_SPREAD_PCT
- Type: Float (decimal number)
- Negative value (e.g., `-4.0` means 4% spread decrease stop)
- Represents the % change in spread ratio to stop loss
- Example: `-4.0`, `-5.5`, `-6.0`

### MAX_HOLD_DAYS
- Type: Integer
- Maximum number of days to hold the position
- Default: `7` (as per your requirement)
- Example: `7`, `10`, `14`

### ENABLE_TRADE
- Type: Boolean
- Set to `true` to enable automatic trading
- Set to `false` to disable (for testing/analysis only)
- Always: `true` for live trades

## What Grok Does NOT Need to Provide

- **STRATEGY_MODE**: This is set manually when adding the strategy to charts
  - Set to `"Long"` on the long symbol chart
  - Set to `"Short"` on the short symbol chart
- **Position Sizing**: Optional, defaults to 50/50 if not specified

## Validation Checklist

Before using Grok's output, verify:

- [ ] TRADE_ID follows format: `[LONG]_[SHORT]_[DATE]`
- [ ] LONG_SYMBOL is valid TradingView format: `EXCHANGE:SYMBOL`
- [ ] SHORT_SYMBOL is valid TradingView format: `EXCHANGE:SYMBOL`
- [ ] TARGET_SPREAD_PCT is positive number
- [ ] STOP_SPREAD_PCT is negative number
- [ ] MAX_HOLD_DAYS is positive integer
- [ ] ENABLE_TRADE is `true` or `false`
- [ ] Both symbols are liquid majors with stablecoin pairs

## Example Output from Grok

```
TRADE_ID: BTC_ETH_2026W04
LONG_SYMBOL: BINANCE:BTCUSDT
SHORT_SYMBOL: BINANCE:ETHUSDT
TARGET_SPREAD_PCT: 6.5
STOP_SPREAD_PCT: -3.5
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true

TRADE_ID: SOL_AVAX_2026W04
LONG_SYMBOL: BINANCE:SOLUSDT
SHORT_SYMBOL: BINANCE:AVAXUSDT
TARGET_SPREAD_PCT: 9.0
STOP_SPREAD_PCT: -4.5
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true
```

## Quick Copy-Paste Template

```
Analyze crypto relative-value opportunities for the next 7 days based on [YOUR DATA SOURCE].

Return up to 2 pair trades using the following exact format.

Use liquid majors. Include target spread %, stop %, and max hold days.

Do NOT include commentary. Use this format for the output:

TRADE_ID: [Long_leg]_[Short_leg]_[date]
LONG_SYMBOL: [EXCHANGE]:[Long_pair w/ Stable]
SHORT_SYMBOL: [EXCHANGE]:[Short_pair w/ Stable]
TARGET_SPREAD_PCT: [X]
STOP_SPREAD_PCT: [-Y]
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true

Example:

TRADE_ID: SOL_ETH_2026W03
LONG_SYMBOL: BINANCE:SOLUSDT
SHORT_SYMBOL: BINANCE:ETHUSDT
TARGET_SPREAD_PCT: 8.0
STOP_SPREAD_PCT: -4.0
MAX_HOLD_DAYS: 7
ENABLE_TRADE: true
```
