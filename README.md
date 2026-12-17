# Temple & Webster (TPW) Stock Analysis in Excel

What happens when a stock loses around 70% of its value in a year? And could different investment strategies have produced a better outcome?

This project analyses Temple & Webster Group Ltd (ASX: TPW) across the 2025–26 financial year using 254 trading days of historical data. Using Excel, I explored share price movements, trading volume, market capitalisation and the outcomes of three hypothetical $1,000 investment strategies.

The analysis combines eight annotated visualisations with calculated investment scenarios to explore how TPW performed and how investment outcomes differed depending on timing.

**Tools:** Microsoft Excel (combo charts, OHLC chart, calculated columns, annotation)

## Lets connect:
[Go to my LinkedIn](https://www.linkedin.com/in/veronica-low-4a4b931bb/)

## About this project

I worked with 254 days of daily trading data from 1 July 2025 to 30 June 2026. After preparing the dataset, I created eight visualisations in Excel to investigate different aspects of TPW's stock performance.

The analysis explored three main areas:

Stock performance: How did share price, trading volume and market capitalisation change throughout the year?

Investment outcomes: What happened to a $1,000 investment held throughout the year?

Trading scenarios: How did hypothetical single-trade and multiple-trade strategies compare with buy-and-hold?

## Key findings

- **TPW's share price fell about 70% over the year**, from $20.92 to $6.20, after it reached a financial-year closing high of $28.35 in August 2025 before trending downwards.
- **Trading volume tended to be highest around sharp price drops.** The largest volume spike was
  10.1 million shares on 12 February 2026, when the stock closed at $7.64.
- **A buy-and-hold strategy produced a significant loss:** An initial $1,000 investment fell to $296.20 by the end of the financial year.
- **Hindsight-based trading scenarios produced different outcomes:** The best single-trade scenario returned 36.58%, while four hypothetical trades returned 152.74%. These scenarios rely on knowing the best buy and sell dates in advance and are not realistic forecasts of achievable returns.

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
  <img width="1293" height="245" alt="image" src="https://github.com/user-attachments/assets/51001419-2994-4d76-a289-d4abba26b990" />
  
# What did the stock's performance look like throughout the year?

### 1. Share Price vs volume

**Finding:** The closing price fell from $20.92 to a low of $4.66 (5 June 2026) and ended at $6.20.
The decline came as large one-day drops, including $20.44 to $13.83 on 25-26 November 2025, rather
than a smooth decline. Trading volume was generally lower earlier in the year and increased around several periods of sharp price declines. The largest spike occurred on 12 February 2026, with 10.1 million shares traded.

**What this tells us:** Some of the largest increases in trading activity coincided with substantial price declines. This is an observed relationship in the data, not evidence that increased trading volume caused the price movements.

<img width="2884" height="1571" alt="01_price_vs_volume" src="https://github.com/user-attachments/assets/02f1c11d-3345-4f7a-917a-8ac0967e2878" />

### 2. Market capitalisation vs shares on issue

**Finding:** Market capitalisation peaked at about $3.37 billion in August 2025. In comparison, shares on issue changed relatively little, moving from approximately 118.8 million to 120.3 million in August before falling to around 116.5 million by June 2026.

**What this tells us:** Changes in market capitalisation came mainly from the share price, rather than from changes in the number of shares.

<img width="2783" height="1578" alt="02_capital_vs_shares" src="https://github.com/user-attachments/assets/44d27115-8495-4789-b784-385e1f24fe1e" />

# How would different investment strategies have performed?

To explore the impact of investment timing, I modelled three hypothetical scenarios using an initial investment of $1,000. The scenarios use historical price data to calculate portfolio values, including cash remaining after purchasing whole shares.

### 3. What if you had simply held the stock for the entire year?
Buy-and-hold: $1,000 held for the year

**Finding:** The portfolio initially increased to $1,315.10 in August 2025 before declining substantially. It eventually fell to $296.20 by 30 June 2026, representing a loss of 70.38%.

One particularly sharp movement saw the portfolio fall from approximately $951 to $647 in a single trading day.

**What this tells us:** Holding TPW throughout the period exposed the investment to the stock's overall downward movement and substantial short-term fluctuations. The result also demonstrates how a positive period early in the year did not prevent a significant loss by the end.

<img width="2486" height="1551" alt="03_buy_and_hold" src="https://github.com/user-attachments/assets/fdba76e4-33ce-4ab5-af0b-668583488c99" />

### 4. Could one well-timed trade have produced a better result?

**Finding:** Using historical prices to identify the optimal buy and sell dates, the best single-trade scenario was:
- Buy 48 shares on 3 July 2025 at $20.73. 
- Sell on 14 August 2025 at $28.35.
- Initial investment: $1,000, of which $995.04 was used to purchase shares.
- Final portfolio value: $1,365.76.
- Portfolio return: +36.58%.

**What this tells us:** Despite the overall decline across the financial year, there was a period of price growth that could have produced a positive return. However, this scenario identifies the optimal dates using information that would not have been available to an investor at the time.

<img width="835" height="466" alt="image" src="https://github.com/user-attachments/assets/b260e355-9984-45dc-a73e-4afe997f7de1" />

### 5. What if the investment had been reinvested across multiple trades?
For this multiple trade scenario I capped it at four hypothetical trades, reinvesting the proceeds from each completed trade.

**Finding:** Starting with $1,000, the portfolio grew to $2,527.40, representing a total return of +152.74%.

The strategy also included periods where the portfolio remained in cash rather than being continuously invested in TPW. This meant it was not exposed to every price decline throughout the year.

**What this tells us:** The timing of buying and selling can greatly affect investment outcomes. However, the four trades were selected retrospectively to maximise returns, so this is a hypothetical best-case scenario rather than a practical trading strategy.

<img width="3392" height="1838" alt="04_multiple_trades" src="https://github.com/user-attachments/assets/72b924ae-eb16-4dae-a9f2-1b8622d0d262" />

<img width="742" height="178" alt="image" src="https://github.com/user-attachments/assets/3e4d7064-828c-4bd6-85bc-dfa0ab2ad54a" />


### 6. Strategy comparison

**Finding:** The three scenarios produced very different outcomes. Buy-and-hold resulted in a loss, while both hindsight-based trading scenarios produced positive returns.

**What this tells us:** Investment timing made a considerable difference to the outcomes in this historical analysis. However, the trading scenarios use optimal historical buy and sell dates, which cannot be identified with certainty in advance.

<img width="2373" height="1412" alt="05_strategy_comparison" src="https://github.com/user-attachments/assets/33a2ceda-f50d-4779-ac02-995387c994bd" />

# Recommendations and considerations for potential investors
Based on the findings, the following considerations may be relevant when evaluating TPW's historical stock performance:
1. **For long term traders:**
   Consider the potential impact of substantial price declines when evaluating a buy-and-hold approach. The hypothetical $1,000 buy-and-hold portfolio declined by 70.38% over the financial year, highlighting the extent of the losses an investor would have experienced during this particular period. Further analysis across multiple financial years and consideration of company fundamentals would be necessary before drawing conclusions about its longer-term investment potential.

2. **For short term traders:**
   Recognise the importance of timing and risk management in short-term trading. Although the analysis identified several periods of price growth, it also showed substantial and sometimes sudden declines. The hypothetical single-trade and multiple-trade scenarios generated positive returns of 36.58% and 152.74%, respectively. However, these outcomes were calculated using optimal historical buy and sell dates and should not be interpreted as realistically achievable returns. Actual trading outcomes would depend on the ability to identify opportunities in advance, and incorrectly timed trades could result in significant losses.
