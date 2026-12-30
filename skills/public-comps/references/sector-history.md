# Sector history

Show where a sector, cohort or custom peer set trades today versus its own history, mainly on EV/NTM Revenue and EV/NTM FCF.

## 1. Pick the group

- Sector or category name, slug or alias: `sector: "Cybersecurity"`, `"high-growth-saas"`, `"enterprise-software"`.
- Investor bucket: `bucket: "enterprise-software"`, `"mag-7"`, `"ai-labs"`.
- Custom peer set: `tickers: ["SNOW", "DDOG", "MDB"]`.
- If unsure which groups exist, call `get_sector_multiples` with no arguments or `sector: "list"`.

## 2. Pick the window

- Default: "5-year history". Set `start_date` to five years before today and `end_date` to today, with `granularity: "monthly"`.
- If the user asks for "all history", omit the dates and set `granularity: "monthly"`; history goes back to 2014.
- Note: the default compact response covers the recent 36 months, while the current-percentile speedometer is computed over full history since 2014. When you quote a percentile, say which window it refers to. If you pass `start_date`, check whether the returned percentile is for that window, and if it is not clear, compute the percentile of the current value within the returned window yourself and label it "percentile over the last 5 years".

## 3. Call

```json
{
  "sector": "high-growth-saas",
  "metrics": ["ev_ntm_revenue", "ev_ntm_fcf"],
  "granularity": "monthly",
  "start_date": "2021-12-29",
  "end_date": "2026-12-29"
}
```

Use today's date for `end_date` and five years earlier for `start_date`.

## 4. Present

- Lead with the answer: "High-growth SaaS trades at X.Xx EV/NTM Revenue, the Nth percentile of its 5-year range."
- A small summary table per metric: current, min, p25, median, p75, p90, max, current percentile.
- Describe the path briefly: peak, trough, and the change over the last 12 months, using the returned series.
- If the user wants a chart, plot one line per metric over time with the median as a reference line. One chart, not a grid.
- List the constituents when useful (`include_constituents` is true by default).
- For one company versus its own history, use `get_multiples` with `ticker` and `history: "weekly"` and the same date range.
- Source: Consensus estimates, public filings and company guidance.
