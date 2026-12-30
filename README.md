# Public Comps for Claude

Comps tables, valuation multiples, consensus estimates and KPIs for public tech, AI, software and fintech companies, with sources.

This plugin connects Claude to the Public Comps MCP server at `https://mcp.publiccomps.com/mcp` and adds the **Public Comps** skill, which tells Claude how to build comps the way an investor would: pick the peer set, use the right multiple for the sector, put growth, margins and KPIs side by side, add median and percentile rows, and cite sources.

## Get started in Claude

1. Open the [Public Comps listing in the Claude Connectors Directory](https://claude.ai/directory/connectors/public-comps).
2. Click **Add** (or **Connect**), sign in with Google or a 6-digit email code, and click **Allow**.
3. Start a new chat and try one of the prompts below.

If the directory listing is not available to you, use this [prefilled custom connector link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Public%20Comps&connectorUrl=https%3A%2F%2Fmcp.publiccomps.com%2Fmcp), which fills in the name **Public Comps** and the URL `https://mcp.publiccomps.com/mcp`.

New accounts start a 30-day Pro trial with no credit card required. All tools are read-only.

### Claude Code

Once the repository is published on GitHub, install the plugin, which adds both the connector and the skill (replace `<github-owner>` with the repository owner):

```text
/plugin marketplace add <github-owner>/publiccomps-claude-plugin
/plugin install public-comps@public-comps
```

Or add only the connector:

```text
claude mcp add --transport http public-comps https://mcp.publiccomps.com/mcp
```

Then run `/mcp`, select `public-comps` and choose **Authenticate**.

## Try these prompts

**Flagship: value a private company from public peers**

> Try: "I work at Hightouch, a private marketing and data activation company. Find the public comps most similar to us and estimate our implied valuation if we have $400M ARR growing 35% with a Rule of 40 of 45. Show the peer table, the growth-adjusted EV/NTM Revenue, and a low / median / high valuation range."

**For professional investors**

> Try: "Build a cybersecurity comps table with EV/NTM Revenue, NTM growth, FCF margin and Rule of 40, plus median and 75th percentile rows."

> Try: "Where is high-growth SaaS trading on EV/NTM Revenue versus its 5-year history?"

> Try: "Preview Snowflake's next earnings: date, consensus revenue and EPS, and how it compares with data peers."

> Try: "Which software companies have NTM revenue growth above 25% and Rule of 40 above 40, sorted by EV/NTM Revenue?"

**For individual investors**

> Try: "Is CRWD expensive vs its peers?"

> Try: "Compare Snowflake and Datadog in plain English."

> Try: "Give me a quick tour of Public Comps."

## What the skill covers

| Workflow | What you get |
| --- | --- |
| [First-run tour](skills/public-comps/references/first-run-tour.md) | A one-prompt tour with a real comps table, sector history and next steps |
| [Comps table](skills/public-comps/references/comps-table.md) | Peer selection, sector-specific primary multiple, growth, margins, KPIs, median and 75th percentile rows, citations |
| [Sector history](skills/public-comps/references/sector-history.md) | EV/NTM Revenue and EV/NTM FCF versus 5-year history, with percentiles |
| [Earnings preview](skills/public-comps/references/earnings-preview.md) | Earnings dates, forward consensus estimates, KPIs such as ARR, net dollar retention and Rule of 40 |
| [Stock screen](skills/public-comps/references/stock-screen.md) | Screens across about 5,200 US companies and plain-English checks like "Is CRWD expensive vs peers?" |
| [Private company valuation](skills/public-comps/references/private-company-valuation.md) | Public peers for a private company and an implied valuation triangulated from peer multiples, growth and Rule of 40 |

The [tool guide](skills/public-comps/references/tools.md) lists the Public Comps MCP tools and parameters the skill uses.

## Coverage

About 5,200 US public companies, with deeper KPI coverage for technology, AI, software and fintech. Private companies other than a small set of curated private AI labs are not covered, so a private-company valuation uses figures you provide.

## Evals

`evals/` contains realistic prompts and graders for the workflows above, including the private-company valuation.

## Data source

Consensus estimates, public filings and company guidance. Nothing produced with this plugin is investment advice.

## Links

- [Documentation](https://docs.publiccomps.com/integrations/mcp-and-api)
- [Support](https://docs.publiccomps.com/mcp/troubleshooting) or team@publiccomps.com
- [Privacy policy](https://publiccomps.com/privacy)
- [Terms of service](https://publiccomps.com/terms)
- [License](LICENSE)
