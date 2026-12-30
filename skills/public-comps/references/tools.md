# Public Comps MCP tool guide

Checked against the live production MCP server source (22 read-only tools). Money is USD millions; ratios are decimals.

## Discovery

| Tool | Use it for | Key parameters |
| --- | --- | --- |
| `search_companies` | Resolve a name to a ticker; list companies in a sector or category. Covers 5,224 US public companies plus curated private AI labs. | `query`, `sector`, `category`, `limit` (default 25, max 250) |
| `list_metrics` | Metric ids, units, and the list of sector / category / cohort slugs. Pass `ticker` to see that company's own KPIs. | `ticker`, `category` (e.g. "valuation", "margin", "saas_kpi", "cohorts"), `verbose` |

## Companies and financials

| Tool | Use it for | Key parameters |
| --- | --- | --- |
| `get_company` | Profile, latest snapshot and current multiples for one company. | `ticker`, `include_kpis` |
| `get_financials` | Quarterly or annual reported financials, most recent first, with SEC citations. | `ticker`, `metrics`, `period` ("quarterly" or "annual"), `statement` (IS/BS/CF/ALL), `limit`, `from`, `to`, `citations` |
| `get_company_kpis` | Company-specific operating KPIs (for example ARR, customers, volumes) with citations. | `ticker`, `kpis`, `periods` (aliases `quarters`, `limit`), `cadence` ("quarterly", "monthly", "all"), `include_citations` |
| `get_estimates` | Consensus estimates: quarterly and annual revenue, gross profit, EBIT, EBITDA, diluted EPS, FCF, capex, with mean/median/high/low and analyst count; NTM snapshots; CY2027E/CY2028E. | `ticker`, `period_type` ("Q", "A", "all"), `include_past`, `since`, `limit`, `metric`, `metrics`, `include_history` |
| `get_prices` | Daily price and volume history. | `ticker`, `from`, `to`, `days`, `limit`, `cursor` |
| `explain_metric` | Show your work for one metric: formula tree, inputs and SEC EDGAR links. Metrics: enterprise_value, market_cap, ev_ntm_revenue, ev_ltm_fcf, ltm_revenue, rule_of_40, net_dollar_retention, ev_ltm_revenue, ltm_free_cash_flow, ltm_revenue_growth, yoy_revenue_growth, organic_revenue_growth, inorganic_revenue_growth, pe_ntm, ntm_revenue_est. | `ticker`, `metric` |

## Comps, valuation history and screens

| Tool | Use it for | Key parameters |
| --- | --- | --- |
| `get_comps_table` | Comparable-companies table. Includes a median row; a saved cohort also returns 9 summary rows (average, median, growth-bucket medians, 25th/75th/90th percentiles). | `tickers`, `sector`, `category`, `cohort` (alias `bucket`), `columns` (alias `metrics`), `preset` ("valuation_overview" or "saas_kpis"), `sections` (alias `benchmarks`), `groups`, `include_markdown`, `sort_by` (default ev_ntm_revenue), `order`, `limit`, `summary_rows` |
| `get_multiples` | Current multiples for one company, optionally with weekly/daily history; or cohort history when given `sector`, `bucket` or `tickers`. | `ticker`, `history` ("none", "weekly", "daily"), `from`, `to`, `limit`; cohort mode: `sector`, `bucket`, `tickers`, `metrics`, `cadence` |
| `get_sector_multiples` | Historical multiples (2014 to present) with median, mean, p25, p75, p90 and a current-percentile speedometer for a sector, category, growth cohort, investor bucket, or custom ticker list. Defaults to a compact recent 36-month series while the percentile uses full history. Omit `sector`/`bucket` or pass "list" to list categories. | `sector`, `bucket`, `tickers`, `metrics` (default ev_ntm_revenue, ev_ltm_revenue, ev_ntm_fcf, ev_ltm_fcf, rule_of_40), `granularity` or `cadence` ("monthly", "weekly", "daily"), `start_date`, `end_date`, `include_constituents` |
| `screen` | Filter companies on snapshot metrics. Default universe is the curated core (~331 companies); `universe: "all_us"` screens all 5,224 US companies. | `filters` (array of `{metric, op, value}`, op one of > >= < <= =, max 10), `sector`, `category`, `cohort`, `universe`, `sort_by`, `order`, `limit`, `offset` |
| `get_earnings_calendar` | Upcoming and recent earnings dates. Default window today to today + 90 days. Upcoming dates can be marked `date_is_estimate`. | `from`, `to`, `tickers`, `sector`, `category`, `covered_only`, `limit` |

## Filings

| Tool | Use it for | Key parameters |
| --- | --- | --- |
| `list_filings` | Indexed SEC filings with accession numbers and EDGAR URLs. | `ticker`, `form` or `forms`, `from`, `to`, `limit` |
| `search_filings` | Full-text search of filings, returning verbatim excerpts with EDGAR URLs. | `query`, `ticker` or `tickers`, `form`, `section`, `from`, `to`, `limit` |
| `get_filing_text` | Read a filing or one section (mda, risk_factors, business, financial_statements, exhibit_99_1). | `ticker`, `accession` or `form`, `section`, `exhibit`, `offset`, `limit` |

## Other markets (use only when asked)

`get_crypto_protocol`, `get_crypto_market`, `list_prediction_market_venues`, `get_prediction_market_volume`, `list_dats`, `get_dat_mnav`.

## Comps column presets

- `valuation_overview`: market_cap, enterprise_value, price_change_ytd, ev_ntm_revenue, ev_to_2027_rev, ev_to_2028_rev, arr, ltm_revenue_growth, ntm_revenue_growth_est, cy2028_revenue_growth_est
- `saas_kpis`: market_cap, enterprise_value, ev_ntm_revenue, ntm_revenue_growth_est, gross_margin, fcf_margin, rule_of_40, net_dollar_retention, arr

Friendly aliases such as "ev" (enterprise_value) and "ntm_revenue_growth" (ntm_revenue_growth_est) are accepted.

## Useful metric ids

- Size: market_cap, enterprise_value, share_price
- Multiples: ev_ntm_revenue, ev_ltm_revenue, ev_ntm_fcf, ev_ltm_fcf, ev_ntm_ebitda, ev_ltm_ebitda, ev_ntm_gross_profit, ev_to_2027_rev, ev_to_2028_rev, pe_ntm, pe_ltm, fcf_yield
- Growth: ltm_revenue_growth, yoy_revenue_growth, ntm_revenue_growth_est, organic_revenue_growth, cy2027_revenue_growth_est, cy2028_revenue_growth_est
- Margins and efficiency: gross_margin, fcf_margin, ltm_fcf_margin, operating_margin, rule_of_40, rule_of_40_ntm
- SaaS KPIs: arr, arr_or_implied, net_dollar_retention, remaining_performance_obligation, gm_adj_payback
- Consensus: ntm_revenue_est, ntm_fcf_est, ntm_eps_est, ntm_ebitda_est, cy2027_revenue_est, cy2028_revenue_est

## Groups

Pass a slug or common name as `sector`, `category`, `cohort` or `bucket`. Examples: cybersecurity, data_analytics, marketing_technology, observability, developer_tools, infrastructure_software, application_software, vertical_saas, high_growth_saas, mid_growth_saas, low_growth_saas, rule_of_40, enterprise_software, payments, fintech, ai_labs, magnificent_7. If a group name is not recognized, the tool falls back to a category match and says so; call `list_metrics` with `category: "cohorts"` to see all slugs.
