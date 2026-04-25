# CRM Contact Enrichment Agent (n8n)

An n8n workflow that audits existing HubSpot contacts against each school's official website, segments records by trustworthiness, and writes the verdict back so the SDR team always knows which contacts are safe to message.

Built during my Growth Internship at Toddle to keep the APAC outbound CRM clean without manual review cycles.

## What it does

CRMs go stale fast. People change schools, get promoted, or leave. This agent runs a periodic audit on existing HubSpot contacts and segments each record into one of five buckets:

- **VERIFIED** — the contact is still listed on the school's official website with the same role.
- **PROMOTED** — the contact is still on the website but in a higher role.
- **UNVERIFIED** — the contact is no longer findable on the school's website.
- **ACTIVE INTERACTION** — the contact has had recent CRM activity, so we trust HubSpot over the website.
- **NEW ADDED** — a leadership contact found on the school's website who isn't yet in HubSpot.

The verdicts go to a shared Google Sheet that the SDR team uses to prioritize re-engagement.

## How it works

1. **Pull contacts**: queries HubSpot `crm/v3/objects/contacts/search` for the target school's contacts.
2. **Group by school**: collapses contacts by associated school account.
3. **Web research**: Tavily Search finds each school's official website, then Tavily Extract pulls the leadership/about page content.
4. **AI verdict**: an LLM agent compares CRM contacts against the website's leadership list and assigns each contact one of the five segment labels.
5. **Activity check**: contacts with recent HubSpot activity are routed through a separate path that preserves CRM truth over the website.
6. **Output**: clean, segmented results are written to a shared Google Sheet.

## Stack

- **Orchestration**: n8n (self-hosted)
- **LLM**: OpenAI `gpt-4.1-mini` (LangChain Agent node)
- **Web research**: Tavily Search + Extract
- **CRM**: HubSpot
- **Storage**: Google Sheets

## Files

- `crm_contact_enrichment.json` — full workflow

## How to import

1. In your n8n instance, **Workflows → Import from File** → import the JSON.
2. Re-link credentials for OpenAI, HubSpot, Tavily (HTTP header auth), and Google Sheets.
3. Replace placeholder `YOUR_GOOGLE_SHEET_ID` and `YOUR_TAVILY_API_KEY` values.
4. Activate the workflow and trigger it from your scheduler or manually.

## Sanitization note

This is a sanitized export of a workflow that ran in production. All API keys, Google Sheet IDs, and sample contact data have been replaced with placeholders before publishing. The workflow logic and prompt design are intact.

## Author

Kshitij Bhavsar — built as part of the Toddle Growth Internship (Jul 2025 – Apr 2026).
[LinkedIn](https://www.linkedin.com/in/kshitij-bhavsar-baaa2625a/) · [GitHub](https://github.com/MysteriousMan0123)
