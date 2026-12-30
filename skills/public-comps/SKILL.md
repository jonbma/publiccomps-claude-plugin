---
name: public-comps
description: Builds comps tables, valuation checks, sector valuation history, earnings previews, stock screens and private-company valuations with the Public Comps MCP (mcp.publiccomps.com). Use whenever a user asks for comparable companies, comps, trading multiples (EV/NTM Revenue, EV/NTM FCF, EV/Revenue, P/E), whether a stock is expensive or cheap versus peers, where a sector trades versus its history, consensus estimates, ARR, net dollar retention, Rule of 40, earnings dates, screens across US public companies, or the implied valuation of a private company from public peers. Picks the right peer set and sector multiple, adds median and percentile rows, and cites sources.
---

# Public Comps

Public Comps brings comparable-company analysis into Claude: peer sets, the right multiple for the sector, growth, margins and KPIs side by side, with median and percentile rows and source citations.

Data source: Consensus estimates, public filings and company guidance. Support: team@publiccomps.com.

## Scope

- Use only the Public Comps MCP server connected in this session (`https://mcp.publiccomps.com/mcp`). All 22 tools are read-only.
- Never fill a missing Public Comps figure with a remembered or estimated number. If a value is null or a company is not covered, say so.
- Figures the user supplies (for example a private company's ARR) are inputs, not Public Comps data. Label them as user-provided.
- This is data and analysis, not investment advice. Do not give buy, sell or price-target opinions; describe what the comps show.

## Units and conventions

- Money is in USD millions unless a field says otherwise. Ratios are decimals: `0.25` = 25%, so Rule of 40 above 40% is `value: 0.40` in `screen`.
- Multiples are "x" (for example `ev_ntm_revenue`). Show multiples with one decimal and a trailing "x" (6.4x), percentages as whole numbers or one decimal.
- NTM = next twelve months consensus. LTM = last twelve months reported. CY2027E / CY2028E = calendarized consensus.
- Growth can be flagged `ma_distorted` when M&A makes reported growth not comparable. Say so, and prefer organic growth or NTM consensus growth for that company.
- ARR can be reported or implied (latest quarter revenue x 4, `arr_basis`). Say which basis is used when ARR matters.

## Start every request

1. Read [the tool guide](references/tools.md) if you are unsure which tool or parameter to use.
2. Work out the outcome the user wants, not just the keywords. Resolve company names to tickers with `search_companies` once, then reuse the ticker.
3. Pick the narrowest workflow below. Read only that reference, plus another when the request truly combines outcomes.
4. Reuse data already fetched in the conversation instead of calling the same tool again.
5. Ask a question only when a material input cannot be found or safely assumed, such as a private company's ARR or growth, or a peer set the user wants to control.

## Choose a workflow

| User outcome | Read |
| --- | --- |
| New user, "what can you do?", "give me a tour", first session | [First-run tour](references/first-run-tour.md) |
| Comps table, peer comparison, "compare X and Y", trading comps | [Comps table](references/comps-table.md) |
| Sector or cohort valuation versus history, "is SaaS cheap versus its 5-year history?" | [Sector history](references/sector-history.md) |
| Upcoming earnings, earnings preview, what consensus expects | [Earnings preview](references/earnings-preview.md) |
| Screen or rank companies, "is CRWD expensive versus peers?", plain-English valuation check | [Stock screen](references/stock-screen.md) |
| Value a private company from public peers, implied valuation, "what would my company be worth?" | [Private company valuation](references/private-company-valuation.md) |

## Try these prompts

- "Build a cybersecurity comps table with EV/NTM Revenue, NTM growth, FCF margin and Rule of 40, plus median and 75th percentile rows."
- "Is CRWD expensive vs its peers?"
- "Where is high-growth SaaS trading on EV/NTM Revenue versus its 5-year history?"
- "Preview Snowflake's next earnings: date, consensus revenue and EPS, and how it compares with data peers."
- "I work at Hightouch, a private marketing and data activation company. Find the public comps most similar to us and estimate our implied valuation if we have $400M ARR growing 35% with a Rule of 40 of 45. Show the peer table, the growth-adjusted EV/NTM Revenue, and a low / median / high valuation range."

## Output contract

- Lead with the answer: the table, the comparison, or the implied range the user asked for.
- Use Markdown tables for comps. Keep peer rows in one neutral style; do not single out a company with color.
- State the as-of date or period when the tool returns one, and the units.
- Show median and, when available, 25th / 75th percentile rows for peer groups.
- Cite sources: link SEC filing citations the tools return (`explain_metric`, `get_financials`, `get_company_kpis`, filings tools), and otherwise write "Source: Consensus estimates, public filings and company guidance."
- Keep missing values blank or "n.m." (not meaningful). Never turn them into zero.
- Mention plan limits, coverage gaps or suppressed growth only when they affect the result.
- End with one useful next step, such as a sector-history check, an earnings preview, or exporting to Excel or Google Sheets.
