# ICT Toolbox (Daily Levels, KillZones, Opening Prices)

An all-in-one intraday session and liquidity level suite built around the New York algorithmic clock (`America/New_York`). Designed primarily for **NQ / MNQ** and **ES / MES** intraday workflows, it automatically handles Daylight Saving Time (DST) transitions and organizes daily session ranges, Killzones, opening price anchors, and vertical time markers into a clean, low-clutter chart layout.

## Core Components & Features
1. **Daily Review Box & Day-of-Week Headers:** Tracks the full trading day cycle (18:00–17:00 ET Globex or 00:00–23:59 ET Midnight) with a centered Day-of-Week header above the session high and optional bullish/bearish range framing.
2. **Dynamic Session & Previous Day Rays:** Automatically plots and resets High of Day (HOD), Low of Day (LOD), Previous Day High/Low (PDH/PDL), and Asia High/Low (18:00–02:00 ET) with right-aligned price labels.
3. **Opening Price Anchors ("Power of 3"):** Up to 5 configurable static opening price rays—pre-configured with Midnight Open (00:00 ET) and NY Open (08:30 ET), plus optional presets for London Open (03:00 ET), NYSE Open (09:30 ET), and a custom time slot.
4. **Customizable Killzone Slots:** 5 independent session windows (pre-configured for Asia KZ, UK KZ, and NY KZ) with full-screen vertical extension toggles, label controls, and per-swatch opacity scaling.
5. **10 NY-Synced Vertical Session Lines:** Pinpoint key macro and killzone opens/closes in New York time regardless of your local chart timezone.
6. **Optional NY-Timestamped Swing Points & Watermark:** Toggleable pivot high/low markers displaying exact New York timestamps (`HH:mm - Price`) and a subtle corner ticker/timeframe watermark.

## Theme Presets & Timeframe Optimization
- **Dark Mode / Light Mode / Custom:** Built-in theme presets automatically adjust box transparencies, ray contrast, and day header colors for dark or light chart backgrounds, with a Custom mode for full manual control.
- **Higher-Timeframe De-Cluttering:** Automatically hides intraday rays and session boxes on timeframes above 1H so higher-timeframe charts remain clean.

**Recommended Markets & Timeframes:** Built for **NQ / MNQ** and **ES / MES** futures on intraday charts (**1m, 3m, 5m, 15m**).

---

**STUDY & REVIEW DISCLAIMER:** This indicator is provided strictly as an educational and analytical utility for chart study, session mapping, and post-market review. It does **NOT** generate buy/sell signals, alerts, or automated trade entries/exits. Always conduct your own analysis and risk management.

![Chart Preview](./0km0KfvV_21049.png)

![Chart Preview](./4iFTQF36_9f6fa.png)
