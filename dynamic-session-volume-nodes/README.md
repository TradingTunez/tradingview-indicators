# Dynamic Session Volume Nodes (HVN/LVN)

## Overview
**Dynamic Session Volume Nodes (HVN/LVN)** automatically maps developing High-Volume Nodes (HVNs) and Low-Volume Nodes (LVNs) in real time across a user-defined trading session. Rather than relying on static historical profiles or manual box drawing, the script dynamically re-bins price and volume as the session range expands—highlighting structural acceptance shelves (HVNs) and low-liquidity rejection pockets (LVNs) as they form.

## Standalone Operation (No Paid Indicators Required)
- **100% Self-Contained:** This indicator calculates its own internal volume distribution directly from chart price and volume data. It works on **all TradingView plans (including Free)** and **does not require** TradingView's built-in Session Volume Profile (SVP) or any other paid indicator to function.
- **Chart Preview Reference:** On the published preview chart, TradingView's built-in **SVP** is displayed on the left solely as a visual reference so you can see how the plotted HVN and LVN bands align with the underlying session histogram.

## How It Works
1. **Dynamic Session Anchor:** Resets automatically at a configurable session open (defaulted to **09:30 AM New York Time / NYSE Cash Open**, running open-to-open).
2. **Adaptive Range Binning:** Divides the developing session High-to-Low range into **N equal horizontal rows** (*Profile Row Resolution*) and distributes session volume across price levels as bars print.
3. **High-Volume Nodes (HVNs — Blue Zones):** Flags rows where accumulated volume meets or exceeds a set percentage of the developing session Point of Control (*HVN Threshold % of POC*), merging contiguous high-volume rows into composite acceptance bands.
4. **Low-Volume Nodes (LVNs — Gold/Taupe Zones):** Detects localized volume troughs (*LVN Local Pinch Ratio*) flanked by thicker volume shelves above and below, isolating thin liquidity shelves where price typically slices through or rejects rapidly.

## Important Note on Contract Selection: MNQ vs. NQ
Because **MNQ** (Micro E-mini Nasdaq-100) and **NQ** (Standard E-mini Nasdaq-100) trade on separate CME order books with different participant compositions, the plotted HVN and LVN zones can vary slightly between the two symbols:
- **MNQ (Prop & Retail Flow):** Most prop firm and retail traders execute on **MNQ**. Because micro volume remains relatively active during intraday rotations and afternoon consolidations, MNQ will often highlight secondary intraday shelves alongside the primary session POC.
- **NQ (Institutional Footprint):** **NQ** reflects heavier institutional block orders and RTH opening flows, concentrating volume more tightly around major structural acceptance zones while filtering out minor afternoon chop.
- **Best Practice:** If you trade **MNQ**, running the indicator directly on **MNQ** aligns your zones with the exact order book you are executing in—while checking **NQ** side-by-side can help confirm where larger institutional liquidity is anchored. Also ensure **B-ADJ (Back-Adjustment)** is matched across your analysis and execution charts when viewing continuous contracts (*MNQ1!* / *NQ1!*).

## Recommended Default Settings (Calibrated for NQ / MNQ Intraday)
- **Session Start:** 09:30 (America/New_York — auto-adjusts for DST)
- **Profile Row Resolution:** 48
- **HVN Threshold (% of POC):** 0.80 (80% of session POC volume)
- **LVN Local Pinch Ratio:** 0.55 (flags valleys 45%+ thinner than surrounding neighbor shoulders)
- **LVN Neighbor Comparison Span:** 5 rows
- **Ignore Extreme Top/Bottom Rows:** 1 row

## How to Use on Your Chart
- **HVN Zones (Blue):** Expect two-sided auctioning, chop, and price acceptance. Look for mean-reversion or wait for clean displacement out of the zone before entering trend continuations.
- **LVN Zones (Gold):** Low-liquidity pockets that act as price accelerators or sharp inflection boundaries. Price rarely lingers inside an LVN—it either slices cleanly through to the next HVN or rejects sharply off the shelf.

![Chart Preview](./AvgomVzh.png)
