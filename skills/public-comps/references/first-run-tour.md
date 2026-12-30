# First-run tour

Use this when a new user asks what Public Comps can do, asks for a tour or demo, or has just connected and has no specific question. Goal: show real output in one prompt, then offer the next step.

## Budget

- Aim for 4 to 6 tool calls. Do not pull full price histories or long filing text.
- Use companies the user names. Otherwise use well-known covered names such as CRWD, SNOW and DDOG.

## Flow

1. `get_comps_table` with `category: "Cybersecurity"`, `preset: "saas_kpis"`, `include_markdown: true`, `summary_rows: true`. This shows a peer table with growth, margins, Rule of 40, net dollar retention and ARR.
2. `get_sector_multiples` with `sector: "cybersecurity"`, `metrics: ["ev_ntm_revenue", "ev_ntm_fcf"]`. This shows where the sector trades versus its own history (current percentile).
3. `get_earnings_calendar` with `tickers: ["CRWD", "SNOW", "DDOG"]` to show the next earnings dates.
4. Optional, if the user seems like a professional investor: `get_estimates` with `ticker: "SNOW"` for forward consensus.

If a tool returns a plan or trial message, show what did load and pass the message on as written, including the upgrade link and team@publiccomps.com.

## Output

Start with one sentence on what Public Comps does. Then:

1. **Comps table**: the Markdown table from step 1, trimmed to about 10 rows plus the median row.
2. **Sector versus history**: one or two sentences, for example "Cybersecurity trades at X.Xx EV/NTM Revenue, the Nth percentile of its history since 2014."
3. **Coming up**: the next earnings dates from step 3.

Then ask which describes the user, and offer matching prompts:

**For professional investors**
- "Build a cybersecurity comps table with EV/NTM Revenue, NTM growth, FCF margin and Rule of 40, plus median and 75th percentile rows."
- "Where is high-growth SaaS trading on EV/NTM Revenue versus its 5-year history?"
- "Value a private company I am evaluating from its public peers: I will give you its ARR, growth and margins."

**For individual investors**
- "Is CRWD expensive vs its peers?"
- "Compare Snowflake and Datadog in plain English."
- "Which software companies are growing faster than 25% and trade below the sector median EV/NTM Revenue?"

Mention that the same data can be exported to Excel or Google Sheets by paying subscribers, and that questions go to team@publiccomps.com.
