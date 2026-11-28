---
name: essentialist
description: Run outbound sales through the Essentialist MCP server - find business contacts, write and send email sequences, read and answer replies, book meetings, and keep the CRM current. Use when the user asks about their leads, pipeline, campaigns, replies, or wants to reach new customers.
---

# Essentialist

Essentialist is a CRM and outbound sales agent with no screens. Its tools come
from the `essentialist` MCP server. If they are missing, the user needs to run
`/mcp` and sign in.

## The rule that matters

Tools that spend money or send email (`buy_leads`, `buy_local_contacts`,
`enrich_records`, `send_email`, `reply_inbound`, `book_meeting`,
`campaign_audience`, `campaign_control`, `create_campaign`, `pause_sales`,
`resume_sales`) first
return a preview. Show the user the preview in plain words (who, how many, what
it costs, what the email says) and call again with `confirm: true` only after
they say yes. A yes covers that one action, not the next one.

## How a typical request goes

0. **Start with `account_status`.** It says what's set up and what's next. A new
   account needs three things before its first campaign: `describe_business`,
   `add_funds` (a Stripe link the user opens; paid tools stay off until then),
   and `sending_domain_setup` then `sending_domain_check` (mail always goes out
   from the customer's own domain).
1. **Learn the business.** Check `company_kb`. If it is thin, ask the owner what
   they sell, prices, service area, the offer to lead with and a booking link,
   then save it with `describe_business`. Never invent any of it.
2. **Find people.** `find_audience` previews counts and cost for free: business
   contacts by title, industry and location, or local businesses on the map
   (`local_query` plus a city or ZIP). Buy with `buy_leads` or
   `buy_local_contacts`. Add the owner's own customers with `import_contacts`.
   Check `pricing` before quoting a number.
3. **Write the sequence.** `generate_sequence` drafts it, or write it yourself
   with `create_campaign`. Short, specific, in the owner's voice, one ask each.
   Show every step and get approval before attaching an audience.
4. **Start it.** `campaign_audience`, then `campaign_control`. A new account's
   first campaign goes to a person for a quick review before it sends; tell the
   user that plainly. Sending starts slow (about 25 a day) and rises as the
   domain proves itself.
5. **Work the replies.** `inbox_list`, `read_thread`, `reply_inbound`. Answer from
   `company_kb`, offer the booking link to interested people, and hand anything
   unclear to the owner instead of guessing.
6. **Report.** `campaign_status`, `leads_funnel`, `crm_summary`. The owner also
   gets a short daily email.

## Limits to respect

- Lead data is business contacts. Do not use it to cold-email consumers. For a
  local consumer business (a mobile car detailer, say), target the businesses
  that buy in volume (dealerships, fleets, property managers) and the owner's
  own past customers.
- If someone asks to stop, use `never_email`. To stop everything, `pause_sales`.
- Do not invent facts, prices, customers or results in any email.
