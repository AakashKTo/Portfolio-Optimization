# Enhance ML Portfolio Optimizer Dashboard

The user wants six enhancements to the Streamlit dashboard: a stock selection landing page, full company names, pre-computed tabs, quantitative buy/sell numbers, tab explanations, and simplified language.

## Proposed Changes

### 1. Landing Page — Stock & Investment Selection

#### [MODIFY] [config.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/config.py)

- Add a `TICKER_NAMES` dictionary that maps every ticker to its full company name (e.g., `'AAPL': 'Apple Inc.'`).
- This single source of truth will be used throughout the app wherever tickers are displayed.

#### [MODIFY] [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py)

- Add a **landing page** (before the analysis tabs) that lets the user:
  1. **Pick stocks** from a multiselect showing full company names (with all 30 pre-selected by default).
  2. **Enter total investment amount** (number input, default `$30,000`).
  3. **Optionally set per-stock amounts** via an expander, or use equal allocation.
  4. Click **"Start Analysis ▶"** to proceed.
- Store selections in `st.session_state` and only show analysis tabs after the user clicks Start.

---

### 2. Full Company Names Everywhere

#### [MODIFY] [config.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/config.py)

Add the mapping:

```python
TICKER_NAMES = {
    'AAPL': 'Apple', 'MSFT': 'Microsoft', 'GOOGL': 'Alphabet (Google)',
    'NVDA': 'NVIDIA', 'ADBE': 'Adobe', 'CRM': 'Salesforce',
    'JNJ': 'Johnson & Johnson', 'UNH': 'UnitedHealth', 'PFE': 'Pfizer',
    'ABBV': 'AbbVie', 'LLY': 'Eli Lilly',
    'JPM': 'JPMorgan Chase', 'BAC': 'Bank of America', 'GS': 'Goldman Sachs',
    'MS': 'Morgan Stanley', 'BLK': 'BlackRock',
    'PG': 'Procter & Gamble', 'KO': 'Coca-Cola', 'WMT': 'Walmart',
    'COST': 'Costco', 'NKE': 'Nike',
    'XOM': 'ExxonMobil', 'CVX': 'Chevron', 'COP': 'ConocoPhillips',
    'CAT': 'Caterpillar', 'BA': 'Boeing', 'HON': 'Honeywell',
    'NEE': 'NextEra Energy', 'DUK': 'Duke Energy', 'SO': 'Southern Company'
}
```

#### [MODIFY] [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py)

- Create a helper `display_name(ticker)` → `"Apple (AAPL)"` and use it in all charts, tables, and labels.
- In the Trading Signals table, replace the `Ticker` column with `Stock`.
- In treemaps, bar charts, and metric labels — use full names.

---

### 3. Pre-Compute All Tabs at Once

#### [MODIFY] [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py)

Current behaviour: each tab has its own **"Run"** button. The user wants everything computed once so they can browse tabs freely.

**Approach:**
- After the user clicks **"Start Analysis ▶"** on the landing page, run all heavy computation in one `st.spinner` block, storing all results in `st.session_state`:
  - `backtest_results` → Rolling Walk-Forward Backtest
  - `frontier_df`, `frontier_weights` → Efficient Frontier
  - `signals_df` → Trading Signals
  - `risk_report`, `risk_data` → Risk Dashboard
  - `factor_results` → Factor Analysis
  - `model_comparison` → Model Comparison (for first ticker by default)
- Each tab then just reads from `session_state` and displays — no per-tab "Run" button needed.
- Show a multi-step progress bar during computation.

> [!IMPORTANT]
> This will make the initial "Start Analysis" step take longer (a few minutes), but once complete, all tabs will be instant. The progress indicator will keep users informed.

---

### 4. Quantitative Buy/Sell/Hold Numbers

#### [MODIFY] [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py) — Live Forecast & Signals tab

After the signals table, add an **"Action Plan"** section that shows:

| Stock | Current Value | Target Value | Action | Shares to Trade | Dollar Amount |
|-------|-------------|-------------|--------|----------------|---------------|
| Apple (AAPL) | $1,500 | $2,100 | **Buy 4 shares** | 4 | +$600 |
| Pfizer (PFE) | $900 | $450 | **Sell 12 shares** | 12 | −$450 |

