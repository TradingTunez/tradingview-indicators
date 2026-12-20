[b]Asia Initial Balance Strategy[/b]

This indicator bridges the New York RTH session with the Globex and Tokyo (JP) sessions to map overnight liquidity ranges, volume value targets, and cross-session rotation setups. Primarily backtested and refined on [b]NQ (E-mini/Micro Nasdaq-100 Futures)[/b] and [b]ES (E-mini/Micro S&P 500 Futures)[/b], it runs dual native clocks ([b]America/New_York[/b] and [b]Asia/Tokyo[/b]) with automatic Daylight Saving Time (DST) handling and terminates all projected rays cleanly at a selectable session cutoff.

[b]Chart Components & Levels[/b]
[list]
[*][b]Prior NYSE Volume Profile Levels (VA HIGH, POC, VA LOW):[/b] Builds a custom-resolution volume distribution (default 250 rows, 70% Value Area) across a user-defined NY session (default 09:30–17:00 ET) and projects horizontal rays forward as primary overnight liquidity targets.
[*][b]Globex Initial Balance (GEX IB High / GEX IB Low — 18:00 to 19:00 ET):[/b] Marks the first hour of overnight Globex trading to establish the initial overnight range.
[*][b]Tokyo / JP Initial Balance (JP IB High / JP IB Low — 09:00 to 10:00 JST):[/b] Marks the first hour after the Tokyo equities open to establish the secondary Asian range.
[*][b]Vertical Session Anchors:[/b] Dotted vertical markers pinpoint the Globex Open (18:00 ET), JP Open (09:00 JST), and JP IB End (10:00 JST).
[/list]

[b]How to Use for Trade Setups & Targets[/b]
[list]
[*][b]Setup A — Post-Globex IB Rotation (After 19:00 ET):[/b] Once the 18:00–19:00 ET range locks in, wait for price to breach either [i]GEX IB High[/i] or [i]GEX IB Low[/i]. If price fails to hold outside the range and confirms back inside (e.g., via a lower-timeframe market structure shift or rejection), look for rotation toward the [b]opposing end of the GEX IB[/b] first, followed by any remaining [b]Prior NYSE Volume Levels (POC, VA HIGH, or VA LOW)[/b] in that direction.
[*][b]Setup B — Post-JP IB Rotation (After 10:00 JST / 20:00 or 21:00 ET):[/b] Once the Tokyo opening hour completes, watch for breaches of either the [i]JP IB[/i] or [i]GEX IB[/i] boundaries—especially sweeps into an unmitigated [i]POC[/i], [i]VA HIGH[/i], or [i]VA LOW[/i]. Upon confirmation back inside the range, primary targets are the [b]opposing JP IB boundary[/b], the [b]opposing GEX IB boundary[/b], and any remaining [b]Prior NYSE Volume Profile levels (POC, VA HIGH, or VA LOW)[/b].
[/list]

[b]Key Settings & Customization[/b]
[list]
[*][b]Color Theme & Ray Cutoff:[/b] Includes [i]Dark Mode[/i], [i]Light Mode[/i], and [i]Custom[/i] color presets, plus a selectable ray termination cutoff ([i]Midnight Open 00:00 ET[/i], [i]London Open 02:00 ET[/i], [i]NY Open 08:30 ET[/i], or [i]NYSE Open 09:30 ET[/i]) to keep historical charts clean.
[*][b]Volume Profile Controls:[/b] Customize the RTH session window (e.g., 09:30–16:00 or 09:30–17:00 ET), Value Area %, row resolution (20–250), and independent line styles/colors for VA High, VA Low, and POC.
[*][b]Right-Aligned Ray Labels:[/b] Toggleable price-edge labels ([i]VA HIGH, POC, VA LOW, GEX IB High/Low, JP IB High/Low[/i]) with adjustable text sizing.
[/list]

[b]Recommended Timeframes:[/b] Designed for intraday charts ([b]1m, 3m, 5m, 15m[/b]) where granular candle data allows accurate volume-bin distribution and exact session open/cutoff alignment.

[b]STUDY & REVIEW DISCLAIMER:[/b] This indicator is designed strictly as an educational and analytical utility for chart study, session mapping, and post-session review. It does [b]NOT[/b] generate buy/sell signals, alerts, or automated trade entries/exits. Past backtest observations on NQ and ES do not guarantee future results—always conduct your own analysis and risk management.
