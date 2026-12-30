# Comps table

Build a comparable-companies table the way an investor would: a sensible peer set, the primary multiple for the sector, growth, margins and the sector's key KPIs, with median and percentile rows and sources.

## 1. Choose the peer set

- If the user gives tickers, use them (`tickers`). Resolve names with `search_companies` first.
- If the user names one company and asks for "its comps" or "peers", call `get_company` for that ticker to see its sector and categories, then pull that group with `category` or `cohort`, and make sure the company itself is in the table.
- If the user names a sector or category ("cybersecurity", "high-growth SaaS"), pass it as `category`, `sector` or `cohort`.
- Keep peer sets focused, usually 6 to 20 companies. If a group is larger, sort by market cap and use `limit`, and say how many were left out.
- Curated private AI labs (ANT, OAI) can be added as a benchmark section when relevant.

## 2. Choose the primary multiple and columns

| Sector type | Primary multiple | Key columns |
| --- | --- | --- |
| Software, SaaS, cybersecurity, data, infrastructure software | `ev_ntm_revenue` | ntm_revenue_growth_est, ltm_revenue_growth, gross_margin, fcf_margin, rule_of_40, net_dollar_retention, arr |
| Profitable, cash-generative software and internet | `ev_ntm_fcf` (also show `ev_ntm_revenue`) | ntm_revenue_growth_est, fcf_margin, rule_of_40, pe_ntm |
| Fintech, payments, marketplaces | `ev_ntm_revenue`, with `pe_ntm` or `ev_ntm_ebitda` | ntm_revenue_growth_est, operating_margin, and the fintech KPIs the companies report |
| Semiconductors, hardware | `ev_ntm_ebitda` or `pe_ntm` | ntm_revenue_growth_est, gross_margin, operating_margin |
| Loss-making, high-growth companies | `ev_ntm_revenue` | ntm_revenue_growth_est, gross_margin, fcf_margin |

If the user names columns, use those. Otherwise `preset: "saas_kpis"` is a good default for software, and `preset: "valuation_overview"` for a valuation-first view. Add `market_cap` and `enterprise_value` when they are not already included.

## 3. Call the tool

```json
{
  "category": "Cybersecurity",
  "preset": "saas_kpis",
  "summary_rows": true,
  "include_markdown": true,
  "sort_by": "ev_ntm_revenue",
  "order": "desc"
}
```

- `summary_rows: true` adds the summary rows (median, average, 25th / 75th / 90th percentiles) even when the group is not a saved cohort.
- To compare groups side by side, use `groups`, for example `[{"label": "Cybersecurity", "category": "Cybersecurity"}, {"label": "High Growth SaaS", "category": "High Growth SaaS", "summary_only": true}]`.
- To add a benchmark, use `sections`, for example `{"label": "Enterprise Software Median", "cohort": "enterprise-software", "mode": "median_only"}`.

## 4. Present

- One Markdown table, sorted by the primary multiple descending. Keep all peer rows in the same neutral style.
- Put the **Median** row under the companies, then the **75th percentile** (and 25th if useful). If the tool did not return a percentile row, compute the median and percentiles from the returned rows and say they were calculated from the table.
- Add a one- or two-sentence takeaway that states facts: where the named company sits versus the median, and whether its growth or Rule of 40 is above or below the peer median. No buy or sell opinion.
- Flag `ma_distorted` growth and say which growth basis is shown. Leave missing values blank or "n.m.".
- Sources: "Source: Consensus estimates, public filings and company guidance." When the user asks where a number comes from, call `explain_metric` for that ticker and metric and link the SEC filing citations it returns.

## Follow-ups to offer

- Sector versus history: [sector history](sector-history.md).
- Next earnings: [earnings preview](earnings-preview.md).
- A private company valued off this peer set: [private company valuation](private-company-valuation.md).
