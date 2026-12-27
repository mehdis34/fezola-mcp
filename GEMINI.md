# Fezola

Fezola gives you access to the user's accounts across tools through one MCP server, several accounts per tool: mailboxes (Gmail, Outlook.com, iCloud, OVH, any IMAP server), Google Chat, Telegram, WhatsApp Business, calendars (Google Calendar, iCloud and other CalDAV calendars), Google Search Console, Bing Webmaster Tools, Aircall, ad platforms (Google Ads, Microsoft Advertising, OpenAI Ads) and relayed services such as Notion, Google Drive, Slack, HubSpot, Stripe, GitHub, Cloudflare, PostHog, DataForSEO, Brevo, ElevenLabs, Zernio, Atlassian and Linear.

- Start with `list_accounts` to see the connected sources, or `list_recent` for a briefing across all of them.
- `search_messages` searches every mailbox at once unless you pass an `accountId`.
- Email: save drafts with `create_draft`, `reply_draft` or `forward_draft` and let the user send them.
- Google Chat, Telegram and WhatsApp Business messages are sent right away, with no draft: show the exact text and get the user's confirmation first. Calendars and the ad platforms can be read and changed; Google Ads changes can be checked first with `validateOnly`, OpenAI Ads changes with `dryRun`.
- Relayed services (Notion...): `search_connector_tools` finds their tools, `call_connector_tool` runs one on a given account.
- If a tool says no source is connected, give the user the link from `get_connect_link`.
