---
name: essentialist
description: Run outbound sales through the Essentialist MCP server - find business contacts, write and send email sequences, read and answer replies, book meetings, and keep the CRM current. Use when the user asks about their leads, pipeline, campaigns, replies, or wants to reach new customers.
---

# Essentialist

Essentialist is a CRM and outbound sales agent with no screens. Its tools come
from the `essentialist` MCP server. If they are missing, the user needs to run
`/mcp` and sign in.

## The rule that matters

Tools that spend money or send email (`buy_leads`, `enrich_records`,
`send_email`, `reply_inbound`, `book_meeting`, `campaign_audience`,
`campaign_control`, `create_campaign`, `pause_sales`, `resume_sales`) first
return a preview. Show the user the preview in plain words (who, how many, what
it costs, what the email says) and call again with `confirm: true` only after
they say yes. A yes covers that one action, not the next one.

## How a typical request goes

1. **Learn the business.** Check `company_kb` before writing anything. If it is
   thin, ask the user what they sell, their prices, where they work, and what
   offer they want to lead with.
2. **Find people.** Describe the audience as job titles, industries, company
   size and location, then `buy_leads` to preview count and cost. Clean the list
   before buying: drop vendors and competitors, wrong titles, and duplicates.
   `filter_leads`, `preview_list` and `save_list` slice what is already there.
3. **Write the sequence.** `generate_sequence` drafts it, or write it yourself
   with `create_campaign`. Keep emails short, specific and in the owner's voice,
   with one ask each. Show every step to the user and get approval before
   attaching an audience.
4. **Start it.** `campaign_audience`, then `campaign_control` to activate. Mail
   starts within about 12 minutes.
5. **Work the replies.** `inbox_list`, `read_thread`, `reply_inbound`. Answer from
   `company_kb`. Hand anything unclear to the owner instead of guessing.
6. **Report.** `campaign_status`, `leads_funnel`, `crm_summary`.

## Limits to respect

- Lead data is business contacts. Do not use it to cold-email consumers. For a
  local consumer business (a mobile car detailer, say), target the businesses
  that buy in volume (dealerships, fleets, property managers) and the owner's
  own past customers.
- If someone asks to stop, use `never_email`. To stop everything, `pause_sales`.
- Do not invent facts, prices, customers or results in any email.
