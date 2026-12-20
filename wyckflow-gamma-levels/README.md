# WyckFlow Daily Gamma Levels

A clean, manual-entry dealer-positioning and gamma level plotter designed to mirror the exact layout and metric sequence of the WyckFlow dashboard. Built for rapid daily workflow across any symbol (**NQ / MNQ, ES / MES, SPX, SPY, QQQ**), it automatically labels the chart with your active ticker.

## How to Use
1. **Pull Your Levels from WyckFlow:** Open the WyckFlow dashboard on the website for the ticker you are trading and view the *Levels & positioning* table.
2. **Open Indicator Settings:** Click the gear icon next to **WyckFlow Levels** on your TradingView chart.
3. **Enter Values Line by Line (Fast Tab Workflow):** The input fields are arranged in the **exact same top-to-bottom order** as the WyckFlow table. This layout is intentional—you can simply type a number, press **Tab** to jump straight to the next box, and enter each value one by one quickly without having to hunt for matching labels.
4. **Hide Unused Metrics:** Leave any numeric level at *0* (or leave *Net GEX* blank) to keep it hidden from both the chart and the info box.

## Plotted Levels & Info Box Metrics (Exact Dashboard Order)
1. **Gamma Flip:** Regime pivot line separating positive gamma (suppressed volatility) from negative gamma (amplified volatility).
2. **Call Wall:** Primary call-side gamma concentration acting as upside resistance.
3. **Put Wall:** Primary put-side gamma concentration acting as downside support.
4. **Max Pain:** Expiration strike where the greatest option value expires worthless.
5. **Call Wall 2:** Secondary upside call gamma resistance level.
6. **Put Wall 2:** Secondary downside put gamma support level.
7. **Abs. Gamma:** Strike holding the highest total absolute gamma exposure.
8. **Near Call Wall (<=7d):** Short-dated (7 DTE or less) call resistance wall.
9. **Near Put Wall (<=7d):** Short-dated (7 DTE or less) put support wall.
10. **Net GEX (Info Box Only):** Displays total net gamma exposure (e.g., *-$1.72B* or *+$4.20B*) inside the summary table with automatic bullish/bearish color coding.

## Key Features & Customization
- **Color-Matched Offset Labels:** Right-margin price chips match each level's line color with automatic dark/light text contrast, adjustable bar offset, and an option to suppress duplicate secondary labels when strikes overlap.
- **Customizable Summary Info Box:** Automatically displays the active chart ticker (*syminfo.ticker*) alongside your active levels, with controls for screen corner position, font size, background color, transparency, bottom logo clearance, and custom session notes.
- **Level-Cross Alerts:** Built-in alert conditions for price crossing any of the 9 plotted levels.

---

**STUDY & REVIEW DISCLAIMER:** This script is a manual plotting utility designed strictly for educational purposes, chart study, and personal reference. It does **NOT** fetch live options data or generate automated buy/sell signals. Always conduct your own analysis and risk management.

![Chart Preview](MNQ1!_2026-12-20_14-41-19_3ef74.png)
