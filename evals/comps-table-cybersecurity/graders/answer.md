type: llm
weight: 3
---

PASS if the response calls get_comps_table for cybersecurity, includes the requested columns, shows median and 75th percentile rows, uses consistent units (x for multiples, % for ratios), and cites "Consensus estimates, public filings and company guidance". FAIL if columns are missing, no summary rows are shown, ratios are shown as raw decimals without conversion, or figures are invented.
