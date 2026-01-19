# TradingView Portfolio Setup Guide for Pairs Trading

This guide explains how to set up the Grok Pairs Trading Engine to execute true pairs trades (long one asset, short another) using TradingView's Portfolio feature.

## Overview

Pine Script strategies can only trade the chart symbol directly. To execute a true pairs trade, you need to run **two instances** of the strategy:
- One instance on the **LONG** symbol chart (goes long)
- One instance on the **SHORT** symbol chart (goes short)

Both strategies coordinate by tracking the same spread and using the same `TRADE_ID`.

## Step-by-Step Setup

### Step 1: Open the Long Symbol Chart
1. In TradingView, open a chart for your **LONG** symbol (e.g., `BINANCE:SOLUSDT`)
2. Set your desired timeframe (e.g., 1D, 4H, etc.)

### Step 2: Add Strategy - Long Leg
1. Click "Pine Editor" at the bottom of TradingView
2. Paste the strategy code
3. Click "Add to Chart"
4. In the strategy settings (click the strategy name in the indicator list):
   - Set **STRATEGY_MODE** = `"Long"`
   - Set **TRADE_ID** = Your trade ID (e.g., `"SOL_ETH_2026W03"`)
   - Set **LONG_SYMBOL** = Your long symbol (e.g., `"BINANCE:SOLUSDT"`)
   - Set **SHORT_SYMBOL** = Your short symbol (e.g., `"BINANCE:ETHUSDT"`)
   - Set **TARGET_SPREAD_PCT** = Your target (e.g., `8.0`)
   - Set **STOP_SPREAD_PCT** = Your stop (e.g., `-4.0`)
   - Set **MAX_HOLD_DAYS** = Maximum hold period (e.g., `7`)
   - Set **Long Leg %** = Position size for long leg (e.g., `50.0`)
   - Set **ENABLE_TRADE** = `true`

### Step 3: Open the Short Symbol Chart
1. Open a **new tab** in TradingView
2. Open a chart for your **SHORT** symbol (e.g., `BINANCE:ETHUSDT`)
3. Use the **same timeframe** as the long chart

### Step 4: Add Strategy - Short Leg
1. Click "Pine Editor" in this new tab
2. Paste the **same strategy code**
3. Click "Add to Chart"
4. In the strategy settings:
   - Set **STRATEGY_MODE** = `"Short"` ⚠️ **IMPORTANT: This must be "Short"**
   - Set **TRADE_ID** = **EXACTLY THE SAME** as the long leg (e.g., `"SOL_ETH_2026W03"`)
   - Set **LONG_SYMBOL** = Same as long leg (e.g., `"BINANCE:SOLUSDT"`)
   - Set **SHORT_SYMBOL** = Same as long leg (e.g., `"BINANCE:ETHUSDT"`)
   - Set **TARGET_SPREAD_PCT** = Same as long leg (e.g., `8.0`)
   - Set **STOP_SPREAD_PCT** = Same as long leg (e.g., `-4.0`)
   - Set **MAX_HOLD_DAYS** = Same as long leg (e.g., `7`)
   - Set **Short Leg %** = Position size for short leg (e.g., `50.0`)
   - Set **ENABLE_TRADE** = `true`

### Step 5: View Portfolio Results
1. Click on the **Strategy Tester** tab (at the bottom)
2. You'll see results for the current chart's strategy
3. To see **combined portfolio results**:
   - TradingView will automatically combine strategies when they share the same settings
   - Or use TradingView's Portfolio feature (if available in your plan)

## Important Notes

### ⚠️ Critical Settings That Must Match:
- **TRADE_ID**: Must be **identical** on both instances
- **LONG_SYMBOL**: Must match on both instances
- **SHORT_SYMBOL**: Must match on both instances
- **TARGET_SPREAD_PCT**: Must match on both instances
- **STOP_SPREAD_PCT**: Must match on both instances
- **MAX_HOLD_DAYS**: Must match on both instances
- **Timeframe**: Should be the same on both charts

### ✅ Settings That Should Differ:
- **STRATEGY_MODE**: `"Long"` on long chart, `"Short"` on short chart
- **Long Leg %** vs **Short Leg %**: Can be different based on your sizing

## How It Works

1. Both strategy instances track the **same spread** between the two symbols
2. When entry conditions are met:
   - Long chart strategy → Goes **LONG** on the long symbol
   - Short chart strategy → Goes **SHORT** on the short symbol
3. Both strategies monitor the spread and exit when:
   - Target spread is reached
   - Stop spread is hit
   - Maximum hold days is reached
4. Both strategies exit simultaneously when any exit condition is met

## Troubleshooting

### Strategies Not Coordinating?
- Verify `TRADE_ID` is **exactly the same** (case-sensitive)
- Check that both charts are on the same timeframe
- Ensure both strategies have `ENABLE_TRADE = true`

### Only One Strategy Executing?
- Check that you're viewing the correct symbol chart for each strategy mode
- Verify price data is available for both symbols
- Check that `strategy.position_size == 0` condition is met (no existing positions)

### Portfolio View Not Showing Combined Results?
- Some TradingView plans may have limited portfolio features
- You can manually track combined P&L by adding the results from both strategies
- Consider using TradingView's Portfolio feature (Premium/Pro plans)

## Example Configuration

**Long Chart (BINANCE:SOLUSDT):**
```
STRATEGY_MODE: "Long"
TRADE_ID: "SOL_ETH_2026W03"
LONG_SYMBOL: "BINANCE:SOLUSDT"
SHORT_SYMBOL: "BINANCE:ETHUSDT"
TARGET_SPREAD_PCT: 8.0
STOP_SPREAD_PCT: -4.0
MAX_HOLD_DAYS: 7
Long Leg %: 50.0
ENABLE_TRADE: true
```

**Short Chart (BINANCE:ETHUSDT):**
```
STRATEGY_MODE: "Short"
TRADE_ID: "SOL_ETH_2026W03"  ← MUST MATCH
LONG_SYMBOL: "BINANCE:SOLUSDT"  ← MUST MATCH
SHORT_SYMBOL: "BINANCE:ETHUSDT"  ← MUST MATCH
TARGET_SPREAD_PCT: 8.0  ← MUST MATCH
STOP_SPREAD_PCT: -4.0  ← MUST MATCH
MAX_HOLD_DAYS: 7  ← MUST MATCH
Short Leg %: 50.0
ENABLE_TRADE: true
```

## Next Steps

Once both strategies are running:
1. Monitor both charts to see entry/exit signals
2. Check the Strategy Tester for performance metrics
3. Set up alerts if you want notifications when trades execute
4. Adjust position sizing based on your risk management
