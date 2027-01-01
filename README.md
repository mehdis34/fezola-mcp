<p align="center">
  <img src="assets/logo.png" alt="Fezola" width="96" height="96">
</p>

<h1 align="center">Fezola: any mailbox in Claude and ChatGPT, a multi-account email MCP server</h1>

<p align="center">
  <b>All your mailboxes in Claude and ChatGPT: OVH, IONOS, Yahoo, iCloud, Outlook, Gmail or any IMAP server, several accounts at once, replies saved as drafts.</b><br>
  One connector for every account you own, with one shared Memory for all your assistants. Beyond mail: Slack, Google Chat, Telegram, WhatsApp Business, Google Calendar, iCloud and other CalDAV calendars, Google Drive, Notion, HubSpot, Stripe, Aircall, GitHub, Search Console, three ad platforms (Google Ads, Microsoft Advertising, OpenAI Ads) and [more connectors](https://fezola.com/en/connectors?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp), several accounts per tool, in Claude, ChatGPT, Grok Build (formerly Cursor), VS Code and any MCP client.
</p>

<p align="center">
  <a href="https://fezola.com/en/lp/multiple-mailboxes?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-start-free"><b>Start free</b></a> ·
  <a href="https://fezola.com?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp">Website</a> ·
  <a href="https://fezola.com/en/docs?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp">Documentation</a> ·
  <a href="https://youtu.be/NPiCLqNoL_0">Demo video</a> ·
  <a href="https://fezola.com/en/pricing?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp">Pricing</a>
</p>

<p align="center">
  <b>English</b> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fezola&connectorUrl=https%3A%2F%2Fapi.fezola.com%2Fmcp"><img alt="Add to Claude" src="https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge"></a>
  <a href="https://cursor.com/en/install-mcp?name=fezola&config=eyJ1cmwiOiJodHRwczovL2FwaS5mZXpvbGEuY29tL21jcCJ9"><img alt="Add to Cursor" src="https://cursor.com/deeplink/mcp-install-dark.svg" height="28"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=fezola&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//api.fezola.com/mcp%22%7D"><img alt="Install in VS Code" src="https://img.shields.io/badge/Install_in-VS_Code-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/Sagargupta16/awesome-mcp-servers"><img alt="Listed in Awesome MCP Servers" src="https://sagargupta.online/awesome-mcp-servers/badge.svg"></a>
</p>

---

Most people have more than one inbox, and many are not Gmail: a work address at OVH, IONOS, Gandi or GoDaddy, a Yahoo, AOL or iCloud account, an Outlook.com or Hotmail, a mailbox on Fastmail, Zoho or any IMAP host. Most also have a Google Chat, a Telegram, a Google Calendar and an iCloud one, several ad accounts (Google Ads, Microsoft Advertising, OpenAI Ads), a couple of Notion workspaces. Fezola is a **hosted remote MCP server** (email over IMAP, plus Gmail OAuth, Outlook.com, Google Chat, Telegram, WhatsApp Business, Google Calendar, CalDAV calendars, Google Ads, Microsoft Advertising, OpenAI Ads, Google Search Console, Slack, Google Drive, Notion, HubSpot, Stripe, Aircall and many others) that puts all of them behind a single connector, so Claude, ChatGPT or any MCP client can answer "what needs my reply today?" across everything. Drafts land in the inbox that got the mail.

Looking for an **IMAP MCP server** without running one yourself? Type your address and password (an app password for iCloud or Gmail) once on [fezola.com](https://fezola.com/en/connectors/imap?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-imap): Fezola looks up the IMAP and SMTP servers for you, and you can still enter them by hand. Then connect `https://api.fezola.com/mcp` with OAuth: no Docker, no local process, no credentials in your MCP client config.

[![Fezola demo](assets/demo.jpg)](https://youtu.be/NPiCLqNoL_0)

> This repository holds the public documentation and client configuration for the hosted Fezola service. The server itself is closed source and runs at `https://api.fezola.com/mcp`.

<p align="center">
  <img src="assets/demo-what-needs-reply.gif" alt="Asking an AI assistant what needs a reply: answers from Gmail, OVH, Google Chat and Telegram, each labeled with its account" width="720">
</p>

## Connect

| | |
|---|---|
| **Server URL** | `https://api.fezola.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with PKCE and dynamic client registration. You sign in to Fezola and approve the assistant on a consent screen. No API key to copy. |
| **Registry** | Official MCP Registry: `com.fezola.app/fezola` |

First [create a free account](https://fezola.com/en/lp/multiple-mailboxes?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp&utm_content=readme-connect) and add your mailboxes and chats. Then add the connector to your client:

### Claude (claude.ai, Desktop, mobile)

Use the **Add to Claude** button above (it opens the form already filled in), or go to **Plugins** (formerly Customize) > **Add** > **Add custom connector**, name it `Fezola`, paste `https://api.fezola.com/mcp`, then sign in.

### ChatGPT

Open the [Fezola plugin page](https://chatgpt.com/plugins/plugin_asdk_app_6af19a1f74e081918140622fb847490c?utm_source=github&utm_medium=readme&utm_campaign=chatgpt-plugin) and click **Install plugin**, then sign in to Fezola. That is all. The plugin works on the Free, Go, Plus and Pro plans; on Business, Enterprise and Edu, the workspace admin decides.

Prefer a manual setup? On ChatGPT web, open **Plugins**, select the plus button, then **Add custom MCP server**. Name it `Fezola`, paste `https://api.fezola.com/mcp`, choose **OAuth**, accept the warning and select **Create as a plugin**. This option depends on your plan and workspace: [which plan you need](https://fezola.com/en/blog/claude-chatgpt-connector-plans?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp).

### Perplexity

Per Perplexity's help page: Plugins > **Add custom** > **Add MCP connector** > **Remote**, name it `Fezola`, paste the URL and choose **OAuth**. We have not tested Fezola in Perplexity ourselves.

### Claude Code

```bash
claude mcp add --transport http fezola https://api.fezola.com/mcp
```

Or as a plugin, from this repository's marketplace:

```bash
/plugin marketplace add mehdis34/fezola-mcp
/plugin install fezola@fezola
```

### Gemini CLI

```bash
gemini extensions install https://github.com/mehdis34/fezola-mcp
```

Then run `/mcp auth fezola` to sign in.

### Grok Build (formerly Cursor)

Use the **Add to Cursor** button above, or add it to `~/.cursor/mcp.json` (Grok Build still reads this file):

```json
{
  "mcpServers": {
    "fezola": { "url": "https://api.fezola.com/mcp" }
  }
}
```

In the Grok Build terminal:

```bash
grok mcp add --transport http fezola https://api.fezola.com/mcp
```

### VS Code

Use the **Install in VS Code** button above, or add it to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "fezola": { "type": "http", "url": "https://api.fezola.com/mcp", "tools": ["*"] }
  }
}
```

### Codex

```bash
codex mcp add fezola --url https://api.fezola.com/mcp
codex mcp login fezola
```

Devin Desktop (formerly Windsurf) and more detail: [email in Grok Build, VS Code, Devin Desktop and Codex](https://fezola.com/en/blog/email-in-cursor-vscode-codex?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp).

Any other client that supports remote MCP servers with OAuth works the same way: give it the URL and follow the sign-in.

## What you can ask

- "What needs my reply today?" One briefing across every mailbox, Google Chat and Telegram.
- "Find the OVH invoice from last month." One search over all accounts, attachments included (PDF, Word, images).
- "Summarize the thread with Paul and draft a reply." The draft lands in the mailbox that received the email; you review and send.
- "Archive the newsletters from this week" or "move this to Receipts."
- "When am I free on Thursday across my Google and iCloud calendars?" Then create the event in the right one.
- "Save the PDF invoices from this thread to my Invoices folder in Drive." The original files are copied from the mailbox to Google Drive, up to 50 MB each.
- "Which customers wrote on WhatsApp today and are still waiting for an answer?" For WhatsApp Business numbers.
- "How did my campaigns do last week across every Google Ads account? Pause the ones over budget." Changes can be checked first, and new campaigns start paused. The same goes for Microsoft Advertising (no simulation mode there) and OpenAI Ads (changes are simulated first).
- "Find the onboarding page in my Notion workspaces."
- "Which pages gained clicks in Search Console this month, and which queries show up in Bing?" Several accounts, one answer.
- "Before my call, what do we know about this company in HubSpot, and what did we last email them?"
- "Show last week's Cloudflare traffic" or "list the DNS records of my domain": Cloudflare, PostHog, DataForSEO, Brevo, ElevenLabs, Zernio (social media), Atlassian and Linear are reached through the relayed-services tools, several accounts each.

## Tools

| Area | Tools |
|---|---|
| Accounts | `list_accounts`, `test_connection`, `rename_account`, `remove_account`, `get_connect_link`, `get_connection_help` |
| Mail: read | `list_recent`, `search_messages`, `get_message`, `get_thread`, `get_attachment`, `list_folders` |
| Mail: drafts | `create_draft`, `reply_draft`, `forward_draft`, `update_draft`, `list_drafts`, `delete_draft` |
| Mail: save attachments | `save_attachments_to_drive` (to a Google Drive account connected to Fezola; up to 50 MB per file) |
| Mail: organize | `mark_as_read`, `mark_as_unread`, `flag_message`, `move_message`, `archive_message`, `trash_message`, `mark_as_spam` |
| Google Chat | `list_chat_spaces`, `list_recent_chat`, `search_chat`, `get_chat_thread`, `send_chat_message`, `reply_chat_message` |
| Telegram | `list_telegram_chats`, `list_recent_telegram`, `search_telegram`, `get_telegram_chat`, `send_telegram_message`, `reply_telegram_message` |
| Calendars (Google Calendar, and CalDAV: iCloud, Fastmail, Posteo, mailbox.org, Infomaniak, Nextcloud, GMX, WEB.DE) | `list_calendar_events`, `find_free_time`, `create_calendar_event`, `update_calendar_event`, `delete_calendar_event`, `respond_to_calendar_event` |
| WhatsApp Business | `whatsapp_list_recent`, `whatsapp_search`, `whatsapp_get_conversation`, `whatsapp_list_templates`, `whatsapp_send_message`, `whatsapp_send_template`, `whatsapp_create_template` |
| Google Ads | `google_ads_list_accounts`, `google_ads_search`, `google_ads_campaign_performance`, `google_ads_keyword_ideas`, `google_ads_mutate`, `google_ads_set_status`, `google_ads_set_budget`, `google_ads_update_campaign`, `google_ads_set_targeting`, `google_ads_add_keywords`, `google_ads_update_keywords`, `google_ads_remove_keywords`, `google_ads_create_ad_group`, `google_ads_update_ad_group`, `google_ads_create_responsive_search_ad`, `google_ads_update_responsive_search_ad` |
| Microsoft Advertising | `msads_list_accounts`, `msads_campaigns`, `msads_ad_groups`, `msads_ads`, `msads_keywords`, `msads_performance`, `msads_create_campaign`, `msads_update_campaign`, `msads_set_status`, `msads_set_budget`, `msads_add_keywords`, `msads_delete` |
| OpenAI Ads | `openai_ads_list_accounts`, `openai_ads_campaigns`, `openai_ads_ad_groups`, `openai_ads_ads`, `openai_ads_insights`, `openai_ads_conversions_insights`, `openai_ads_pixels`, `openai_ads_geo_lookup`, `openai_ads_create_campaign`, `openai_ads_update_campaign`, `openai_ads_set_campaign_status` |
| Google Search Console | `search_console_list_properties`, `search_console_add_property`, `search_console_performance`, `search_console_inspect_url`, `search_console_list_sitemaps`, `search_console_get_sitemap`, `search_console_submit_sitemap`, `search_console_delete_sitemap` |
| Bing Webmaster Tools | `bing_webmaster_list_sites`, `bing_webmaster_traffic`, `bing_webmaster_query_stats`, `bing_webmaster_page_stats`, `bing_webmaster_keyword`, `bing_webmaster_links`, `bing_webmaster_crawl`, `bing_webmaster_url_info`, `bing_webmaster_sitemaps`, `bing_webmaster_submit_sitemap`, `bing_webmaster_submit_urls`, `bing_webmaster_submission_quota` |
| Aircall | `aircall_list_accounts`, `aircall_list_calls`, `aircall_get_call`, `aircall_comment_call`, `aircall_tag_call`, `aircall_list_tags`, `aircall_list_numbers`, `aircall_list_users`, `aircall_list_teams`, `aircall_search_contacts`, `aircall_get_contact`, `aircall_create_contact`, `aircall_update_contact` |
| Pexels (read-only) | `pexels_list_accounts`, `pexels_search_photos`, `pexels_curated_photos`, `pexels_get_photo`, `pexels_search_videos`, `pexels_popular_videos`, `pexels_get_video`, `pexels_list_collections`, `pexels_get_collection_media` |
| Shutterstock | `shutterstock_search_images`, `shutterstock_get_image`, `shutterstock_search_videos`, `shutterstock_get_video`, `shutterstock_search_music`, `shutterstock_account`, `shutterstock_license_image`, `shutterstock_license_video`, `shutterstock_list_licenses`, `shutterstock_download_link`, `shutterstock_list_collections`, `shutterstock_get_collection`, `shutterstock_create_collection`, `shutterstock_add_to_collection`, `shutterstock_remove_from_collection` |
| Twilio | `twilio_list_accounts`, `twilio_list_subaccounts`, `twilio_search_operations`, `twilio_describe_operation`, `twilio_call_operation`, `twilio_explain_error_code`, `twilio_list_messages`, `twilio_get_message`, `twilio_message_stats`, `twilio_lookup_number`, `twilio_lookup_number_data`, `twilio_list_messaging_services`, `twilio_list_senders`, `twilio_list_calls`, `twilio_get_call`, `twilio_usage_and_balance`, `twilio_send_sms`, `twilio_send_whatsapp`, `twilio_make_call`, `twilio_update_messaging_service`, `twilio_update_number_webhooks`, `twilio_buy_number`, `twilio_release_number`, `twilio_cancel_scheduled_message`, `twilio_delete_message` |
| Memory | `remember`, `recall`, `update_memory`, `forget`, `list_memories`, `list_notes`, `read_note`, `create_note`, `update_note` |
| Relayed services (Slack, Notion, Google Drive, Docs, Sheets and Slides, HubSpot, Stripe, ClickUp, Atlassian, Linear, GitHub, GitLab, Vercel, Railway, Sentry, Cloudflare, PostHog, DataForSEO, Brevo, Beehiiv, Klaviyo, Triple Whale, Lifetimely, ElevenLabs, Higgsfield, Zernio, OVHcloud, Wispr Flow) | `search_connector_tools`, `call_connector_tool` |
| Profile and access | `get_profile`, `update_profile`, `list_workspaces`, `list_connected_assistants`, `revoke_assistant` |
| Plan | `get_plan`, `get_upgrade_link`, `get_billing_portal_link`, `list_invoices` |
| Help and requests (not in the ChatGPT plugin) | `report_to_fezola`, `request_connector`, `list_my_requests` |

In Claude, the Aircall, Search Console, Bing Webmaster Tools, Pexels, Shutterstock, Twilio and WhatsApp tools are called through `call_connector_tool`; ChatGPT lists them one by one.

In beta: Meta Ads and custom MCP servers (any remote MCP server you add yourself). New tools appear without reconnecting Fezola in Claude or ChatGPT.

`send_message` exists but is **off by default**: Fezola saves drafts and you send them yourself. Every tool carries MCP annotations (read-only, destructive, idempotent) so clients can ask for confirmation where it matters. The next section lists every tool that can change something.

## Tools that act on your behalf

Most tools only read. The ones below can send, publish, delete, spend or change access. "Marked destructive" means the tool carries the MCP `destructiveHint`, so your assistant asks you to confirm before it runs. That is up to each assistant, not a hard guarantee. The switches are in the Fezola app at [app.fezola.com](https://app.fezola.com): the **Sources** page for each account, and the **MCP connector** page, where **Choose tools** sets what each assistant can see (unticked tools disappear for that assistant right away).

| Family | What it does | Default | Confirmation | How to turn it off |
|---|---|---|---|---|
| Sending email (`send_message`) | Sends an email right away from one of your mailboxes. It cannot be recalled. | **Off.** Until you allow direct sending on a mailbox, Fezola refuses to send from it. | Marked destructive: your assistant asks you to confirm each send. | Sources, the mailbox menu: **Turn off direct sending**. Fezola then only writes drafts. |
| Drafts (`create_draft`, `reply_draft`, `forward_draft`, `update_draft`, `delete_draft`) | Writes, changes or deletes a draft in your Drafts folder. Nothing is sent. A deleted draft cannot be restored; received emails are never deleted. | On | Changing and deleting a draft are marked destructive: your assistant asks you to confirm. Creating one is not. | Choose tools: untick email (this hides every email tool). |
| Organizing email (`move_message`, `archive_message`, `trash_message`, `mark_as_spam`, `mark_as_read`, `mark_as_unread`, `flag_message`) | Moves an email to another folder, the archive, the trash or spam, or marks it read, unread or flagged. Nothing is deleted for good: an email in the trash can be moved back until the trash is emptied. | On | Moving, archiving, trash and spam are marked destructive: your assistant asks you to confirm. Read, unread and flag are not. | Choose tools: untick email. |
| Google Chat (`send_chat_message`, `reply_chat_message`) | Posts a message or a thread reply as you, with files up to 700 KB each. It is sent right away: Google Chat has no drafts. | On | Marked destructive: your assistant asks you to confirm. A retry with the same request id is posted only once. | Sources, the Google Chat account menu: **Turn off sending**. Reading keeps working. |
| Telegram (`send_telegram_message`, `reply_telegram_message`) | Sends a text message or a reply as you, only in a conversation you already have. It is sent right away, never retried, and limited to 20 messages a minute and 200 a day per account. | On | Marked destructive: your assistant asks you to confirm, and must name the conversation. | Sources, the Telegram account menu: **Turn off sending**. Reading keeps working. |
| WhatsApp Business (`whatsapp_send_message`, `whatsapp_send_template`, `whatsapp_create_template`) | Sends a text message or an approved template from your WhatsApp Business number, right away. Free text works only within 24 hours after the contact's last message. Creating a template submits it to Meta's review. Meta may bill messages to your WhatsApp Business account. Limited to 20 messages a minute and 500 a day per number. | On | Sending is marked destructive: your assistant asks you to confirm. In Claude the tools run through `call_connector_tool`, also marked destructive. | Sources, the WhatsApp number: turn off sending. Reading keeps working. |
| Saving attachments (`save_attachments_to_drive`) | Copies email attachments to your Google Drive as the original files. An existing file is never replaced, and the emails are not changed. | On once you connect Google Drive | Marked destructive: your assistant asks you to confirm. | Remove the Google Drive account, or untick Google Drive in Choose tools. |
| Calendar (`create_calendar_event`, `update_calendar_event`, `delete_calendar_event`, `respond_to_calendar_event`) | Creates, changes or deletes events, and accepts, declines or answers maybe to invitations. Guests are told only if you ask. In Google Calendar, a deleted event stays in the trash for 30 days. | On | Changing, deleting and answering are marked destructive: your assistant asks you to confirm. Creating is not. | Choose tools: untick Google Calendar. |
| Google Drive, Docs, Sheets and Slides (through `call_connector_tool`) | Creates, edits, copies and shares files, and moves them to the trash. No tool deletes a file for good. | On once you connect the account | Every tool that is not on Fezola's read-only list is marked destructive: your assistant asks you to confirm. | Choose tools: untick the service, or remove the account. |
| Google Ads | Changes campaigns, budgets, targeting, keywords, ads and ad groups, and enables, pauses or removes them. A higher budget can spend more real money. | On | Every change is marked destructive: your assistant asks you to confirm. Creating an ad or ad group is not, and both start paused. `validateOnly` lets Google check a change without applying it. | Choose tools: untick Google Ads. |
| Microsoft Advertising | Creates and changes campaigns, budgets and status, adds keywords, and deletes campaigns, ad groups, ads or keywords (a deletion cannot be undone). There is no simulation mode. | On | Changes, status, budgets and deletions are marked destructive: your assistant asks you to confirm. Creating a campaign or adding keywords is not; new campaigns start paused. | Choose tools: untick Microsoft Advertising. |
| OpenAI Ads | Creates and changes campaigns, budgets and status. Archiving cannot be undone. | On | Changes and status are marked destructive: your assistant asks you to confirm. Every write is only simulated unless the assistant turns simulation off, and new campaigns start paused. | Choose tools: untick OpenAI Ads. |
| Search Console and Bing Webmaster Tools | Adds a Search Console property, submits or removes sitemaps, and submits URLs to Bing within its daily quota. | On | In Claude they run through `call_connector_tool`, marked destructive: your assistant asks you to confirm. Listed one by one (ChatGPT), only removing a sitemap is marked destructive. | Choose tools: untick the service. |
| Aircall | Creates and updates contacts, and adds comments and tags to calls. No tool places a call, sends a text or deletes anything. | On | In Claude they run through `call_connector_tool`, marked destructive: your assistant asks you to confirm. Listed one by one (ChatGPT), only updating a contact is marked destructive. | Choose tools: untick Aircall. |
| Relayed services (`call_connector_tool`) | Runs a tool of the connected service (Notion, GitHub, Cloudflare and the others above), which can create, change or delete data there. | On once you connect the account | `call_connector_tool` is marked destructive: your assistant asks you to confirm. Listed one by one (ChatGPT), each tool keeps the service's own hint. Some of these tools spend money when the service offers them, such as buying a domain on Vercel or ordering at OVHcloud: Fezola marks them destructive so your assistant asks first, and in a team only the person who connected the account can use them. | Choose tools: untick the service, or remove the account. |
| Twilio (`twilio_send_sms`, `twilio_send_whatsapp`, `twilio_make_call`, `twilio_buy_number`, `twilio_release_number`, `twilio_call_operation` and the other write tools) | Sends SMS and WhatsApp messages, places calls, buys or releases phone numbers, changes settings and deletes data, with your own Twilio API key. All of this is real and may be billed by Twilio to your account: a bought number is billed every month until it is released. Each request is sent once and never retried. | Sending (SMS, WhatsApp, calls, verification codes): **on**, with a confirmation in your assistant. Buying (phone numbers and usage-billed operations such as AI search, transcription operators and messaging campaigns): **on**, with a confirmation in your assistant; in a team, only for the person who connected the account. Creating or rotating keys and tokens: **on**, with a confirmation. | Sending, calling, buying, releasing, changing and deleting are marked destructive: your assistant asks you to confirm. In Claude they run through `call_connector_tool`, also marked destructive. | Sources, the Twilio account, **Permissions**: one switch each for sending and calls, buying or releasing numbers and any billed operation, deleting, and configuration. A switched-off family is refused before anything reaches Twilio. |
| Shutterstock (`shutterstock_license_image`, `shutterstock_license_video`) | Licenses (buys) an image or a video on your Shutterstock subscription. It spends download credits and cannot be undone or refunded. Fezola first checks that the subscription is yours, has downloads left and covers the size; otherwise nothing is licensed. An asset already licensed on that subscription is not bought again, and a license is never retried. | **On**, with a confirmation in your assistant. In a team, only the person who connected the account can license. | Marked destructive: your assistant asks you to confirm. In Claude they run through `call_connector_tool`, also marked destructive. | Sources, the Shutterstock account, **Permissions**: **License images and videos**: switch it off to refuse every license. |
| Memory (`remember`, `update_memory`, `forget`, `create_note`, `update_note`) | Saves, changes or deletes what your assistants remember about you, inside Fezola only. `forget` deletes for good. | On | Changing and deleting are marked destructive: your assistant asks you to confirm. Saving is not. | Memory page: turn off **Assistants can write** (read only), or untick Memory in Choose tools. |
| Accounts and access (`remove_account`, `revoke_assistant`) | Removes a source from Fezola (its stored access is erased; nothing is deleted in the mailbox or chat), or removes another assistant's access to Fezola. | Always available | Marked destructive: your assistant asks you to confirm. | Cannot be turned off. You can connect the source or the assistant again. |
| Plan (`get_upgrade_link`, `get_billing_portal_link`) | Creates a Stripe link that you open yourself to subscribe or manage billing. No tool pays, charges you or changes your plan. | Always available | Not marked destructive: nothing happens until you open the link. | Cannot be turned off. |

## Guides

- [Multiple Gmail accounts in Claude](https://fezola.com/en/guides/multiple-gmail-accounts-in-claude?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [All your inboxes in Claude](https://fezola.com/en/guides/all-your-inboxes-in-claude?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [IMAP MCP server](https://fezola.com/en/guides/imap-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Outlook.com and Hotmail in Claude and ChatGPT](https://fezola.com/en/blog/outlook-hotmail-claude-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=outlook)
- [iCloud Mail in Claude](https://fezola.com/en/guides/icloud-mail-in-claude?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Yahoo Mail in Claude and ChatGPT](https://fezola.com/en/guides/yahoo-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Google Chat in Claude and ChatGPT](https://fezola.com/en/guides/google-chat-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Telegram in Claude and ChatGPT](https://fezola.com/en/guides/telegram-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [iCloud and other CalDAV calendars in Claude and ChatGPT](https://fezola.com/en/connectors/caldav?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Save email attachments to Google Drive](https://fezola.com/en/blog/save-email-attachments-to-google-drive?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Connect a business email on your own domain](https://fezola.com/en/blog/connect-custom-domain-email-to-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Aircall in Claude and ChatGPT](https://fezola.com/en/guides/aircall-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Is it safe to connect your email to AI?](https://fezola.com/en/guides/is-it-safe-to-connect-email-to-ai?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Claude connectors vs MCP: which one to pick](https://fezola.com/en/blog/claude-connectors-vs-mcp?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Send email from Claude and ChatGPT over SMTP](https://fezola.com/en/blog/smtp-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Connect n8n to Fezola's MCP server](https://fezola.com/en/guides/n8n-mcp-client?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Instagram MCP servers compared](https://fezola.com/en/blog/instagram-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)

Mailbox settings and fixes:

- [IMAP authentication failed, but the password is right](https://fezola.com/en/blog/imap-authentication-failed-correct-password?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [You receive email but cannot send](https://fezola.com/en/blog/emails-not-sending-smtp?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)
- [Titan Mail settings (IMAP and SMTP)](https://fezola.com/en/blog/titan-mail-in-claude-and-chatgpt?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp)

## Security and privacy

- Messages are read live when the assistant asks. Fezola keeps no copy of your mailbox. Two exceptions: WhatsApp Business messages, kept encrypted for 30 days, and Memory, which can save useful facts from what your assistants read (you can turn off its automatic enrichment and delete any note).
- Mailbox passwords and OAuth tokens are encrypted at rest and never leave the server.
- Each access token only sees the accounts of the user who approved it. You can revoke any assistant at any time.
- Google Chat and Telegram: the assistant reads, and sends a message or a reply only when you ask (you confirm each send in the assistant). Sending can be switched off per account in Sources to stay read-only. Telegram sends text only, in conversations the account already has.
- Full details: [privacy policy](https://fezola.com/en/privacy?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp). Vulnerability reports: [security.txt](https://fezola.com/.well-known/security.txt).

## Plans

- **Free**: unlimited sources, 50 tool calls a day (reset at midnight, Paris time). Tools to connect, manage your account or your plan are not counted.
- **Pro**: unlimited tool calls. 9 EUR a month or 90 EUR a year in Europe, 11 USD a month or 110 USD a year elsewhere. Every new account gets a 14-day Pro trial, no card needed.
- **Team**: per seat, 11 EUR a month or 108 EUR a year in Europe, 13 USD a month or 130 USD a year elsewhere. 2 seats minimum.

## Screenshots

| Your sources | The connector | Consent |
|---|---|---|
| ![Sources](assets/app-sources.png) | ![Connector](assets/app-connector.png) | ![Consent](assets/app-consent.png) |

## Support

- In the [Fezola app](https://app.fezola.com/?utm_source=github&utm_medium=readme&utm_campaign=fezola-mcp): account menu, **Help and requests**. Report a problem, request a connector, ask a question or suggest an idea, then follow its status.
- From your assistant (not in ChatGPT): "Report this problem to Fezola". You see the exact text first, and it is sent once you agree.
- Email: [support@fezola.com](mailto:support@fezola.com)
- Issues and feature requests: [open an issue](../../issues) in this repository. Which tool should come next?

## License

The documentation and configuration examples in this repository are under the [MIT License](LICENSE). The Fezola service is proprietary.
