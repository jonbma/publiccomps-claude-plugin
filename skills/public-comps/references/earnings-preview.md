# Earnings preview

Prepare a preview for one company or a group: when it reports, what consensus expects, how the stock is valued versus peers, and the KPIs to watch.

## 1. Dates

- One company or a list: `get_earnings_calendar` with `tickers: ["SNOW"]`.
- A sector this week or this month: `get_earnings_calendar` with `sector` or `category` and `from` / `to`.
- Default window is today to today + 90 days. For recent results, set `from` to a past date.
- If a date is marked `date_is_estimate`, call it a projected date, not a confirmed one. Include before-open / after-close timing when returned.

## 2. Consensus expectations

- `get_estimates` with `ticker` and `period_type: "Q"` for the next reported quarter; `period_type: "A"` for the fiscal year.
- Show mean, and high / low or analyst count when returned. Include NTM revenue, EPS and FCF snapshots, and CY2027E / CY2028E when relevant.
- Use `include_past: true` to compare the last few quarters of consensus with what was reported.

## 3. Valuation and KPIs

- `get_company` with `include_kpis: true` for the current snapshot.
- `get_comps_table` with the company plus its peers (or its category) and `preset: "saas_kpis"` to place valuation, growth, FCF margin, Rule of 40, net dollar retention and ARR next to peers.
- `get_company_kpis` for company-specific KPIs such as ARR, net dollar retention, customers or product adoption, with citations.
- Optional: `get_multiples` with `history: "weekly"` to show whether the multiple has moved into the print.
- Optional: `search_filings` for the latest earnings release (Exhibit 99.1) if the user asks what management guided last quarter.

## 4. Present

1. **When**: date, timing, confirmed or projected.
2. **What consensus expects**: next-quarter and fiscal-year revenue, EPS, and growth, with ranges.
3. **Setup versus peers**: EV/NTM Revenue and EV/NTM FCF versus the peer median, and growth and Rule of 40 versus the peer median.
4. **KPIs to watch**: the 3 to 5 KPIs that matter for this company, with the latest reported value and citation.
5. Source: Consensus estimates, public filings and company guidance.

Do not predict the earnings outcome or give a trading opinion. Describe expectations and the setup.
