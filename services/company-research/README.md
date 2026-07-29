# Company Research

Research a company and generate a structured business report with sources.

## One-line Description

Turn a company name or website into a structured research report for sales, BD, investment, FDE discovery, and founder decision-making.

## Use Cases

- Sales account research
- Customer discovery
- Competitor analysis
- FDE pre-delivery research
- Investor or partner background research
- Market mapping

## Inputs

| Field | Type | Required | Description |
|---|---|---:|---|
| company | string | yes | Company name or website |
| research_goal | string | no | Why this research is needed |
| focus_areas | string[] | no | Product, customers, funding, competitors, GTM, technology |
| output_language | enum | no | `en` or `zh` |
| max_sources | integer | no | Maximum number of sources to use |

## Outputs

| Field | Type | Description |
|---|---|---|
| summary | string | Short executive summary |
| company_profile | object | Company profile |
| key_findings | string[] | Key findings |
| opportunities | string[] | Opportunities for sales, FDE, or partnership |
| risks | string[] | Risks or uncertainties |
| recommended_next_steps | string[] | Recommended actions |
| sources | object[] | Source list |
| report_markdown | string | Human-readable report |

## How It Works

1. Search public web sources.
2. Scrape and clean relevant pages.
3. Extract company facts and signals.
4. Summarize findings with citations.
5. Return JSON and Markdown artifacts.

## Limitations

- Only public information should be used.
- Do not infer private personal data.
- Mark uncertain information clearly.
- Do not provide legal, financial, or investment advice.

