# Advanced MTF Multi EMA/SMA Suite

A streamlined Pine Script v6 indicator for tracking higher-timeframe trend data without cluttering your chart with multiple separate indicators. It consolidates **10 moving averages (5 EMAs and 5 SMAs)** into a single tool using TradingView's native multi-timeframe menu[cite: 24].

## Features
- **10-in-1 Design:** Includes 5 EMAs and 5 SMAs, each with its own toggle so you only show what you need[cite: 24].
- **Native Multi-Timeframe (MTF) Menu:** Uses TradingView's built-in **Timeframe** setting as the master switch, interpolating higher-timeframe curves smoothly on lower-timeframe charts (e.g., viewing Daily MAs on a 15m chart)[cite: 24].
- **Granular Control:** Individual inputs for Length, Source, and Offset on every moving average[cite: 24].
- **Wait for Timeframe Closes:** Optional toggle to lock values to the previous closed higher-timeframe candle so levels stay fixed during your session and avoid repainting[cite: 24].

## How to Use
1. Open `mtf_ma_suite.pine` above.
2. Click **Copy raw file**.
3. Open TradingView's **Pine Editor**, paste the code, click **Save**, and **Add to chart**.

![Chart Preview](./yDQIVPQd.png)
