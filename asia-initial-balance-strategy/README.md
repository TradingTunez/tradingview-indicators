# Asia Initial Balance Strategy

This indicator bridges the New York RTH session with the Globex and Tokyo (JP) sessions to map overnight liquidity ranges, volume value targets, and cross-session rotation setups. Primarily backtested and refined on **NQ (E-mini/Micro Nasdaq-100 Futures)** and **ES (E-mini/Micro S&P 500 Futures)**, it runs dual native clocks (**America/New_York** and **Asia/Tokyo**) with automatic Daylight Saving Time (DST) handling and terminates all projected rays cleanly at a selectable session cutoff.

## Chart Components & Levels
- **Prior NYSE Volume Profile Levels (VA HIGH, POC, VA LOW):** Builds a custom-resolution volume distribution (default 250 rows, 70% Value Area) across a user-defined NY session (default 09:30–17:00 ET) and projects horizontal rays forward as primary overnight liquidity targets.
- **Globex Initial Balance (GEX IB High / GEX IB Low — 18:00 to 19:00 ET):** Marks the first hour of overnight Globex trading to establish the initial overnight range.
- **Tokyo / JP Initial Balance (JP IB High / JP IB Low — 09:00 to 10:00 JST):** Marks the first hour after the Tokyo equities open to establish the secondary Asian range.
- **Vertical Session Anchors:** Dotted vertical markers pinpoint the Globex Open (18:00 ET), JP Open (09:00 JST), and JP IB End (10:00 JST).

## How to Use for Trade Setups & Targets
- **Setup A — Post-Globex IB Rotation (After 19:00 ET):** Once the 18:00–19:00 ET range locks in, wait for price to breach either *GEX IB High* or *GEX IB Low*. If price fails to hold outside the range and confirms back inside (e.g., via a lower-timeframe market structure shift or rejection), look for rotation toward the **opposing end of the GEX IB** first, followed by any remaining **Prior NYSE Volume Levels (POC, VA HIGH, or VA LOW)** in that direction.
- **Setup B — Post-JP IB Rotation (After 10:00 JST / 20:00 or 21:00 ET):** Once the Tokyo opening hour completes, watch for breaches of either the *JP IB* or *GEX IB* boundaries—especially sweeps into an unmitigated *POC*, *VA HIGH*, or *VA LOW*. Upon confirmation back inside the range, primary targets are the **opposing JP IB boundary**, the **opposing GEX IB boundary**, and any remaining **Prior NYSE Volume Profile levels (POC, VA HIGH, or VA LOW)**.

## Key Settings & Customization
- **Color Theme & Ray Cutoff:** Includes *Dark Mode*, *Light Mode*, and *Custom* color presets, plus a selectable ray termination cutoff (*Midnight Open 00:00 ET*, *London Open 02:00 ET*, *NY Open 08:30 ET*, or *NYSE Open 09:30 ET*) to keep historical charts clean.
- **Volume Profile Controls:** Customize the RTH session window (e.g., 09:30–16:00 or 09:30–17:00 ET), Value Area %, row resolution (20–250), and independent line styles/colors for VA High, VA Low, and POC.
- **Right-Aligned Ray Labels:** Toggleable price-edge labels (*VA HIGH, POC, VA LOW, GEX IB High/Low, JP IB High/Low*) with adjustable text sizing.

**Recommended Timeframes:** Designed for intraday charts (**1m, 3m, 5m, 15m**) where granular candle data allows accurate volume-bin distribution and exact session open/cutoff alignment.

---

**STUDY & REVIEW DISCLAIMER:** This indicator is designed strictly as an educational and analytical utility for chart study, session mapping, and post-session review. It does **NOT** generate buy/sell signals, alerts, or automated trade entries/exits. Past backtest observations on NQ and ES do not guarantee future results—always conduct your own analysis and risk management.

![Chart Preview](./F7RS3rXd.png)