**Logic:**
- Use the ML+MV optimized weights (from efficient frontier / MV optimization) as the **target allocation**.
- Compare target allocation vs. the user's current allocation.
- Divide the dollar difference by the current stock price to get the **number of shares** to buy or sell.
- Colour-code: green for buy, red for sell, grey for hold.

---

### 5. Plain-English Tab Explanations

#### [MODIFY] [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py)

Add a friendly explanation box (`st.info(...)`) at the top of each tab:

| Tab | Explanation |
|-----|-------------|
| Rolling Backtest | *"This shows how your portfolio would have performed over the past few years if we had rebalanced it every 3 months using our AI model. It compares several strategies to help you understand which approach has worked best historically."* |
| Efficient Frontier | *"The efficient frontier shows you the best possible portfolios — ones that give you the highest return for a given level of risk. The red star marks the single best portfolio on a risk-vs-reward basis."* |
| Live Forecast & Signals | *"Our AI model analyzes current market data and predicts which stocks are likely to go up or down. Based on these predictions, it recommends whether you should buy more, sell, or hold each stock."* |
| Risk Dashboard | *"This measures how risky your portfolio is. It tells you the worst-case daily loss you might expect, how deep your portfolio could drop, and whether your investments are more or less volatile than the overall market."* |
| Factor Analysis | *"This breaks down each stock's performance into three forces: the overall market, company size, and whether it's a 'value' or 'growth' stock. It helps you understand what's really driving your returns."* |
| Model Comparison | *"This compares four different AI models to see which one predicts stock prices most accurately. It helps us pick the best model for your portfolio."* |

---

### 6. Simplify Technical Language

#### [MODIFY] [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py)

Replace jargon with plain English throughout:

| Before | After |
|--------|-------|
| Sharpe Ratio | Reward-to-Risk Score |
| Sortino Ratio | Downside Risk Score |
| Beta | Market Sensitivity |
| Alpha (ann.) | Yearly Outperformance |
| VaR 95% | Worst Daily Loss (95% confidence) |
| CVaR 95% | Average Worst-Case Loss |
| Max Drawdown | Biggest Drop from Peak |
| R² | Prediction Accuracy |
| RMSE | Average Prediction Error |
| MAE | Typical Prediction Error |
| SMB Loading | Small vs. Large Company Effect |
| HML Loading | Value vs. Growth Effect |
| Market Beta | Market Sensitivity |
| Fama-French Three-Factor Analysis | Return Drivers Analysis |

Add hover-style tooltips (using `st.metric`'s `help=` parameter) for metrics that provide a short definition.

---

## Open Questions

> [!IMPORTANT]
> **Model Comparison stock selection:** Currently the Model Comparison tab lets you pick a single stock to compare models on. Should we pre-compute this for **all stocks** (much slower), or keep it as a pick-one selector but pre-compute for the **first stock** and let users re-run for others?
> 
> I'll default to pre-computing for the **first selected stock** and keeping a dropdown to re-run for others — this balances speed and flexibility.

> [!NOTE]
> **Backtest parameters:** The sidebar currently lets users tweak volatility, slippage, train window, etc. Since we're pre-computing, I'll use sensible defaults (the values currently shown). Users can still adjust in the sidebar and re-run if needed by clicking a "Recalculate" button.

---

## Files Changed Summary

| File | Change |
|------|--------|
| [config.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/config.py) | Add `TICKER_NAMES` dict |
| [app.py](file:///c:/Users/Owner/Desktop/E%20Drive/Aryan%20Bhatt/Personal/MLPO/app.py) | Major rewrite: landing page, pre-computation, full names, quant buy/sell, explanations, simplified language |

No changes to `backtesting_engine.py`, `machine_learning_strategies.py`, `mean_variance_optimization.py`, `portfolio_statistics.py`, `factor_analysis.py`, or `black_litterman_model.py` — all logic changes live in the UI layer.

---

## Verification Plan

### Manual Verification
1. Run `streamlit run app.py` and verify the landing page appears first with stock selection and investment amount.
2. Click "Start Analysis" and confirm all tabs pre-load with a progress indicator.
3. Verify full company names appear everywhere instead of ticker abbreviations.
4. Check the "Action Plan" table shows specific share counts and dollar amounts.
5. Confirm each tab has a plain-English explanation at the top.
6. Verify tooltips appear on metric cards and technical jargon is replaced.
