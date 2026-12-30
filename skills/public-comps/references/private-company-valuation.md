# Private company valuation from public peer comps

Flagship workflow. Find the public companies most similar to a private company the user works at or is evaluating, then triangulate the private company's implied valuation from peer multiples, growth and Rule of 40.

Inspired by a public-comps analysis of Hightouch built with Public Comps: a public peer landscape (marketing technology and data & analytics peers) with ARR, growth and EV/NTM Revenue, plus a valuation calculator that takes the private company's ARR, growth rate and peer group and returns the peer median EV/NTM Revenue, peer median growth, a growth-adjusted implied EV, a p25 to p75 implied EV range, and EV per point of growth.

## Inputs

Needed from the user (ask only for what is missing and cannot be assumed):

- The private company, and what it does (or its category).
- Scale: ARR, or annual / NTM revenue. Say which one is used.
- Growth rate (ARR or revenue growth, YoY).
- Optional: FCF margin or Rule of 40, net dollar retention, gross margin, last funding round valuation, net cash.

If the user gives no figures, still build the peer landscape, and ask for ARR and growth before computing an implied valuation. Never invent private-company figures. Label user-provided inputs as "user-provided".

Public Comps covers public companies, plus a small set of curated private AI labs (ANT, OAI) priced from their latest funding round. Other private companies, such as Hightouch, are not in the data, so their figures must come from the user.

## 1. Find the public peers

1. Map the business to Public Comps categories with `search_companies` (`category`) or `list_metrics` (`category: "cohorts"`). Use one or two categories, for example `marketing_technology` and `data_analytics` for a marketing and data activation company, or `cybersecurity` for a security company.
2. Pull each peer group with `get_comps_table`:
   - `columns`: market_cap, enterprise_value, arr, arr_basis, ltm_revenue_growth, ntm_revenue_growth_est, ev_ltm_revenue, ev_ntm_revenue, fcf_margin, rule_of_40, net_dollar_retention
   - `summary_rows: true`, `include_markdown: true`
3. Refine the set: prefer peers with a similar business model and buyer, and note scale. If the user names peers, use those. Keep 6 to 20 peers, and show the groups separately when there are two.
4. Mark peers whose growth is `ma_distorted`, and use their NTM consensus growth instead of LTM growth for comparisons.

## 2. Peer statistics

For the chosen peer group (and each group separately if there are two), compute from the returned rows:

- Median, 25th percentile and 75th percentile EV/NTM Revenue.
- Median growth, on the same basis as the user's growth figure where possible (NTM consensus growth if the user gives forward growth, otherwise LTM growth). State the basis.
- Median Rule of 40.
- EV per point of growth: peer median EV/NTM Revenue divided by peer median growth in percentage points.

## 3. Triangulate implied valuation

Use the private company's scale figure as the revenue base. If the user gives ARR, use ARR as a proxy for NTM revenue and say so.

**Method A: peer median multiple**
Implied EV = revenue base x peer median EV/NTM Revenue.
Range = revenue base x peer p25 and p75 EV/NTM Revenue.

**Method B: growth-adjusted multiple**
Growth-adjusted multiple = peer median EV/NTM Revenue x (company growth / peer median growth).
Implied EV = revenue base x growth-adjusted multiple.
Apply the same adjustment to the p25 and p75 multiples for a growth-adjusted range.
Only use this method when peer median growth is positive and the company's growth is positive. Cap the adjustment if the ratio is extreme (for example above 2x or below 0.5x) and say so.

**Method C: Rule of 40 cross-check (when the user gives Rule of 40 or FCF margin)**
Compare the company's Rule of 40 with the peer median. If it is well above the peer median, the upper half of the range is more relevant; if well below, the lower half. You can also look at peers with a similar Rule of 40 and use their median multiple as a check. Describe this as a cross-check, not a separate precise valuation.

**Triangulated range**
Report low / median / high implied enterprise value across the methods, and state which method drives the median.

## 4. From enterprise value to equity value

- If the user gives net cash (cash minus debt), implied equity value = implied EV + net cash.
- If not, show enterprise value and say equity value depends on net cash.
- If the user gives a last funding round valuation, compare it with the implied range and describe the difference as a percentage. Do not call it a fair value.

## 5. Private company adjustments to mention

- Public multiples are for liquid, listed shares. Private shares are illiquid, and private rounds can include preferences. Mention this once, briefly, without applying an arbitrary discount unless the user asks for one.

## Output

1. **Peer landscape**: Markdown table with ticker, company, category, ARR (and whether reported or implied), growth (and basis), EV/LTM Revenue, EV/NTM Revenue, Rule of 40, market cap; then Median, 25th percentile and 75th percentile rows. Neutral styling for all peers.
2. **Inputs used**: the private company's figures, labeled user-provided.
3. **Implied valuation table**:

| Method | Multiple | Implied EV | Range (p25 to p75) |
| --- | --- | --- | --- |
| Peer median EV/NTM Revenue | | | |
| Growth-adjusted EV/NTM Revenue | | | |
| Rule of 40 cross-check | | | |
| **Triangulated** | | | **low / median / high** |

4. **Takeaway**: two or three factual sentences on the implied range and how growth and Rule of 40 compare with peers.
5. **Caveats**: ARR used as an NTM revenue proxy, growth basis, M&A-distorted peers, illiquidity.
6. Source: Consensus estimates, public filings and company guidance.

If the user wants charts, use one scatter of growth versus EV/NTM Revenue with bubble size for ARR, and mark the private company only if its figures were provided.

## Try

"I work at Hightouch, a private marketing and data activation company. Find the public comps most similar to us and estimate our implied valuation if we have $400M ARR growing 35% with a Rule of 40 of 45. Show the peer table, the growth-adjusted EV/NTM Revenue, and a low / median / high valuation range."
