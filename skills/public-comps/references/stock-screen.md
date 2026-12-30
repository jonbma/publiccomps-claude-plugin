# Stock screen and plain-English valuation check

Two related jobs: screening companies on metrics, and answering a plain-English question like "Is CRWD expensive vs its peers?"

## A. Screens

- Default universe is the curated core of about 331 technology, AI, software and fintech companies. For broad US screens, pass `universe: "all_us"` (all 5,224 US companies). Some KPIs such as ARR and net dollar retention are only available for curated companies.
- Translate the user's words into filters. Ratios are decimals: "growth above 25%" is `{"metric": "ntm_revenue_growth_est", "op": ">", "value": 0.25}`; "Rule of 40 above 40" is `{"metric": "rule_of_40", "op": ">", "value": 0.40}`.
- Restrict with `sector`, `category` or `cohort` when the user names a group.
- Sort by the metric the user cares about, and cap the output at 10 to 25 rows unless asked for more.

Example: fast-growing software below the sector median multiple.

```json
{
  "cohort": "high-growth-saas",
  "filters": [
    {"metric": "ntm_revenue_growth_est", "op": ">", "value": 0.25},
    {"metric": "ev_ntm_revenue", "op": "<", "value": 8}
  ],
  "sort_by": "ev_ntm_revenue",
  "order": "asc",
  "limit": 20
}
```

If the user says "below the sector median" without a number, first get the median from `get_comps_table` with `summary_rows: true` or from `get_sector_multiples`, then use it as the filter value and say which median you used.

Present a table with ticker, company, the primary multiple, growth, FCF margin and Rule of 40, and state the filters and universe in one line.

## B. "Is CRWD expensive vs its peers?"

Answer in plain English first, then show the table.

1. Resolve the company with `search_companies` if needed, then `get_company` with `ticker: "CRWD"` to get its category and current multiples.
2. `get_comps_table` with the company's category (for CRWD, cybersecurity), `preset: "saas_kpis"`, `summary_rows: true`.
3. `get_multiples` with `ticker: "CRWD"` and `history: "weekly"` over the last 5 years, to say whether it is expensive versus its own history.
4. Compare:
   - EV/NTM Revenue versus the peer median and 75th percentile.
   - NTM revenue growth versus the peer median.
   - Rule of 40 and FCF margin versus the peer median.
   - Growth-adjusted multiple: EV/NTM Revenue divided by NTM growth in percentage points (EV/NTM Revenue / growth). Compare it with the peer median of the same ratio.

Answer pattern:

> CRWD trades at X.Xx EV/NTM Revenue, versus a cybersecurity median of Y.Yy (75th percentile Z.Zz). It is growing NTM revenue at A%, versus a peer median of B%, and its Rule of 40 is C versus D for peers. On a growth-adjusted basis it trades at E versus F for peers. So CRWD trades at a premium (or discount) to peers, and its growth and Rule of 40 are above (or below) the peer median.

Use "premium" or "discount" as descriptions of the numbers, not as a recommendation. Add one line on where its multiple sits versus its own 5-year history.

Source: Consensus estimates, public filings and company guidance. If the user asks how the multiple is built, call `explain_metric` with `metric: "ev_ntm_revenue"`.
