# Temple & Webster (TPW) Stock Analysis in Excel

An Excel-only analysis of Temple & Webster Group Ltd (ASX: TPW) over the 2025-26 financial year,
covering share price, trading volume, market capitalisation and three $1,000 investment scenarios.

**Tools:** Microsoft Excel (combo charts, OHLC chart, calculated columns, annotation)

## About this project

I took 254 trading days of daily price and volume data and produced
eight annotated visualisations, supported by calculated columns for market capitalisation,
potential gain and portfolio value. 

## Summary

- **TPW's share price fell about 70% over the year**, from $20.92 to $6.20, after a closing high
  of $28.35 on 14 August 2025.
- **Trading volume tended to be highest around sharp price drops.** The largest spike was
  10.1 million shares on 12 February 2026, when the close was $7.64.
- **Timing dominated the outcome.** Over the year, $1,000 held from start to finish fell to
  $296.20 (-70.38%). In hindsight, one well-timed trade would have returned +36.58% and four
  well-timed trades +152.74%. These scenarios used knowledge of the future and are not achievable
  in practice.
  
## Dataset preparation
- **Source:** DatAnalysis, daily data for TPW from 1 July 2025 to 30 June 2026 (254 trading days).
  Columns: ASX Code, Company Name, Date, Open, High, Low, Close, Volume, Market Capitalisation,
  Shares on Issue.
- **Formatting:** dates as DD/MM/YYYY and sorted earliest to latest on separate sheets (raw data
  kept unchanged), prices to 2 decimal places, volume as whole numbers.
- **Calculated columns:**
  - Market Capitalisation = Close x Shares on Issue
  - Max Price from date = highest close from the current date to the end of the year
  - Potential Gain (%) = (Max Price - Close) / Close, used to find the best single trade
  - Portfolio Value = Shares bought x Close + Cash balance
## Key findings

### 1. Price vs volume
<img width="2884" height="1571" alt="01_price_vs_volume" src="https://github.com/user-attachments/assets/02f1c11d-3345-4f7a-917a-8ac0967e2878" />

**Finding:** The closing price fell from $20.92 to a low of $4.66 (5 June 2026) and ended at $6.20.
The decline came as large one-day drops, including $20.44 to $13.83 on 25-26 November 2025, rather
than a smooth slide. Volume was generally lower from July to November and rose around steep drops.

**What it suggests:** Heavy trading and steep price falls occurred together. This is a visual
observation and does not show that one caused the other.

### 2. Market capitalisation vs shares on issue
<img width="2783" height="1578" alt="02_capital_vs_shares" src="https://github.com/user-attachments/assets/44d27115-8495-4789-b784-385e1f24fe1e" />

**Finding:** Market capitalisation peaked at about $3.37 billion in August 2025. Shares on issue
changed by only a few percent (about 118.8M to 120.3M in August 2025, then down to about 116.5M
in June 2026), while the share price moved about 70%.

**What it suggests:** Changes in market capitalisation came mainly from the share price, not from
the number of shares.

### 3. Buy-and-hold: $1,000 held for the year
<img width="2486" height="1551" alt="03_buy_and_hold" src="https://github.com/user-attachments/assets/fdba76e4-33ce-4ab5-af0b-668583488c99" />

**Finding:** The portfolio peaked at $1,315.10 in August 2025, fell to $229.50 and ended at
$296.20, a loss of 70.38%.

**What it suggests:** An investor who held through this period saw large swings, including a
one-day fall from $951 to $647.

### 4. Hindsight scenario: four trades
<img width="3392" height="1838" alt="04_multiple_trades" src="https://github.com/user-attachments/assets/72b924ae-eb16-4dae-a9f2-1b8622d0d262" />
<img width="742" height="178" alt="image" src="https://github.com/user-attachments/assets/3e4d7064-828c-4bd6-85bc-dfa0ab2ad54a" />

**Finding:** Reinvesting each trade's proceeds turned $1,000 into $2,527.40 (+152.74%). The best
single trade alone (Trade 1) returned +36.58% on the $1,000 portfolio, or 36.76% on the $995.04
invested, because $4.96 stayed in cash after buying whole shares.

**What it suggests:** Short rallies existed inside the downtrend, and sitting in cash between
trades avoided two sharp falls. The trades were chosen with hindsight, so the result shows what
was possible rather than what was achievable.

### 5. Strategy comparison
<img width="2373" height="1412" alt="05_strategy_comparison" src="https://github.com/user-attachments/assets/33a2ceda-f50d-4779-ac02-995387c994bd" />

**Finding:** Buy-and-hold returned -70.38%, the best single trade +36.58% and four trades
+152.74%.

**What it suggests:** The gap between strategies reflects timing knowledge that is only available
in hindsight. It illustrates the cost of mistimed trades as much as the potential of well-timed
ones.

## Excel skills demonstrated
- Combo charts with a secondary axis (price vs volume, market cap vs shares)
- OHLC (stock) chart with highlighted high and low
- Line chart with marker series for buy and sell points
- Chart annotation, colour-matched axes, trendlines and label spacing for readability
- Calculated columns and formulas supporting the portfolio analysis (Index

  <img width="1293" height="245" alt="image" src="https://github.com/user-attachments/assets/51001419-2994-4d76-a289-d4abba26b990" />

